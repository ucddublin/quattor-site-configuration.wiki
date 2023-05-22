# AII Server Configuration

These instructions are for an AII server that runs on the same host as the aquilon broker.

- Define some of the network settings again, in case they have not persisted from earlier:
```bash
# As 'root' user
if_name="eth0"
aq_ip_address=$(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'} | cut -d '/' -f 1)
net_address=$(ipcalc -n $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/NETWORK=//')
net_prefix=$(ipcalc -p $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/PREFIX=//')
subnet_mask=$(ipcalc -m $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/NETMASK=//')
gw_address=${net_address%.*}.1
domain_name="example.net"

# If you are using the infrastructure server (described elsewhere in this documentation) with your Aquilon server,
# assign its IP address to the 'dns_ip_address' variable, otherwise use your site DNS IP address
dns_ip_address="192.168.1.101"
```

- If you are using the infrastructure server, change the IP address used by the resolver to its IP address:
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

## Create Directories to Store the Kickstart Files, OS Installers and PXE Configuration
- Create the required directories:
```bash
# As 'root' user
mkdir -p /www/ks
mkdir /srv/installers
mkdir -p /osinstall/nbp/payload/{pxelinux.cfg,grub-efi}
mkdir -p /osinstall/nbp/images/pxeboot
```

- Add symlink to help older pxeboot stacks find boot images:
```bash
# As 'root' user
cd /osinstall/nbp/payload
ln -s ../images images
cd -
```

- Create a file system on an external USB disk for storing the OS installers and mount it:
```bash
# As 'root' user
# The storage device may be /dev/sda as the boot device on a Pi is /dev/mmcblk0
disk="sda"

# Remove any previous file system (if necessary)
size=$(parted -s /dev/$disk u MiB print | grep "Disk /" | cut -f3 -d' ' | tr -d 'MiB')
dd if=/dev/zero of=/dev/$disk bs=1048576 count=4
dd if=/dev/zero of=/dev/$disk bs=1048576 count=4 seek=$(((size-4)))

# Create the partition table and the file system (if necessary)
parted -s /dev/${disk} mktable gpt
parted -s /dev/${disk} u MiB print
parted -s /dev/${disk} u MiB mkpart primary 1 $(((size-1)))
mkfs.xfs -f /dev/${disk}1

# Add an entry for the storage device into the fstab so it is automatically mounted on boot
srv_uuid=$(blkid -s UUID -o value /dev/${disk}1)
echo "UUID=${srv_uuid}  /srv/installers xfs defaults,noatime 0 0" >> /etc/fstab
mount -a
```

## Download OS Installers

### Rocky Linux 8
- Create the top-level directory for Rocky Linux 8 required by rsync:
```bash
# As 'root' user
mkdir -p /srv/installers/rocky/8.7
```

- Save this script as `sync-rocky-8-dual-arch.sh`:
```bash
cat << EOF > sync-rocky-8-dual-arch.sh
#!/bin/bash

rsync -rlptDv --progress --delete \
--exclude 'AppStream/aarch64/debug' \
--exclude 'AppStream/source' \
--exclude 'AppStream/x86_64/debug' \
--exclude 'BaseOS/aarch64/debug' \
--exclude 'BaseOS/source' \
--exclude 'BaseOS/x86_64/debug' \
--exclude 'Devel' \
--exclude 'HighAvailability' \
--exclude 'Live' \
--exclude 'Minimal' \
--exclude 'NFV' \
--exclude 'PowerTools/aarch64/debug' \
--exclude 'PowerTools/source' \
--exclude 'PowerTools/x86_64/debug' \
--exclude 'RT' \
--exclude 'ResilientStorage' \
--exclude 'devel' \
--exclude 'extras/aarch64' \
--exclude 'extras/source' \
--exclude 'extras/x86_64' \
--exclude 'images/aarch64' \
--exclude 'images/x86_64' \
--exclude 'isos' \
--exclude 'live' \
--exclude 'nfv' \
--exclude 'plus' \
rsync://mirror.in2p3.fr/pub/linux/rocky/8.7/ /srv/installers/rocky/8.7/

# Exit with success code
exit 0
EOF

```

- Make the script executable and download the installer:
```bash
# As 'root' user
chmod u+x sync-rocky-8-dual-arch.sh
./sync-rocky-8-dual-arch.sh
```

