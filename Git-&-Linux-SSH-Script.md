# [02-20-2020 Git & Linux SSH Script](https://docs.google.com/document/d/1Ct6ivjkCQmdQgmyfh5qYTxFnZn8zC8C_cBxihccaisg/edit?usp=sharing)

Download git on mgmt01, docker01, and web01. To begin, clone the git using `git clone {link}` and then move into the git repository via `cd`. Create a directory within the main branch that contains docker01 configuration files, specifically 50-cloud, cloud.cfg, docker-compose.yml, docker.txt(?) and hosts (from /etc/hosts). After those changes aremade, add, commit, and push the update to the git repository.

`git add .`

In the main branch, make sure the email and username are configured before pushing the updates.

`git config user.email {email here}`

`git config user.name {username here}`

Follow that with the commit to the update.

`git commit -m "{message here}"`

The message just says what 'update' was made, just so it's understood on the website. Finally, push the updates.

`git push`

If a file was deleted from the repository it can be recovered using `git checkout .`

If an edit is made from another location and made any local repository out-of-date, Use `git pull` to update the local repository.

Add directories to the web01 git repository that were pulled down (linux and within that, public-keys and centos7). Add a file in centos7 called secure-ssh.sh with the following text:

<pre>
#secure-ssh.sh
#author gmcyber
#creates a new ssh user using $1 parameter
#adds a public key from the local repo or curled from the remote repo
#removes roots ability to ssh in
echo "ALL YOUR CODE GOES HERE"
</pre>

Push all of the new changes (the new directories plus secure-ssh.sh). Creat a new RSA keypair.

`ssh-keygen -t rsa -C "sys265"`

When asked what file in which to save the key, just hit enter, and then when asked what passphrase, just hit enter twice. The public key is then copied to the repo's linux/public-keys directory. Moving the public key into the home directory of the new user allowed for them to ssh into web01 without their password. Add, commit, push. 

Pull the changes to the mgmt01 and docker01 repos so everything is in sync again. Create a script called testscript.ps in the tao home directory (outside of the repo) with the following commands:

<pre>
sudo useradd -m -d /home/taoscript -s /bin/bash taoscript
sudo mkdir /home/taoscript/.ssh
sudo cp /home/tao/SYS265_S20/linux/public-keys/id_rsa.pub /home/taoscript/.ssh/authorized_keys
sudo chmod 700 /home/taoscript/.ssh
sudo chmod 600 /home/taoscript/.ssh/authorized_keys
sudo chown -R taoscript:taoscript /home/taoscript/.ssh
</pre>

Test the script with `bash testscript.ps`

Create the real script, which was just editing the secure-ssh.sh script. It was just a copy/paste of the testscript code pretty much, but it replaced 'taoscript' with '$1', which referred to the first parameter which could be passed when the script was called via:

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