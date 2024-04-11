# Standard Server Installation

This document details a standard server installation of Rocky Linux 8 on a Raspberry Pi 4.

## Installation

This will serve as the base installation for both the infrastructure server and the Aquilon server.

### Write the OS Image to a Micro SD Card

- Ensure that your main PC is connected to your local area network (LAN) via an Ethernet cable to the gigabit switch.
- Insert the Micro SD card into your main PC.
- Unmount the Micro SD card if it got automatically mounted and wipe its contents as follows:
```bash
# As 'root' user
disk="mmcblk0"
dd if=/dev/zero of=/dev/${disk} bs=1M status=progress
```

- Download the OS image and check its checksum:
```bash
mkdir -p ~/Documents/computing/software/rpi-images
cd ~/Documents/computing/software/rpi-images
url_prefix="https://dl.rockylinux.org/pub/sig/8/altarch/aarch64/images"
wget ${url_prefix}/RockyRpi_8.8.img.xz
wget ${url_prefix}/RockyRpi_8.8.img.xz.sha256sum
sha256sum -c RockyRpi_8.8.img.xz.sha256sum
```

- Write the OS image onto the SD card:
```bash
# As 'root' user
disk="mmcblk0"
xzcat RockyRpi_8.8.img.xz | dd of=/dev/${disk} bs=1M status=progress
```

### Boot the OS Image for the First Time

- Insert the micro SD into the Raspberry Pi.
- Connect the Raspberry Pi to a monitor, a keyboard but __not__ the network.
- Now connect the Pi to its power supply, it will power on and boot as soon as you do so.
- When the Pi has booted, login with the username `rocky` and the password `rockylinux`.
- Now switch user to `root` with sudo and the `rockylinux` password then change the `root` user's password:
```bash
sudo -i
passwd
```
- Logout as the `root` user and again as the `rocky` user:
```bash
exit
exit
```
- Login this time as the `root` user and delete the `rocky` user:
```bash
userdel -r rocky
```

### Set the Date and Time

- Set the date and time on the Raspberry Pi:
```bash
date -s "17 MAR 2024 12:00:00"
```

- Reset failed systemd units caused by the time change:
```bash
systemctl reset-failed
```

### Configure Networking and Connect to the Network

- If you do not have a DHCP server on your LAN, configure networking on the Pi by typing the following (a non-persistent configuration is fine for now), otherwise you can skip this step:
```bash
# Use the correct IP address for the server that you are configuring
if_name="eth0"
ip_address="192.168.1.101"
net_prefix="24"
gw_address=${ip_address%.*}.1

# Assign an IP address and a default route to the NIC
ip addr add ${ip_address}/${net_prefix} brd + dev ${if_name}
ip route add default via ${gw_address} dev ${if_name}
```

- Connect the Raspberry Pi to your local area network (LAN).
- If you do have a DHCP server on your LAN and the Pi acquires an address from it, find the IP address in use and the default route and make sure they are the addresses you want to use:
```bash
ip addr
ip route
```

- If the Pi aquired an IP address from the DHCP server and it is not the one you want to use, change it like so:
```bash
# Use the correct IP address for the server that you are configuring
if_name="eth0"
correct_ip_address="192.168.1.101"
wrong_ip_address=$(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'} | cut -d '/' -f 1)
net_prefix=$(ipcalc -p $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/PREFIX=//')

ip addr del ${wrong_ip_address}/${net_prefix} dev ${if_name}
ip addr add ${correct_ip_address}/${net_prefix} brd + dev ${if_name}
```

- Logout of the console you used to change the password on the Raspberry Pi:
```bash
exit
```

- You can now disconnect the monitor and keyboard from the Pi if you wish.
- Login to the Raspberry Pi as `root` from your main PC via SSH using the new password you set earlier:
```bash
# Use the correct IP address for the server that you are configuring
ssh root@192.168.1.101
```

- Install some prerequisite packages:
```bash
dnf -y install ipcalc
```

- Define some parameters that are required for the next steps (some are repeated from earlier as we are in a different session now):
```bash
# Server networking
if_name="eth0"
ip_address=$(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'} | cut -d '/' -f 1)
net_address=$(ipcalc -n $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/NETWORK=//')
net_prefix=$(ipcalc -p $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/PREFIX=//')
subnet_mask=$(ipcalc -m $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/NETMASK=//')
gw_address=${ip_address%.*}.1
brd_address=${ip_address%.*}.255

# Domain name
domain_name="example.net"

# Network services
dns_ip_address=${gw_address}
ntp_ip_address=${gw_address}

# Locale
language="en_IE.UTF-8"
kbrd_map="ie"
time_zone="Europe/Dublin"
```

### Configure SELinux and Set the Locale

