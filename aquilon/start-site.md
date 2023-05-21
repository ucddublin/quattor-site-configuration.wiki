# Initial Site Configuration with Aquilon

- Ensure you are still logged in as the `aquilon` user.

- Define some of the network settings again, in case they have not persisted from earlier:
```bash
# As 'aquilon' user
if_name="eth0"
aq_ip_address=$(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'} | cut -d '/' -f 1)
net_address=$(ipcalc -n $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/NETWORK=//')
net_prefix=$(ipcalc -p $(ip -f inet a show dev ${if_name} | grep inet | awk {'print $2'}) | sed 's/PREFIX=//')
gw_address=${net_address%.*}.1
domain_name="example.net"
```

- Define the site configuration:
```bash
# As 'aquilon' user

organisation="bud"
organisation_name="Belfield University Dublin"

hub="atlantic"
hub_name="Atlantic"

continent="europe"
continent_name="Europe"

country="ireland"
country_name="Ireland"

city="dublin"
city_name="Dublin"

time_zone="Europe/Dublin"

campus="gortdeas"
campus_name="Gort Deas"

building="datacentre"
building_name="Data Centre"
building_address="Stillorgan Road"

collection="core-services"

room="room1"
room_floor="1"
room_name="Core Services Room"

rack_row="1"
rack_column="1"
rack_name="Core Infrastructure"
```

## Tidy Up Leftovers in DB from Instantiation

- Remove leftovers from database instantiation (provided by Morgan Stanley) that we do not need:
```bash
# As 'aquilon' user
aq del_model --vendor intel --model l5520
aq del_model --vendor ibm --model hs21-8853
aq del_model --vendor hp --model dl360g9
aq del_model --vendor hp --model bl460cg8
aq del_model --vendor bnt --model 'rs g8000'
aq del_model --vendor cisco --model ws-c2960-48tt-l
aq del_model --vendor hp --model c-class
aq del_model --vendor virtual --model virtual_cpu
aq del_model --vendor virtual --model vm
aq del_model --vendor f5 --model f5_model
aq del_model --vendor f5 --model f5_cpu
aq del_model --vendor dell --model r730
aq del_model --vendor aurora_vendor --model aurora_chassis_model
aq del_model --vendor aurora_vendor --model aurora_model
aq del_model --vendor aurora_vendor --model aurora_cpu
aq del_model --vendor intel --model e5-2697-v3
aq del_model --vendor intel --model e5-2660-v3
aq del_model --vendor intel --model e5-2660
aq del_model --vendor intel --model e5-2640
aq del_model --vendor generic --model temp_switch
aq del_model --vendor generic --model generic_nic
aq del_vendor --vendor bnt
aq del_vendor --vendor cisco
aq del_vendor --vendor dell
aq del_vendor --vendor generic
aq del_vendor --vendor intel
aq del_vendor --vendor hp
aq del_vendor --vendor ibm
aq del_vendor --vendor aurora_vendor
aq del_vendor --vendor f5
aq del_vendor --vendor virtual
aq del_vendor --vendor vmware
aq del_dns_domain --dns_domain ms.com
aq del_dns_domain --dns_domain msad.ms.com
aq del_dns_domain --dns_domain new-york.ms.com
aq del_dns_domain --dns_domain one-nyp.ms.com
aq del_user --username otheruser
aq del_user --username orphantestuser
```

## Configure the First Two Domains

- Add the `test` domain:
```bash
# As 'aquilon' user
aq add_domain --domain 'test'
```

- Configure the `prod` domain that was created during installation:
```bash
# As 'aquilon' user
cd /var/quattor/domains/
cp -R test prod
cd prod/
git checkout prod
git branch -d test

# Fix Pan compiler path for prod domain
aq update_domain --domain prod --compiler_version prod
```

## Add the First Archetype

- Add the `core-services` archetype:
```bash
# As 'aquilon' user
aq add_archetype --archetype ${collection} --compilable
```

## Site Setup

- Define the computing site:
```bash
# As 'aquilon' user
aq add_organization --organization $organisation --fullname "${organisation_name}"
aq add_hub --hub $hub --organization $organisation --fullname "${hub_name}"
aq add_continent --continent $continent --hub $hub --fullname "${continent_name}"
aq add_country --country $country --continent $continent --fullname "${country_name}"
aq add_city --city $city --fullname "${city_name}" --timezone "${time_zone}" --country $country
aq add_campus --campus $campus --country $country --fullname "${campus_name}"
aq add_building --building $building --fullname "${building_name}" --city $city --address "${building_address}"
aq add_room --room $room --floor $room_floor --building $building --fullname "${room_name}"
aq add_rack --row $rack_row --column $rack_column --room $room --fullname "${rack_name}"
```

