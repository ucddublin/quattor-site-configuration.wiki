# Kerberos Installation and Configuration for Aquilon

- Define some of the network settings again, in case they have not persisted from earlier:
```bash
# As 'root' user
domain_name="example.net"
kerberos_realm="EXAMPLE.NET"
```

## Installation

- Install the required packages:
```bash
# As 'root' user
yum -y install krb5-server krb5-libs krb5-workstation
```

## Configuration

### Configure Kerberos for This Site

- Save this patch as `krb5.conf.diff`:
```patch
cat << EOF > krb5.conf.diff
--- /etc/krb5.conf	2019-09-13 17:40:41.000000000 +0100
+++ /etc/krb5.conf	2020-02-18 10:58:50.362949157 +0000
@@ -8,20 +8,20 @@
 
 [libdefaults]
  dns_lookup_realm = false
- ticket_lifetime = 24h
- renew_lifetime = 7d
+ ticket_lifetime = 8h
+ renew_lifetime = 0
  forwardable = true
  rdns = false
  pkinit_anchors = FILE:/etc/pki/tls/certs/ca-bundle.crt
-# default_realm = EXAMPLE.COM
+ default_realm = ${kerberos_realm}
  default_ccache_name = KEYRING:persistent:%{uid}
 
 [realms]
-# EXAMPLE.COM = {
-#  kdc = kerberos.example.com
-#  admin_server = kerberos.example.com
-# }
+ ${kerberos_realm} = {
+  kdc = aquilon.${domain_name}
+  admin_server = aquilon.${domain_name}
+ }
 
 [domain_realm]
-# .example.com = EXAMPLE.COM
-# example.com = EXAMPLE.COM
+ .${domain_name} = ${kerberos_realm}
+ ${domain_name} = ${kerberos_realm}
EOF

```

- Backup the `/etc/krb5.conf` file and patch it:
```bash
# As 'root' user
cp -a /etc/krb5.conf /etc/krb5.conf.bak
patch /etc/krb5.conf < krb5.conf.diff
```

- Save this patch as `kdc.conf.diff`:
```patch
cat << EOF > kdc.conf.diff
--- /var/kerberos/krb5kdc/kdc.conf	2020-01-30 15:14:57.192289714 +0000
+++ /var/kerberos/krb5kdc/kdc.conf	2020-01-30 14:38:28.560651375 +0000
@@ -3,8 +3,8 @@
  kdc_tcp_ports = 88
 
 [realms]
- EXAMPLE.COM = {
-  #master_key_type = aes256-cts
+ ${kerberos_realm} = {
+  master_key_type = aes256-cts
   acl_file = /var/kerberos/krb5kdc/kadm5.acl
   dict_file = /usr/share/dict/words
   admin_keytab = /var/kerberos/krb5kdc/kadm5.keytab
EOF

```

- Backup the `/var/kerberos/krb5kdc/kdc.conf` file and patch it:
```bash
# As 'root' user
cp -a /var/kerberos/krb5kdc/kdc.conf /var/kerberos/krb5kdc/kdc.conf.bak
patch /var/kerberos/krb5kdc/kdc.conf < kdc.conf.diff
```

- Backup the `/var/kerberos/krb5kdc/kadm5.acl` file and adapt it for the site:
```bash
# As 'root' user
cp -a /var/kerberos/krb5kdc/kadm5.acl /var/kerberos/krb5kdc/kadm5.acl.bak
echo -e "*/admin@${kerberos_realm}\t*" > /var/kerberos/krb5kdc/kadm5.acl
```

### Create the Kerberos Database and Start the Kerberos Service

- Create the Kerberos database for the EXAMPLE.NET realm:
```bash
# As 'root' user
kdb5_util create -r ${kerberos_realm} -s
```

You will be prompted to supply a password for the `KDC database master key`.

- Enable and start the Kerberos KDC and Admin services:
```bash
# As 'root' user
systemctl enable krb5kdc.service kadmin.service
systemctl start krb5kdc.service kadmin.service
systemctl status krb5kdc.service kadmin.service
```

### Create the Kerberos Principals

- Create the Kerberos `admin` user, or _principal_ in Kerberos terminology:
```bash
# As 'root' user
kadmin.local -q "addprinc admin/admin"
```

- Create the `aquilon` principal, the `aquilon` *service* principal and the keytab for the `aquilon` *service* principal:
```bash
# As 'root' user
bash>  kadmin.local
kadmin.local:  addprinc aquilon
kadmin.local:  addprinc aquilon/aquilon.example.net
kadmin.local:  ktadd -k /var/spool/keytabs/aquilon aquilon/aquilon.example.net@EXAMPLE.NET
kadmin.local:  quit
```

You will be prompted to supply a password for each of these principals, I chose a different password for each.

- Set the correct ownership and mode on the keytab [1]:
```bash
# As 'root' user
chown aquilon:aquilon /var/spool/keytabs/aquilon
chmod g+r /var/spool/keytabs/aquilon
```

Note that, by design, a principal cannot have both a password and a keytab in Kerberos. If a malicious user were to obtain a keytab stolen from another user, the malicious user could impersonate the other user without the other user's knowledge.  

### Adding a Subsequent User

This process is described on the [users](aquilon/users) wiki page for aquilon.

### References
[1] Correct ownership and mode for [Kerberos keytab](https://github.com/quattor/aquilon/issues/33#issuecomment-200751626)