- Copy the boot images to the location configured in the templates:
```bash
# As 'root' user
rocky_origin_dir="/srv/installers/rocky/8.7/BaseOS"
rocky_destination_dir="/osinstall/nbp/images/pxeboot/rocky/8.7"

mkdir -p ${rocky_destination_dir}/{aarch64,x86_64}

cp -a ${rocky_origin_dir}/aarch64/kickstart/images/pxeboot/initrd.img ${rocky_destination_dir}/aarch64/
cp -a ${rocky_origin_dir}/aarch64/kickstart/images/pxeboot/vmlinuz ${rocky_destination_dir}/aarch64/
cp -a ${rocky_origin_dir}/x86_64/kickstart/images/pxeboot/initrd.img ${rocky_destination_dir}/x86_64/
cp -a ${rocky_origin_dir}/x86_64/kickstart/images/pxeboot/vmlinuz ${rocky_destination_dir}/x86_64/
```

- Make grub{aa64,x64}.efi available to the installation infrastructure (Rocky Linux 8 only, for now):
```bash
# As 'root' user
cp -a ${rocky_origin_dir}/aarch64/kickstart/EFI/BOOT/grubaa64.efi /osinstall/nbp/payload/grub-efi/
cp -a ${rocky_origin_dir}/x86_64/kickstart/EFI/BOOT/grubx64.efi /osinstall/nbp/payload/grub-efi/
```

Note: I don't really like this deployment of `grubaa64.efi` and `grubx64.efi` as they come from a specific release of a specific OS. However, by accident, these files from Rocky Linux 8 were used in the deployment of a CentOS 7 installation and that installation worked.

### CentOS 7

- Create the top-level directories for CentOS 7 required by rsync:
```bash
# As 'root' user
mkdir -p /srv/installers/centos/7.9.2009/os/{aarch64,x86_64}
mkdir -p /srv/installers/centos/7.9.2009/kernel/aarch64
```

- Save this script as `sync-centos-7-dual-arch.sh`:
```bash
cat << EOF > sync-centos-7-dual-arch.sh
#!/bin/bash

rsync -rlptDv --progress --delete \
rsync://mirror.in2p3.fr/pub/linux/CentOS/7.9.2009/os/x86_64/ /srv/installers/centos/7.9.2009/os/x86_64/

rsync -rlptDv --progress --delete \
rsync://mirror.wd6.net/centos-altarch/7.9.2009/os/aarch64/ /srv/installers/centos/7.9.2009/os/aarch64/

rsync -rlptDv --progress --delete \
rsync://mirror.wd6.net/centos-altarch/7.9.2009/kernel/aarch64/ /srv/installers/centos/7.9.2009/kernel/aarch64/

# Exit with success code
exit 0
EOF

```

- Make the script executable and download the installer:
```bash
# As 'root' user
chmod u+x sync-centos-7-dual-arch.sh
./sync-centos-7-dual-arch.sh
```

- Copy the boot images to the location configured in the templates:
```bash
# As 'root' user
centos_origin_dir="/srv/installers/centos/7.9.2009/os"
centos_destination_dir="/osinstall/nbp/images/pxeboot/centos/7.9.2009"

mkdir -p ${centos_destination_dir}/{aarch64,x86_64}

cp -a ${centos_origin_dir}/aarch64/images/pxeboot/initrd.img ${centos_destination_dir}/aarch64/
cp -a ${centos_origin_dir}/aarch64/images/pxeboot/vmlinuz ${centos_destination_dir}/aarch64/
cp -a ${centos_origin_dir}/x86_64/images/pxeboot/initrd.img ${centos_destination_dir}/x86_64/
cp -a ${centos_origin_dir}/x86_64/images/pxeboot/vmlinuz ${centos_destination_dir}/x86_64/
```

## Add the Required Sudo Rules

- Add a sudo rule that allows the `aquilon` user to execute `/usr/sbin/shellfe` as `root` with the following command:
```bash
# As 'root' user
visudo -f /etc/sudoers.d/aiiserver
```
with the following content:
```
aquilon ALL=(root)      NOPASSWD:       /usr/sbin/aii-shellfe   *
apache  ALL=(root)      NOPASSWD:       /usr/sbin/aii-shellfe   *
```

## Create a Link to the Installation Acknowledgement Script

- Create a symlink the CGI script used during installation to switch the host from installation mode to local disk boot mode:
```bash
# As 'root' user
cd /var/www/cgi-bin
ln -s /usr/sbin/aii-installack.cgi aii-installack.cgi
cd -
```

