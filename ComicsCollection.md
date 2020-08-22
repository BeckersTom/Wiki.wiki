# EntityFrameworkCore
## Scaffold from existing Database
Packages needed:
- Microsoft.EntityFrameworkCore.Tools
- Pomelo.EntityFrameworkCore.MySQL

Command to scaffold Database and generate Model :

Tools -> NuGet Package Manager -> Package Manager Console

`PMC > Scaffold-DbContext "connectionstring" Provider -OutputDir Models`

Provider for MySQL = Pomelo.EntityFrameworkCore.MySQL

### Move ConnectionString to Appsettings
1. Create appsettings.json file in root folder of solution 
  - Change Property : Copy to output directory : Copy always
  - Add Nuget Package : Microsoft.Extensions.Configuration.Json
  - Add import : using Microsoft.Extensions.Configuration
  - Add content: 
  ```
  {
  "ConnectionStrings": 
    {
      "MariaDBConnection": "server=192.168.1.107;user id=sa_strips;password=*****;persistsecurityinfo=True;port=3307;database=strips"
    }
  }
  ```
2. Change database context file
```        
  private string connectionString;
  public stripsContext()
  {
    var builder = new ConfigurationBuilder();
    builder.AddJsonFile("appsettings.json", optional: false);
    var configuration = builder.Build();
    connectionString = configuration.GetConnectionString("MariaDBConnection").ToString();
  }
  protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
  {
    if (!optionsBuilder.IsConfigured)
    {
      optionsBuilder.UseMySql(connectionString);
    }
  }
```
## Create Migration to keep Model and DB in sync
1. Add migration

`PMC > add-migration InitialMigration`
2. Change Migration code to remove Database creation/destruction on Up/Down commands
3. Apply update

`PMC > Update-Database`
4. Change Model
5. Add new migration

`PMC > add-migration ChangedModel`
6. [Optional] Change migration files get correct fieldtype settings
7. Update database 

`PMC > Update-Database`
## Remove Database updates
1. Downgrade database to previous migration

`PMC > Update-Database InitialMigration`
2. Remove last migration

`PMC > remove-migration`
