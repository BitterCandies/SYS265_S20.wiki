# Tao's SYS-265 Journal

## [1-17-2020 Lab00 - Routing and Windows](https://docs.google.com/document/d/1C05LtQ3G426Wxt2cS9AJryeQVPx1M1WYaPGjbAeB38E/edit?usp=sharing)

Configured and set up a new vm environment. Dealt with fw01, ad01, wks01, and mgmt01. Fw01 is set up as usual with one NetAdapt on LAN and another on WAN. WAN received the ip of 10.0.7.64 and LAN received the ip of 10.0.5.2, both with a netmask of 24.
Wks01 has 10.0.5.100 with a /24 and gateway of 10.0.5.2. The usual hostname. Local admin added at tao.zimm with usual password. On firewall wiz, renamed fw01 to usual with domain, dns server of 8.8.8.8, unchecked block RFC1918 private networks. Password was not changed. Ad01 is on lan with wks01. 10.0.5.5/24. Gateway and dns 10.0.5.2. Computer name is normal, windows updates manually. 
ON ad01, use powershell to INSTALL ACTIVE DIRECTORY and create a forest with the usual domain name.

`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

`Install-ADDSForest -DomainName tao.local`

Join wks01 to the domain with named domain user. This will require making a named domain user. Users were probably created on ad01, wks01, and mgmt01.

Add mgmt01 to the LAN and give it 10.0.5.10/24, gateway 10.0.5.2, dns 10.0.5.5. Hostname is usual. Add to tao.local. User server manager to add dhcp and dns server tools, as well as file services and ADDS/ADLDS tools. All are under remote server admin tools in the FEATURES (and then under role admin tools).

Add ad01 to the list of servers. Create a normal and domain admin user on mgmt01. Create a reverse lookup zone for 10.0.5, add an A record and PTR for fw01. Add PTR for ad01 and mgmt01.

### Note Commands

`Get-ADComputer -Filter`

`Get-ADUser -Filter 'Name -like "tao.zimm"' -Properties MemberOf`

`Get-DnsClientServerAddress`

`Get-DnsServerResourceRecord -ZoneName tao.local -ComputerName ad01-hermione -RRType A`

`Get-DnsServerResourceRecord -ZoneName 5.0.10.in-addr.arpa -ComputerName ad01-hermione -RRType PTR`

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

## [02-12-2020 Testing New OS](https://docs.google.com/document/d/1zFzxaBlJdGU0EGkP8wJw5P0H391F4x3VKebwqTg4D1A/edit?usp=sharing)

Worked with CentOS 8 and learned about some differences between it and CentOS 7. It was configured with 10.0.5.123 as the initial IP address. SSH Remote Root login was turned to false and a named sudo user was created for initial start up. Used nmcli to edit the ethernet connection.

`nmcli con edit ens192`

Upon doing this, entered the nmcli command line (that's what it stands for, after all).

`remove ipv4.address 10.0.5.123/24`

`set ipv4.address 10.0.5.234/24`

`save`

`quit`

Confirmed the nmcli edit went smoothly using nmtui (just to check). Activated the cockpit web console as told to from the screenshot at the beginning of the lab.

`systemctl enable --now cockpit.socket`

Made sure cockpit is getting through the centos8 firewall and then connected to it via wks01 with a url. It's just the usual http with the ip and then the port of 9090 because that's what Cockpit uses.

Once connected, joined the test system to tao.local via realmd. Initially made sure the following were installed.
relamd sssd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation. Followed the computingforgeeks.com How To Join CentOS 8 system to AD Domain. Used realmd to join to tao.local (or whatever it was)

`realm join tao.local -U tao.zimm-mgmtadm`

Now that it's joined, added the Domain Admins group to the sudoers by editing the sudoers file via:

`visudo`

Visudo uses vi to edit the sudoers file (it is directed to edit it that way). Go down to where wheel allows users to use all commands and add beneath the "%wheel ALL=(ALL) ALL" a similar addition:

`%domain\ admins@tao.local ALL=(ALL) ALL`

Now domain admins can become root. Downloaded the cockpit-dashboard via 

`yum -y install cockpit-dashboard`

on the centos8 vm. In order to add other devices onto the dashboard, install cockpit on those devices.

`yum -y install cockpit`

Used web01 as a test device to add. Cockpit dashboard now monitors it.

"nmcli" finding the correct syntax for the nmcli commands was interesting. Clearly it's probably an efficient way to actually change network configuration and it would be useful to learn more about changing connections and such. Cockpit clearly has a lot of potential uses and it would be fun to explore what that can do. It downloaded on CentOS 7 so I'm simply guessing that CentOS 7 simply doesn't come with it but CentOS 8 does. I also wouldn't mind learning more about realmd rather than just following basic instructions. I have a vague understanding of it but from what I'm guessing, there's more to it than just joining a domain.

## [2-18-2020 Docker Lab](https://docs.google.com/document/d/1EL3e-lhlQZFOhXllYvIzKGfUN-jaO0EWBKMb-JfPT1Q/edit?usp=sharing) ##

Set up docker01 with the basic configuration (LAN, 10.0.5.12, docker01-tao). In order to network the device, went to 50-cloud-init.yaml, which is under the netplan directory.

`vi /etc/netplan/50-cloud-init.yaml`

Then edited the .yaml to look like:

<pre>
network:
     ethernets:
          ens160:
               dhcp4: false
               addresses: [10.0.5.12/24]
               gateway4: 10.0.5.2
               nameservers:
                    search: [tao.local]
                    addresses: [10.0.5.5]
     version: 2
</pre>

If wasn't added to the dns server on its own, made a manual A record with a PTR. Created a named sudo user by doing so as usual but instead of -aG wheel, used -aG sudo. Also added the user to the docker group, which allows it to run any docker command without being/using sudo. Changed the hostname by running:

`hostnamectl docker01-tao`

`vi /etc/hostname` and then just added my hostname.

It never changed the hostname back, the hosts file was not edited. Unsure if that will be needed in the future*

_*If it needs it, I'll update this later._

`vi /etc/ssh/sshd_config`

Edited the file by uncommenting PermitRootLogin and replacing the text after it with 'no'. SSH'd into docker01-tao using the named sudo user. Followed the steps from DigitalOcean to install Docker. It was more useful to do all of this on an ssh session because if I ran a docker command in the centos8 vm, the cursor would 'hang' after the command, which meant it wouldn't return to the base command-line. (Ctrl+C, exit, quit, and clear DO NOT work to escape it, I had to reboot the whole thing).

`sudo apt update`

`sudo apt install apt-transport-https ca-certificates curl software-properties-common`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

`sudo add-apt-repository "deb [arch-amd64] https://download.docker.com/linux/ubuntu bionic stable"`

`sudo apt update`

`apt-cache policy docker-ce`

`sudo apt install docker-ce`

`sudo systemctl status docker`

Docker commands work as so: `docker [option] [command] [arguments]` and to view all of the available subcommands, type `docker`. You can view available sub-command options by doing `docker [sub-command] --help` and to view system-wide information about Docker, use `docker info`. To see the docker version, do `docker version`.

Ran `docker run hello-world` and then installed docker-compose. Just did `apt install docker-compose`. 

Ran `docker run --rm archlinux:latest /bin/echo "HELLO SYS265"`, which runs the echo command with the message HELLO SYS265 and then deletes the container it just created. I then ran `docker images` which lists the images on docker01.

Allowed the required port through the firewalld by looking at `docker ps`. Saw that it was 32768/tcp and allowed that through, along with 8000 and 80. 

Created a tao wordpress directory underneath /home/tao, and then a docker-compose.yaml beneath that so the path was:

/home/tao/tao_wp/docker-compose.yaml

I edited the docker-compose.yaml to look like this:

<pre>
version '3.3'
     
services:
     db:
          image: mysql:5.7
          volumes:
            - db_data:/var/lib/mysql
          restart: always
          environment:
               MYSQL_ROOT_PASSWORD: someRootPassword
               MYSQL_DATABASE: theDatabaseName
               MYSQL_USER: theUserName
               MYSQL_PASSWORD: theUserPassword

          wordpress:
               depends_on:
                 - db
               images: wordpress:latest
               ports:
                 - "8000:80"
               restart: always
               environment:
                    WORDPRESS_DB_HOST: db:3306
                    WORDPRESS_DB_USER: theDatabaseUser
                    WORDPRESS_DB_PASSWORD: theDatabasePassword
                    WORDPRESS_DB_NAME: theDatabaseName
volumes:
     db_data: {}
</pre>

Ran `docker-compose up -d` via ssh session. Once that completed, returned to command-line and ran `docker-compose up` and then opened the wordpress up on chrome as: `http://` + `docker01-tao:8000` and set everything up in there as I wished.

### Docker ###

Docker commonly used commands that I learned about:

`docker-compose -f stack.yml up` this mostly just focuses on the docker-compose file that is used, commonly named stack.yml

`docker container ls -a` lists all of the existing containers, including ones that are not running

`docker image ls` lists all of the downloaded docker images

`docker container rm -container name-` removes the named container, if you use docker container rm and hit tab, it will list the ones you can remove

`docker image rm -image name-` same as the docker container rm.