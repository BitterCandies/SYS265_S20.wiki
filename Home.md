# Tao's SYS-265 Journal

## [1-17-2020 Lab00 - Routing and Windows](https://docs.google.com/document/d/1C05LtQ3G426Wxt2cS9AJryeQVPx1M1WYaPGjbAeB38E/edit?usp=sharing)

Through this lab, we configure and set up a new vm environment. We deal with fw01, ad01, wks01, and mgmt01. Fw01 is set up as usual with one NetAdapt on LAN and another on WAN. WAN received the ip of 10.0.7.64 and LAN received the ip of 10.0.5.2, both with a netmask of 24.
Wks01 has 10.0.5.100 with a /24 and gateway of 10.0.5.2. The usual hostname. Local admin added at tao.zimm with usual password. On firewall wiz, renamed fw01 to usual with domain, dns server of 8.8.8.8, unchecked block RFC1918 private networks. Password was not changed. Ad01 is on lan with wks01. 10.0.5.5/24. Gateway and dns 10.0.5.2. Computer name is normal, windows updates manually. 
ON ad01, use powershell to INSTALL ACTIVE DIRECTORY and create a forest with the usual domain name.

**Install-WindowsFeature AD-Domain-Services -IncludeManagementTools**

**Install-ADDSForest -DomainName tao.local**

Join wks01 to the domain with named domain user. This will require making a named domain user. Users were probably created on ad01, wks01, and mgmt01.

Add mgmt01 to the LAN and give it 10.0.5.10/24, gateway 10.0.5.2, dns 10.0.5.5. Hostname is usual. Add to tao.local. User server manager to add dhcp and dns server tools, as well as file services and ADDS/ADLDS tools. All are under remote server admin tools in the FEATURES (and then under role admin tools).

Add ad01 to the list of servers. Create a normal and domain admin user on mgmt01. Create a reverse lookup zone for 10.0.5, add an A record and PTR for fw01. Add PTR for ad01 and mgmt01.

### Note Commands

Get-ADComputer -Filter *

Get-ADUser -Filter 'Name -like "tao.zimm*"' -Properties MemberOf

Get-DnsClientServerAddress

Get-DnsServerResourceRecord -ZoneName tao.local -ComputerName ad01-hermione -RRType A

Get-DnsServerResourceRecord -ZoneName 5.0.10.in-addr.arpa -ComputerName ad01-hermione -RRType PTR