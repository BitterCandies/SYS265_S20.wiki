# [02-27-2020 Automation with Ansible](https://docs.google.com/document/d/1ykNrhiUL4oyESXiA4vv8HHijtt011yAcihW4vwhxaG4/edit?usp=sharing)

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

I installed the geerlingguy.apache role from the ansible hub. `ansible-galaxy install geerlingyguy.apache`. I also wrote the playbook for the apache install under `apache.yml`

<pre>
---
  - name: apache ansible01-tao
    hosts: apache
    become: true
    vars:
         install_utilities: true
         firewalld_enable: true
    roles:
         - geerlingguy.apache
</pre>

I also edited inventory.txt so that ansible01 was under `[apache]` and then did the playbook command `ansible-playbook -i inventory.txt roles/apache.yml` and once that completed, I tested it by visiting the basic apache welcome page from ansible01's ip address.

On mgmt01 go to powershell and do:

`wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1`

Once that is done, run powershell as an administrator and do `Unblock-File .\ansible.ps1` and then do `.\ansible.ps1 -Verbose`. After that, edit inventory.txt on controller and add at the end:

<pre>
[windows]
mgmt01-tao
[windows:vars]
ansible_user=tao.zimm-mgmtadm@tao.local
ansible_connection=winrm
ansible_winrm_server_cert_validation=ignore
ansible_winrm_transport=ntlm
ansible_windrm_port=5986
</pre>

Once that's done, test it with `ansible windows -i inventory.txt -m win_ping --ask-pass` which will then ask you for the SSH password (your mgmt01 admin password). It should return with a green success message.

Create a new playbook called windows_software.yml and then put the following in it:

<pre>
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox and 7zip
      win_chocolatey:
        name:
        - firefox
        - 7zip
        state: present
</pre>

Run that by typing `ansible-playbook -i inventory.txt roles/windows_software.yml --ask-pass`. When it completes, you can uninstall it by editing the playbook and changing `state: present` to `state: absent`. To add notepad++, just add another name underneath -7zip and add `- notepadplusplus` and then change the state back to present and run the playbook again. Check that notepad++ is installed by going onto the windows powershell and running `C:\ProgramData\chocolatey\bin\choco.exe list --local-only`.

## Ansible Commands

`ansible-playbook -i inventory.txt roles/role.yml` (add --ask-pass if using the windows applications installation)

`ansible-galaxy install random-role -p roles/`

`ansible all -m ping -i inventory.txt`

## Ansible files

### [Ansible Inventory.txt](https://github.com/BitterCandies/SYS265_S20/wiki/Ansible-Inventory.txt)

### [Ansible Playbooks](https://github.com/BitterCandies/SYS265_S20/wiki/Ansible-Playbooks)