- Stop enforcing SELinux now and keep it disabled on reboot:
```bash
setenforce 0
cp -a /etc/selinux/config /etc/selinux/config.bak
sed -i s/SELINUX=enforcing/SELINUX=disabled/g /etc/selinux/config
```

- Configure the locale, keymap and timezone:
```bash
localectl set-locale LANG=${language}
localectl set-keymap $kbrd_map
timedatectl set-timezone $time_zone
```

### Configure Networking on the Server

- Install some prerequisite packages:
```bash
dnf -y install network-scripts
```

- Configure the resolver:
```bash
cat << EOF > /etc/resolv.conf
# Generated by Hand
search ${domain_name}
nameserver ${dns_ip_address}
EOF

```

- Configure the network interface:
```bash
mac_address=$(ip link show ${if_name} | grep link/ether | awk {'print $2'})

cat << EOF > /etc/sysconfig/network-scripts/ifcfg-${if_name}
ONBOOT=yes
NM_CONTROLLED='no'
DEVICE=${if_name}
TYPE=Ethernet
HWADDR=${mac_address}
BOOTPROTO=static
IPADDR=${ip_address}
PREFIX=${net_prefix}
BROADCAST=${brd_address}
RESOLV_MODS=no
PEERDNS=no
EOF

echo "GATEWAY=${gw_address}" >> /etc/sysconfig/network
```

- Stop and disable NetworkManager then restart the network service:
```bash
systemctl stop NetworkManager.service
systemctl disable NetworkManager.service
systemctl enable network.service
systemctl start network.service
systemctl status network.service
```

### Complete the Filesystem Layout

- Expands the `/` partition to 10 GiB and use the remainder for the `/home` partition:
```bash
disk="mmcblk0"
size=$(parted -s /dev/${disk} u MiB print | grep "Disk /" | cut -f3 -d' ' | tr -d 'MiB')
parted /dev/${disk} u MiB mkpart primary 11018 $(((size-1)))
growpart /dev/${disk} 3
resize2fs /dev/${disk}p3
mkfs.ext4 /dev/${disk}p4
home_uuid=$(blkid -s UUID -o value /dev/${disk}p4)
echo "UUID=${home_uuid}  /home ext4 defaults,noatime 0 0" >> /etc/fstab
```

### Configure SSH for the Root User

- Create the required files and directories:
```bash
mkdir /${HOME}/.ssh
chmod 700 /${HOME}/.ssh
touch /${HOME}/.ssh/authorized_keys
chmod 600 /${HOME}/.ssh/authorized_keys
```

- Upload your public SSH key to the server:
```bash
# From your main PC
# Use the correct IP address for the server that you are configuring
scp ~/.ssh/id_rsa.pub root@192.168.1.101:/root/id_rsa.pub
```

- Add your public SSH key to the `root` user's `authorized_keys` file:
```bash
cat /root/id_rsa.pub >> /root/.ssh/authorized_keys
```

### Configure the YUM Package Manager, the Core Software Repositories and Update the Installed Software

- Configure the YUM package manager:
```bash
mkdir /etc/yum.site.repos.d
echo "clean_requirements_on_remove=True" >> /etc/yum.conf
echo "pluginconfpath=/etc/yum/pluginconf.d" >> /etc/yum.conf
echo "reposdir=/etc/yum.site.repos.d" >> /etc/yum.conf
echo "obsoletes=True" >> /etc/yum.conf
echo "deltarpm=False" >> /etc/yum.conf
```

- Configure the core software repositories:
```bash
cat << EOF > /etc/yum.site.repos.d/rocky-8x-aarch64-AppStream.repo
[rocky-8x-aarch64-AppStream]
name=rocky-8x-aarch64-AppStream
baseurl=http://mirror.in2p3.fr/pub/linux/rocky/8/AppStream/aarch64/os/
#metadata_expire=7d
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-rockyofficial
priority=50
skip_if_unavailable=0
EOF

cat << EOF > /etc/yum.site.repos.d/rocky-8x-aarch64-BaseOS.repo
[rocky-8x-aarch64-BaseOS]
name=rocky-8x-aarch64-BaseOS
baseurl=http://mirror.in2p3.fr/pub/linux/rocky/8/BaseOS/aarch64/os/
#metadata_expire=7d
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-rockyofficial
priority=50
skip_if_unavailable=0
EOF

cat << EOF > /etc/yum.site.repos.d/rocky-8x-aarch64-extras.repo
[rocky-8x-aarch64-extras]
name=rocky-8x-aarch64-extras
baseurl=http://mirror.in2p3.fr/pub/linux/rocky/8/extras/aarch64/os/
#metadata_expire=7d
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-rockyofficial
priority=50
skip_if_unavailable=0
EOF

cat << EOF > /etc/yum.site.repos.d/rocky-8x-aarch64-PowerTools.repo
[rocky-8x-aarch64-PowerTools]
name=rocky-8x-aarch64-PowerTools
baseurl=http://mirror.in2p3.fr/pub/linux/rocky/8/PowerTools/aarch64/os/
#metadata_expire=7d
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-rockyofficial
priority=50
skip_if_unavailable=0
EOF

cat << EOF > /etc/yum.site.repos.d/rocky-8x-aarch64-Rocky-SIG-AltArch-RPi.repo
[rocky-8x-aarch64-Rocky-SIG-AltArch-RPi]
name=rocky-8x-aarch64-Rocky-SIG-AltArch-RPi
baseurl=http://dl.rockylinux.org/pub/sig/8/altarch/aarch64/altarch-rockyrpi/
#metadata_expire=7d
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-Rocky-SIG-AltArch
priority=40
skip_if_unavailable=0
EOF
```

