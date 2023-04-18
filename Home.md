Welcome to the AppSettingsManager wiki!

App Links:
- [UI](https://appsettingsmanager.z13.web.core.windows.net/)
- [API](https://appsettingsmanagerapi.azurewebsites.net/)
- [BFF](https://appsettingsmanagerbff.azurewebsites.net/)
- [SampleApp](https://appsettingsmanager-sampleapp.azurewebsites.net/swagger/index.html)

Helpful Information:

[.net API Information](https://learn.microsoft.com/en-us/aspnet/core/web-api/?view=aspnetcore-7.0)

[Dependency Injection](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)

[Install EntityFramework](https://learn.microsoft.com/en-us/ef/core/cli/dotnet)

[Setting up HttpClient](https://www.tutorialsteacher.com/webapi/consuming-web-api-in-dotnet-using-httpclient)

[IEnumerable Information (includes method list)](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-7.0)

# Local Testing:

## Docker Setup
- Start docker
- Navigate to AppSettingsManager/AppSettingsManagerApi/.dev in terminal
- Run command: docker-compose up
- After container is running, navigate to localhost:8081 in your browser (if it doesn't let you log in, give it a minute, open localhost:8081 in a new tab and try again)
- From here, select the "db" tab on the left
- Select the "SQL" tab on top, from here you can run your SQL script to create the database tables

## Updating Migrations
- After making changes to tables/table models, navigate to AppSettingsManagerApi.Infrastructure in terminal
- Run "dotnet ef migrations add", the migration information will be added to the Migrations folder
- Create a new SQL file in the "sql" folder following the previous naming pattern
- In terminal run "dotnet ef migrations script <previous migration name> <new migration name>", copy the SQL output and paste it into the new file in the "sql" folder

## Getting Script For Database Setup
- Navigate to AppSettingsManagerApi.Infrastructure in terminal
- Run "dotnet ef migrations script" and copy that SQL script

*ef migrations commands will not work if your project has errors and won't build

## Running API Locally
- Get docker container running locally and db setup
- You should now be able to run the API
- Navigate to AppSettingsManagerAPI\AppSettingsManagerApi in terminal
- Run "dotnet run AppsettingsManagerApi.csproj"
- A swagger window should automatically open in your browser, if it doesn't this should work: https://localhost:7107/swagger/
- You can test any controller methods from the swagger window

![image](https://user-images.githubusercontent.com/94927509/217981566-5868864e-4023-4e3f-bfd3-527e741639d5.png)
