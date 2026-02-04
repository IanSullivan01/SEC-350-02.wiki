### Setting up mgmt01
. First in Proxmox we set the mgmt01 to the lan<br>
. Then going into the network settings I set the address to 172.16.150.10, netmask to 255.255.255.0, gateway to 172.16.150.2, and DNS to 172.16.150.2 <br>
. After doing so, I was able to ping fw01<br>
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

### Setting up chrome + remote desktop
Commands:<br>
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb<br>
sudo apt install -y ./google-chrome-stable_current_amd64.deb<br>
wget https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb<br>
sudo apt install -y ./chrome-remote-desktop_current_amd64.deb<br>
<br>
sudo systemctl enable chrome-remote-desktop<br>
sudo systemctl start chrome-remote-desktop<br>
systemctl status chrome-remote-desktop<br>
<br>
### 3 hours of troubleshooting
. 3 hours later of chrome-remote-desktop not working, it was solved by doing these commands (and others I long forgot)<br>
cat > /home/ian/.chrome-remote-desktop-session << 'EOF'<br>
exec dbus-launch --exit-with-session startxfce4<br>
EOF<br>
<br>
chmod +x /home/ian/.chrome-remote-desktop-session<br>
sudo apt install -y xfce4 xfce4-goodies dbus-x11<br>
systemctl --user daemon-reexec<br>
sudo systemctl restart chrome-remote-desktop@ian<br>

### Centralized logging on log01
sudo mkdir -p /var/log/remote<br>
sudo mkdir -p /var/log/remote/{rw01,web01}<br>
sudo chown -R root:root /var/log/remote<br>
sudo chmod -R 750 /var/log/remote<br>

Then in sudo vi /etc/rsyslog.d/10-remote.conf, paste this:<br>
module(load="imudp")<br>
input(type="imudp" port="514")<br>
<br>
module(load="imtcp")<br>
input(type="imtcp" port="514")<br>
<br>
template(name="RemoteLogs" type="string"<br>
         string="/var/log/remote/%HOSTNAME%/%PROGRAMNAME%.log")<br>
<br>
*.* ?RemoteLogs<br>
& stop<br>
<br>
sudo systemctl restart rsyslog<br>
sudo systemctl status rsyslog<br>
. After checking the status, it failed. It was because I wasn't supposed to repeat the imudp and imtcp in the code. After taking those back out it worked.<br>

### Rollback for all VMs
Went down a rabbit hole of troubleshooting for 6 hours because rw01 was not sending logs to log01 dispite it being able to ping.<br>
. I started going through the entire lab again from the start.<br>
<br>
Once I hit back where I made my original mistake, I worked out the solution with this:<br>
<br>
curl https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf -o /etc/rsyslog.d/03-sec350.conf<br>
after that, comment out the udp tcp in sudo vi /etc/rsyslog.conf<br>
On web do: logger -t testingweb01<br>
Back on log: ls -lR --color /var/log/remote-syslog/<br>
This is where you look for the web01-ian and note the ending at the bottom like "2026.02.04.test.log"<br>
Then: sudo cat /var/log/remote-syslog/web01-ian/2026.02.04.test.log<br>
You should see the log proof at the bottom "testingweb01"<br>