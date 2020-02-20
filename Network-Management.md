## [1-23-2020 Network Management](https://docs.google.com/document/d/1VHHQ_2lZAH-VnfoLVcbTTG_sHfOVUyc4q-iPNFObHqM/edit?usp=sharing)

Web01 was set up with an ip of 10.0.5.200. It was given the usual hostname and has a sudo-user of 'tao'. DNS entries were updated to have ad01, web01, and fw01. SNMP services were enabled via pfsense on fw01. Underneath Services, enable SNMP Daemon and its controls (like the picture in the document). Specifically change community string to SYS265. Bind Interfaces to LAN. Restart the service via the little spinning arrow on the SNMP pfsense page.

Nmon01 is configured with the ip of 10.0.5.11 with a 10.0.5.2 gateway and 10.0.5.5 dns. Added it to the domain with the proper hostname. Added the dns on ad01. Added sudo-user, disabled root ssh using vi on the config file. Used SSH from mgmt01. Installed SNMP client on nmon01 via ssh from mgmt01. 

`yum install net-snmp-utils`

`snmpwalk -Os -c SYS265 -v2c fw01-tao system`

SSH'd to web01 and downloaded snmp onto it.

`yum install net-snmp-utils net-snmp`

Moved the default configuration snmp file to the directory 'stuff' on the root home (~). Created a new snmp.conf in the /etc/snmp/snmp.conf and wrote the following lines:

`com2sec myNetwork 10.0.5.0/24 SYS265`

`group myROGroup v2c myNetwork`

`view all included .1 80`

`access myROGroup "" any noauth exact all none none`

Enabled and started snmpd. Allowed 161/udp through the firewall permanently. Installed SNMP Service **Feature** on ad01 using Server manager on mgmt. Also added the SNMP Tools **Feature** from the Remote Admin Feature. Went on ad01 and changed the firewall rules to allow Remote Event Log Management.

`Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True`

By using remote computer management to ad01 from mgmt01, went down into the services & applications > services > Security, added SYS265 as a read only community name. Accepted SNMP packets from nmon01-tao. Restarted the SNMP service on ad01. 

`snmpwalk -Os -c SYS265 -v2c ad01-tao | wc -l`

That lists all of the snmp info available for ad01. Used tcpdump to see packets.

`tcpdump -i ens192 port 161 -c10 -AAA`

In order to use tcp dump, must open it for listening and then do the snmpwalk from nmon to ad01.