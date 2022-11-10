## Intro
In this project we are using Caprover which is an open-source PaaS (Platform as a service) for app/database deployment and web server manager. 

### Participants in this group project:
- Alva Thunberg
- Arash Afazeli
- Kjell Bovin 
- Ludvig Ravelin
- Bad Luck


## The assignment contains of following parts
1. Infrastructure as Code and Configuration Management
2. Continuous Deployment showcase

### Prerequisites
- Terraform and Ansible installed on local computer
- Attached Terraform file
- Attached Ansible 

## To execute part 1

**Starting up:**
1. Make sure you do not already have an initalized terraform by destroying everything with: 
###
    terraform destroy 
2. Move RC-file and keys from Elastx
3. Source the chas-RC file
4. Change name to you own keypair name:
###
    Change row 58, 179 (Compute instance) and 200 (Compute instance) in Terraform-file
5. Check connectivity to server:
###
    ssh -i my_keypair ubuntu@IP
6. Head over to Elastx and copy your `new assigned floating IP` and paste it hosts-file in projects root directory
7. Change path to your SSH-keys in hosts-file
8. Make the sure that the `key-file` is not too open with command
###
    chmod 400 my_keypair
9. Initialize and start Terraform:
###
    terraform init
    terraform fmt
    terraform plan
    terraform apply

13. Run ansible playbook in projects root directory:
###
    ansible-playbook main.yml

14. If Error occurs try following on your computer
###
    ssh-keygen -R "hostname"

## To execute part 2
**Starting up:**
### !!!Mer information om hur man sätter upp CapRover server!!!

15. In Gitlab, click Settings, CI/CD and add following variables
###
    CAPROVER_URL = 
    CAPROVER_PASSWORD = 
    CAPROVER_APP = 



16. To activate the pipline and add to CapRover 
- Make changes and commit them to `index.php`
- The pipeline will push the changes to the Docker container, which will then be added to Caprover

![tada](https://www.pngkit.com/png/detail/165-1650218_at-the-movies-will-smith-meme-tada.png)






