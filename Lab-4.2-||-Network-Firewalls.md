### Configuring fw01
set firewall zone WAN<br>
set firewall zone DMZ<br>
set firewall zone LAN<br>
set firewall zone WAN member interface eth0<br>
set firewall zone DMZ member interface eth1<br>
set firewall zone LAN member interface eth2<br>
commit save<br>
