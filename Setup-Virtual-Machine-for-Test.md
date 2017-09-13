## Install Apache
```
sudo apt-get update
sudo apt-get install apache2
sudo ufw allow 'Apache Full'
sudo ufw allow 'OpenSSH'
sudo ufw allow ssh
sudo ufw allow 22/tcp
sudo ufw enable
```

## Install Java
```
sudo apt-get update
sudo apt-get install default-jdk
```

## Install Gatling Test Project
```
git clone https://bizagidev.visualstudio.com/DefaultCollection/ToolsAndLibs/_git/RNF
```

