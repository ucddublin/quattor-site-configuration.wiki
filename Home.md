# Configure a Quattor/Aquilon Server for Your Site

This documentation details how to standup a working example of a Quattor/Aquilon configuration management system; together with a basic, organisational (or institutional) infrastructure server if required.

## Preamble

If you are following this documentation using a domestic internet connection, or an isolated segement of a site network, you will most likely benefit from building the infrastructure server in addition to the Aquilon server. However, if you are following at a computing site, it is unlikely that you will need to build the infrastructure server if you can already avail of site services, such as DNS and DHCP.

## Materials

To follow this documentation, you will need to have the following materials:
- At least one Raspberry Pi 4 single board computer, case and power supply.
- At least one Micro SD card with at least 16 GB capacity.
- At least one four-piece Raspberry Pi 4 heatsink set (optional but recommended).
- At least one real-time clock module for the Raspberry Pi, I have used two of these:
    - The RasClock V4.2, which uses a replacable CR1220 3V cell and is based on the PCF2129AT chip (preferred).
    - The Pi Hut Mini RTC Module, which uses a non-replacable CR927 3V cell and is based on the DS3231 chip.
    - Other RTC modules are available, such as the ChronoPi 1.0 Real-Time Clock (Ultra-Precise) which also uses a replacable CR1220 3V cell and the DS3231SN chip. It may have the advantage over the RasClock V4.2, as it does not cover the SOC of the Pi (albeit with sufficient clearance for the heatsink) once fitted, but I have not tested this module.
- A gigabit Ethernet switch.
- A number of Ethernet cables.
- Another computer from which you will configure the Raspberry Pi (from now on called your "main PC"), this must be able to:
    - Read from and write to a Micro SD card.
    - Connect to a network switch via an Ethernet cable.

## Network Configuration Assumptions

This documentation assumes that you have no existing domain in which to establish this infrastuture, therefore we will use the RFC6761 special use domain name `example.net` for this exercise. However, the documentation makes use of a variable to define the domain name, so if you use a different domain, there are only a few places where you will need to change `example.net` to your chosen domain.

This documentation also assumes you are using a domestic internet connection, therefore the IP range used will be in the `192.168.1.0/24` range and enumerates from 100, which is hopefully in the unassigned region of the IP range. This assumes that existing devices on the domestic connection are enumerated consequtively from 1 and there are fewer than 99 devices in total. Again, the documentation makes use of variables to define IP addresses and queries to recall addresses that have already been assigned, so if you are not using this IP range, there are only a few places where you will need to change the IP addresses to those that you want to use.

In summary, the following network settings are used:

| Role                            | Network Address | FQDN                | Notes                             |
| ------------------------------- | --------------- | ------------------- | --------------------------------- |
| IP address range                | 192.168.1.0/24  |                     |                                   |
| Network gateway (default route) | 192.168.1.1     |                     | IP address of your router         |
| External domain name service    | 192.168.1.1     |                     | Most domestic routers provide DNS |
| Network time protocol server    | 192.168.1.1     |                     | My router also provides NTP       |
| Main PC                         | 192.168.1.100   |                     |                                   |
| Infrastructure server           | 192.168.1.101   | dns.example.net     |                                   |
| Quattor/Aquilon serve           | 192.168.1.102   | aquilon.example.net |                                   |

## Standard Server Configuration
Both systems are first installed and configured according to a [standard server configuration](standard-server-configuration-el7) before being transformed into their specific system.

## Specific Systems
- [Infrastructure Server](infrastructure) - A simple, organisational/institutional infrastructure server.
- [Aquilon](aquilon) - The advanced configuration management system.
