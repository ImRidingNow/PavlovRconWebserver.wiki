Install Linux:
======= 

1. Download newest build in the releases https://github.com/devinSpitz/PavlovRconWebserver/releases
2. unzip the zip archive: unzip PavlovRconBuildLinux.zip
3. Go into the folder and to Build Linux step 5

Build Linux:
======= 

Requirements:
1. dotnet sdk 5.0:  https://dotnet.microsoft.com/download/dotnet/5.0
2. git

Steps :
1. git clone https://github.com/devinSpitz/PavlovRconWebserver.git
2. cd PavlovRconWebserver/PavlovRconWebserver
3. (without brackets) dotnet publish -c release -o "Full build path" --runtime linux-x64 --self-contained true --framework net5.0
4. copy the default database to your "Full build path"/Database/Database.db.
5. create a service: sudo nano /etc/systemd/system/pavlovRconWebserver.service
6. Content (without brackets) and replace your variables:   
```
        
[Unit]
Description=PavlovWebServer
 
[Service]
WorkingDirectory="Full build path"
ExecStart="Full build path"/PavlovRconWebserver --urls=http://*:5001/
Restart=always
RestartSec=10 # Restart service after 10 seconds if dotnet service crashes
SyslogIdentifier=dotnet-core-app
User=steam
Environment=ASPNETCORE_ENVIRONMENT=Production
#Environment=ASPNETCORE_ENVIRONMENT=Development
[Install]
WantedBy=multi-user.target
```
7. sudo systemctl enable pavlovRconWebserver
8. sudo systemctl start pavlovRconWebserver  
9. sudo apt install nginx
10. sudo nano /etc/nginx/sites-available/default
11. Replace content (without brackets) and replace your variables:
```
server {
        listen 80 default_server;
        server_name "Domain/subdomain";
    location / {
        proxy_pass         http://localhost:5001;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection keep-alive;
        proxy_set_header   Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_read_timeout 300;
        proxy_connect_timeout 300;
        proxy_send_timeout 300;
  }
}
```

12. sudo apt-get install certbot python-certbot-nginx  
13. sudo certbot --nginx -d "Domain/subdomain"  
14. Go to your Domain/subdomain  
15. Login as Admin  
16. Change password  
17. Goto Hangfire -> Recurring Jobs -> Start: 	SteamService.CrawlSteamMaps  
![MapCrawl](https://raw.githubusercontent.com/devinSpitz/PavlovRconWebserver/master/PavlovRconWebserver/Pictures/StartMapCrawl.png)
18. Use the software as you like.

Docker:
======= 

1. Just wget the [docker-compose.yml](./PavlovRconWebserver/docker-compose.yml) file
2. In the same folder where you downloaded the file execute: docker-compose up -d
3. For lets encrypt etc. i would use something like: https://github.com/nginx-proxy/docker-gen


Install Windows:
======= 

1. Download newest build in the releases https://github.com/devinSpitz/PavlovRconWebserver/releases  
2. unzip the zip archive: PavlovRconBuildWindows.zip
3. Go into the folder and to Build Windows step 6  

Build Windows:
======= 

Requirements:
1. Install dotnet sdk 5.0:  https://dotnet.microsoft.com/download/dotnet/5.0
2. git CLI: https://git-scm.com/download/win


Steps:
1. open the git cli wherever you want to download the files.
2. git clone https://github.com/devinSpitz/PavlovRconWebserver.git
3. goto to created directory and then to this folder: PavlovRconWebserver/PavlovRconWebserver
4. open a Powershell and enter the command: dotnet publish -c release -o "Full build path" --runtime win-x64 --self-contained true --framework net5.0
5. copy the default database to your "Full build path"\Database\Database.db.
6. run the PavlovRconWebserver.exe in the "Full build path"
7. Please don't use it public like this. You need at least a SSL Certificate. Use something like that: https://certbot.eff.org/lets-encrypt/windows-other.html
8. After you have your ssl done go to your Domain/subdomain  
9. Login as Admin  
10. Change password  
11. Goto Hangfire -> Recurring Jobs -> Start: SteamService.CrawlSteamMaps  
![CrawlMap](https://raw.githubusercontent.com/devinSpitz/PavlovRconWebserver/master/PavlovRconWebserver/Pictures/StartMapCrawl.png)
12. Use the software as you like.  
