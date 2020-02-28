Controller - .90
Ansible01 - .91
Ansible02 - .92

*Ubuntu uses sudo group, use `adduser` to create a user that has a home directory

Created a sudo user called deployer that has the same password as ansible01 and ansible02 (changed deployer password on ansible01 and 02).

`apt-add-repository ppa:ansible/ansible`

`apt-get update`

`apt-get install sshpass ansible-y`

`apt-get install python-pip python-setuptools -y`

`pip install wheel pywinrm pywinrm[kerberos]`

Edited sudoers via `visudo` to add deployer so it can elevate without a password (on ansible01 and 02). Used `ssh-keygen` to generate an rsa keypair for controller. Used `ssh-copy-id` to copy the public key to ansible01 and 02. Typed `ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible01-tao` and copied it to ansible02 as well. 

`eval $(ssh-agent)`

`ssh-add -t 14400`

This allowed me to ssh without a password for 4 hours. Ensured that ansible01 and 02 resolve in DNS.