## Install the AII Server Configuration Files

- Prepare the directory under `/etc`:
```bash
# As 'root' user
mkdir /etc/aii
```

### Install the `aii-dhcp.conf` File

- Save this patch as `aii-dhcp.conf.diff`:
```patch
cat << EOF > aii-dhcp.conf.diff
--- /etc/aii/aii-dhcp.conf      2021-12-24 12:45:08.000000000 +0000
+++ /etc/aii/aii-dhcp.conf      2022-10-24 09:00:19.899225537 +0100
@@ -22,11 +22,11 @@
 
 # Configuration file of DHCP server
 # (default: /etc/dhcpd.conf)
-# dhcpconf = /etc/dhcpd.conf
+dhcpconf = /etc/dhcp/dhcpd.conf.quattor
 
 # Command to be used to restart the server
 # (default: /sbin/service dhcpd restart)
-# restartcmd = /sbin/service dhcpd restart
+restartcmd = /usr/bin/systemctl restart dhcpd.service
 
 # Do not restart the DHCP server. Useful only for debug!!
 # norestart
EOF

```

- Copy the example `aii-dhcp.conf` file to `/etc/aii/` and patch it:
```bash
# As 'root' user
cp -a /usr/share/doc/aii-server-21.12.0/eg/aii-dhcp.conf /etc/aii/
patch /etc/aii/aii-dhcp.conf < aii-dhcp.conf.diff
```

### Install the `aii-installfe.conf` File

- Save this patch as `aii-installfe.conf.diff`:
```patch
cat << EOF > aii-installfe.conf.diff
--- /etc/aii/aii-installfe.conf 2021-12-24 12:45:08.000000000 +0000
+++ /etc/aii/aii-installfe.conf 2022-10-24 09:05:25.620529304 +0100
@@ -41,4 +41,4 @@
 #
 # Default value: localhost
 #
-# servers = localhost
+servers = localhost
EOF

```

- Copy the example `aii-installfe.conf` file to `/etc/aii/` and patch it:
```bash
# As 'root' user
cp -a /usr/share/doc/aii-server-21.12.0/eg/aii-installfe.conf /etc/aii/
patch /etc/aii/aii-installfe.conf < aii-installfe.conf.diff
```

### Install the `aii-shellfe.conf` File

- Save this patch as `aii-shellfe.conf.diff`:
```patch
cat << EOF > aii-shellfe.conf.diff
--- /etc/aii/aii-shellfe.conf   2021-12-24 12:45:08.000000000 +0000
+++ /etc/aii/aii-shellfe.conf   2022-10-24 09:12:18.876905569 +0100
@@ -24,30 +24,39 @@
 # URL where XML profiles are available
 # REPLACE 'quattor_server' by your server name and uncomment that line!
 
-# cdburl = http://quattor_server/profiles
+cdburl = http://aquilon.${domain_name}/profiles
 
 # Prefix for the host profiles
 # The default is profile_ for backward compatibility
 # Comment this out when not prefix is needed
-profile_prefix = profile_
+#profile_prefix = profile_
 
 # Directory on TFTP server where PXELINUX configuration files are.
 # Must be an absolute path or 'none' to disable PXELINUX configuration.
-# nbpdir = /osinstall/nbp/pxelinux.cfg
+nbpdir = /osinstall/nbp/payload/pxelinux.cfg
+
+# Kickstart files directory
+osinstalldir = /www/ks
+
+# Profile format at cdburl
+profile_format = json
+
+# Use FQDN of host
+use_fqdn = true
 
 # Directory on TFTP server where Grub2 PXE configuration files are.
 # Must be an absolute path or none to disable Grub2 PXE configuration.
 # Default value is based on 'npbdir' option (used for PXELINUX) if defined, 
 # with last path token replaced by 'grub-efi'. If 'nbpdir' is not defined
 # (or 'none') the default value is '/osinstall/nbp/grub-efi'.
-# nbpdir_grub2 =
+nbpdir_grub2 = /osinstall/nbp/payload/grub-efi
 
 
 # Parent directory for the installation kernel/initrd to use with Grub2 EFI.
 # Must be an absolute path (starting with /), relative to TFTP server root directory.
 # Default value is based on 'nbpdir_grub2' with first and last path tokens removed
 # (if 'nbpdir_grub2' is /a/b/c/d, 'grub2_efi_kernel_root' will be '/b/c').
-# grub2_efi_kernel_root =
+grub2_efi_kernel_root = none
 
 # Grub2 command to use to load the installation kernel.
-# grub2_efi_linux_cmd = linuxefi
+grub2_efi_linux_cmd = linuxefi
EOF

```

