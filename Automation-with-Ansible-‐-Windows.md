# Introduction
This is the second half of the automation with ansible lab. 
***
# Preparing MGMT01 for Ansible
### Step 1: Make sure OpenSSH is running on MGMT01.
> 1. Navigate to services.msc
> 2. Check to see if OpenSSH SSH server is running.      
>       
> ![image](https://github.com/user-attachments/assets/e46adb72-e540-4d58-9dbd-a0297c07b260)      
>     

### Step 2: Install OpenSSH
> 1. Open Powershell as an administrator
> 2. ```Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0```
> 3. ```Start-Service sshd```
> 4. ```Set-Service -Name sshd -StartupType 'Automatic'```
>      
> ![image](https://github.com/user-attachments/assets/8b8c88be-9af2-4be7-96d4-7fe3f5db5faf)     
>

***

# SSH into MGMT01-Emma

### Step 1: Changing Default Shell to be Powershell
> 1. ```Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true```
> 2. ```New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force```    
> 3. Try to SSH back into MGMT1
>     
> ![image](https://github.com/user-attachments/assets/24b64fec-07ee-4985-8df1-66076997df5f)      
>      
> Deliverable 9:      
>  
> ![image](https://github.com/user-attachments/assets/0298c3be-221f-44f8-b714-f2efb81b4591)     
>    

### Step 2: Update inventory.txt
> 1. Exit back to deployer@controller-emma
> 2. ```cat inventory.txt```
> 3. Update Inventory.txt     
>     
> ![image](https://github.com/user-attachments/assets/8b3645f5-91b8-402c-b3f3-81ba563850ed)      
>    

### Step 3: Ping Windows machine
> 1. ```ansible windows -i inventory.txt -m win_ping -u emma.sullivan-adm@emma.local --ask-pass```    
>     
> 



*** 
# Troubleshooting
Step 2.1 I got this error
![image](https://github.com/user-attachments/assets/a3a4817e-21be-4095-9b59-e2deb1eeb73f)

### Fix: 
> 1. Navigate to services.msc
> 2. Find Windows Update
> 3. Double-click -> set "startup type" to manual and start it
> 4. Retry step 2.1      
> Success!     
