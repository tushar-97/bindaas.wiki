Prior to the release of Bindaas 4.0.0, Bindaas only used API Keys for authentication (other methods had been deprecated). Therefore there was no need to mention the protocol explicitly. With Bindaas 4.0.0 onwards, the user can switch to JSON Web Tokens. The protocol can be configured in the `bindaas.config.json` file.

Any `bindaas.config.json` file from prior releases **WILL NOT BE COMPATIBLE with Bindaas 4.0.0+** Please edit your file to any one of the below sample configurations. Bindaas is configured to use API Keys by default.

## Using JWT as the authentication protocol 

```
{
  "host": "0.0.0.0",
  "port": 9099,
  "protocol": "http",
  "enableAuthentication": true,
  "enableAuthorization": false,
  "enableAudit": true,
  "authenticationProviderClass": "edu.emory.cci.bindaas.security.impl.OAuthProvider",
  "authorizationProviderClass": "edu.emory.cci.bindaas.security_dashboard.service.AuthorizationProviderImpl",
  "authenticationProtocol": "jwt",
  "auditProviderClass": "edu.emory.cci.bindaas.security.impl.DBAuditProvider",
  "proxyUrl": "http://localhost:9099",
  "instanceName": "bindaas"
}
```
If you are using JWTs please ensure that auth0 has been configured properly with Bindaas, the steps of which are outlined in [Configure auth0 with Bindaas](https://github.com/tushar-97/bindaas/wiki/Configure-auth0-with-Bindaas).


## Using API Key as the authentication protocol 

```
{
  "host": "0.0.0.0",
  "port": 9099,
  "protocol": "http",
  "enableAuthentication": true,
  "enableAuthorization": false,
  "enableAudit": true,
  "authenticationProviderClass": "edu.emory.cci.bindaas.security.impl.DBAuthenticationProvider",
  "authorizationProviderClass": "edu.emory.cci.bindaas.security_dashboard.service.AuthorizationProviderImpl",
  "authenticationProtocol": "api_key",
  "auditProviderClass": "edu.emory.cci.bindaas.security.impl.DBAuditProvider",
  "proxyUrl": "http://localhost:9099",
  "instanceName": "bindaas"
}
```

## Design Changes

A new attribute has been added to `edu.emory.cci.bindaas.core.config.BindaasConfiguration`to support multiple authentication protocols - `authenticationProtocol`. The same has been configured as `jwt` or `api_key` in the above sample configurations. For managing/verifying the JWTs a new authentication provider class has been added as `edu.emory.cci.bindaas.security.impl.OAuthProvider`. The following are valid authentication provider - authentication protocol combinations:

|                                                              |       api_key      |         jwt        |
|--------------------------------------------------------------|:------------------:|:------------------:|
| edu.emory.cci.bindaas.security.impl.DBAuthenticationProvider | :heavy_check_mark: |         :x:        |
| edu.emory.cci.bindaas.security.impl.OAuthProvider            |         :x:        | :heavy_check_mark: |