- Copy the example `aii-shellfe.conf` file to `/etc/aii/` and patch it:
```bash
# As 'root' user
cp -a /usr/share/doc/aii-server-21.12.0/eg/aii-shellfe.conf /etc/aii/
patch /etc/aii/aii-shellfe.conf < aii-shellfe.conf.diff
```

## Patch for Bug Fixes in 21.12.0

We need to patch `/usr/lib/perl/NCM/Component/pxelinux.pm` and `/usr/lib/perl/AII/Shellfe.pm` in order to create correctly formated PXE configuration files. This requirement is discussed in pull request #323 against [Quattor/AII](https://github.com/quattor/aii/pull/323).

- Save this patch as `pxelinux.pm.diff`:
```patch
cat << 'EOF' > pxelinux.pm.diff
--- /usr/lib/perl/NCM/Component/pxelinux.pm     2021-12-24 12:44:18.000000000 +0000
+++ /usr/lib/perl/NCM/Component/pxelinux.pm     2022-10-24 09:18:12.041881040 +0100
@@ -510,9 +510,17 @@
         return 0;
     };
     my $kernel_root = $this_app->option(GRUB2_EFI_KERNEL_ROOT);
-    $kernel_root = '' unless defined($kernel_root);
-    my $kernel_path = "$kernel_root/$pxe_config->{kernel}";
-    my $initrd_path = "$kernel_root/$pxe_config->{initrd}";
+    my $prefix = defined($kernel_root) ? "$kernel_root/" : "";
+
+    # Avoid having an uncoditional "/" at the beginning, because that would
+    # break if the kernel/initrd location uses the "(http,XXXX)/..." or
+    # "(tftp,XXXX)/..." syntax
+    my ($kernel_path, $initrd_path);
+    $kernel_path = $pxe_config->{kernel} =~ m/^\((http|tftp),/ ? "" : $prefix;
+    $initrd_path = $pxe_config->{kernel} =~ m/^\((http|tftp),/ ? "" : $prefix;
+
+    $kernel_path .= $pxe_config->{kernel};
+    $initrd_path .= $pxe_config->{initrd};
 
     $kernel_path =~ s{\bLOCALHOST\b}{LOCALHOST}e;
     $initrd_path =~ s{\bLOCALHOST\b}{LOCALHOST}e;
EOF

```

- Backup `/usr/lib/perl/NCM/Component/pxelinux.pm` and patch it:
```bash
# As 'root' user
cp -a /usr/lib/perl/NCM/Component/pxelinux.pm /usr/lib/perl/NCM/Component/pxelinux.pm.bak
patch /usr/lib/perl/NCM/Component/pxelinux.pm < pxelinux.pm.diff
```

- Save this patch as `Shellfe.pm.diff`:
```patch
cat << 'EOF' > Shellfe.pm.diff
--- /usr/lib/perl/AII/Shellfe.pm        2021-12-24 12:45:08.000000000 +0000
+++ /usr/lib/perl/AII/Shellfe.pm        2022-10-24 09:23:22.995225550 +0100
@@ -416,6 +416,8 @@
             $kernel_root = '' if ( $kernel_root eq '/' );
             $self->{CONFIG}->set(GRUB2_EFI_KERNEL_ROOT, $kernel_root);
         }
+    } else {
+        $self->{CONFIG}->set(GRUB2_EFI_KERNEL_ROOT, undef) if $self->option(GRUB2_EFI_KERNEL_ROOT) eq NBPDIR_VARIANT_DISABLED;
     }
     # GRUB2_EFI_INITRD_CMD is always derived from GRUB2_EFI_LINUX_CMD as
     # Grub2 has a set of linux/initrd command pairs that must match together.
EOF

```

- Backup `/usr/lib/perl/AII/Shellfe.pm` and patch it:
```bash
# As 'root' user
cp -a /usr/lib/perl/AII/Shellfe.pm /usr/lib/perl/AII/Shellfe.pm.bak
patch /usr/lib/perl/AII/Shellfe.pm < Shellfe.pm.diff
```

## Install and Configure the TFTP Server

- Install the required packages:
```bash
# As 'root' user
yum -y install tftp tftp-server xinetd
```

