# **All instructions below meant to be used with Ubuntu!!!   Tested with Ubuntu 16.04 LTS**

Let's start!


`sudo su`

Enter root password if needed 

`apt-get update && apt-get upgrade`

Enter YES  - y - if required 

## Nginx installation 

`sudo add-apt-repository ppa:nginx/stable`

Press ENTER

`apt-get update`

Install nginx

`apt-get install nginx-full`

Config nginx as described in docs

## Installing MySQL server

`apt-get install mysql-server mysql-client`

Type password [mysql_root_password] NOTE save password in a secure place


## Installing FreeRadius
Lets add freeRadius from PPA

 `add-apt-repository ppa:freeradius/stable-3.0`

Press ENTER

 `apt-get update`

Install FreeRadius

`apt-get install freeradius freeradius-mysql freeradius-utils`


if error occurs with freeradius-mysql do:


`nano /var/lib/dpkg/info/freeradius-mysql.postinst`

change - force-reload to restart and save file, after do`

`dpkg --configure -a`

### Optional :
To add freeradius to startup`

`update-rc.d freeradius enable`

## install OpenVPN

`curl -s https://swupdate.openvpn.net/repos/repo-public.gpg | apt-key add`

`echo "deb http://build.openvpn.net/debian/openvpn/stable xenial main" > /etc/apt/sources.list.d/openvpn-aptrepo.list`

`apt-get update && apt-get -y install openvpn easy-rsa`


## Install PHP

`add-apt-repository ppa:ondrej/php`

Press enter

`apt-get update`

Install PHP 
_Note: The commands below are going to install PHP 7.1 ! By the time you are installing this new version could be available_

`apt-get install php7.1-fpm php7.1-common php7.1-cli php7.1-opcache php7.1-bcmath php7.1-bz2 php7.1-curl php7.1-dba php7.1-enchant php7.1-gd php7.1-gmp php7.1-imap php7.1-interbase php7.1-intl php7.1-json php7.1-ldap php7.1-mbstring php7.1-mcrypt php7.1-mysql php7.1-odbc php7.1-pspell php7.1-readline php7.1-recode php7.1-snmp php7.1-soap php7.1-sybase php7.1-tidy php7.1-xml php7.1-xmlrpc php7.1-zip php-redis`

Press YES - y - 

`apt-get install curl`

## Install Redis

`apt-get update && sudo apt-get install redis-server -y`

start redis

` service redis-server start`

add redis to startup

`update-rc.d redis-server enable`

`update-rc.d redis-server defaults`

change Redis config to work with UNIX socket  (faster then over TCP, we need because we have 3000 users every day)

`nano /etc/redis/redis.conf `

change as below

`# 0 = do not listen on a port`

`port 0`

`# listen on localhost only`

`bind 127.0.0.1`

`# create a unix domain socket to listen on`

`unixsocket /var/run/redis/redis.sock`

`# set permissions for the socket`

`unixsocketperm 777`

Save and exit


 make the redis user a member of the www-data group

`sudo usermod -g www-data redis`

make socket dir readible

`chown -R redis:www-data /var/run/redis`

restart redis

`service redis-server restart`

## Install Node.JS

`curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -`

`sudo apt-get install -y nodejs`

Optional: install build tools

`sudo apt-get install -y build-essential`