- Update the installed software:
```bash
dnf clean all
rm -rf /var/cache/dnf
dnf -y update
```

- Install the epel-release package:
```bash
dnf -y install epel-release
```

- Configure the EPEL repository:
```bash
cat << EOF > /etc/yum.site.repos.d/epel-8-aarch64.repo
[epel-8-aarch64]
name=epel-8-aarch64
baseurl=http://mirror.in2p3.fr/pub/linux/epel/8/Everything/aarch64/
#metadata_expire=7d
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-8
priority=50
skip_if_unavailable=0
EOF

cat << EOF > /etc/yum.site.repos.d/epel-modular-8-aarch64.repo
[epel-modular-8-aarch64]
name=epel-modular-8-aarch64
baseurl=http://mirror.in2p3.fr/pub/linux/epel/8/Modular/aarch64/
#metadata_expire=7d
enabled=0
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-8
priority=50
skip_if_unavailable=0
EOF
```

- Update the installed software again:
```bash
dnf clean all
rm -rf /var/cache/dnf
dnf -y update
```

- Remove the python3-perf and kernel-tools packages as they are for kernel 4.xx and the Pi runs kernel 6.1 on Rocky Linux 8:
```bash
dnf -y remove python3-perf kernel-tools
```

- Install the wget package:
```bash
dnf -y install wget
```

### Configure NTP and the Real-Time Clock

- Configure the chronyd service:
```bash
cp -a /etc/chrony.conf /etc/chrony.conf.bak
sed -i "s/pool 2.rocky.pool.ntp.org/server ${ntp_ip_address}/g" /etc/chrony.conf
sed -i '/^server/a server 0.ie.pool.ntp.org iburst' /etc/chrony.conf
sed -i '/^server 0/a server 1.ie.pool.ntp.org iburst' /etc/chrony.conf
sed -i '/^server 1/a server 2.ie.pool.ntp.org iburst' /etc/chrony.conf
sed -i '/^server 2/a server 3.ie.pool.ntp.org iburst' /etc/chrony.conf
```

- Restart the chronyd service:
```bash
systemctl restart chronyd.service
```

- Install the i2c-tools package to enable operation of the RTC module:
```bash
dnf -y install i2c-tools
```

- Disable wifi and bluetooth at boot-time as they are not needed on a server:
```bash
echo "dtoverlay=disable-wifi" >> /boot/config.txt
echo "dtoverlay=disable-bt" >> /boot/config.txt
```

- Enable the real-time clock module at boot-time:
```bash
echo "dtparam=i2c_arm=on" >> /boot/config.txt
echo "dtoverlay=i2c-rtc,pcf2127" >> /boot/config.txt
```

- Install a systemd unit file to synchronise the system clock with the real-time clock module at boot time:
```bash
cat << EOF > /lib/systemd/system/rtc.service
[Unit]
Description=rtc

[Service]
ExecStart=/sbin/hwclock -s
ExecStop=/sbin/hwclock -w
Type=oneshot

[Install]
WantedBy=multi-user.target
EOF
```

- Enable the RTC service (it will be started on next reboot):
```bash
systemctl enable rtc.service
```

### Install and Configure IP Tables

- Install the required package:
```bash
dnf -y install iptables-services
```

- Configure the rules and policies:
```bash
cat << EOF > /etc/sysconfig/iptables
# Generated by Hand on Fri Mar 17 12:30:00 2024
*filter
:INPUT DROP [0:0]
:FORWARD DROP [0:0]
:OUTPUT ACCEPT [0:0]
-A INPUT -s ${net_address}/${net_prefix} -j ACCEPT
-A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
-A INPUT -i lo -j ACCEPT
COMMIT
# Completed on Fri Mar 17 12:30:01 2024
EOF

```

- Activate the new firewall configuration:
```bash
systemctl stop firewalld.service
systemctl disable firewalld.service
systemctl mask firewalld.service
systemctl status firewalld.service
systemctl enable iptables.service
systemctl start iptables.service
systemctl status iptables.service
```

