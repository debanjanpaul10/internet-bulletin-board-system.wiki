## API Solution
- Add a new file in the InternetBulletin.API solution called `appsettings.Development.json`
- Add the following configuration;
```json
{
	"ManagedIdentityClientId": "4e1df089-f5e9-499f-807b-b396d8e4c88d",
	"AppConfigurationEndpoint": "https://appcs-internet-bulletin-service.azconfig.io",
	"LocalSqlServerConnection": "Server=.\\DEBANJANSQL;Initial Catalog=sql-internet-bulletin;Trusted_Connection=True;TrustServerCertificate=True;"
}
```