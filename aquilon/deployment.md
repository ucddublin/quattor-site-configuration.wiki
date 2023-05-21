# Deploy a Host with Aquilon

This is a worked example, so it will use real parameters not use variables. 

## Configure the Hardware

- Login to the Aquilon server as the `kay` user if you are not already logged in as `kay`.
- Change directory to the site-init sandbox:
```bash
# As 'kay' user
cd ~/site-init
```

### Configure the Hardware Components

- Add a new CPU, NIC and other components (if required) if they are not already in the inventory:
```bash
# As 'kay' user
aq add_vendor --vendor intel
aq add_model --model celeron_j4005 --vendor intel --type cpu --comments 'Intel(R) Celeron(R) J4005 CPU @ 2.00GHz'
aq add_vendor --vendor realtek
aq add_model --model rtl8111 --vendor realtek --type nic
```

### Configure the Server Hardware

- Add a new machine model and the machine, an instance of the model:
```bash
# As 'kay' user
aq add_model --model nuc7jy --vendor intel --type workstation --cpuvendor intel --cpuname celeron_j4005 --cpunum 1 --memory 16384 --disktype local --diskcontroller sata --disksize 120 --nicvendor realtek --nicmodel rtl8111
aq add_machine --prefix system --model nuc7jy --vendor intel --serial 0123456789AB --rack datacentre2
```

### Configure Server Networking and Operating System

- Configure the network interface on the new machine:
```bash
# As 'kay' user
aq add_interface --interface eth0 --machine system1 --mac '01:23:45:67:89:ab'
aq update_interface --interface eth0 --machine system1 --boot --default_route
```

- Configure the server FQDN, IP address and operating system:
```bash
# As 'kay' user
aq add_host --host host1.example.net --machine system1 --ip 192.168.1.103 --sandbox kay/site-init --archetype core-services --personality generic --osname centos --osversion 7x-x86_64
```

## Create an Entry in DNS for Host

- If using the infrastructure server, login to it as root and add forward and reverse entries for `host1.example.net`:
```bash
# As 'root' on the infrastructure server
cat "host1           IN      A       192.168.1.103" >> /var/named/db.example.net
cat "103     IN      PTR     host1.example.net." >> /var/named/db.1.168.192
systemctl restart named.service
```

## Compile the Host Profile

- Reconfigure the host in order to bind the services and compile (or make) the host's profile:
```bash
# As 'kay' user
aq reconfigure --hostname host1.example.net
aq make --hostname host1.example.net
```

## Deploy the Configured Operating System on the Host

- Switch to the `root` user:
```bash
# As 'kay' user
su -l root
```

- Configure PXE booting for the host and set it to install:
```bash
# As 'root' user
quattor-installer --configure host1.example.net
quattor-installer --install host1.example.net
```

- Boot, reboot or reset the system and ensure it boots from the network in order to pick up the installation.

- Return to the `kay` user:
```bash
# Logout to return to the 'kay' user
exit
```

- Once the host has been installed successfully, publish the updated pan code for review:
```bash
# As 'kay' user
aq publish --sandbox site-init
```

- When the code has been reviewed and approved, deploy the updated pan code into the `prod` domain:
```bash
# As 'kay' user
aq deploy --source site-init --target prod
```

- Now move the host from the `site-init` sandbox to the `prod` domain:
```bash
# As 'kay' user
aq manage --hostname host1.example.net --domain prod
```

This will cause the host's profile to be recompiled. It is a good itea to compile the entire `prod` domain now that new code has been contributed to it. However, at this stage this is unnecessary, as there is only one host in the `prod` domain which has just been compiled.

- To compile the `prod` domain, run this:
```bash
# As 'kay' user
aq compile --domain prod
```

The sandbox we created earlier was for the purpose of initialising the site. As this task has been completed, we no-longer need it.

- Delete the `site-init` sandbox:
```bash
# As 'kay' user
aq del_sandbox --sandbox kay/site-init

# The output from the above command will invite you to delete the directory that contained the sandbox
rm -rf /var/quattor/templates/kay/site-init
```