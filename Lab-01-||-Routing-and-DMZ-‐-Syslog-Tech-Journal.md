## Overview
This tech journal documents the configuration of a syslog server (log01) and syslog client (web01)

### Configuring rsyslog services on log01
. Started by checking if it was installed and running (systemctl status rsyslog). It was.<br>
. Did the following firewall commands to add port 514 udp and tcp:<br>
sudo firewall-cmd --permanent --add-port=514/udp<br>
sudo firewall-cmd --permanent --add-port=514/tcp<br>
sudo firewall-cmd --reload<br>
and verified it worked with sudo firewall-cmd --list-ports.<br>
. Next was enabling rsyslog to recieve remote logs with:<br>
sudo nano /etc/rsyslog.conf