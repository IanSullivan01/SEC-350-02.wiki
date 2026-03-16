### Configurations for fw01 in week 3:<br>
set interfaces ethernet eth0 address '10.0.17.131/24'<br>
set interfaces ethernet eth0 description  'SEC-350-02-WAN'<br>
set interfaces ethernet eth0 offload gro<br>
set interfaces ethernet eth0 offload gso<br>
set interfaces ethernet eth0 offload sg<br>
set interfaces ethernet eth0 offload tso<br>
set interfaces ethernet eth1 address '172.16.50.2/29'<br>
set interfaces ethernet eth1 description 'IAN-DMZ'<br>
set interfaces ethernet eth2 address '172.16.150.2/24'<br>
set interfaces ethernet eth2 description 'IAN-LAN'<br>
set nat source rule 10 description 'NAT FROM DMZ to WAN'<br>
set nat source rule 10 outbound-interface name 'eth0'<br>
set nat source rule 10 source address '172.16.50.0/29'<br>
set nat source rule 10 translation address 'masquerade'<br>
set nat source rule 30 description 'NAT MGMT to WAN'<br>
set nat source rule 30 outbound-interface name 'eth0'<br>
set nat source rule 30 source address '172.16.200.0/28'<br>
set nat source rule 30 translation address 'masquerade'<br>
set nat source rule 200 description 'LAN to WAN NAT'<br>
set nat source rule 200 outbound-interface name 'eth0'<br>
set nat source rule 200 source address '172.16.150.0/24'<br>
set nat source rule 200 translation address 'masquerade'<br>
set protocols rip interface eth2<br>
set protocols rip network '172.16.50.0/29'<br>
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2<br>
set service dns forwarding allow-from '172.16.50.0/29'<br>
set service dns forwarding allow-from '172.16.150.0/24'<br>
set service dns forwarding listen-address '172.16.50.2'<br>
set service dns forwarding listen-address '172.16.150.2'<br>
set service dns forwarding system<br>
set system host-name 'fw1-ian'<br>
set system name-server '10.0.17.2'<br>
set system option reboot-on-upgrade-failure '5'<br>
set system syslog local facility all level 'info'<br>
set system syslog local facility local7 level 'debug'