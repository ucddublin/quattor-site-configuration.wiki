# Setup the Aquilon Broker

- Define some of the network settings again, in case they have not persisted from earlier:
```bash
# As 'root' user
domain_name="example.net"
```

## Configure the Aquilon Broker
- Save this patch as `aqd.conf.diff`:
```patch
cat << EOF > aqd.conf.diff
--- /etc/aqd.conf       2022-02-08 16:19:41.364758311 +0000
+++ /etc/aqd.conf       2022-02-11 16:25:09.029878632 +0000
@@ -21,17 +21,19 @@
 # Could be repaced with /etc/passwd, used by refresh_user
 user_list_location =
 
+# User added lines
+keytab = /var/spool/keytabs/aquilon
+
 ###############################################################################
 
 [database]
-#database_section = database_postgresql
-database_section = database_sqlite
+database_section = database_postgresql
 
 [database_postgresql]
+server = aquilon.${domain_name}
+dbuser = aquilon
 dbname = aquilon
-
-[database_sqlite]
-dbfile = %(quattordir)s/aquilondb/aquilon.db
+password_file = /etc/aqd/password
 
 ###############################################################################
 
@@ -62,14 +64,15 @@
 get_camtable =
 
 # Used by pxeswitch command
-aii_installfe =
+aii_installfe = /usr/sbin/aii-installfe --cfgfile /etc/aii/aii-installfe.conf
+installfe_cdburl = http://aquilon.${domain_name}/profiles
 
 # Used by get command
 mean = %(srcdir)s/tests/fakebin/fake_mean
 
 # Git config
 # default to binary available in PATH
-git =
+git = /usr/bin/git
 git_daemon = /usr/libexec/git-core/git-daemon
 
 # default to binary available in PATH
@@ -126,7 +129,7 @@
 # any interface name format will be allowed
 [interface_name_regex]
 # Interface model name field validation regex
-public = ^[a-z]+\d+[a-z]?$
+public = ^(eth\d+|p[1-9]+\d*p[1-9]+\d*|em[1-9]+\d*|((P[1-9]+\d*)(?=(en|wl|ww)s)|)(en|wl|ww)((o[1-9]+\d*)|(s[1-9]+\d*(f\d+)?(d\d+)?)|(p\d+s\d+(f\d+)?((d|u)\d+)?)|x[0-9a-f]{12}))$
 management = ^[a-z]+\d*$
 vlan = ^[a-z]+\d*\.[1-9]\d*$
 # Linux: ncm-networks wants "bond.*", but Netapp is more relaxed
@@ -135,4 +138,4 @@
 ###############################################################################
 
 [protocols]
-directory = /usr/local/lib/aquilon/protocols/lib/python
+directory = /usr/lib/python2.7/site-packages
EOF

```

- Copy the example broker configuration file to `/etc/aqd.conf` and patch it:
```bash
# As 'root' user
cp /opt/aquilon/etc/aqd.conf.noms /etc/aqd.conf
patch /etc/aqd.conf < aqd.conf.diff
```

- Create a file in which to store the password that the Aquilon broker will use to access the database:
```bash
# As 'root' user
echo "changemequickly" > /etc/aqd/password
```

You should update the password in `/etc/aqd/password` with something more secure than the password used in the example above.

- Now add a path to the `$PATH` environment variable for the Aquilon binaries, define the `$AQDCONF` environment variable to be the path to the Aquilon configuration file `/etc/aqd.conf` and make `aq` and alias of `aq.py` with this profile script:
```bash
cat << 'EOF' > /etc/profile.d/aquilon.sh
# /etc/profile.d/aquilon.sh - Environment configuration for Aquilon

AQDCONF=/etc/aqd.conf
export AQDCONF

PATH=/opt/aquilon/bin:$PATH
export PATH

alias aq='aq.py'
EOF

```

## Configure the Aquilon Database
- Comment out lines 145 - 150 in `/opt/aquilon/lib/aquilon/aqdb/model/network.py` to remove the constraint in the network table that is illegal pgsql syntax [1]:
```bash
# As 'root' user
sed -i '145,150 {s/^/#/}' /opt/aquilon/lib/aquilon/aqdb/model/network.py
```

- Login to the database server:
```bash
# Switch user to the 'postgres' user
su -l postgres

# Connect to the database server and switch to the 'aquilon' database
psql
\c aquilon
```

- Set the password for the `aquilon` database:
```sql
-- The password should be the same string as in '/etc/aqd/password'
ALTER USER aquilon WITH PASSWORD 'changemequickly';
QUIT;
```

- Return to the `root` user:
```bash
# Logout to return to the 'root' user
exit
```

- Populate the Aquilon database:
```bash
# Switch user to the 'aquilon' user
su -l aquilon

# Authenticate with Kerberos as the 'aquilon' principal
# You will need to supply the kerberos password for 'aquilon@SINGER.AC.UK' you created earlier
kinit

# Populate the aquilon database by running this script
/opt/aquilon/tests/aqdb/build_db.py
```

## Check the Configuration with the Test Aquilon Broker
- Run a test instance of the Aquilon broker to check it is working properly:
```bash
# As 'aquilon' user
/opt/aquilon/tests/dev_aqd.sh
```

