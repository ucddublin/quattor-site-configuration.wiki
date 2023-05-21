# Build the Aquilon Protocol Buffers and Test the Installation

## Build the Protocol Buffers
- Build the protocol buffers twice, the first time installs the protocol buffers in the local directory, the second time installs the protocol buffers under `/usr/lib/python2.7/site-packages/`:
```bash
# As 'root' user
cd /opt/aquilon-protocols/
./setup.py install
./setup.py install
```

## Test the Installation
- Change directory back to your original directory:
```bash
# As 'root' user
cd -
```

- Create a dummy log file for the test broker:
```bash
# As 'root' user
mkdir -p /var/tmp/root/quattor/logs
touch /var/tmp/root/quattor/logs/aqd_cm.log
```

- Change the value of 'enable' in the [dsdb] section of `/opt/aquilon/etc/aqd.conf.dev` to 'False':
```bash
# As 'root' user
crudini --set /opt/aquilon/etc/aqd.conf.dev dsdb enable False
```

- Start the test broker:
```bash
# As 'root' user
/opt/aquilon/tests/dev_aqd.sh
```

The test broker should fail to start with the penultimate line of the stacktrace reading:
```
sqlalchemy.exc.OperationalError: (sqlite3.OperationalError) unable to open database file
```
This error demonstrates that the installation of the Aquilon software is now complete.