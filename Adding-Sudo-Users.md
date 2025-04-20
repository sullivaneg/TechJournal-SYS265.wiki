# Introduction
I find myself typing this process out a lot in all my tech journals so I'm going to centralize it here. 

# Adding sudo user to Rocky Linux Box
1. Sign in as the default root user
2. ```useradd emma```
3. ```passwd emma``` -> set password
4. ```usermod -aG wheel emma```
5. Exit out and sign back in

# Adding sudo user to Ubuntu
1. Sign in as the default root user
2. ```useradd emma``` -> set password when prompted
3. Add user information if wanted, click enter to use defaults
4. ```usermod -aG sudo emma```
5. Exit out and sign back in