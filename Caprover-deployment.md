**Participants in group project:** Kjell Bovin, Alva Thunberg, Ludvig Ravelin, Arash Afazeli.

In this project we are using Caprover which is an open-source PaaS (Platform as a service) for app/database deployment and web server manager. 

**The assignment contains of following parts:**
Part 1 - Infrastructure as Code and Configuration Management
Part 2 - Continuous Deployment showcase

**Prerequisites:**
- Install Terraform
- Terraform file
- Install Ansible 
- Ansible Playbook

To execute step 1:

**Starting up:**
- Make sure you do not already have an initalized terraform by destroying everything with `terraform destroy` 
- Move RC-file and keys from Elastx
- Source the `. chas`-RC file
- Change row 58 in Terraform-file to you own public key
- Change row 179 (Compute instance) in `Terraform-file` to you own keypair name 
- Change row 200 (Compute instance) in `Terraform-file` to you own keypair name
- To log in to server: `ssh -i my_keypair ubuntu@IP`
- Head over to Elastx and copy your new assigned floating IP and paste it `hosts`-file
- Change path to `SSH-keys` in `hosts`-file
- Make the sure that the `key-file` is not too open with command `chmod 400 my_keypair`
- Initialize Terraform with command `terraform init`
- Make sure the format is correct with command `terraform fmt`
- Plan and see what changes will be commited with `terraform plan`
- Apply changes with `terraform apply`
- Run ansible playbook with `ansible-playbook main.yml`
  - (If Error occurs try `ssh-keygen -R "hostname"` locally on your computer)

Part 2:
- Make changes and commit them to `index.php`
- The pipeline will push the changes to the Docker container, which will then be added to Caprover






