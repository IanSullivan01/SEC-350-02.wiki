## Overview
This tech journal documents the VyOS (fw01) configuration performed

###  Proxmox Config
First, I went into the hardware settings for fw01 and added 2 new network devices. The 3 in total are now net0 = WAN, net1 = DMZ, and net2 = LAN.

### VyOS Commands 1
. configure -> commit -> save -> exit. This is the general workflow where commit runs but doesn't save after exit.<br>
. set system host-name fw1-ian<br>
. delete interfaces ethernet eth0 address dhcp. Is how you delete dhcp addresses.<br>
. show interfaces<br>

Next, I set descriptions on each interface with:<br>
set interfaces ethernet eth0 description (description)<br>
I named them SEC-350-02-WAN, IAN-DMZ, and IAN-LAN.<br>

You can set IP addresses with the command: set interfaces ethernet ethX address IPADDRESS/MASK<br>
The WAN is 10.0.17.131/24, DMZ is 172.16.50.2/29, and LAN is 172.16.150.2/24.

### Gateway and DNS
. set protocols static route 0.0.0.0/0 next-hop 10.0.17.2<br>
. set system name-server 10.0.17.2<br>

### Configuring fw01 for NAT and DNS Forwarding
. set nat source rule 10 description "NAT FROM DMZ to WAN"<br>
. set nat source rule 10 outbound-interface name eth0<br>
. set nat source rule 10 source address 172.16.50.0/29<br>
. set nat source rule 10 translation address masquerade<br>

### Configuring fw01 for DNS forwarding
. set service dns forwarding listen-address 172.16.50.2<br>
. set service dns forwarding allow-from 172.16.50.0/29<br>
. set service dns forwarding system