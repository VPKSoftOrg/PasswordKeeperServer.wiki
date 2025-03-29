# Run the migrations

`PasswordKeeper.DatabaseMigrations/bin $`
```powershell
dotnet PasswordKeeper.DatabaseMigrations.dll -c "Server=localhost;Port=3306;Database=password_keeper;Uid=root;Pwd=strong_password_here;" -m
```