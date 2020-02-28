## [1-23-2020 Network Management](https://docs.google.com/document/d/1VHHQ_2lZAH-VnfoLVcbTTG_sHfOVUyc4q-iPNFObHqM/edit?usp=sharing)

Web01 is set up with an ip of 10.0.5.200. It has the usual hostname and has a sudo-user of 'tao'. DNS entries are updated to have ad01, web01, and fw01. SNMP services are enabled via pfsense on fw01. Underneath Services, enable SNMP Daemon and its controls (like the picture in the document). Specifically change community string to SYS265. Bind Interfaces to LAN. Restart the service via the little spinning arrow on the SNMP pfsense page.

Configure nmon01 with the ip of 10.0.5.11 with a 10.0.5.2 gateway and 10.0.5.5 dns. Add it to the domain with the proper hostname. Add the dns on ad01. Add sudo-user, disabled root ssh using vi on the config file. Use SSH from mgmt01. Install SNMP client on nmon01 via ssh from mgmt01. 

`yum install net-snmp-utils`

`snmpwalk -Os -c SYS265 -v2c fw01-tao system`

SSH to web01 and download snmp onto it.

`yum install net-snmp-utils net-snmp`

Move the default configuration snmp file to the directory 'stuff' on the root home (~). Create a new snmp.conf in the /etc/snmp/snmp.conf and write the following lines:

`com2sec myNetwork 10.0.5.0/24 SYS265`

`group myROGroup v2c myNetwork`

`view all included .1 80`

`access myROGroup "" any noauth exact all none none`

Enable and starte snmpd. Allow 161/udp through the firewall permanently. Install SNMP Service **Feature** on ad01 using Server manager on mgmt. Also add the SNMP Tools **Feature** from the Remote Admin Feature. Go on ad01 and change the firewall rules to allow Remote Event Log Management.

`Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True`

By using remote computer management to ad01 from mgmt01, go into the services & applications > services > Security, add SYS265 as a read only community name. Accept SNMP packets from nmon01-tao. Restart the SNMP service on ad01. 

`snmpwalk -Os -c SYS265 -v2c ad01-tao | wc -l`

That lists all of the snmp info available for ad01. Use tcpdump to see packets.

`tcpdump -i ens192 port 161 -c10 -AAA`

In order to use tcp dump, open it for listening and then do the snmpwalk from nmon to ad01.