### Setting up Active Directory Domain Services
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools<br>
Import-Module ADDSDeployment<br>
once done, run:<br>
<br>
Install-ADDSForest *backtick*<br>
-DomainName "ian.local" *backtick*<br>
-InstallDNS *backtick*<br>
-Force<br>
<br>
It will then restart the machine. If it doesn't, do it manually.<br>
After loggin into the new account, go to powershell and type dsa.msc<br>
expand ian.local<br>
right click users and click new user<br>
IanDomain first name, ian-adm logon name<br>
Open the new user -> member of -> add -> type Domain Admins -> check names -> ok.<br>
On fw-mgmt run:<br>
configure<br>
set firewall ipv4 name LAN-TO-MGMT rule 5 action 'accept'<br>
set firewall ipv4 name LAN-TO-MGMT rule 5 source address '172.16.150.50'<br>
set firewall ipv4 name LAN-TO-MGMT rule 5 destination address '172.16.200.11'<br>
commit save exit<br>
<br>
On wks set DNS to domain controller<br>
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.200.11<br>
Add-Computer -DomainName "ian.local" -Credential "ian.local\Administrator" -Restart<br>
It will then ask for the password and then join domain + reboot.<br>
Once back at login, click other user, then login as "ian.local\ian-adm"

### Wazuh setup
Wazuh setup was easy for wks. super straightforward. However, for mgmt02 it was a little different.<br>
On wks in google search: https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.5-1.msi<br>
for the newest version. It will download. Then in powershell run:<br>
New-Item -ItemType Directory -Path C:\share<br>
Copy-Item "C:\Users\ian-adm\Downloads\wazuh-agent*.msi" C:\share<br>
net share share=C:\share /grant:everyone,FULL<br>
And just like that, I was able to access that file by looking up:<br>
\\\172.16.150.100\share<br>
in file explorer of mgmt02<br>
Then in powershell run: msiexec /i C:\Users\ianadmin\Desktop\wazuh-agent-4.7.5-1.msi WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_NAME='mgmt02-ian'<br>
Start-Service WazuhSvc<br>
& "C:\Program Files (x86)\ossec-agent\agent-auth.exe" -m 172.16.200.10<br>
I actually didnt need this but its good to know if we didnt do the WAZUH_MANAGER thing. ^ <br>
Both were connected after this.<br>