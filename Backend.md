### Setting up Postman 

To test the backend APIs, you'll need to authenticate with the government's keycloak server. In order to do so:
1. Under Authorization, tab select the `OAuth 2.0` type
2. Click on `Get New Access Token`
3. Fill up the fields as follow
  - __Grant Type__: Authorization Code
  - __Callback URL__: https://localhost:3000
  - __Auth URL__: https://sso-dev.ised-isde.canada.ca/auth/realms/individual/protocol/openid-connect/auth
  - __Access Token URL__: https://sso-dev.ised-isde.canada.ca/auth/realms/individual/protocol/openid-connect/token
  - __Client ID__: upskill-client
  - __Client Secret__: (the same secret in your backend .env file)
  - __Scope__: openid email
  - __Client Authentication__: Send as Basic Auth header
4. Click on _Request Token_ and login via your government credentials