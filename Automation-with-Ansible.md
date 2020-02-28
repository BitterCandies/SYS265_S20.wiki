# 02-27-2020 Automation with Ansible

Controller - .90
Ansible01 - .91
Ansible02 - .92

*Ubuntu uses sudo group, use `adduser` to create a user that has a home directory

Create a sudo user called deployer that has the same password as ansible01 and ansible02 (change deployer password on ansible01 and 02).

`apt-add-repository ppa:ansible/ansible`

`apt-get update`

`apt-get install sshpass ansible-y`

`apt-get install python-pip python-setuptools -y`

`pip install wheel pywinrm pywinrm[kerberos]`

Edit sudoers via `visudo` to add deployer so it can elevate without a password (on ansible01 and 02). Use `ssh-keygen` to generate an rsa keypair for controller. Use `ssh-copy-id` to copy the public key to ansible01 and 02. Type `ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible01-tao` and copied it to ansible02 as well. 

`eval $(ssh-agent)`

`ssh-add -t 14400`

This allowed me to ssh without a password for 4 hours. Ensure that ansible01 and 02 resolve in DNS. In deployer's home directory, make the directory ansible and a sub-directory in that called roles. Go into ansible and create `inventory.txt`. Just type ansible01-tao into the first line and ansible02-tao into the second line. Test this with:

`ansible all -m ping -i inventory.txt`

`ansible all -a id -i inventory.txt` will show the id of deployer on ansible01 and 02.

Edit inventory.txt and add `[webmin]` in a line between ansible 01 and 02. Test the webmin by doing:

`ansible webmin -m ping -i inventory.txt`

which will only ping ansible02. Install webmin's role via `ansible-galaxy install semuadmin.webmin -p roles/`. Then create the webmin playbook by creating `webmin.yml` in the roles directory with:

<pre>
---
  - name: webmin
    hosts: webmin
    become: true
    vars:
      install_utilities: true
      firewalld_enable: true
    roles:
    - semuadmin.webmin
</pre>

Execute the webmin playbook with `ansible-playbook -i inventory.txt roles/webmin.yml`. Once that completes, check the connection via chrome on mgmt01 or a different windows vm. Connect to `ansible02-tao.tao.local:10000`.

I installed the geerlingguy.apache role from the ansible hub. `ansible-galaxy install geerlingyguy.apache`.