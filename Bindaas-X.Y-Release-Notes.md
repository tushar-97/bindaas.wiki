With the release of Bindaas X.Y, we are introducing a new set of authentication/authorization mechanisms for improved security and scalability. These features are built on top of a new authentication protocol - JSON Web Tokens (JWTs) as compared to the existing protocol of API Keys. These features are entirely backward compatible and can be turned off by changing the authentication protocol.

[Get Bindaas X.Y](https://github.com/sharmalab/bindaas/releases)

## What's New in Release X.Y

### 1. Using JSON Web Tokens for authentication
The user can now switch between authentication protocols - JWTs and API Keys. All of the new features of this release are only available with the JWT protocol at the moment . The protocol can be configured in `bindaas.config.json` file. For more details please check [Configure Bindaas' Authentication Protocol](https://github.com/tushar-97/bindaas/wiki/Configure-Bindaas'-Authentication-Protocol)

### 2. Using auth0 for authentication
- separate page to explain how to configure auth0
-

### 3. Authorization check for Mongo queries
- explain here
-
### 4. Role based view of web console
- explain here
-

### 5. Trusted App Client
- explain here
-