- **From another window**, login as the `aquilon` user and run the following command:
```bash
# As 'aquilon' user
aq status
```

The command should produce output like so:
```
[aquilon@aquilon ~]$ aq status
Aquilon Broker TRAIN_DIST_aquilon/aqd/1.16.5
Server: aquilon.example.net
Database: aquilon@aquilon.example.net/aquilon
Sandboxes: /var/quattor/templates
Connected as: aquilon@EXAMPLE.NET [aqd_admin]
```

- In the original window, use `<CTRL> c` to quit the test instance of the broker and run `exit` to log out as the `aquilon` user and return to the `root` user:
```bash
# As 'aquilon' user
<CTRL> c

# Return to 'root' user
exit
```

## Prepare the Production Aquilon Broker

- Copy the boiler-plate systemd unit file to the appropriate location:
```bash
# As 'root' user
cp /opt/aquilon/etc/systemd/aquilon-broker.service /usr/lib/systemd/system/
```

Note: The next two steps will become unnecessary once issue [#133](https://github.com/quattor/aquilon/issues/133) has been resolved.

- Save this patch as `aquilon-broker.service.diff`:
```patch
cat << 'EOF' > aquilon-broker.service.diff
--- /lib/systemd/system/aquilon-broker.service  2020-02-20 12:16:57.004252740 +0000
+++ /lib/systemd/system/aquilon-broker.service  2020-02-20 14:39:44.924563658 +0000
@@ -7,7 +7,7 @@
 EnvironmentFile=/etc/sysconfig/aqd
 # Update python path to reflect your configuration. If a virtualenv is used, be sure to use the python path
 # for the virutalenv
-ExecStart=/usr/bin/python ${TWISTD} --logfile=${LOGFILE} --pidfile=${PIDFILE} aqd --config=${CONF_FILE}"
+ExecStart=/usr/bin/python ${TWISTD} --logfile=${LOGFILE} --pidfile=${PIDFILE} aqd --config=${CONF_FILE}
 Restart=always
 SyslogIdentifier=aqd
 User=aquilon
EOF

```

- Apply the patch to `/lib/systemd/system/aquilon-broker.service`:
```bash
# As 'root' user
patch /lib/systemd/system/aquilon-broker.service < aquilon-broker.service.diff
```

- Reload the systemd manager configuration to inform systemd of the new unit file:
```bash
# As 'root' user
systemctl daemon-reload
```

- Save this patch as `aqd.diff`:
```patch
cat << EOF > aqd.diff
--- /etc/sysconfig/aqd	2020-02-20 12:16:57.004252740 +0000
+++ /etc/sysconfig/aqd	2020-02-20 14:44:24.558067758 +0000
@@ -1,6 +1,6 @@
 PROG="aqd"
-PIDFILE=/var/run/aquilon/aqd.pid
-TWISTD=/usr/bin/aqd.py
+PIDFILE=/var/quattor/run/aqd.pid
+TWISTD=/opt/aquilon/sbin/aqd.py
 CONF_FILE="/etc/aqd.conf"
 LOGFILE=/var/log/aquilon/aqd.log
 LOCKFILE=/var/lock/subsys/aqd
EOF

```

- Copy the boiler-plate sysconfig file to `/etc/sysconfig/aqd` and patch it:
```bash
# As 'root' user
cp /opt/aquilon/etc/sysconfig/aqd /etc/sysconfig/
patch /etc/sysconfig/aqd < aqd.diff
```

## Start the Production Aquilon Broker
- Enable and start the production Aquilon broker then check its status:
```bash
# As 'root' user
systemctl enable aquilon-broker.service
systemctl start aquilon-broker.service
systemctl status aquilon-broker.service
```

- Test the Production Aquilon Broker:
```bash
# Switch user to the 'aquilon' user
su -l aquilon

# Check that you are still authenticated from earlier
klist

# Authenticate with Kerberos as the 'aquilon@SINGER.AC.UK' principal if you are not already authenticated from before
kinit

# Query the status of the aquilon broker
aq status
```

The command should produce output like so:
```
[aquilon@aquilon ~]$ aq status
Aquilon Broker TRAIN_DIST_aquilon/aqd/1.16.5
Server: aquilon.example.net
Database: aquilon@aquilon.example.net/aquilon
Sandboxes: /var/quattor/templates
Connected as: aquilon@EXAMPLE.NET [aqd_admin]
```

- Return to the `root` user by logging out:
```bash
# As 'aquilon' user
exit
```

## Enable the Broker to Create New Sandboxes for Users

- Start a `visudo` session to create a sudo rule that will allow the `aquilon` user to execute `/bin/chown` as `root` so it can set the correct ownership of new sandboxes:
```bash
# As 'root' user
visudo -f /etc/sudoers.d/aquilonbroker
```

- Add the following content to `/etc/sudoers.d/aquilonbroker`:
```
aquilon ALL=(root)      NOPASSWD:       /bin/chown
```

## References
[1] The script `build_db.py` is [broken for postgresql](https://github.com/quattor/aquilon/issues/81).
