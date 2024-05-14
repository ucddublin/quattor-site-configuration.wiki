# Finish Configuring the Aquilon Users

- Ensure you are still logged in as the `aquilon` user.
- Define some settings again, just in case they have not persisted from earlier:
```bash
# As 'aquilon' user
kerberos_realm="EXAMPLE.NET"
```

## Finalise the Configuration of the Aquilon User

- Delete some accounts that were created by default when the aquilon database was instantiated (we will be using the uid/gid these accounts use):
```bash
aq del_user --username otheruser
aq del_user --username orphantestuser
```

- Add the `aquilon` user to the Aquilon configuration data base:
```bash
# As 'aquilon' user
aq add_user --user aquilon --uid 2002 --gid 2002 --home_directory /home/aquilon --full_name "Aquilon Broker"
```

- Make the Kerberos realm used a trusted realm so the user can add a sandbox:
```bash
# As 'aquilon' user
aq update_realm --realm ${kerberos_realm} --trusted
```

- Return to the `root` user:
```bash
# Logout to return to the 'root' user
exit
```

## Create Linux and Aquilon User Accounts for Other Users

- Login as `root` user.
- To change the default location where a user's home directory is created when their Linux account is created, save this patch as `useradd.diff`:
```patch
cat << EOF > useradd.diff
--- /etc/default/useradd	2019-08-06 14:44:46.000000000 +0100
+++ /etc/default/useradd	2020-02-24 17:43:38.638775840 +0000
@@ -1,6 +1,6 @@
 # useradd defaults file
 GROUP=100
-HOME=/home
+HOME=/var/quattor/templates
 INACTIVE=-1
 EXPIRE=
 SHELL=/bin/bash
EOF

```

- Backup the `/etc/default/useradd` file and patch it:
```bash
# As 'root' user
cp -a /etc/default/useradd /etc/default/useradd.bak
patch /etc/default/useradd < useradd.diff
```

- Create a Linux user account for the `kay` user, then configure SSH and Git for `kay`:
```bash
# As 'root' user
# Define the 'kay' user
user="kay"
user_name="Kay McNulty"
id=1000

# Create the 'kay' user account
groupadd --gid $id $user
useradd --uid $id -g $user --comment "${user_name}" $user
usermod -a -G ssh $user

# Change the mode on the user's home directory so that the broker can create files in it
chmod 755 /var/quattor/templates/$user

# Switch user to the 'kay' user
su -l $user

# Define domain name (again, as we have switched users), user name and email address for the 'kay' user
domain_name="example.net"
user_name="Kay McNulty"
user_email="kay.mcnulty@${domain_name}"

# Prepare the SSH configuration for the 'kay' user
mkdir .ssh
chmod 700 .ssh
touch .ssh/authorized_keys
chmod 600 .ssh/authorized_keys

# Configure Git for the 'kay' user
git config --global user.name "${user_name}"
git config --global user.email "${user_email}"
git config --global color.ui "auto"
git config --global core.editor "vim"
git config --global alias.st "status"
git config --global alias.br "branch"
git config --global alias.cm "commit"
git config --global alias.co "checkout"

# Logout to return to the 'root' user
exit

# Add your public to the 'kay' user's authorized_keys file
cat id_rsa.pub >> /var/quattor/templates/${user}/.ssh/authorized_keys
```

- Create the `kay` principal in the Kerberos database:
```bash
# As 'root' user
bash>  kadmin.local
kadmin.local:  addprinc kay
kadmin.local:  addprinc kay/aquilon.example.net
kadmin.local:  ktadd -k /var/spool/keytabs/aquilon kay/aquilon.example.net@EXAMPLE.NET
kadmin.local:  quit
```

You will be prompted to supply a password for these two principals. I chose a different password for each. Note that, by design, a principal cannot have both a password and a keytab in Kerberos. If a malicious user were to obtain a keytab stolen from another user, the malicious user could impersonate the other user without the other user's knowledge.

- Switch user to the `aquilon` user:
```bash
# As 'root' user
su -l aquilon
```

- Add the `kay` user to Aquilon:
```bash
# As 'aquilon' user
# Define the 'kay' user (again, as we have switched users)
user="kay"
user_name="Kay McNulty"
id=1000

# Add the 'kay' user to the Aquilon configuration data base
aq add_user --user $user --uid $id --gid $id --home_directory /var/quattor/templates/$user --full_name "${user_name}"

# Logout to return to the 'root' user
exit
```

- Switch user to the `kay` user:
```bash
# As 'root' user
su -l $user
```

- Authenticate with Kerberos and run `aq status` in order to make your first connection as the `kay` principal:
```bash
# As 'kay' user
kinit
aq status

# Logout to return to the 'root' user
exit
```

- Switch user to the `aquilon` user:
```bash
# As 'root' user
su -l aquilon
```

- Assign an Aquilon role to the `kay` user to give them the appropriate permissions:
```bash
# As 'aquilon' user
# Define 'kay' user again, as we have switched users
user="kay"
kerberos_realm="EXAMPLE.NET"

# Assign the required role to the 'kay' user
aq permission --principal ${user}@${kerberos_realm} --role aqd_admin
```
