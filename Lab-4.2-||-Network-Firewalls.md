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
set firewall ipv4 name DMZ-to-WAN rule 1 state established<br>
<br>
LAN to DMZ connection:<br>
set firewall ipv4 name LAN-to-DMZ default-action drop<br>
set firewall ipv4 name LAN-to-DMZ default-log<br>
set firewall ipv4 name DMZ-to-LAN default-action drop<br>
set firewall ipv4 name DMZ-to-LAN default-log<br>
set firewall zone DMZ from LAN firewall name LAN-to-DMZ<br>
set firewall zone LAN from DMZ firewall name DMZ-to-LAN<br>
commit save<br>
<br>
Listening for wazuh traffic on fw01:<br>
cat /var/log/messages.1 | grep 1514 | head -1<br>
cat /var/log/messages.1 | grep 1515 | head -1<br>
<br>
Allowing wazuh traffic:<br>
set firewall ipv4 name DMZ-to-LAN rule 10 action accept<br>
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp<br>
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514<br>
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1515<br>
commit save<br>
<br>
Allow return traffic:<br>
set firewall ipv4 name LAN-to-DMZ rule 1 action accept<br>
set firewall ipv4 name LAN-to-DMZ rule 1 state established<br>
commit save<br>
<br>
Creating LAN-to-WAN firewall:<br>
set firewall ipv4 name LAN-to-WAN default-action drop<br>
set firewall ipv4 name LAN-to-WAN default-log<br>
set firewall ipv4 name LAN-to-WAN rule 1 action accept<br>
set firewall zone WAN from LAN firewall name LAN-to-WAN<br>
commit save<br>
<br>
Creating WAN-to-LAN firewall:<br>
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 state established
set firewall zone LAN from WAN firewall name WAN-to-LAN
commit save<br>
<br>
Allowing HTTP to web01:<br>
set firewall ipv4 name LAN-to-DMZ rule 10 action accept<br>
set firewall ipv4 name LAN-to-DMZ rule 10 protocol tcp<br>
set firewall ipv4 name LAN-to-DMZ rule 10 destination address 172.16.50.3<br>
set firewall ipv4 name LAN-to-DMZ rule 10 destination port 80<br>
<br>
Allowing SSH from mgmt01:<br>
set firewall ipv4 name LAN-to-DMZ rule 20 action accept<br>
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp<br>
set firewall ipv4 name LAN-to-DMZ rule 20 source address 172.16.150.10<br>
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22<br>
commit save<br>
<br>
Adding these rules for a fix:<br>
set firewall ipv4 name DMZ-to-LAN rule 1 action accept<br>
set firewall ipv4 name DMZ-to-LAN rule 1 state established<br>
<br>
<br>
Had a troubleshooting issue that after changing fw01 configs, web01 wouldnt connect to wazuh. The fix was making a rule 11 for 1515:<br>
set firewall ipv4 name DMZ-to-LAN rule 10 action accept<br>
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp<br>
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514<br>
<br>
set firewall ipv4 name DMZ-to-LAN rule 11 action accept<br>
set firewall ipv4 name DMZ-to-LAN rule 11 protocol tcp<br>
set firewall ipv4 name DMZ-to-LAN rule 11 destination port 1515<br>
<br>
### Configuring on fw-mgmt<br>
set firewall zone LAN<br>
set firewall zone MGMT<br>
set firewall zone LAN member interface eth1<br>
set firewall zone MGMT member interface eth0<br>
set firewall ipv4 name LAN-to-MGMT default-action drop<br>
set firewall ipv4 name LAN-to-MGMT default-log<br>
Wazuh:<br>
set firewall ipv4 name LAN-to-MGMT rule 10 action accept<br>
set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp<br>
set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514<br>
set firewall ipv4 name LAN-to-MGMT rule 11 action accept<br>
set firewall ipv4 name LAN-to-MGMT rule 11 protocol tcp<br>
set firewall ipv4 name LAN-to-MGMT rule 11 destination port 1515<br>
Https:<br>
set firewall ipv4 name LAN-to-MGMT rule 20 action accept<br>
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp<br>
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10<br>
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443<br>
SSH:<br>
set firewall ipv4 name LAN-to-MGMT rule 30 action accept<br>
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp<br>
set firewall ipv4 name LAN-to-MGMT rule 30 source address 172.16.150.10<br>
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22<br>
set firewall ipv4 name LAN-to-MGMT rule 1 action accept<br>
set firewall ipv4 name LAN-to-MGMT rule 1 state established<br>
set firewall ipv4 name MGMT-to-LAN default-action drop<br>
set firewall ipv4 name MGMT-to-LAN default-log<br>
set firewall ipv4 name MGMT-to-LAN rule 10 action accept<br>
set firewall ipv4 name MGMT-to-LAN rule 1 action accept<br>
set firewall ipv4 name MGMT-to-LAN rule 1 state established<br>
set firewall zone MGMT from LAN firewall name LAN-to-MGMT<br>
set firewall zone LAN from MGMT firewall name MGMT-to-LAN<br>
commit save<br>
### Reflection
After this lab, I was able to fully understand firewall zones and rules. How to troubleshoot connectivity, how different zones connect to each other, how pings don't work, but other connections do. There was certainly a lot learned throughout this lab, which includes further effort into learning how wazuh works and maintains connectivity. How to interpret and find events on a wazuh server.