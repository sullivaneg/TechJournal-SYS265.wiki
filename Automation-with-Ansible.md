# Introduction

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

### Networking "Ansible2" - Rocky Linux 8.6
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
