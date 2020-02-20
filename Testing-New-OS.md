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
