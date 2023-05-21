# PostgreSQL Installation and Configuration for Aquilon

## Installation

### Software Repositories

- Configure the PostgreSQL repository:
```bash
# As 'root' user
yum -y -d1 install https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-aarch64/pgdg-redhat-repo-latest.noarch.rpm
cp -a /etc/yum.repos.d/pgdg-redhat-all.repo /etc/yum.cfg.repos.d/
yum-config-manager --disable pgdg15 pgdg14 pgdg13 pgdg11
yum clean all
rm -rf /var/cache/yum
yum -y update
```

### Package Installation

- Install the PostgreSQL and other packages:
```bash
# As 'root' user
yum -y install postgresql12 postgresql12-libs postgresql12-server postgresql12-devel postgresql12-contrib python2-psycopg2
```

- Lock the version of PostgreSQL DBMS packages:
```bash
# As 'root' user
yum versionlock postgresql12*
```

## Configuration

### Profile scripts

The PostgreSQL binaries and libraries cannot be found from within the `$PATH` environment variable and the PostgreSQL man pages cannot be found from within the `$MANPATH` environment variable. To remedy this, install the following profile scripts that will be executed when any user logs into the system.

- Install a profile script for PostgreSQL binaries, libraries and man pages:
```bash
cat << 'EOF' > /etc/profile.d/postgresql.sh
# /etc/profile.d/postgresql.sh - Environment configuration for PostgreSQL 12

PATH=/usr/pgsql-12/bin:$PATH
export PATH

if [ -z $LD_LIBRARY_PATH ]; then
    LD_LIBRARY_PATH=/usr/pgsql-12/lib
else
    LD_LIBRARY_PATH=/usr/pgsql-12/lib:$LD_LIBRARY_PATH
fi
export LD_LIBRARY_PATH

if [ -z $LD_RUN_PATH ]; then
    LD_RUN_PATH=/usr/pgsql-12/lib
else
    LD_RUN_PATH=/usr/pgsql-12/lib:$LD_RUN_PATH
fi
export LD_RUN_PATH

if [ -z $MANPATH ]; then
    MANPATH=/usr/pgsql-12/share/man/
else
    MANPATH=/usr/pgsql-12/share/man/:$MANPATH
fi
export MANPATH
EOF

```

- Now install a profile script to make the man page configuration for PostgreSQL work:
```bash
cat << 'EOF' > /etc/profile.d/man.sh
# /etc/profile.d/man.sh - Environment configuration for Man Pages

if [ -z $MANPATH ]; then
    MANPATH=/usr/man/:/usr/share/man/:/usr/local/share/man/
else
    MANPATH=/usr/man/:/usr/share/man/:/usr/local/share/man/:$MANPATH
fi
export MANPATH
EOF

```

- Logout and log back in again so these changes take effect:
```bash
# As 'root' user
exit

# Login as 'root' user
ssh -i ~/.ssh/id_rsa root@192.168.1.102
```

### Configure the PostgreSQL Database

- Obtain the IP address of the Raspberry Pi:
```bash
# As 'root' user
aq_ip_address=$(ip -f inet a show dev eth0 | grep inet | awk {'print $2'} | cut -d '/' -f 1)
```

- Initialise the database:
```bash
# As 'root' user
postgresql-12-setup initdb
```

- Backup and change the host-based authentication file `/var/lib/pgsql/12/data/pg_hba.conf` to permit connections from the Aquilon broker:
```bash
# As 'root' user
cp -a /var/lib/pgsql/12/data/pg_hba.conf /var/lib/pgsql/12/data/pg_hba.conf.bak
echo "host    aquilon         aquilon         ${aq_ip_address}/32       password" >> /var/lib/pgsql/12/data/pg_hba.conf
```

- Backup and change the main configuration file `/var/lib/pgsql/12/data/postgresql.conf` to define the IP address and port number the database listens on:
```bash
# As 'root' user
cp -a /var/lib/pgsql/12/data/postgresql.conf /var/lib/pgsql/12/data/postgresql.conf.bak
sed -i 's/^#port/port/' /var/lib/pgsql/12/data/postgresql.conf
sed -i 's/^#listen_addresses/listen_addresses/' /var/lib/pgsql/12/data/postgresql.conf
sed -i "/^listen_addresses/s/localhost/${aq_ip_address}/" /var/lib/pgsql/12/data/postgresql.conf
```

- Enable and start the PostgreSQL service:
```bash
# As 'root' user
systemctl enable postgresql-12.service
systemctl start postgresql-12.service
```

- Create a user and a database for the Aquilon broker in PostgreSQL:
```bash
# As 'root' user
su -l postgres -c 'createuser aquilon'
su -l postgres -c 'createdb -O aquilon aquilon'
```