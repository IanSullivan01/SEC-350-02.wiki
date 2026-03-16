### Installation
curl -O https://packages.wazuh.com/4.3/wazuh-install.sh<br>
sudo bash ./wazuh-install.sh -a -i<br>
<br>
https://172.16.200.10 on mgmt01<br>
After it finished, it gave a username and pass:<br>
admin<br>
D+TTt6?LKe?CVj0t.C?h4EmNpdDt.tiZ<br>
Was able to access it and see the dashboard.<br>

### Setup
Find the groups screen in Wazuh, create a new group called linux<br>
Find the agents screen in Wazuh, Deploy a new agent with the following configuration.<br>
Redhat/CentoS<br>
CentOS 6 or higher (Note, it will work on Rocky)<br>
x86_64<br>
172.16.200.10<br>
Linux<br>
Install chkconfig on web01 with sudo yum install chkconfig -y<br>
Then run the wazuh provided commands on web01<br>
Use the systemctl commands provided by Wazuh to Start the Wazuh agent on web01<br>
<img width="856" height="57" alt="image" src="https://github.com/user-attachments/assets/cf7d2757-254b-496c-ba7a-172bdca5dad3" />
<img width="262" height="81" alt="image" src="https://github.com/user-attachments/assets/f3419d0f-a7c4-4fe9-a980-98eb302ce1ec" /> <br>
Lastly, after intentionally failing an ssh attempt to web01, I was able to find the event in wazuh's modules -> security events.

### Where agent files are located
The agent files are located in /var/ossec.<br>
First, though, you need to sudo -i, then you can cd /var/ossec. Then ls.<br>
This shows this:<br>
<img width="736" height="51" alt="image" src="https://github.com/user-attachments/assets/5fc3c1a6-1dca-4d20-8fa0-25db49b34c29" />
<br>
Where you can:<br>
<img width="989" height="391" alt="image" src="https://github.com/user-attachments/assets/068bcaba-b009-4b1a-b47d-9fa6ef2bbb97" />


