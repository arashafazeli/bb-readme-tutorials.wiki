# Openstack CLI
​
Guide: https://docs.elastx.cloud/docs/openstack-iaas/guides/getting_started/
​
###### Installing Openstack CLI
- Install Openstack-CLI: `pip install python-openstackclient`
- Go to -> openstack web -> API Access -> Download RC File 
- Run RC-file: `. chasacademy-<lastname>-openrc.sh`
- Headover to your CLI and type: `openstack`
​
###### Network
- Create network: `network create <networkname>`
- Create subnet: `subnet create --network <networkname> --dns-nameserver 4.4.4.4 --subnet-range 10.42.10.0/24 cli-subnet`
- Create router (make sure to delete existing routers and release floating IP): `router create --external-gateway  elx-public1 cli-router`
- Add subnet to router: `router add subnet <routername> <subnetname>`
​
###### Keypair:
- Create keypair: `keypair create --type ssh <keypairname>`
- Create .pem-file in pwd: `vim <name>.pem`
- Change permissions on file: `chmod 600 <name>.pem`
​
###### Security Group
- Create security group: `security group create <securitygroupname>`
- Add Rule for Port 22: `security group rule create  --remote-ip 0.0.0.0/0 --dst-port 22 --protocol tcp <securitygroupname>`
- Add HTTP to instance sec rules
- Check that rule was added succesfully: `security group rule list <securitygroupname>`
- (You can also add ping possibility if neccessary: `security group rule create  --remote-ip 0.0.0.0/0  --protocol icmp <securitygroupname>`)
​
###### Set up instance
 - Use at least a flavor with minimal 4gb ram
 - List image: `image list`
 - Create instance from image: `server create --network <networkname> --flavor <flavorname> --image <imagename> --key-name <keypairname> <instancename>`
 - Remove default security group from instance: `server remove security group <instancename> default`
 - Add correct security group to instance: `server add security group <instancename> <securitygroupname>`
 - Create floating IP: `floating ip create elx-public1`
 - Add floating IP to instance: `server add floating ip gitlab-selfhosted  217.61.247.239``
 - Try SSH-ing into server: `ssh -i <keyname>.pem <imageversion>@<floatingip`

###### Set up instance
    sudo apt-get update
    sudo apt upgrade
    sudo apt-get install -y curl openssh-server ca-certificates tzdata perl
    sudo apt-get install -y postfix
    choose no config
    curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ee/script.deb.sh | sudo bash
    sudo EXTERNAL_URL="http://<local ip of instance>" apt-get install gitlab-ee

http://floating ip

username (unless other given); root

password :sudo cat /etc/gitlab/initial_root_password

##Hardening:
   - sudo ufw enable
   - sudo ufw allow 80
   - sudo ufw allow 443


### Voila!
​
To register Gitlab runners
https://www.fosstechnix.com/how-to-install-gitlab-runner-on-ubuntu/