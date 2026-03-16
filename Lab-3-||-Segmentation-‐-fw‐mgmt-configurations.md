### Firewall configs for fw-mgmt<br>
set interfaces ethernet eth0 address '172.16.150.3/24'<br>
set interfaces ethernet eth0 description 'IAN-LAN'<br>
set interfaces ethernet eth0 offload gro<br>
set interfaces ethernet eth0 offload gso<br>
set interfaces ethernet eth0 offload sg<br>
set interfaces ethernet eth0 offload tso<br>
set interfaces ethernet eth1 address '172.16.200.2/28'<br>
set interfaces ethernet eth1 description 'IAN-MGMT'<br>
set protocols rip interface eth0<br>
set protocols rip network '172.16.200.0/28'<br>
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2<br>
set service dns forwarding allow-from '172.16.200.0/28'<br>
set service dns forwarding list-address '172.16.200.2'<br>
set service dns forwarding system<br>
set system host-name 'fw-mgmt-ian'<br>
set system name-server '172.16.150.2'<br>
set system option reboot-on-upgrade-failure '5'<br>
set system syslog local facility all level 'info'<br>
set system syslog local favility local7 level 'debug'