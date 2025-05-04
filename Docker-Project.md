# Introduction
For this project I'm going to set up a multi-container Blog App using Docker Compose. I'm doing it on the Rocky Linux Util machine from our final enterprise. I am following this [tutorial](https://medium.com/@shaline.cse123/building-a-simple-blog-with-docker-compose-3d3c50a4ab3e)

***
# Install Docker - [Rocky Documentation](https://docs.rockylinux.org/gemstones/containers/docker/)
### Step 1: Add the Docker Repository
```sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo```
### Step 2: Install packages
```sudo dnf -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin```
### Step 3: Start and enable Docker
```sudo systemctl --now enable docker```
### Step 4: Check that Docker is installed and running
```systemctl status docker```        
![image](https://github.com/user-attachments/assets/37d03560-7514-4213-aef5-ceccebb78374)

### Step 5: Allow local user to manage and run docker commands
```sudo usermod -aG docker gay-adm```

### Notes:
* docker-ce: provides functionality for building and running docker containers (dockerd)
* docker-ce-cli: provides the command line interface
* containerd.io: provides the container runtime (runc)
* docker-buildx-plugin: Docker Buildx plugin for Docker CLI
* docker-compose-plugin: provides docker compose

***

# File Structure
The following is the final file structure for this mini project.

![image](https://github.com/user-attachments/assets/d4d16f4e-a5d7-41cf-8d73-1917f935a2ba)   

***

# Frontend
### Step 1: create index.html
![image](https://github.com/user-attachments/assets/94941ea6-34dd-490a-ba45-90c29a525297)

***

# Backend
### Step 1: Create the index.js file
![image](https://github.com/user-attachments/assets/30d756cf-a9ae-4bd2-909f-dc448744eb15)

### Step 2: Create the package.json file
![image](https://github.com/user-attachments/assets/d780f1e7-9d44-437c-953d-08e43a4e7eb6)

***

# Dockerize the Frontend, Backend and Database
### Step 1: Create the frontend Dockerfile        
![image](https://github.com/user-attachments/assets/fe6bb1b6-b1fb-4dae-9c33-39568510a326)

### Step 2: Create the backend Dockerfile
![image](https://github.com/user-attachments/assets/4e3360de-03f6-45d2-b7a6-bb384eee20e3)

### Step 3: Create the Database Dockerfile
![image](https://github.com/user-attachments/assets/eeebeae4-b11d-4086-8c75-939dc27e58a9)

***

# Configure Docker Compose
### Step 1: Create the docker-compose.yml file
![image](https://github.com/user-attachments/assets/76410025-9690-42b0-9c87-aa295d7c4453)

***

# Build and run the services
```docker-compose up```      

***
# Testing
### Step 1: On WKS1-TheGays navigate to http://util-thegays:80
![image](https://github.com/user-attachments/assets/b32131fb-1d5e-4975-bffb-e94a30412598)

### Step 2: On WKS1-TheGays navigate to http://util-thegays:3000

