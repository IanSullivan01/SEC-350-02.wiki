## Overview
This tech journal documents the VyOS (fw01) configuration performed

###  Proxmox Config
First, I went into the hardware settings for fw01 and added 2 new network devices. The 3 in total are now net0 = WAN, net1 = DMZ, and net2 = LAN.

### VyOS Commands
. configure -> commit -> save -> exit. This is the general workflow where commit runs but doesn't save after exit.<br>
. set system host-name fw1-ian<br>
. delete interfaces ethernet eth0 address dhcp. Is how you delete dhcp addresses.<br>
. show interfaces<br>

Next, I set descriptions on each interface with:<br>
set interfaces ethernet eth0 description *description*<br>
I named them SEC-350-02-WAN, IAN-DMZ, and IAN-LAN.<br>