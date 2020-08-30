### To build Pavlov Rcon Webserver:  
 1. Add the dotnet repository to your sources list  
`sudo sh -c 'echo "deb [arch=amd64] https://apt-mo.trafficmanager.net/repos/dotnet-release/ xenial main" > /etc/apt/sources.list.d/dotnetdev.list'`  
 
 2. Update and install dotnet-sdk-3.1  
`sudo apt-get update; sudo apt-get install -y apt-transport-https && sudo apt-get update && sudo apt-get install -y dotnet-sdk-3.1`  

 3. Go to your folder where you want your source  
`cd /home/pavlov/pavlovSource`  

 3. Clone  
`git clone https://github.com/devinSpitz/PavlovRconWebserver`  
 4. Update  
`git fetch && git pull`   
 
5. Build / Publish  
6.1 you may also want to create the folder first: `mkdir /home/pavlov/PavlovWebServerBuild/`  
`dotnet publish -c release -o /home/pavlov/PavlovWebServerBuild/ --runtime linux-x64 --self-contained true --framework netcoreapp3.1`  
 
6. Copy Database  
Note you should copy the database if you install the webserver the first time. In my case it would be:  
`cp /home/pavlov/pavlovSource/PavlovRconWebserver/DefaultDB/Database.db /home/pavlov/PavlovWebServerBuild/Database.db`  
 
7. Jump to step make a service  
 
### To install the Pavlov Rcon Webserver
 
 1. Download and unzip the files:
 
`wget https://github.com/devinSpitz/PavlovRconWebserver/releases/download/0.0.2/PavlovRconWebServerLinuxDebian9StandaloneBuild.zip && apt-get install unzip && unzip PavlovRconWebServerLinuxDebian9StandaloneBuild.zip -d /home/pavlov/PavlovWebServerBuild/`
 
### To make a service
1. Create file  
`sudo nano /etc/systemd/system/pavlovRconWebserver.service`
 
///////Content//////////////////////  
[Unit]  
Description=PavlovWebServer  
   
[Service]  
WorkingDirectory=/home/pavlov/PavlovWebServerBuild  
ExecStart=/home/pavlov/PavlovWebServerBuild/PavlovRconWebserver --urls=http://*:5001/  
Restart=always  
RestartSec=10 # Restart service after 10 seconds if dotnet service crashes  
SyslogIdentifier=dotnet-core-app  
User=pavlov  
Environment=ASPNETCORE_ENVIRONMENT=Production  
#Environment=ASPNETCORE_ENVIRONMENT=Development  
[Install]  
WantedBy=multi-user.target  
/////////////End////////////////////////  

3. Enable and start service  
`sudo systemctl enable pavlovRconWebserver`  
`sudo systemctl start pavlovRconWebserver`  
 
 
### Install nginx
 
 1. Install  
`sudo apt install nginx`  
 
 2. Create/edit site  
`sudo nano /etc/nginx/sites-available/default`  

///////Content//////////////////////  
server {  
        listen 80 default_server;  
        server_name pavlov.spitz.ninja;  
    location / {  
        proxy_pass         http://localhost:5001;  
        proxy_http_version 1.1;  
        proxy_set_header   Upgrade $http_upgrade;  
        proxy_set_header   Connection keep-alive;  
        proxy_set_header   Host $host;  
        proxy_cache_bypass $http_upgrade;  
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;  
        proxy_set_header   X-Forwarded-Proto $scheme;  
  }  
/////////////End////////////////////////  
 
### Install cerbot
Requirements:  
* A record  
 1. Install certbot
`sudo apt-get install certbot python-certbot-nginx`
 2. Register domain
`sudo certbot --nginx -d pavlov.spitz.ninja`
 