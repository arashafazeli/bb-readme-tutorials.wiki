More information about this lab: https://gitlab.com/chas-doe21/pmox-labb-1
In part 1 we installed a VM on VirutalBox instead of proxmox.

## Goals for this lab part 1:
- Set up a VM (full-clone VM 9000, and use cloud-init to setup the inital credentials for login and networking. Be sure to provide also an ssh-pubkey). 
- Update the system to the latest packages available. Make also sure you have an editor you're familiar with installed in the VM.
- Set up a firewall (suggestion: ufw or firewalld) and block all incoming traffic on all ports
- Setup an ssh server listening on port 2222. Make sure that it is only possible to login with an ssh key and not with a password. Make sure only your user is allowed to log in via ssh. (use openssh and not dropbear). Open port 2222 in the firewall.
- Setup a wordpress instance behind a reverse proxy, served on https default port with a self-signed certificate (tip: use either Caddy or Nginx. If you use nginx you'll have to generate the certificate yourself). Make sure to open the https port on the firewall.
- Setup zabbix-agent2, so that it will accept connections from the server from Part 2 (ask whoever you're working with the address for their VM). Make sure to open the zabbix-agent port on the firewall.


## Setting up VM
    sudo apt upgrade && sudo apt update -y
    sudo apt-get install openssh-server
    sudo systemctl enable ssh
    sudo systemctl start ssh


## Install Caddy
    sudo apt update
    sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https
    curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo apt-key add -
    curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
    sudo apt update
    sudo apt install caddy

## Allow the Caddy binary to connect to privileged ports (e.g. 80, 443)

    sudo setcap 'cap_net_bind_service=+ep' /usr/bin/caddy

## Configure www-data settings

    Add group www-data (if not exist)
    sudo groupadd -g 33 www-data
    sudo useradd \
      -g www-data --no-user-group \
      --home-dir /var/www --no-create-home \
      --shell /usr/sbin/nologin \
      --system --uid 33 www-data
    
    sudo mkdir /etc/caddy
    sudo mkdir -p /var/www/html/php
    sudo chown -R root:root /etc/caddy
    sudo mkdir /etc/ssl/caddy
    sudo chown -R root:www-data /etc/ssl/caddy
    sudo chmod 0770 /etc/ssl/caddy

## Install mysql-server

    sudo apt install mysql-server
    sudo mysql -u root
    mysql> CREATE DATABASE wordpress;
    mysql> CREATE USER wordpress@localhost IDENTIFIED BY '<your-password>'; (change password)
    mysql> GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,ALTER ON wordpress.* TO wordpress@localhost;
    mysql> FLUSH PRIVILEGES;
    mysql> quit

## Download and install WordPress

    wget http://wordpress.org/latest.tar.gz
    tar xvf latest.tar.gz
    sudo mv wordpress /var/www/html
    sudo chown -R www-data:www-data /var/www/html/wordpress
    sudo mv /var/www/html/wordpress/wp-config-sample.php /var/www/html/wordpress/wp-config.php

## Configure wp-config.php
  
    sudo vim  /var/www/html/wordpress/wp-config.php
    define( 'DB_NAME', 'wordpress' );
    define( 'DB_USER', 'wordpress' );
    define( 'DB_PASSWORD', '<your password>' );
    define( 'DB_HOST', 'localhost' );
    define( 'DB_CHARSET', 'utf8' );
    define( 'DB_COLLATE', '' );

## Configure Caddyfile
Reversed proxy is not needed. Caddy resolves https.

    sudo vim /etc/caddy/Caddyfile
    Change to:
    :<VM IPadress> {
        root * /var/www/html/wordpress
        encode gzip zstd
        php_fastcgi unix//run/php/php7.4-fpm.sock
        file_server

## Check WordPress Instance
    sudo systemctl restart caddy.service
    http:// <VM IP adress>

## Install Zabbix-agent2 
    wget https://repo.zabbix.com/zabbix/5.2/debian/pool/main/z/zabbix-release/zabbix-release_5.2-1+debian10_all.deb
    sudo dpkg -i zabbix-release_5.2-1+debian10_all.deb
    sudo apt update
    sudo apt install zabbix-agent2

## Configure Zabbix-agent2
    vim /etc/zabbix/zabbix_agent2.conf
    
    Adjust the following properties:
     - Server=<Write the hostname of your ZABBIX server here>
     - ServerActive=<Write the hostname of your ZABBIX server here>
     - Hostname=<Write the hostname of your CURRENT server here>

    systemctl restart zabbix-agent2


## Setting up a firewall 
    sudo apt install ufw
    sudo ufw status
    sudo ufw allow 10050
    sudo ufw allow 10051
    sudo ufw allow 2222
    sudo ufw allow https
    sudo ufw enable


## Change settings in sshd_config

    sudo ufw default deny incoming
    sudo vim /etc/ssh/sshd_config
    uncomment row #port 22
    change from 22 to 2222
    close sshd_config

## Setting up login with an ssh key 
    ssh-keygen on local computer
    cat ~/.ssh/id_rsa.pub
    copy and paste all info to the server's ~/.ssh/authorized_keys
    sudo reboot