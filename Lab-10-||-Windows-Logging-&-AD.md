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
After firewall changes, go to wks01 and set dns:<br>
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.200.11<br>