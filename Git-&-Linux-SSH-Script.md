# [02-20-2020 Git & Linux SSH Script](https://docs.google.com/document/d/1Ct6ivjkCQmdQgmyfh5qYTxFnZn8zC8C_cBxihccaisg/edit?usp=sharing)

Git was downloaded on mgmt01, docker01, and web01. To begin, cloned the git using `git clone {link}` and then moved into the git repository via `cd`. Created a directory within the main branch that contained docker01 configuration files, specifically 50-cloud, cloud.cfg, docker-compose.yml, docker.txt(?) and hosts (from /etc/hosts). When those changes were made, added, committed, and pushed the update to the git repository.

`git add .`

In the main branch, made sure the email and username were configured before pushing the updates.

`git config user.email {email here}`

`git config user.name {username here}`

Followed that with the commit to the update.

`git commit -m "{message here}"`

The message just told what 'update' was made, just so it's understood on the website. Finally pushed the updates.

`git push`

If a file was deleted from the repository it can be recovered using `git checkout .`

If an edit was made from another location and made any local repository out-of-date, I used `git pull` to update the local repository.

Added directories to the web01 git repository that was pulled down (linux and within that, public-keys and centos7). Added a file in centos7 called secure-ssh.sh with the following text:

<pre>
#secure-ssh.sh
#author gmcyber
#creates a new ssh user using $1 parameter
#adds a public key from the local repo or curled from the remote repo
#removes roots ability to ssh in
echo "ALL YOUR CODE GOES HERE"
</pre>

Pushed all of the new changes (the new directories plus secure-ssh.sh). Created a new RSA keypair.

`ssh-keygen -t rsa -C "sys265"`

When asked what file in which to save the key, just hit enter, and then when asked what passphrase, just hit enter twice. The public key was then copied to the repo's linux/public-keys directory. Moving the public key into the home directory of the new user allowed for them to ssh into web01 without their password. Added, committed, pushed. 

Pulled the changes to the mgmt01 and docker01 repos so everything was in sync again. Created a script called testscript.ps in the tao home directory (outside of the repo) with the following commands:

<pre>
sudo useradd -m -d /home/taoscript -s /bin/bash taoscript
sudo mkdir /home/taoscript/.ssh
sudo cp /home/tao/SYS265_S20/linux/public-keys/id_rsa.pub /home/taoscript/.ssh/authorized_keys
sudo chmod 700 /home/taoscript/.ssh
sudo chmod 600 /home/taoscript/.ssh/authorized_keys
sudo chown -R taoscript:taoscript /home/taoscript/.ssh
</pre>

Tested the script with `bash testscript.ps`

Created the real script, which was just editing the secure-ssh.sh script. It was just a copy/paste of the testscript code pretty much, but it replaced 'taoscript' with '$1', which referred to the first parameter which could be passed when the script was called via:

`./secure-ssh.sh {enter name here}`

## Git Commands

`git add .`

`git commit -m "{message}"`

`git push`

`git pull`

`git clone {repo url here}`

`git checkout .`

`git config user.email {email here}`

`git config user.name {username here}`