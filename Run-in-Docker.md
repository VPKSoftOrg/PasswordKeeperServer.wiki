# Build the container
```powershell
docker build -t password-keeper -f .\PasswordKeeper.Server\Dockerfile . 
```

# Run the container
Use `AspNetCert` environment variable for the self-generated certificate password.

Powershell
```powershell
docker run --rm -it -p 8080:80 -p 8081:443 -e ASPNETCORE_URLS="https://+;http://+" -e Migrate__Enabled=true -e Migrate__CreateDatabase=true -e ASPNETCORE_HTTPS_PORTS=8081 -e DefaultConnection="Server=host.docker.internal;Port=3306;Database=password_keeper;Uid=root;Pwd=strong_password_here;" -e ASPNETCORE_Kestrel__Certificates__Default__Password="$Env:AspNetCert" -e ASPNETCORE_Kestrel__Certificates__Default__Path=/app/Certificates/AspNetApp.pfx password-keeper
```

Shell / Bash
```sh
docker run --rm -it -p 8080:80 -p 8081:443 -e ASPNETCORE_URLS="https://+;http://+" -e Migrate__Enabled=true -e Migrate__CreateDatabase=true -e ASPNETCORE_HTTPS_PORTS=8081 -e DefaultConnection="Server=host.docker.internal;Port=3306;Database=password_keeper;Uid=root;Pwd=strong_password_here;" -e ASPNETCORE_Kestrel__Certificates__Default__Password="$AspNetCert" -e ASPNETCORE_Kestrel__Certificates__Default__Path=/app/Certificates/AspNetApp.pfx password-keeper
```

# Run mariadb inside docker
```powershell
docker run --name mariadb -e MYSQL_ROOT_PASSWORD=strong_password_here -p 3306:xxxx mariadb:latest
```
Where `xxxx` is the port exposed to `localhost` and `host.docker.internal`.