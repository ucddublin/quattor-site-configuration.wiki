# Core Software and Repository Installation

- Define some parameters again, in case they have not persisted from earlier:
```bash
domain_name="example.net"
```

- Set the hostname of the server:
```bash
hostnamectl set-hostname aquilon.${domain_name}
```

## Install the Base Repositories

- Install the Quattor RPM key and the base repositories:
```bash
rpm --import http://yum.quattor.org/GPG/RPM-GPG-KEY-quattor-jrha

# KNC package
yum-config-manager --add-repo http://chemeng2.ucd.ie/software/apps/aarch64/el7
echo 'gpgcheck=0' >> /etc/yum.cfg.repos.d/chemeng2.ucd.ie_software_apps_aarch64_el7.repo

# Protocol buffer packages
yum-config-manager --add-repo http://chemeng2.ucd.ie/software/python2/aarch64/el7
echo 'gpgcheck=0' >> /etc/yum.cfg.repos.d/chemeng2.ucd.ie_software_python2_aarch64_el7.repo

# Other python packages
yum-config-manager --add-repo http://chemeng2.ucd.ie/software/python2/noarch/el7
echo 'gpgcheck=0' >> /etc/yum.cfg.repos.d/chemeng2.ucd.ie_software_python2_noarch_el7.repo

# Still more python packages
yum-config-manager --add-repo http://mirror.wd6.net/centos-altarch/7/cloud/aarch64/openstack-queens
echo 'gpgcheck=0' >> /etc/yum.cfg.repos.d/mirror.wd6.net_centos-altarch_7_cloud_aarch64_openstack-queens.repo
echo 'includepkgs=python-characteristic,python-service-identity' >> \
/etc/yum.cfg.repos.d/mirror.wd6.net_centos-altarch_7_cloud_aarch64_openstack-queens.repo

# Pan compiler and Perl packages
yum-config-manager --add-repo http://yum.quattor.org/externals/noarch/el7
echo 'gpgcheck=0' >> /etc/yum.cfg.repos.d/yum.quattor.org_externals_noarch_el7.repo

# Quattor software
yum-config-manager --add-repo http://yum.quattor.org/21.12.0/el7
echo 'gpgcheck=0' >> /etc/yum.cfg.repos.d/yum.quattor.org_21.12.0_el7.repo
```

## Install the Required Packages

- Core packages:
```bash
yum -y install crudini gcc git git-daemon knc ksh libxml2 libxslt libyaml-devel make wget
```

- Core python packages:
```bash
yum -y install ipython python-attrs python-cdb python-cheetah python-dateutil python-dateutil \
python-ipaddr python-ipaddress python-lxml python-mako python-setuptools python-six python2-devel \
python2-incremental python2-jsonschema python2-pydot PyYAML
```

- Docbook packages:
```bash
yum -y install docbook5-schemas docbook5-style-xsl docbook5-style-xsl-extensions docbook-dtds docbook-simple
```

- Protobuf packages:
```bash
yum -y install protobuf protobuf-compiler protobuf-python
```

- Python packages for Aquilon:
```bash
yum -y install python-characteristic python-service-identity python2-Automat python2-constantly \
python2-hyperlink python2-sqlalchemy python2-twisted
```

- Quattor and service-related packages:
```bash
yum -y install ant-apache-regexp ant-contrib aii-custom aii-dhcp aii-server ncm-ncd panc httpd
```

- Install the YUM versionlock plugin:
```bash
yum -y install yum-plugin-versionlock
```

- Lock versions of Quattor packages so we can control upgrades:
```bash
yum versionlock aii-*
yum versionlock ccm-*
yum versionlock ncm-*
yum versionlock perl-CAF perl-LC
```

## Install the Aquilon Code

- Clone the `aquilon` code repository:
```bash
git clone https://github.com/quattor/aquilon.git /opt/aquilon
```

- Change directory to the aquilon code repository, checkout the 1.16.5 branch and return to your previous directory:
```bash
cd /opt/aquilon
git checkout 1.16.5
cd -
```

### Patch the Aquilon Code