- Backup the `/etc/xinetd.d/tftp` file and update it:
```bash
# As 'root' user
cp -a /etc/xinetd.d/tftp /etc/xinetd.d/tftp.bak
awk '/service tftp/,/}/{if(/disable/)sub("yes","no")}1' /etc/xinetd.d/tftp > /tmp/tftp1
awk '/service tftp/,/}/{if(/server_args/)sub("-s /var/lib/tftpboot","-v -s /osinstall/nbp")}1' /tmp/tftp1 > /tmp/tftp2
cat /tmp/tftp2 > /etc/xinetd.d/tftp
```

- Check that xinetd is enabled:
```bash
# As 'root' user
systemctl status xinetd.service
```

## Install the Required Boot Files

To support legacy, BIOS booting we need to obtain `pxelinux.0` and install it under `/osinstall/nbp/payload/` on our AII server. This file is packaged by CentOS in the `syslinux` package for x86_64 architecture, but not for aarch64 architecture. Whilst aarch64 systems mostly boot with UEFI booting and therefore do not need this file, to support BIOS-booting x86_64 systems we must obtain the x86_64 package, empty it and install the `pxelinux.0` from the contents.

- Install `pxelinux.0`:
```bash
# As 'root' user
# On an x86_64 system, install the 'syslinux' package and copy pxelinux.0 to the required directory:
yum install syslinux
cp -a /usr/share/syslinux/pxelinux.0 /osinstall/nbp/payload/

# On an aarch64 system, obtain x86_64 package, unpackage it and copy pxelinux.0 to the required directory:
wget http://mirror.wd6.net/centos/7/os/x86_64/Packages/syslinux-4.05-15.el7.x86_64.rpm
rpm2cpio syslinux-4.05-15.el7.x86_64.rpm | cpio -imdv
cp -a $(pwd)/usr/share/syslinux/pxelinux.0 /osinstall/nbp/payload/
```

- Complete the AII installation by copying the `localboot.cfg` files to their required directories:
```bash
# As 'root' user
cp -a /usr/share/doc/aii-pxelinux-21.12.0/eg/localboot.cfg.pxelinux /osinstall/nbp/payload/pxelinux.cfg/localboot.cfg
cp -a /usr/share/doc/aii-pxelinux-21.12.0/eg/localboot.cfg.grub2 /osinstall/nbp/payload/grub-efi/localboot.cfg
```

## Install and Configure the DHCP Server

- Install the required package:
```bash
# As 'root' user
yum -y install dhcp
```

- Configure the DHCP server:
```conf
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
#authoritative;

# Use this to send dhcp log messages to a different log file (you also
# have to hack syslog.conf to complete the redirection).
log-facility local7;

# Admin defined directives
ignore unknown-clients;
ignore bootp;

# Pxelinux configuration
option space pxelinux;
option pxelinux.magic code 208 = string;
option pxelinux.configfile code 209 = text;
option pxelinux.pathprefix code 210 = text;
option pxelinux.reboottime code 211 = unsigned integer 32;
option architecture-type code 93 = unsigned integer 16;

# Write here your network name
shared-network "Local" {
    deny unknown-clients;
    not authoritative;

    # Complete with (at least) the gateway + DNS.
    # Hosts entries will be inserted
    # automatically by AII in this section
    subnet ${net_address} netmask ${subnet_mask} {
        option routers ${gw_address};

        class "pxeclients" {
            match if substring (option vendor-class-identifier, 0, 9) = "PXEClient";
            next-server ${aq_ip_address};

            # UEFI x86_64 (1)
            if option architecture-type = 00:07 {
                filename "/payload/grub-efi/grubx64.efi";
            }

            # UEFI x86_64 (2)
            else if option architecture-type = 00:09 {
                filename "/payload/grub-efi/grubx64.efi";
            }

            # UEFI aarch64
            else if option architecture-type = 00:0b {
                filename "/payload/grub-efi/grubaa64.efi";
            }

            # BIOS x86
            else {
                filename "/payload/pxelinux.0";
            }
        }

        # Include host config generated by AII
        include "/etc/dhcp/dhcpd.conf.quattor";
    }
}
EOF

```

- Create the dhcp configuration file that will be managed by quattor:
```bash
# As 'root' user
touch /etc/dhcp/dhcpd.conf.quattor
```

- Enable and start the DHCP server:
```bash
# As 'root' user
systemctl enable dhcpd.service
systemctl start dhcpd.service
```
