Bindaas X.Y is a Bindaas major release. With this release we are introducing a new set of authentication/authorization mechanisms for improved security and scalability. These features are built on top of a new authentication protocol - JSON Web Tokens (JWTs) as compared to the existing protocol of API Keys. These features are entirely backward compatible and can be turned off by changing the authentication protocol.

[Access the Release: Binary and the source code archives](https://github.com/sharmalab/bindaas/releases)

## What's New in Release X.Y

### 1. Using JSON Web Tokens for authentication
The user can now switch between authentication protocols - JWT and API Key. All of the new features in this release are only available with the JWT protocol at the moment . For more details please check [Configure Bindaas' Authentication Protocol](https://github.com/tushar-97/bindaas/wiki/Configure-Bindaas'-Authentication-Protocol)

### 2. Using auth0 as an authentication provider
Bindaas can now be configured to use an external authentication provider - auth0. To know more about its advantages and steps to configure the same please check [Configure auth0 with Bindaas](https://github.com/tushar-97/bindaas/wiki/Configure-auth0-with-Bindaas)

### 3. Authorization check for Mongo queries
- explain here
-
### 4. Role based view of web console
- explain here
-

### 5. Trusted App Client
- explain here
-