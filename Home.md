# Tao's SYS-265 Journal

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