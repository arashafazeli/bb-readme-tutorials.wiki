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
    - sudo apt upgrade && sudo apt update
    - sudo apt-get install openssh-server
    - sudo systemctl enable ssh
    - sudo systemctl start ssh

## Setting up a firewall 
    - sudo apt install ufw
    - sudo ufw status
    - sudo ufw enable

## Alowing port 2222
    - sudo ufw default deny incoming
    - sudo ufw allow 2222/tcp
    - sudo vim /etc/ssh/sshd_config
    - uncomment row #port 22
    - change from 22 to 2222
    - close sshd_config
    - sudo reboot

## Setting up login with an ssh key 
    - ssh-keygen on local computer
    - cat ~/.ssh/id_rsa.pub
    - copy and paste all info to the server's ~/.ssh/authorized_keys
    - sudo reboot

