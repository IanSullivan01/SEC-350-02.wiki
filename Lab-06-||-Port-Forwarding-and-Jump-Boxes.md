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

