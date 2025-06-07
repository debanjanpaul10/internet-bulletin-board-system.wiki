## API Solution
- Setup the appsettings
  - Add a new file in the InternetBulletin.API solution called `appsettings.Development.json`
  - Add the following configuration;
  ```json
  {
  	  "ManagedIdentityClientId": "4e1df089-f5e9-499f-807b-b396d8e4c88d",
	  "AppConfigurationEndpoint": "https://appcs-internet-bulletin-service.azconfig.io",
	  "LocalSqlServerConnection": "Server=.\\DEBANJANSQL;Initial Catalog=sql-internet-bulletin;Trusted_Connection=True;TrustServerCertificate=True;"
  }
  ```
- Configure VS Code Tasks:
  - Create a `launch.json` file with the following script:
  ```json
  {
      "version": "0.2.0",
      "configurations": [
          {
              "name": "DEBUG: InternetBulletin.API",
              "type": "dotnet",
              "request": "launch",
              "projectPath": "${workspaceFolder}/InternetBulletin.API/InternetBulletin.API.csproj"
          },
          {
              "name": "Attach to .NET Functions",
              "type": "coreclr",
              "request": "attach",
              "processId": "${command:azureFunctions.pickProcess}"
          }
      ]
  }
  ```

## WEB Solution
- Go to `InternetBulletin.Web > Helpers > http.utility.js` and make:
  ![image](https://github.com/user-attachments/assets/92cd2076-b42e-4d9b-a8e3-bd2db8f6609d)
   ```js
    static WebApiEndpoint = UrlConstants.WebApiUrls.LocalUrl;
   ```
- Similarly, go to `InternetBulletin.Web > Services > auth.config.js` and make:
![image](https://github.com/user-attachments/assets/d5b13868-064a-4d7a-afbd-f7d1b32c76cc)
  ```js
    redirectUri: UrlConstants.WebUrls.LocalDevUrl,
  ```