### Removing static route
sudo ip route del 172.16.50.0/24 via 10.0.17.131 dev ens18<br>

### Port forwarding
set nat destination rule 10 description HTTP->WEB01<br>
set nat destination rule 10 inbound-interface name eth0<br>
set nat destination rule 10 protocol tcp<br>
set nat destination rule 10 destination port 80<br>
set nat destination rule 10 translation address 172.16.50.3<br>
set nat destination rule 10 translation port 80<br>
commit save<br>

### Jump box
In /etc/netplan/50-cloud-init.yaml:<br>
<img width="298" height="181" alt="image" src="https://github.com/user-attachments/assets/49de4101-7d3a-4fa4-8784-864628c60e8e" />
<br>
sudo netplan apply<br>

### Key generation
on fw01:<br>
set firewall ipv4 name LAN-to-DMZ rule 10 action accept<br>
set firewall ipv4 name LAN-to-DMZ rule 10 source address 172.16.150.0/24<br>
set firewall ipv4 name LAN-to-DMZ rule 10 destination address 172.16.50.0/29<br>
set firewall ipv4 name LAN-to-DMZ rule 10 protocol tcp<br>
set firewall ipv4 name LAN-to-DMZ rule 10 destination port 22<br>
commit save<br>
set service ssh listen-address 172.16.150.2<br>
commit save<br>
Create ssh key on rw01:<br>
mkdir -p ∼/.ssh<br>
chmod 700 ∼/.ssh<br>
ssh-keygen -t rsa -b 4096 -f ~/.ssh/jump_key -C "jump access"<br>
<img width="458" height="243" alt="image" src="https://github.com/user-attachments/assets/dc8f3a1f-0cf3-4e58-a7b1-9ce4ef7fd978" />
### Passwordless User on jump
Okay this was incredibly difficult. To get the key over, I chose to manually type in every character into /home/ian-jump/.ssh/authorized_keys<br>
After doing that, some fw needed editing:<br>
set nat destination rule 20 description SSH-to-JUMP<br>
set nat destination rule 20 inbound-interface name eth0<br>
set nat destination rule 20 protocol tcp<br>
set nat destination rule 20 destination port 22<br>
set nat destination rule 20 translation address 172.16.50.4<br>
set nat destination rule 20 translation port 22<br>
<br>
set firewall ipv4 name WAN-to-DMZ rule 20 action accept<br>
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4<br>
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22<br>
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp<br>
And then it worked.<br>
### Wazuh agent on Jump
on mgmt:<br>
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.7.3-1_amd64.deb<br>
scp wazuh-agent_*.deb champuser@172.16.50.4:/home/champuser/<br>
on jump:<br>
sudo dpkg -i /home/champuser/wazuh-agent_(star).deb<br>
configure ossec:<br>
sudo vi /var/ossec/etc/ossec.conf<br>
Find MANAGER_IP and change it to the 172.16.200.10<br>
Register with wazuh:<br>
sudo /var/ossec/bin/agent-auth -m 172.16.200.10<br>
sudo systemctl start wazuh-agent<br>
sudo systemctl enable wazuh-agent<br>
<br>
### Reflection:
This was an interesting lab. I learned a lot about how port forwarding is implemented and how useful it is. The jump box was also interesting, making things more interconnected. I really only struggled when it came to the "figure out how to create a passwordless user and how to copy over the public keypair". My solution was brute force typing all the characters out and changing some firewall configs. Very grateful I didn't mess up a character.