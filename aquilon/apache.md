# Apache Server Configuration for Aquilon

- Define some of the network settings again, in case they have not persisted from earlier:
```bash
# As 'root' user
if_name="eth0"
aq_ip_address=$(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'} | cut -d '/' -f 1)
net_address=$(ipcalc -n $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/NETWORK=//')
net_prefix=$(ipcalc -p $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/PREFIX=//')
domain_name="example.net"
```

- Save this patch as `httpd.conf.diff`:
```patch
cat << EOF > httpd.conf.diff
--- /etc/httpd/conf/httpd.conf  2019-08-06 14:44:34.000000000 +0100
+++ /etc/httpd/conf/httpd.conf  2020-02-24 16:05:10.522637456 +0000
@@ -39,7 +39,7 @@
 # prevent Apache from glomming onto all bound IP addresses.
 #
 #Listen 12.34.56.78:80
-Listen 80
+#Listen 80

 #
 # Dynamic Shared Object (DSO) Support
@@ -254,7 +254,7 @@
 #
 <Directory "/var/www/cgi-bin">
     AllowOverride None
-    Options None
+    Options FollowSymlinks
     Require all granted
 </Directory>

EOF

```

- Backup the `/etc/httpd/conf/httpd.conf` file and patch it:
```bash
# As 'root' user
cp -a /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.bak
patch /etc/httpd/conf/httpd.conf < httpd.conf.diff
```

- Configure a virtual host for the profile server:
```apache
cat << EOF > /etc/httpd/conf.d/vhost.conf
# Ensure that Apache listens on port 80
Listen ${aq_ip_address}:80

# Profile server
<VirtualHost ${aq_ip_address}:80>
    ServerName aquilon.${domain_name}
    ServerAlias aquilon
    DocumentRoot /var/quattor/web/htdocs/
</VirtualHost>

<Directory "/var/quattor/web">
    AllowOverride None
    Require all denied
    Require ip ${net_address}/${net_prefix}
</Directory>

<Directory "/var/quattor/web/htdocs">
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all denied
    Require ip ${net_address}/${net_prefix}
</Directory>
EOF

```

- Configure an alias from which to serve kickstart files:
```apache
cat << EOF > /etc/httpd/conf.d/alias-ks.conf
Alias "/ks" "/www/ks"

<Directory "/www/ks">
    Options Indexes MultiViews
    AllowOverride None
    Require all denied
    Require ip ${net_address}/${net_prefix}
</Directory>
EOF

```

- Configure an alias from which to serve OS installers:
```apache
cat << EOF > /etc/httpd/conf.d/alias-installers.conf
Alias "/installers" "/srv/installers"

<Directory "/srv/installers">
    Options Indexes MultiViews
    AllowOverride None
    Require all denied
    Require ip ${net_address}/${net_prefix}
</Directory>
EOF

```

- Configure an alias from which to serve local software repositories:
```apache
cat << EOF > /etc/httpd/conf.d/alias-repos.conf
Alias "/repos" "/var/www/repos"

<Directory "/var/www/repos">
    Options Indexes MultiViews
    AllowOverride None
    Require all denied
    Require ip ${net_address}/${net_prefix}
</Directory>
EOF

```

- Create a local repository for essential software:
```bash
yum -y install createrepo
mkdir -p /var/www/repos/perl/noarch/el8
cd /var/www/repos/perl/noarch/el8
wget http://chemeng2.ucd.ie/software/perl/noarch/el8/ncm-spma-21.12.1-1.noarch.rpm
createrepo .
cd -
```

- Enable and start the apache web server:
```bash
# As 'root' user
systemctl enable httpd.service
systemctl start httpd.service
```
