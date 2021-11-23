Not to be mistaken for OAuth 2.0 - NetSuite has multiple options for authentication. Read up all you can before enabling features!

# Requirements
This is the correct order to get the account info set and meshing:
 
* Create Employee Role: Setup -> Users/Roles -> Manage Roles
  * Ensure has Webservice access

* Create Employee Record: Setup -> Users/Roles -> Manage Users
  * Give Access
  * Concurrent Web Services User - Not required, but handy

* Create Access Tokens: Setup -> Users/Roles -> Access Tokens
  * Link created employee and role 
  * STORE SECRETS IN A VAULT

* Create Integration Account Setup: -> Integrations -> Manage Integrations 
  * Enable Token-Based Authentication
  * STORE SECRETS IN A VAULT

Once completed, you're ready to test samples from this repo. 