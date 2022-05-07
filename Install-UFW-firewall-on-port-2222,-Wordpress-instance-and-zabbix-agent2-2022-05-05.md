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
    sudo apt upgrade && sudo apt update
    sudo apt-get install openssh-server
    sudo systemctl enable ssh
    sudo systemctl start ssh

## Setting up a firewall 
    sudo apt install ufw
    sudo ufw status
    sudo ufw enable

## Alowing ports
    sudo ufw default deny incoming
    sudo ufw allow 2222/tcp
    sudo ufw allow https
    sudo vim /etc/ssh/sshd_config
    uncomment row #port 22
    change from 22 to 2222
    close sshd_config
    sudo reboot

## Setting up login with an ssh key 
    ssh-keygen on local computer
    cat ~/.ssh/id_rsa.pub
    copy and paste all info to the server's ~/.ssh/authorized_keys
    sudo reboot

## Install caddy

    sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https
    curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo tee /etc/apt/trusted.gpg.d/caddy-stable.asc
    curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
    sudo apt update
    sudo apt install caddy


## Edit Caddyfile
    sudo nano /etc/caddy/Caddyfile
    - Change :80 to :<vm ipadress>


WordPress

    - sudo mkdir -p /srv/www
    - sudo chown www-data: /srv/www
    - curl https://wordpress.org/latest.tar.gz | sudo -u www-data tar zx -C /srv/www

Apache for WordPress
Create Apache site for WordPress. Create /etc/apache2/sites-available/wordpress.conf with following lines:

    <VirtualHost *:80>
        DocumentRoot /srv/www/wordpress
        <Directory /srv/www/wordpress>
            Options FollowSymLinks
            AllowOverride Limit Options FileInfo
            DirectoryIndex index.php
            Require all granted
        </Directory>
        <Directory /srv/www/wordpress/wp-content>
            Options FollowSymLinks
            Require all granted
        </Directory>
    </VirtualHost>

Enable the site with:

    sudo a2ensite wordpress

Enable URL rewriting with:

    sudo a2enmod rewrite

Disable the default “It Works” site with:

    sudo a2dissite 000-default

    sudo service apache2 reload

Configure database

    - sudo mysql -u root
    - mysql> CREATE DATABASE wordpress;
    - CREATE USER wordpress@localhost IDENTIFIED BY '<your-password>'; (Change password)
    - GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,ALTER
        -> ON wordpress.*
        -> TO wordpress@localhost;
    - mysql> FLUSH PRIVILEGES;
    - mysql> quit
    - sudo service mysql start

Configure WordPress to connect to the database

    - sudo -u www-data cp /srv/www/wordpress/wp-config-sample.php /srv/www/wordpress/wp-config.php
    - sudo -u www-data sed -i 's/database_name_here/wordpress/' /srv/www/wordpress/wp-config.php
    - sudo -u www-data sed -i 's/username_here/wordpress/' /srv/www/wordpress/wp-config.php
    - sudo -u www-data sed -i 's/password_here/<your-password>/' /srv/www/wordpress/wp-config.php 
Do not replace database_name_here or username_here in the commands . Do replace <your-password> with your database password.

Change entries in the wp-config.php configuration file
    - sudo -u www-data nano /srv/www/wordpress/wp-config.php
    - change those lines

        define('AUTH_KEY',         'zmFWS2w;K#pI%M)H_E`2QTrG&Q[,ThCYjQ<JYHHmvKKYb:,ND)U;`F&A,38I@+&R');
        define('SECURE_AUTH_KEY',  'LWJC6CJ@mFt73Km-VLC<h&,K-n<}#l$&Q]I%_KUo /.>Q`27o#&e:FOBL!@iQ6]~');
        define('LOGGED_IN_KEY',    'FdMS?p2|{/`lHGcO%_sezE:%20dLvs0|buOn+C.J([_vrtG]2+++@UpV0|pXDC{H');
        define('NONCE_KEY',        '2yc+n88(P2@1UJYA-wZWgQ8+q}CYG3`L#X_j!8k|n$eq~F>{^5YQgYIa94Ik2{$<');
        define('AUTH_SALT',        '1dagm,C`kW]j;-=bz|#y~2MGF,?OJNeS|U2n0Pp+q{~DC/#)rKhr[pAQ5+1m|2D6');
        define('SECURE_AUTH_SALT', '.,%doK]/^.H`F>5^s|+I|O2,a+e[?$,nPEhE/k+B6>&$}6)jy+<bs9zBk0;u6u3%');
        define('LOGGED_IN_SALT',   'WMiUhWQ+z3RQ0X4fEenM?IFYUkbrSVr`7HK#h3O)&}lkl1$8KzCY]GC/{1j:ttd^');
        define('NONCE_SALT',       '55Z)]5is;H$]C,(W.?| HI:7T{r*(tw,bW%O_eZPS%=CHsC&c`{xZ;%6h@lhzWv~');
Save and close the configuration file by typing ctrl+x followed by y then enter

