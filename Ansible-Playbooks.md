# apache.yml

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

# webmin.yml

<pre>
---
  - name: webmin ansible02-tao
    hosts: webmin
    become: true
    vars:
        install_utilities: true
        firewalld_enable: true
    roles:
        - semuadmin.webmin
</pre>

# windows_software.yml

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
                - notepadplusplus
            state: present
</pre>