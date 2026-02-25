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
sudo vi /etc/rsyslog.conf<br>
. Uncomment the imudp and imtcp lines for port 514<br>
. Save and restart rsyslog
. sudo ss -tulnp | grep 514 to check if it is listening to tcp and udp. It was.

### Configuring rsyslog client on web01
. Started by checking if it was installed and running (systemctl status rsyslog). It was.<br>
. Created client config file by going into (creating) /etc/rsyslog.d/sec350.conf and adding:<br>
user.notice @172.16.50.5<br>
. Then saving and restating.

### Test
. To test, I start by capturing the log from log01 with:<br>
sudo tail -f /var/log/messages<br>
. Then I go to web01 and use logger to send:<br>
Logger "TEST FROM WEB01 TO LOG01"<br>
. Lastly, it should be viewable back in log01.