- Remove the previously-running firewall:
```bash
dnf -y remove firewalld firewalld-filesystem python-firewall
```

### Configure the SSH Server

- Install the patch package:
```bash
dnf -y install patch
```

- Start a `vim` session, paste this patch into it and save it as `sshd_config.diff`:
```patch
--- /etc/ssh/sshd_config        2024-01-30 17:05:32.000000000 +0000
+++ /etc/ssh/sshd_config        2024-04-11 20:58:38.283025465 +0100
@@ -14,7 +14,7 @@
 # SELinux about this change.
 # semanage port -a -t ssh_port_t -p tcp #PORTNUMBER
 #
-#Port 22
+Port 22
 #AddressFamily any
 #ListenAddress 0.0.0.0
 #ListenAddress ::
@@ -33,19 +33,18 @@
 # Please, check manual pages for update-crypto-policies(8) and sshd_config(5).
 
 # Logging
-#SyslogFacility AUTH
 SyslogFacility AUTHPRIV
-#LogLevel INFO
+LogLevel VERBOSE
 
 # Authentication:
 
 #LoginGraceTime 2m
-PermitRootLogin yes
+PermitRootLogin without-password
 #StrictModes yes
 #MaxAuthTries 6
 #MaxSessions 10
 
-#PubkeyAuthentication yes
+PubkeyAuthentication yes
 
 # The default is to check both .ssh/authorized_keys and .ssh/authorized_keys2
 # but this is overridden so installations will only check .ssh/authorized_keys
@@ -65,12 +64,10 @@
 #IgnoreRhosts yes
 
 # To disable tunneled clear text passwords, change to no here!
-#PasswordAuthentication yes
-#PermitEmptyPasswords no
-PasswordAuthentication yes
+PasswordAuthentication no
+PermitEmptyPasswords no
 
 # Change to no to disable s/key passwords
-#ChallengeResponseAuthentication yes
 ChallengeResponseAuthentication no
 
 # Kerberos options
@@ -82,7 +79,7 @@
 
 # GSSAPI options
 GSSAPIAuthentication yes
-GSSAPICleanupCredentials no
+GSSAPICleanupCredentials yes
 #GSSAPIStrictAcceptorCheck yes
 #GSSAPIKeyExchange no
 #GSSAPIEnablek5users no
@@ -110,9 +107,9 @@
 
 # It is recommended to use pam_motd in /etc/pam.d/sshd instead of PrintMotd,
 # as it is more configurable and versatile than the built-in version.
-PrintMotd no
+PrintMotd yes
 
-#PrintLastLog yes
+PrintLastLog yes
 #TCPKeepAlive yes
 #PermitUserEnvironment no
 #Compression delayed
@@ -139,7 +136,8 @@
 
 # Example of overriding settings on a per-user basis
 #Match User anoncvs
-#    X11Forwarding no
 #    AllowTcpForwarding no
 #    PermitTTY no
 #    ForceCommand cvs server
+AllowGroups ssh root
+Protocol 2
```

- Backup the `/etc/ssh/sshd_config` file, remove the tab characters (as this can cause patching to fail), apply the patch to the file and restart the service:
```bash
cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sed -i 's/\t/    /g' /etc/ssh/sshd_config
patch /etc/ssh/sshd_config < sshd_config.diff
systemctl restart sshd.service
```

- Create the `ssh` group:
```bash
groupadd --gid 2001 ssh
```

### Reboot the Raspberry Pi

- Reboot the system to use the newer kernel and the real-time clock:
```bash
shutdown -r now
```

### Set the Time on the Real-Time Clock

- Login to the Raspberry Pi as `root` from your main PC via SSH using your key:
```bash
# Use the correct IP address for the server that you are configuring
ssh -i ~/.ssh/id_rsa root@192.168.1.101
```

- Define some of parameters again, as they will not have persisted from earlier:
```bash
ntp_ip_address=$(egrep -m 1 ^server /etc/chrony.conf | awk {'print $2'})
```

- Check if the Raspberry Pi has set the system clock from the real-time clock or the NTP server:
```bash
date
```

- If the date is not correct, set the date and time on the Pi again:
```bash
date -s "17 MAR 2024 13:00:00"
```

- Synchronise the system clock with the NTP service:
```bash
ntpdate -u ${ntp_ip_address}
```

- Synchronise the hardware clock with the system clock, this will set the correct time on th RTC module:
```bash
hwclock -w
```

### Install Standard System Tools

```bash
dnf -y install atop bind-utils blktrace colordiff dmidecode dstat edac-utils hdparm htop iftop iotop jq moreutils \
nmap pciutils powertop screen sdparm smartmontools strace sysfsutils sysstat whois usbutils yum-utils
```
