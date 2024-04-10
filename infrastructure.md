# A Simple Organisational Infrastructure Server

- This page describes how to build a simple infrastructure server to mimic existing organisational systems at a computing site.
- This server will provide the following services:
    - DNS
    - DHCP

## Installation of the Infrastructure Server

- Install CentOS 7 on the server and prepare it according to the instructions for a [standard server configuration](standard-server-configuration-el7).
- NOTE: You will need to be using an existing DNS server until you reach the `configure the resolver` stage.
- Define some parameters again, in case they have not persisted from earlier:
```bash
domain_name="example.net"
```

- Set the hostname of the server:
```bash
hostnamectl set-hostname dns.${domain_name}
```

- Install the required software:
```bash
yum -y install bind dhcp
```

## Configure the Name Server

- Define some network parameters that are required for the next steps (some of these are repeated from earlier, but we are in a different session now):
```bash
# Server networking
if_name="eth0"
dns_ip_address=$(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'} | cut -d '/' -f 1)
dns_mac_address=$(ip link show ${if_name} | grep link/ether | awk {'print $2'})
net_address=$(ipcalc -n $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/NETWORK=//')
net_prefix=$(ipcalc -p $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/PREFIX=//')
subnet_mask=$(ipcalc -m $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/NETMASK=//')
gw_address=${net_address%.*}.1

# Aquilon server (use the correct IP and MAC addresses)
aq_ip_address="192.168.1.102"
aq_mac_address="01:23:45:67:89:ab"

# Domain name
domain_name="example.net"

# Parameters for name resolution
net_id=$(echo $net_address | awk -F. {'print $1"."$2"."$3'})
reverse_net_id=$(echo $net_address | awk -F. {'print $3"."$2"."$1'})
zone=$(echo ${domain_name} | awk -F. {'print $1'})
reverse_zone="${reverse_net_id}.in-addr.arpa"

# Server IP addresses
dns_ip_final_octet=$(echo $dns_ip_address | awk -F. {'print $4'})
gw_ip_final_octet=$(echo $gw_address | awk -F. {'print $4'})
aq_ip_address="${net_id}.102"
aq_ip_final_octet=$(echo $aq_ip_address | awk -F. {'print $4'})
```

- Open a `vim` session, paste this patch into it and save it as `named.conf.diff`:
```patch
--- /etc/named.conf     2023-01-26 08:11:33.000000000 +0000
+++ /etc/named.conf     2023-04-28 16:12:11.944121236 +0100
@@ -9,8 +9,12 @@
 // See the BIND Administrator's Reference Manual (ARM) for details about the
 // configuration located in /usr/share/doc/bind-{version}/Bv9ARM.html
 
+acl "trusted" {
+	NET_ADDRESS/NET_PREFIX;
+};
+
 options {
-	listen-on port 53 { 127.0.0.1; };
+	listen-on port 53 { NS_IP_ADDRESS; };
 	listen-on-v6 port 53 { ::1; };
 	directory 	"/var/named";
 	dump-file 	"/var/named/data/cache_dump.db";
@@ -18,7 +22,7 @@
 	memstatistics-file "/var/named/data/named_mem_stats.txt";
 	recursing-file  "/var/named/data/named.recursing";
 	secroots-file   "/var/named/data/named.secroots";
-	allow-query     { localhost; };
+	allow-query     { trusted; };
 
 	/* 
 	 - If you are building an AUTHORITATIVE DNS server, do NOT enable recursion.
@@ -31,6 +35,12 @@
 	   reduce such attack surface 
 	*/
 	recursion yes;
+	allow-recursion { trusted; };
+	allow-transfer { none; };
+
+	forwarders {
+		GW_ADDRESS;
+	};
 
 	dnssec-enable yes;
 	dnssec-validation yes;
@@ -51,6 +61,8 @@
         };
 };
 
+include "/etc/named/ZONE_NAME";
+
 zone "." IN {
 	type hint;
 	file "named.ca";
```

- Adapt the patch file for the site:
```bash
sed -i "s/NET_ADDRESS/${net_address}/g" named.conf.diff
sed -i "s/NET_PREFIX/${net_prefix}/g" named.conf.diff
sed -i "s/NS_IP_ADDRESS/${dns_ip_address}/g" named.conf.diff
sed -i "s/GW_ADDRESS/${gw_address}/g" named.conf.diff
sed -i "s/ZONE_NAME/${zone}/g" named.conf.diff
```

- Backup the `/etc/named.conf` file and patch it:
```bash
cp -a /etc/named.conf /etc/named.conf.bak
patch /etc/named.conf < named.conf.diff
```