There are errors in two of the Aquilon upgrade scripts when upgrading to 1.15.0, the [tracking issue](https://github.com/quattor/aquilon/issues/131) and [pull request](https://github.com/quattor/aquilon/pull/132) are on GitHub.

This is unlikely to affect us, as we are going straight to Aquilon 1.16.5, but for the sake of completeness, we should patch these files.

- Save this patch as `30_hostlinks_parents.psql.diff`:
```patch
cat << EOF > 30_hostlinks_parents.psql.diff
--- /opt/aquilon/upgrade/1.15.0/30_hostlinks_parents.psql   2022-10-23 19:14:58.572159745 +0100
+++ /opt/aquilon/upgrade/1.15.0/30_hostlinks_parents.psql   2022-10-23 19:14:30.272483136 +0100
@@ -1,4 +1,4 @@
-ALTER TABLE hostlink ALTER target SET NULL;
+ALTER TABLE hostlink ALTER COLUMN target DROP NOT NULL;
 
 CREATE TABLE hostlink_parent_map (
         resource_id INTEGER NOT NULL,
EOF

```

- Save this patch as `70_hostlinks_parents.psql.backout.diff`:
```patch
cat << EOF > 70_hostlinks_parents.psql.backout.diff
--- /opt/aquilon/upgrade/1.15.0/70_hostlinks_parents.psql.backout   2022-10-23 19:20:58.164049904 +0100
+++ /opt/aquilon/upgrade/1.15.0/70_hostlinks_parents.psql.backout   2022-10-23 19:20:32.080348417 +0100
@@ -1,3 +1,3 @@
-ALTER TABLE hostlink ALTER target SET NOT NULL;
+ALTER TABLE hostlink ALTER COLUMN target SET NOT NULL;
 
 DROP TABLE IF EXISTS hostlink_parent_map;
EOF

```

- Apply these patches to the Aquilon code as follows:
```bash
patch /opt/aquilon/upgrade/1.15.0/30_hostlinks_parents.psql < 30_hostlinks_parents.psql.diff
patch /opt/aquilon/upgrade/1.15.0/70_hostlinks_parents.psql.backout < 70_hostlinks_parents.psql.backout.diff
```

## Install the Aquilon Protocol Buffer Code

- Clone the `aquilon-protocols` repository:
```bash
git clone https://github.com/quattor/aquilon-protocols.git /opt/aquilon-protocols
cd /opt/aquilon-protocols
git checkout TRAIN_RELEASE_aquilon/protocols/master/1.53
cd -
```

## Create Accounts and Directories

- To change the default umask for non-privileged users so that files have mode 0644 and directories have mode 0755, save this patch as `profile.diff`:
```patch
cat << 'EOF' > profile.diff
--- /etc/profile 2020-04-01 05:29:31.000000000 +0100
+++ /etc/profile 2023-04-21 18:14:42.585713971 +0100
@@ -57,7 +57,7 @@
 # You could check uidgid reservation validity in
 # /usr/share/doc/setup-*/uidgid file
 if [ $UID -gt 199 ] && [ "`/usr/bin/id -gn`" = "`/usr/bin/id -un`" ]; then
-    umask 002
+    umask 022
 else
     umask 022
 fi
EOF

```

- Apply the patch to `/etc/profile`:
```bash
cp -a /etc/profile /etc/profile.bak
patch /etc/profile < profile.diff
```

- Create the Aquilon user account:
```bash
groupadd --gid 2002 aquilon
useradd --uid 2002 -g aquilon --comment "Aquilon Broker" aquilon
usermod -a -G ssh aquilon
```

- Login as the `aquilon` user:
```bash
su -l aquilon
```

- Configure the `aquilon` user account for SSH access:
```bash
# As 'aquilon' user
mkdir /${HOME}/.ssh
chmod 700 /${HOME}/.ssh
touch /${HOME}/.ssh/authorized_keys
chmod 600 /${HOME}/.ssh/authorized_keys

# Return to 'root' user
exit
```

- Install your public SSH key in the `aquilon` user's `authorized_keys` file:
```bash
# As 'root' user
cat id_rsa.pub >> /home/aquilon/.ssh/authorized_keys
```

- Create the required directories:
```bash
# As 'root' user
for dir in /etc/aqd /var/log/aquilon /var/run/aquilon /var/spool/keytabs /var/quattor{,/domains,/logs,/templates}
do
    mkdir -vp $dir && chown -v aquilon:aquilon $dir
done
```