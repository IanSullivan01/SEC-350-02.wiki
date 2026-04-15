### Setting up Active Directory Domain Services
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools<br>
Import-Module ADDSDeployment<br>
once done, run:<br>
<br>
Install-ADDSForest `<br>
-DomainName "ian.local" `<br>
-InstallDNS `<br>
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