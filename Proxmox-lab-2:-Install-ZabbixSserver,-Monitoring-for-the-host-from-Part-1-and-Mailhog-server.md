Set up a VM (full-clone VM 9000, and use cloud-init to setup the inital credentials for login and networking. Be sure to provide also an ssh-pubkey).
Update the system to the latest packages available. Make also sure you have an editor you're familiar with installed in the VM.
Set up a firewall (suggestion: ufw or firewalld) and block all incoming traffic on all ports
Setup an ssh server listening on port 2222. Make sure that it is only possible to login with an ssh key and not with a password. Make sure only your user is allowed to log in via ssh. (use openssh and not dropbear). Open port 2222 in the firewall.
Setup Zabbix server. Make sure to open all the needed ports in the firewall.
Setup monitoring for the host from Part 1. Use the Linux template, and set up even a web scenario to make sure wordpress and the admin panel for wordpress are up and reachable.
Setup a MailHog server to receive mail from zabbix server. Setup the media type in Zabbix and the right actions and triggers so you get a mail for all alarms that come up in Zabbix.