- Add some GRNs:
```bash
# As 'aquilon' user
aq add_grn --grn /${organisation}/${collection}/new-host --eon_id 1
aq add_grn --grn /${organisation}/${collection}/core --eon_id 2
```

- Add a new archetype, network and domain:
```bash
# As 'aquilon' user
aq add_network --network ${building}-server --ip $net_address --prefixlen $net_prefix --building $building --type server --comments "Server Network"
aq add_dns_domain --dns_domain $domain_name
aq add_router_address --fqdn gateway.${domain_name} --ip $gw_address --building $building
```

- Map core services to the archetype:
```bash
# As 'aquilon' user

# Bootserver
aq add_service --service bootserver
aq add_service --service bootserver --instance ${collection}
aq map_service --service bootserver --instance ${collection} --networkip $net_address
aq add_required_service --service bootserver --archetype ${collection}

# Profile Server
aq add_service --service profileserver
aq add_service --service profileserver --instance ${collection}
aq map_service --service profileserver --instance ${collection} --networkip $net_address
aq add_required_service --service profileserver --archetype ${collection}

# Domain Name Server
aq add_service --service dns
aq add_service --service dns --instance $organisation
aq map_service --service dns --instance $organisation --organization $organisation
aq add_required_service --service dns --archetype ${collection}

# Network Time Protocol Server
aq add_service --service ntp
aq add_service --service ntp --instance $organisation
aq map_service --service ntp --instance $organisation --organization $organisation
aq add_required_service --service ntp --archetype ${collection}
```

- Bind core features to the archetype:
```bash
# As 'aquilon' user

# core/cron
aq add_feature --feature core/cron --type host --activation dispatch --deactivation dispatch --grn /${organisation}/${collection}/core
aq bind_feature --feature core/cron --archetype ${collection}

# core/hardware/graphics
aq add_feature --feature core/hardware/graphics --type host --activation dispatch --deactivation dispatch --grn /${organisation}/${collection}/core
aq bind_feature --feature core/hardware/graphics --archetype ${collection}

# core/hardware/machine
aq add_feature --feature core/hardware/machine --type host --activation dispatch --deactivation dispatch --grn /${organisation}/${collection}/core
aq bind_feature --feature core/hardware/machine --archetype ${collection}

# core/hardware/network
aq add_feature --feature core/hardware/network --type host --activation dispatch --deactivation dispatch --grn /${organisation}/${collection}/core
aq bind_feature --feature core/hardware/network --archetype ${collection}

# core/hardware/storage
aq add_feature --feature core/hardware/storage --type host --activation dispatch --deactivation dispatch --grn /${organisation}/${collection}/core
aq bind_feature --feature core/hardware/storage --archetype ${collection}

# core/iptables
aq add_feature --feature core/iptables --type host --activation dispatch --deactivation dispatch --grn /${organisation}/${collection}/core
aq bind_feature --feature core/iptables --archetype ${collection}

# core/logrotate
aq add_feature --feature core/logrotate --type host --activation dispatch --deactivation dispatch --grn /${organisation}/${collection}/core
aq bind_feature --feature core/logrotate --archetype ${collection}

# core/motd
aq add_feature --feature core/motd --type host --activation dispatch --deactivation dispatch --grn /${organisation}/${collection}/core
aq bind_feature --feature core/motd --archetype ${collection}

# core/selinux
aq add_feature --feature core/selinux --type host --activation dispatch --deactivation dispatch --grn /${organisation}/${collection}/core
aq bind_feature --feature core/selinux --archetype ${collection}

# core/services
aq add_feature --feature core/services --type host --activation dispatch --deactivation dispatch --grn /${organisation}/${collection}/core
aq bind_feature --feature core/services --archetype ${collection}

# core/sysadmin-tools
aq add_feature --feature core/sysadmin-tools --type host --activation dispatch --deactivation dispatch --grn /${organisation}/${collection}/core
aq bind_feature --feature core/sysadmin-tools --archetype ${collection}
```

- Add some operating systems:
```bash
# As 'aquilon' user
aq add_os --osname centos --osversion 7x-aarch64 --archetype ${collection}
aq add_os --osname centos --osversion 7x-x86_64 --archetype ${collection}
aq add_os --osname rocky --osversion 8x-aarch64 --archetype ${collection}
aq add_os --osname rocky --osversion 8x-x86_64 --archetype ${collection}
```

- Create the first personality:
```bash
# As 'aquilon' user
aq add_personality --personality generic --archetype ${collection} --grn /${organisation}/${collection}/core --host_environment prod
aq promote --personality generic --archetype ${collection}
```

- Return to the `root` user:
```bash
# Logout to return to the 'root' user
exit
```
