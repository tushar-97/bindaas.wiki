The `trusted-app-client` can be used to manage tokens (both API Keys & JWTs) without administering the admin console. The client supports four operations

1. Authorize new user
2. Revoke user access
3. Issue Short Lived Token
4. List Tokens

## Command Line Options

```
> cd BINDAAS-BINARY-HOME/bin
> java -jar trusted-app-client-0.0.1.jar [options]

 -action <arg>     Action to be performed. Allowed values are :
                   a - authorize new user
                   r - revoke user
                   i - issue short-lived token
                   l - list tokens
 -comments <arg>   comments. Optional
 -expires <arg>    Expiration Date. Must be specified with authorize new
                   user action in mm/dd/yyyy format
 -id <arg>         Application ID
 -lifetime <arg>   lifetime of the short-lived token in seconds.
                   Optional
 -protocol <arg>   Authentication protocol to use (optional). Allowed values are :
                   api_key - use API KEY
                   jwt - use JSON Web Token
 -secret <arg>     Application Secret
 -url <arg>        Base URL of the service
 -username <arg>   Username
```

## Usage
The protocol `api_key` supports all four operations (authorize, revoke, issue, list) whereas the protocol `jwt` only supports two operations (revoke, list). The command line argument `protocol` is optional and has a default value of `api_key`.

### Authorize User

```
java -jar trusted-app-client-0.0.1.jar \
-action a \
-protocol api_key \
-username test-user-1 \
-id demo-id \
-secret demo-secret-key \
-expires 12/31/2060 \
-url http://localhost:9099/trustedApplication
```

### Revoke User
```
java -jar trusted-app-client-0.0.1.jar \
-action r \
-protocol api_key \
-username test-user-1 \
-id demo-id \
-secret demo-secret-key  \
-url http://localhost:9099/trustedApplication
```

### Issue Short Lived Token
```
java -jar trusted-app-client-0.0.1.jar \
-action i \
-protocol api_key \
-username test-user-1 \
-id demo-id \
-secret demo-secret-key \
-lifetime 3600 \
-url http://localhost:9099/trustedApplication
```

### List Tokens
```
java -jar trusted-app-client-0.0.1.jar \
-action l \
-protocol api_key \
-id demo-id \
-secret demo-secret-key \
-url http://localhost:9099/trustedApplication
```