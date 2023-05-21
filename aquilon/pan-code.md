# Obtain the Pan Code Required to Deploy Hosts

- Login as the `kay` user.

- Define some of the network settings again, in case they have not persisted from earlier:
```bash
# As 'kay' user
# Server networking
if_name="eth0"
aq_ip_address=$(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'} | cut -d '/' -f 1)
net_address=$(ipcalc -n $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/NETWORK=//')
net_prefix=$(ipcalc -p $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/PREFIX=//')
gw_address=${net_address%.*}.1

# Domain name
domain_name="example.net"

# Configure your DNS hostname and IP address as appropriate, this example uses the infrastructure server
dns_hostname="dns.${domain_name}"
dns_ip_address=$(grep -m 1 nameserver /etc/resolv.conf | awk {'print $2'})

# Configure your NTP hostname and IP address as appropriate, this example uses the infrastructure server
ntp_hostname="ntp.${domain_name}"
ntp_ip_address=${gw_address}
```

- Get the template collection from `ucddublin` on GitHub:
```bash
# As 'kay' user
# Add a new standbox in which to work
aq add_sandbox --sandbox site-init

# Obtain the computing site pan code from ucddublin
git clone https://github.com/ucddublin/quattor-site-configuration.git

# Copy the pan code from ucddublin into the sandbox directory
cd quattor-site-configuration
mv ./* ../site-init

# Remove the directory in which the code was obtained
cd ~
rm -rf quattor-site-configuration
cd site-init
```

- Commit the template collection as is:
```bash
# As 'kay' user
git add .
git commit -m "Initial commit of computing site pan code from UCD."
```

- Adapt the template collection for the computing site:
```bash
# As 'kay' user
cd core-services
sed -i "s/NET_ADDRESS/${net_address}/g" common/core/iptables.pan
sed -i "s/NET_PREFIX/${net_prefix}/g" common/core/iptables.pan
sed -i "s/AQ_HOSTNAME/aquilon.${domain_name}/g" service/bootserver/core-services/client/config.pan
sed -i "s/AQ_IP_ADDRESS/${aq_ip_address}/g" service/bootserver/core-services/client/config.pan
sed -i "s/DNS_HOSTNAME/${dns_hostname}/g" service/dns/bud/client/config.pan
sed -i "s/DNS_IP_ADDRESS/${dns_ip_address}/g" service/dns/bud/client/config.pan
sed -i "s/NTP_HOSTNAME/${ntp_hostname}/g" service/ntp/bud/client/config.pan
sed -i "s/NTP_IP_ADDRESS/${ntp_ip_address}/g" service/ntp/bud/client/config.pan
sed -i "s/AQ_HOSTNAME/aquilon.${domain_name}/g" service/profileserver/core-services/client/config.pan
sed -i "s/AQ_IP_ADDRESS/${aq_ip_address}/g" service/profileserver/core-services/client/config.pan
```

- Commit the changes made:
```bash
# As 'kay' user
git add .
git commit -m "Replace hostname and IP address placeholders with real hostnames and IP addresses."
```

- Add the SSH public key for `kay` (the default admin) to the `keys-and-config` template:
```bash
# As 'kay' user
key=$(head -n 1 ~/.ssh/authorized_keys | awk {'print $1" "$2'})
sed -i "s?kayKEYKEYKEYKEY?${key}?g" common/core/accounts/keys-and-config.pan
```

- Create a default root password and a root password for the `/bud/core-services/core` GRN in the `access-control` template:
    - The `/bud/core-services/new-host` GRN will use the default root password.
    - Passwords are stored in the same encrypted form as used in the `/etc/shadow` file [1].
```bash
# As 'kay' user
default_password=$(python -c 'import crypt,getpass; print crypt.crypt(getpass.getpass())')
sed -i "s?defaultPASSWDPASSWDPASSWDPASSWD?${default_password}?g" common/core/accounts/access-control.pan

core_password=$(python -c 'import crypt,getpass; print crypt.crypt(getpass.getpass())')
sed -i "s?corePASSWDPASSWDPASSWDPASSWD?${core_password}?g" common/core/accounts/access-control.pan
```

- Commit the changes made:
```bash
# As 'kay' user
git add .
git commit -m "Replace SSH public key and root password placeholders with real keys and passwords."
```

[1] [How to generate a SHA-2 (sha256 or sha512) hashed password compatible with /etc/shadow](https://access.redhat.com/solutions/221403)
