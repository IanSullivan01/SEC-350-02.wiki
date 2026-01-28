### Setting up mgmt01
. First in Proxmox we set the mgmt01 to the lan<br>
. Then going into the network settings I set the address to 172.16.150.10, netmask to 255.255.255.0, gateway to 172.16.150.2, and DNS to 172.16.150.2 <br>
. After doing so, I was able to ping pw01<br>
. Next I changed the password, created the ian user, and made ian admin<br>

### Configuration on fw01
set nat source rule 200 description 'LAN to WAN NAT'<br>
set nat source rule 200 outbound-interface name eth0<br>
set nat source rule 200 source address 172.16.150.0/24<br>
set nat source rule 200 translation address masquerade<br>
<br>
To test, go to mgmt "ping -c3 1.1.1.1". If it works, it worked.<br>
<br>
To update DNS forwarding, enter these in config:<br>
set service dns forwarding listen-address 172.16.150.2<br>
set service dns forwarding allow-from 172.16.150.0/24<br>