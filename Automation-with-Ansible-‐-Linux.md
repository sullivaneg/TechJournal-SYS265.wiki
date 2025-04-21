# Introduction
This is the first 10 or so pages of the Automation with Ansible Lab for part two navigate to [[Automation with Ansible - Windows]].
***
# Networking
## Networking "Controller" - Ubuntu
### Step 1: Change cabling to be on LAN network
### Step 2: Use netplan to configure IP, Default Gateway, DNS     
> 1. Sign in with the default crednetials
> 2. cd /etc/netplan
> 3. sudo vi 00-installer-config.yaml    
>     
> ![image](https://github.com/user-attachments/assets/8dfcc49f-af23-4235-b2ed-f9f100f287a2)     
>    
> 4. sudo netplan apply
> 5. ip addr to check that IP is configured correctly     
>    
> ![image](https://github.com/user-attachments/assets/ce568b57-978c-4472-ab7e-fb097dffe796)     
>    
> 6. ping fw01-emma to show that DNS is working and controller can ping the default gateway     
>     
> ![image](https://github.com/user-attachments/assets/22fc7498-56e0-49d3-b3bc-0a5d36ab03e1)     
>      
> 7. ```hostnamectl set-hostname controller-emma```
> 8. ```hostname```     
>     
> ![image](https://github.com/user-attachments/assets/b4ab360d-6b4e-4f61-8ec3-140092442ee0)     
>     
> 9. On MGMT01-emma add A and PTR records

## Networking "Ansible1" - Rocky Linux 8.6
### Step 1: Change cabling to be on LAN network
### Step 2: Using Nmtui to edit network configuration
> 1. sudo nmtui
> 2. Edit a connection -> edit...      
>     
> ![image](https://github.com/user-attachments/assets/4087038d-4c95-413c-81c2-4028625aa4e3)     
>  
> 3. <back> -> Set system hostname -> "ansible01-emma" -> <OK>
> 4. Quit
> 5. ipconfig
> 6. On MGMT01-emma add all A and PTR records.

## Networking "Ansible2" - Rocky Linux 8.6
Same steps as networking Ansible01-emma but IP address is 10.0.5.92 and hostname ansible02-emma.

***
# Linux Accounts
The following are the added sudo accounts to the three boxes we are setting up. To see how to add a sudo user to Rocky or Ubuntu go to my [[Adding Sudo Users]] entry.
### Controller
> 1. emma
> 2. deployer

### Ansible 1 and Ansible 2
> 1. deployer      
>    
> ![image](https://github.com/user-attachments/assets/1bcb71a8-2cec-4312-ac20-70bcd394491f)    
>
***
# Installing Ansible
### Step 1: SSH into deployer
> 1. I used putty to SSH in to emma@controller-emma
> 2. Flight check for connectivity (Deliverable 1):     
>      
> ![image](https://github.com/user-attachments/assets/63793c36-be2e-429f-88e6-82f131ef6898)     
>    
> 3. ```sudo su - deployer``` to switch to the deployer user
> 4. ```sudo -i``` to elevate to root privileges (Steps 3 + 4 for Deliverable 2)     
>     
> ![image](https://github.com/user-attachments/assets/1f6b78d5-06d8-4fb8-838c-1c7b553fff4c)      
>    

### Step 2: Install ansible  
> 1. ```sudo apt install ansible sshpass python3-paramiko```      
> 2. ```ansible --version``` to check for successful installation (Deliverable 3)      
>       
> ![image](https://github.com/user-attachments/assets/bc1a1616-02c4-4687-84b3-b2be41e7e5d5)     
>    

### Step 3: Create /etc/sudoers.d/sys265 on all Linux systems
> 1. On controller: ```nano /etc/sudoers.d/sys265```      
>       
> ![image](https://github.com/user-attachments/assets/416429f6-13a2-4991-8c49-dd8e6d1c3367)     
>    
> 2. On ansible01-emma: ```nano /etc/sudoers.d/sys265```      
>     
> ![image](https://github.com/user-attachments/assets/d6e5d3e3-e28c-43f1-869e-fdd92520e323)     
>    
> 3. On ansible02-emma: ```nano /etc/sudoers.d/sys265```   
>       
> ![image](https://github.com/user-attachments/assets/e90cf14e-f0ba-4f14-865f-020b0b9c61ed)      
>     

### Step 4: On Controller create an RSA keypair
> 1. On controller-emma, ```exit``` back to deployer from root and ```ssh-keygen``` -> saved to default /home/deployer/.ssh/id_rsa
> 2. Created a lovely passphrase
> 3. ```ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible01-emma``` to copy the key to the ansible01-emma box.
> 4. ``ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible02-emma``` to copy the key to the ansible02-emma box.
> 5. ```eval $(ssh-agent)``` to start the ssh agent
> 6. ```ssh-add -t 14400``` to extend the time before authenticating again

### Step 5: Attempting passwordless login
> 1. ```ssh deployer@ansible01-emma```      
>     
> ![image](https://github.com/user-attachments/assets/a58e5c48-aeb8-4408-bc3e-8cee65817e81)      
>      
> 2. ```ssh deployer@ansible02-emma```      
>     
> ![image](https://github.com/user-attachments/assets/cf72836b-a770-47da-96cb-8c6f4f902d4c)      
>     
> Deliverable 4:      
>      
> ![image](https://github.com/user-attachments/assets/08529a30-5c1b-49f6-a95b-6f23ebc6ca5c)     
>    

***
# First Run
### Step 1: Set up directory structure and inventory file
> 1. ```pwd``` should be "/home/deployer" on controller-emma 
> 2. ```mkdir -p ansible/roles```
> 3. ```cd ansible/```
> 4. ```echo ansible01-emma >> inventory.txt```
> 5. ```echo ansible02-emma >> inventory.txt```    
> 6. ```cat inventory.txt```    
>     
> ![image](https://github.com/user-attachments/assets/4aa4338c-85c5-4488-a5f1-2e13559ba688)     
>     

### Step 2: Ping all machines in inventory.txt
```ansible all -m ping -i inventory.txt```     
    
![image](https://github.com/user-attachments/assets/2db33556-dfbc-4c53-aa20-2979b5eb73ae)
    
### Step 3: Run a different command
> 1. ```ansible all -a hostname -i inventory.txt```
> 2. ```ansible all -a ifconfig -i inventory.txt```      
>     
> ![image](https://github.com/user-attachments/assets/868fc161-5a58-4cdf-b481-a377236f4456)     
>
   
***
# Categorizing Hosts by Type
> 1. ```nano inventory.txt```     
>     
> ![image](https://github.com/user-attachments/assets/bd34af9f-4ebb-4c7a-ac0a-c89c532aae22)    
>    
> 2. We're going to ping just ansible02-emma by pinging ```ansible webmin -m ping -i inventory.txt```      
>    
> ![image](https://github.com/user-attachments/assets/26ae8a2c-751e-49b9-b50d-0df7fab79998)      
>     

***
# webmin playbook installation
### Step 1: Ansible Galaxy script 
> 1. We're going to use an ansible script from Ansible Galaxy to install webmin playbook. 
> 2. ```ansible-galaxy install semuadmin.webmin -p roles/```    
>      
> ![image](https://github.com/user-attachments/assets/6e7cbc8b-a42d-4c1e-96a7-fcafa598cc3a)      
>    
### Step 2: Create a playbook called webmin.yml
> 1. Configure inventory.txt so that ansible2 is in the webmin group, which I think I did above. I'm going to add [apache] above ansible01-emma.
> 2. ```cd /roles```
> 3. ```nano webmin.yml```       
>     
> ![image](https://github.com/user-attachments/assets/d021f52d-195f-40ad-ae89-ebed8abb0249)      
>     

### Step 3: Execute the playbook
> 1. ```cd ~``` -> ansible
> 2. ```ansible-playbook -i inventory.txt roles/webmin.yml```    
> Error: fatal: no package webmin available
> 3. Go to Ansible Galaxy
> 4. ```ansible-galaxy role install Avery-Luther.rockywebmin -p roles/```
> 5. ```cd roles``` -> ```nano webmin.yml```      
>      
> ![image](https://github.com/user-attachments/assets/8d387783-8ced-4f8c-a042-c6e3b722351c)
>      
> 6. Repeat steps 1-2 again
> 7. Yippee it worked!    
>    
> ![image](https://github.com/user-attachments/assets/1afb1993-02c4-4bfd-ad64-f3eeb62d4078)     
> 

***
# Login to webmin as root@ansible02-emma
> 1. On ansible02-emma ```firewall-cmd --permanent --add-port=10000/tcp```
> 2. ```firewall-cmd --reload```
> 3. navigate to https://ansible02-emma:10000 (Deliverable 6)        
>      
> ![image](https://github.com/user-attachments/assets/2ee411e8-d4c1-4853-bba8-fccd7d503e0a)       
>    
***
# Installing a role of my choosing
### Step 1: Ansible Galaxy script 
> 1. We're going to use an ansible script from Ansible Galaxy to install webmin playbook. 
> 2. ```ansible-galaxy role install geerlingguy.apache -p roles/```         
>       
> ![image](https://github.com/user-attachments/assets/7b9d1696-4407-4125-ae67-45ec9c141245)     
>    

### Step 2: Create a playbook called apache.yml
> 1. Configure inventory.txt so that ansible2 is in the apache group, which I did above. 
> 2. ```cd /roles```
> 3. ```nano apache.yml```       
>     
> ![image](https://github.com/user-attachments/assets/34d2e3f2-09eb-4dde-9325-1a3bcf7edfd8)       
>     

### Step 3: Execute the playbook
> 1. ```cd ~``` -> ansible
> 2. ```ansible-playbook -i inventory.txt roles/apache.yml```     

```    
TASK [geerlingguy.apache : Include OS-specific variables.] *********************
fatal: [ansible01-emma]: FAILED! => {"ansible_facts": {}, "ansible_included_var_files": [], "changed": false, "message": "Could not find or access 'Rocky.yml'\nSearched in:\n\t/home/deployer/ansible/roles/geerlingguy.apache/vars/Rocky.yml\n\t/home/deployer/ansible/roles/geerlingguy.apache/Rocky.yml\n\t/home/deployer/ansible/roles/geerlingguy.apache/tasks/vars/Rocky.yml\n\t/home/deployer/ansible/roles/geerlingguy.apache/tasks/Rocky.yml\n\t/home/deployer/ansible/roles/vars/Rocky.yml\n\t/home/deployer/ansible/roles/Rocky.yml on the Ansible Controller.\nIf you are using a module and expect the file to exist on the remote, see the remote_src option"}    
```    
> 3. Create a symbolic link in ```~/ansible/roles/geerlingguy.apache/vars```
> * ```ln -s RedHat.yml Rocky.yml```
> 4. Step 2 again      

'''      
TASK [geerlingguy.apache : include_tasks] *************************************
fatal: [ansible01-emma]: FAILED! => {"reason": "Could not find or access '/home/deployer/ansible/roles/setup-Rocky.yml' on the Ansible Controller."}     
'''     
> 5. Go to ```~/ansible/roles/geerlingguy.apache/tasks`` and create a symlink ```ln -s setup-RedHat.yml setup-Rocky.yml```    
> 6. Step 2 again    

```     
TASK [geerlingguy.apache : Configure Apache.] 
*******************************************************************
fatal: [ansible01-emu]: FAILED! => {"reason": "Could not find or access '/home/deployer/ansible/roles/configure-Rocky.yml' on the Ansible Controller."}     
```

> 7. 
> 3. Go to Ansible Galaxy
> 4. ```ansible-galaxy role install Avery-Luther.rockywebmin -p roles/```
> 5. ```cd roles``` -> ```nano webmin.yml```      
>      
> ![image](https://github.com/user-attachments/assets/8d387783-8ced-4f8c-a042-c6e3b722351c)
>      
> 6. Repeat steps 1-2 again
> 7. Yippee it worked!    
>    
> ![image](https://github.com/user-attachments/assets/1afb1993-02c4-4bfd-ad64-f3eeb62d4078)     
> 




***
# Troubleshooting
## Nmtui Ansible 1 and Ansible 2
I've set up a dozen rocky linux boxes at this point and never had any trouble using nmtui but for some reason this time it was not updating my IP address. Here are the steps I took to fix this:
> 1. ```dnf update```    
> 2. ```sudo systemctl restart NetworkManager.service```
> 3. ```sudo dnf update NetworkManager NetworkManager-tui```
> 4. ```cd /etc/sysconfig/network-scripts``` -> ```ls```
> 5. ```vi /etc/sysconfig/network-scripts```     
>     
> ![image](https://github.com/user-attachments/assets/0b30abb6-6ef8-4564-bcc7-9408cd7c243b)    
>     
> That's correct I don't know why ifconfig isn't showing that and why I can't ping that address.        
> 6. ```nmcli connection modify "ens192" ipv4.method manual ipv4.addresses "10.0.5.91/24" ipv4.gateway "10.0.5.2" ipv4.dns "10.0.5.5"```     
> 7. nmcli connection reload     
> 8. Okay so I had someone come look at it and we deduced that my DHCP was automatically assigning IPs to both of them.     
> 9. on MGMT01 DHCP manager I deleted 152 and 153.     
> 10. nmtui I deleted the Dns and search domain    
> 11. deactivated and reactivated the connection      
> 12. Added dns and search domain back and then restarted network manager.      
> 13. Both IP addresses are correct now
