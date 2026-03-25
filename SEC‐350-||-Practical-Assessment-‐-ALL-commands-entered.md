### Here are all the commands I entered throughout the assessment. Of course, I bet I missed some, and I only covered the networking and stuff, but here's what I wrote:
<br>
<br>
show interfaces<br>
show ip route<br>
ping 172.16.200.10<br>
ping 172.16.50.3<br>
configure<br>
<br>
set firewall zone WAN default-action 'drop'<br>
set firewall zone WAN member interface 'eth0'<br>
set firewall zone DMZ default-action 'drop'<br>
set firewall zone DMZ member interface 'eth1'<br>
set firewall zone LAN default-action 'drop'<br>
set firewall zone LAN member interface 'eth2'<br>
set firewall zone MGMT default-action 'drop'<br>
set firewall zone MGMT member interface 'eth3'<br>
set firewall ipv4 name 'WAN-TO-DMZ' default-action 'drop'<br>
set firewall ipv4 name 'WAN-TO-DMZ' default-log<br>
set firewall ipv4 name 'WAN-TO-DMZ' rule 10 action 'accept'<br>
set firewall ipv4 name 'WAN-TO-DMZ' rule 10 state established<br>
set firewall ipv4 name 'WAN-TO-DMZ' rule 10 state related<br>
set firewall ipv4 name 'WAN-TO-DMZ' rule 20 action 'accept'<br>
set firewall ipv4 name 'WAN-TO-DMZ' rule 20 destination port '80'<br>
set firewall ipv4 name 'WAN-TO-DMZ' rule 20 protocol 'tcp'<br>
set firewall ipv4 name 'WAN-TO-DMZ' rule 30 action 'accept'<br>
set firewall ipv4 name 'WAN-TO-DMZ' rule 30 destination port '22'<br>
set firewall ipv4 name 'WAN-TO-DMZ' rule 30 protocol 'tcp'<br>
set firewall ipv4 name 'WAN-TO-LAN' default-action 'drop'<br>
set firewall ipv4 name 'WAN-TO-LAN' default-log<br>
set firewall ipv4 name 'WAN-TO-LAN' rule 10 action 'accept'<br>
set firewall ipv4 name 'WAN-TO-LAN' rule 10 state established<br>
set firewall ipv4 name 'WAN-TO-LAN' rule 10 state related<br>
set firewall ipv4 name 'LAN-TO-WAN' default-action 'drop'<br>
set firewall ipv4 name 'LAN-TO-WAN' default-log<br>
set firewall ipv4 name 'LAN-TO-WAN' rule 10 action 'accept'<br>
set firewall ipv4 name 'DMZ-TO-MGMT' default-action 'drop'<br>
set firewall ipv4 name 'DMZ-TO-MGMT' default-log<br>
set firewall ipv4 name 'DMZ-TO-MGMT' rule 10 action 'accept'<br>
set firewall ipv4 name 'DMZ-TO-MGMT' rule 10 state established<br>
set firewall ipv4 name 'DMZ-TO-MGMT' rule 10 state related<br>
set firewall ipv4 name 'DMZ-TO-MGMT' rule 20 action 'accept'<br>
set firewall ipv4 name 'DMZ-TO-MGMT' rule 20 destination port '1514-1515'<br>
set firewall ipv4 name 'DMZ-TO-MGMT' rule 20 protocol 'tcp'<br>
set firewall ipv4 name 'LAN-TO-DMZ' default-action 'drop'<br>
set firewall ipv4 name 'LAN-TO-DMZ' default-log<br>
set firewall ipv4 name 'LAN-TO-DMZ' rule 10 action 'accept'<br>
set firewall ipv4 name 'LAN-TO-DMZ' rule 10 state established<br>
set firewall ipv4 name 'LAN-TO-DMZ' rule 10 state related<br>
set firewall ipv4 name 'LAN-TO-DMZ' rule 20 action 'accept'<br>
set firewall ipv4 name 'LAN-TO-DMZ' rule 20 destination port '80'<br>
set firewall ipv4 name 'LAN-TO-DMZ' rule 20 protocol 'tcp'<br>
set firewall ipv4 name 'LAN-TO-DMZ' rule 30 action 'accept'<br>
set firewall ipv4 name 'LAN-TO-DMZ' rule 30 destination port '22'<br>
set firewall ipv4 name 'LAN-TO-DMZ' rule 30 protocol 'tcp'<br>
set firewall ipv4 name 'LAN-TO-MGMT' default-action 'drop'<br>
set firewall ipv4 name 'LAN-TO-MGMT' default-log<br>
set firewall ipv4 name 'LAN-TO-MGMT' rule 10 action 'accept'<br>
set firewall ipv4 name 'LAN-TO-MGMT' rule 10 state established<br>
set firewall ipv4 name 'LAN-TO-MGMT' rule 10 state related<br>
set firewall ipv4 name 'LAN-TO-MGMT' rule 20 action 'accept'<br>
set firewall ipv4 name 'MGMT-TO-LAN' default-action 'accept'<br>
set firewall ipv4 name 'MGMT-TO-LAN' default-log<br>
set firewall ipv4 name 'MGMT-TO-LAN' rule 10 action 'accept'<br>
set firewall ipv4 name 'MGMT-TO-LAN' rule 10 state established<br>
set firewall ipv4 name 'MGMT-TO-LAN' rule 10 state related<br>
set firewall zone WAN from DMZ firewall name 'DMZ-TO-WAN'<br>
set firewall zone WAN from LAN firewall name 'LAN-TO-WAN'<br>
set firewall zone DMZ from WAN firewall name 'WAN-TO-DMZ'<br>
set firewall zone DMZ from LAN firewall name 'LAN-TO-DMZ'<br>
set firewall zone LAN from WAN firewall name 'WAN-TO-LAN'<br>
set firewall zone LAN from DMZ firewall name 'DMZ-TO-LAN'<br>
set firewall zone LAN from MGMT firewall name 'MGMT-TO-LAN'<br>
set firewall zone MGMT from DMZ firewall name 'DMZ-TO-MGMT'<br>
set firewall zone MGMT from LAN firewall name 'LAN-TO-MGMT'<br>
commit<br>
save<br>
exit<br>
<br>
set service dhcp-server shared-network-name LAN subnet 172.16.150.0/24 subnet-id 1<br>
set service dhcp-server shared-network-name LAN subnet 172.16.150.0/24 default-router '172.16.150.2'<br>
set service dhcp-server shared-network-name LAN subnet 172.16.150.0/24 name-server '172.16.150.2'<br>
set service dhcp-server shared-network-name LAN subnet 172.16.150.0/24 range 0 start '172.16.150.100'<br>
set service dhcp-server shared-network-name LAN subnet 172.16.150.0/24 range 0 stop '172.16.150.150'<br>
<br>
ipconfig /release<br>
ipconfig /renew<br>
ipconfig /all<br>
<br>
sudo /var/ossec/bin/agent_control -l<br>
<br>
ssh fakeuser@172.16.50.3<br>
ssh baduser@172.16.50.3<br>
ssh test@172.16.50.3<br>
<br>
ssh-keygen<br>
type $env:USERPROFILE\.ssh\id_rsa.pub | ssh ian@10.0.17.131 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"<br>
<br>
ping 172.16.200.10<br>
ping 172.16.50.3<br>
ping champlain.edu<br>
<br>
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"<br>