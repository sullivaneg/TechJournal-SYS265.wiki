# Setting Up Docker01

Parameters: Docker01 is running on Ubuntu 20.4 cloud server. 



1. Cabling: Change network to LAN
2. Login to defaults
3. Adduser emma, set password
4. Add emma to the root group
5. Usermod -aG sudo emma
6. Ip a (to check ip information)
7. Static IP address assignment ([https://ubuntu.com/server/docs/configuring-networks](https://ubuntu.com/server/docs/configuring-networks))
    1. Find the config file: cd /etc/netplan | ls
        1. In 00-installer-config.yaml: Write in:

            Network:


            	Ethernets:


            		Ens160:


                    Dhcp4: false


            			Addresses: [10.0.5.12/24]


            			Routes:


            				- to: default


            				Via: 10.0.5.2


            			Nameservers:


            				Search: [emma.local]


            				Addresses: [10.0.5.5]


            Version: 2

        2. Sudo netplan apply
        3. Ip a (to check info) 
        4. Check if default gateway is correct ip route | grep default
8. Update Cloud.cfg to change hostname (help from perplexity)
    2. Navigate to the cloud.cfg file (vi /etc/cloud/cloud.cfg)
    3. Change: Preserve_hostname = true
    4. Add: hostname: docker01-emma

        Fqdn: docker01-emma.emma.local

    5. Sudo hostnamectl set-hostname docker01-emma
    6. Hostname to check
9. Go to mgmt01-emma and add DNS entry for 10.0.5.12
10. Installing Docker ([https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04))
    7. Step 1: Installing Docker
        5. Sudo apt update
        6. Sudo apt install apt-transport-https ca-certificates curl software-properties-common
        7. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
        8. sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
        9. apt-cache policy docker-ce
        10. sudo apt install docker-ce
        11. sudo systemctl status docker
    8. Step 2: Executing the Docker Command without sudo
        12. sudo usermod -aG docker emma
        13. Id emma to check
        14. Su emma
        15. Groups
    9. Step 3: Using the Docker Command
11. Installing Docker Compose
    10. Step 1: Install Docker Compose
        16. sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
        17. sudo chmod +x /usr/local/bin/docker-compose
        18. docker-compose --version
12. Allowing the docker-assigned port through firewalld
    11. Docker ps
    12. Install firewalld
        19. Sudo apt update
        20. Sudo apt install firewalld
        21. Sudo systemctl enable firewalld
        22. Sudo systemctl start firewalld
        23. Sudo firewall-cmd --state
    13. Firewalld is not the default firewall for ubuntu. If we were using firewalld this would be the way to add the ephemeral port to it.
        24. Sudo firewall-cmd --add-port=32768/tcp --permanent
        25. Sudo firewall-cmd --reload