- Configure the DNS zone:
```bash
cat << EOF > /etc/named/${zone}
zone "${domain_name}" {
        type master;
        file "db.${domain_name}";
        allow-query { trusted; };
};

zone "${reverse_zone}" {
        type master;
        file "db.${reverse_net_id}";
        allow-query { trusted; };
};
EOF

```

- Configure forward name resolution:
```bash
cat << EOF > /var/named/db.${domain_name}
;
; BIND forward data file
;
\$TTL    604800
\$ORIGIN ${domain_name}.
@       IN      SOA     dns.${domain_name}. root.${domain_name}. (
                              1         ; serial number
                         604800         ; refresh
                          86400         ; update retry
                        2419200         ; expiry
                         604800 )       ; negative cache TTL
; DNS servers
                IN      NS      dns.${domain_name}.
; A records
gw              IN      A       ${net_id}.${gw_ip_final_octet}
ntp             IN      CNAME   gw.${domain_name}.
dns             IN      A       ${net_id}.${dns_ip_final_octet}
aquilon         IN      A       ${net_id}.${aq_ip_final_octet}
repos           IN      CNAME   aquilon.${domain_name}.
EOF

```

- Configure reverse name resolution:
```bash
cat << EOF > /var/named/db.${reverse_net_id}
;
; BIND reverse data file
;
\$TTL    604800
\$ORIGIN ${reverse_zone}.
@       IN      SOA     dns.${domain_name}. root.${domain_name}. (
                              1         ; serial number
                         604800         ; refresh
                          86400         ; update retry
                        2419200         ; expiry
                         604800 )       ; negative cache TTL
; DNS servers
        IN      NS      dns.${domain_name}.
; PTR records
${gw_ip_final_octet}     IN      PTR     gw.${domain_name}.
${dns_ip_final_octet}     IN      PTR     dns.${domain_name}.
${aq_ip_final_octet}     IN      PTR     aquilon.${domain_name}.
EOF
```

- Enable and start the name server:
```bash
systemctl enable named.service
systemctl start named.service
```

- Swap the name server used by the infrastructure server to itself:
```bash
sed -i "s/^nameserver.*$/nameserver\ ${dns_ip_address}/g" /etc/resolv.conf
```

- Check that you can resolve the IP address of the aquilon host from the infrastructure server:
```bash
nslookup aquilon.${domain_name}
```

If the address resolution succeeds, it will produce output like this:
```
[root@dns ~]# nslookup aquilon.${domain_name}
Server:         192.168.1.101
Address:        192.168.1.101#53

Name:   aquilon.example.net
Address: 192.168.1.102

```

## Configure the DHCP Server

- Save this file as `/etc/dhcp/dhcpd.conf`:
```bash
cat << EOF > /etc/dhcp/dhcpd.conf
#
# DHCP Server Configuration file.
#   see /usr/share/doc/dhcp*/dhcpd.conf.example
#   see dhcpd.conf(5) man page
#
# dhcpd.conf
#
# Sample configuration file for ISC dhcpd
#

# option definitions common to all supported networks...
option domain-name "${domain_name}";
option domain-name-servers ${dns_ip_address};

default-lease-time 600;
max-lease-time 7200;

# Use this to enble / disable dynamic dns updates globally.
ddns-update-style none;

# If this DHCP server is the official DHCP server for the local
# network, the authoritative directive should be uncommented.
authoritative;

# Use this to send dhcp log messages to a different log file (you also
# have to hack syslog.conf to complete the redirection).
log-facility local7;

# Locally-defined directives
ignore unknown-clients;
ignore bootp;

# This is a very basic subnet declaration, with only fixed IP address
# assignments that are specified in a separate file
subnet ${net_address} netmask ${subnet_mask} {
    option routers ${gw_address};

    include "/etc/dhcp/dhcpd.conf.hosts";
}
EOF

```

- Create the DHCP configuration file for hosts:
```bash
touch /etc/dhcp/dhcpd.conf.hosts
```

- Add static IP address configurations for the DNS and Aquilon servers:
```bash
cat << EOF > /etc/dhcp/dhcpd.conf.hosts
host dns.${domain_name} {
  hardware ethernet ${dns_mac_address};
  fixed-address ${dns_ip_address};
}

host aquilon.${domain_name} {
  hardware ethernet ${aq_mac_address};
  fixed-address ${aq_ip_address};
}
EOF

```

- Enable and start the DHCP server:
```bash
systemctl enable dhcpd.service
systemctl start dhcpd.service
```
