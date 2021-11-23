Not to be mistaken for OAuth 2.0 - NetSuite has multiple options for authentication. Read up all you can before enabling features!

# Requirements
This is the correct order to get the account info set and meshing:
 
### Create Employee Role: _Setup > Users/Roles > Manage Roles_
  * Ensure has Webservice access

### Create Employee Record: _Setup > Users/Roles > Manage Users_
  * Give Access
  * Concurrent Web Services User - Not required, but handy

### Create Access Tokens: _Setup > Users/Roles > Access Tokens_
  * Link created employee and role 
  * STORE SECRETS IN A VAULT

### Create Integration Account: _Setup > Integrations > Manage Integrations_ 
  * Enable Token-Based Authentication
  * STORE SECRETS IN A VAULT

Once completed, you're ready to test samples from this repo. 