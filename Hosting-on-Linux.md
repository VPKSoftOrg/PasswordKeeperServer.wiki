# Install Nginx
```sh
sudo apt install nginx
```

# Create a service of the software
```sh
sudo nano /etc/systemd/system/kestrel-password-keeper.service
```

The contents for the file:
```INI
[Unit]
Description=PasswordKeeperServer .NET Web API App running on Linux

[Service]
WorkingDirectory=/var/www/password-keeper-server
ExecStart=/usr/bin/dotnet /var/www/password-keeper-server/PasswordKeeper.Server.dll
Restart=always
# Restart service after 10 seconds if the dotnet service crashes:
RestartSec=10
KillSignal=SIGINT
SyslogIdentifier=password-keeper-server
User=www-data
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=DOTNET_NOLOGO=true

[Install]
WantedBy=multi-user.target
```

# Create a folder for the software and copy the publish files on it
After the files have been copied, set the permissions:
```sh
sudo chmod -R a+rw /var/www/password-keeper-server/
```

# Enable the PasswordKeeperServer service
```sh
sudo systemctl enable kestrel-password-keeper.service
```

# Edit the Nginx proxy configuration
```sh
sudo nano /etc/nginx/proxy.conf
```

```conf
proxy_redirect          off;
proxy_set_header        Host $host;
proxy_set_header        X-Real-IP $remote_addr;
proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header        X-Forwarded-Proto $scheme;
client_max_body_size    10m;
client_body_buffer_size 128k;
proxy_connect_timeout   90;
proxy_send_timeout      90;
proxy_read_timeout      90;
proxy_buffers           32 4k;
```

# Edit the Nginx configuration
The port 50170 is used here, change it to what you wish to use:

```conf
events {}
http {
    include        /etc/nginx/proxy.conf;
    limit_req_zone $binary_remote_addr zone=one:10m rate=5r/s;
    server_tokens  off;

    sendfile on;
    # Adjust keepalive_timeout to the lowest possible value that makes sense 
    # for your use case.
    keepalive_timeout   29;
    client_body_timeout 10; client_header_timeout 10; send_timeout 10;

    upstream password-keeper{
        server 127.0.0.1:5000;
    }

    server {
        listen                    50170 ssl http2;
        listen                    [::]:50170 ssl http2;
        server_name               example.com *.example.com;
        ssl_certificate           /etc/ssl/certs/testCert.crt;
        ssl_certificate_key       /etc/ssl/certs/testCert.key;
        ssl_session_timeout       1d;
        ssl_protocols             TLSv1.2 TLSv1.3;
        ssl_prefer_server_ciphers off;
        ssl_ciphers               ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;
        ssl_session_cache         shared:SSL:10m;
        ssl_session_tickets       off;
        ssl_stapling              off;

        add_header X-Frame-Options "SAMEORIGIN";
        add_header X-Content-Type-Options nosniff;

        #Redirects all traffic
        location / {
            proxy_pass http://password-keeper;
            limit_req zone=one burst=10 nodelay;
        }
    }
}
```

# Generate self-signed SSL certificates
```sh
openssl req -newkey rsa:4096 \
            -x509 \
            -sha256 \
            -days 365 \
            -nodes \
            -out /etc/ssl/certs/testCert.crt \
            -keyout /etc/ssl/certs/testCert.key \
            -subj "/C=FI/ST=Etelä-Savo/L=Mikkeli/O=VPKSoft/OU=OSS Development/CN=www.example.com"
```

# Run the migrations to the MariaDB
```sh
dotnet PasswordKeeper.DatabaseMigrations.dll -c "Server=localhost;Port=3306;Database=password_keeper;Uid=root;Pwd=strong_password_here;"
```

# Allow the port configured for Nginx trough the firewall
```sh
sudo ufw allow 50170/tcp
```

# Attribution
Based on the article [Host ASP.NET Core on Linux with Nginx](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-9.0&tabs=linux-ubuntu)