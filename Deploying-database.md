1. Run the following query in Azure Cloud Shell:
```
az ad sp create-for-rbac --name IBBSDBDeploy --role contributor --scopes /subscriptions/84cffac0-cf36-40be-a860-aefe843f6a77/resourceGroups/rg-ibbs --sdk-auth
```
2. Which will give the following JSON:

<img width="734" height="351" alt="image" src="https://github.com/user-attachments/assets/7af28e1b-fb8d-44dd-b708-3b07f91d453c" />

3. Once done, save the required secrets in Github Actions secrets page to help in CI CD deployment