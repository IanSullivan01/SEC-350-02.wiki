### Configuring fw01
set firewall zone WAN<br>
set firewall zone DMZ<br>
set firewall zone LAN<br>
set firewall zone WAN member interface eth0<br>
set firewall zone DMZ member interface eth1<br>
set firewall zone LAN member interface eth2<br>
commit save<br>
set firewall ipv4 name WAN-to-DMZ default-action drop<br>
set firewall ipv4 name DMZ-to-WAN default-action drop<br>
set firewall ipv4 name WAN-to-DMZ default-log <br>
set firewall ipv4 name DMZ-to-WAN default-log<br>
set firewall zone WAN from DMZ firewall name DMZ-to-WAN <br>
set firewall zone DMZ from WAN firewall name WAN-to-DMZ <br>
commit save<br>
<br>
To monitor the logs, the command is tail -f /var/log/messages | grep WAN<br>
Adding rule 10:<br>
set firewall ipv4 name WAN-to-DMZ rule 10 action accept<br>
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp<br>
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3<br>
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80<br>
Allowing traffic to works, now to allow traffic back:<br>
set firewall ipv4 name DMZ-to-WAN rule 1 action accept<br>
set firewall ipv4 name DMZ-to-WAN rule 1 state established enable<br>
