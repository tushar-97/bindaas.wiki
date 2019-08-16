auth0 is an Authentication as a Service platform that can be configured to be used with Bindaas. It enables users to login via any of the supported identity providers (Google, GitHub etc) and removes the need to implement the different logic for each of these providers, server side. This also decouples the process of generating tokens from Bindaas. You could add the auth0 login to any service running on top of Bindaas and use the token generated after logging in to execute Bindaas endpoints. It also allows us to enable Role Based Access Control. The following are end to end steps to add sign in via Google. Other identity providers can be configured in a similar manner.

## Creating a new auth0 account
1. Sign up on [auth0](https://auth0.com/) and create a new account. You will be prompted to setup a tenant domain. For example we have set the tenant as `bindaas-demo` below which gives us the domain as `bindaas-demo.auth0.com`.  

![auth0-tenant](https://user-images.githubusercontent.com/19520011/63169504-991b4d80-c054-11e9-9efa-6ba42dfdfda9.jpg)

## Setting up Google Sign In

1. Go to Google's [API Console](https://console.developers.google.com) and from the top left corner create a new project. After creating the project click on OAuth consent screen and specify an application name. In the authorized domains section add `auth0.com`. Other fields (optional) can be filled as per your preference.  

![google-oauth-screen](https://user-images.githubusercontent.com/19520011/63169532-aa645a00-c054-11e9-89cd-28659bd2d18c.jpg)

2. Then select credentials from the left hand menu, click on New Credentials. Select `OAuth client ID` and application type as `Web Application`. Give an appropriate name.
3. In the authorized java script origins section, add `http://<BINDAAS_DOMAIN>`. For example if you are running bindaas locally add `http://localhost:8080`
4. In the authorized redirect URIs section, add `https://<AUTH0_DOMAIN>/login/callback`. Using the domain from above, we add the uri as `https://bindaas-demo.auth0.com/login/callback`.  

![google-credentials](https://user-images.githubusercontent.com/19520011/63169552-b4865880-c054-11e9-938b-4eb572a75492.jpg)


## Setting up auth0

1. go to the auth0 dashboard and then Connections -> Social -> Google. Update client id and secret as per the credentials created in the previous section. Click on TRY to test your connection.  

![google-provider](https://user-images.githubusercontent.com/19520011/63171067-66735400-c058-11e9-90e4-727ae7c34a87.jpg)

2. From the auth0 dashboard, select Applications -> Create Application. Enter the application name and set type as `Single Page Web Applications`.
3. Now click on Settings Tab and add the following urls:  
Allowed Callback URLs: `http://<BINDAAS_DOMAIN>`  
Allowed Web Origins: `http://<BINDAAS_DOMAIN>`  
Allowed Logout URLs: `http://<BINDAAS_DOMAIN>/dashboard/`  
If you are running locally then the <BINDAAS_DOMAIN> is `localhost:8080`.  

![auth0-application](https://user-images.githubusercontent.com/19520011/63171104-7e4ad800-c058-11e9-98de-bd2de834f00d.jpg)

4. Now go to the Connections tab and ensure that Google Sign In is toggled on.
5. Now from the auth0 dashboard, select APIs -> Create API. Give an appropriate name and set the identifier as `http://bindaas.com`. The identifier can be any string but a URL is recommended.
6. The token expiration time can be set from Settings -> Token Settings -> Token Expiration.  

![api-token-settings](https://user-images.githubusercontent.com/19520011/63171144-91f63e80-c058-11e9-945f-bc64f0426292.jpg)


## Enabling Role Based Access Control
1. To enable RBAC, select the API created in the previous section and then Settings -> RBAC Settings -> Enable RBAC.
2. Now from the auth0 dashboard, select Rules -> Create Rule. Rules are code snippets that run after authentication which can be used to modify the access tokens. Following is a sample rule to add a role to the token based on the email id used for logging in. 
```
function (user, context, callback) {
  user.app_metadata = user.app_metadata || {};

 // replace with custom logic below
  var addRolesToUser = function(user, cb) {
    var adminEmails = ['tushar1997@gmail.com','kk.pradeeban@gmail.com'];
    if (adminEmails.includes(user.email)) {
      cb(null, 'admin');
    } else {
      cb(null, 'user');
    }
  };

  addRolesToUser(user, function(err, roles) {
    if (err) {
      callback(err);
    } else {
      // compulsory to add namespace for custom claim
      const namespace = 'https://bindaas.com/';
      user.app_metadata.roles = roles;
      auth0.users.updateAppMetadata(user.user_id, user.app_metadata)
        .then(function(){
          context.idToken[namespace+'role'] = user.app_metadata.roles;
          callback(null, user, context);
        })
        .catch(function(err){
          callback(err);
        });
    }
  });
}
```

## Configuring auth0 with bindaas

1. Note down the domain name. From the above example it is `bindaas-demo.auth0.com`.
2. Note down the client id of the application you have created.
3. Note down the audience/identifier of the api you have created. From the above example it is `http://bindaas.com`.
4. Update these values in the `bindaas.auth0.properties` file as:
```
auth0.clientId=wGOmDFTldymcMFjiVVnEkAMbxj1Rd9E9
auth0.audience=http://bindaas.com
auth0.domain=bindaas-demo.auth0.com
```
5. Ensure that you are using `jwt` as the authentication protocol in `bindaas.config.json`.
```
"authenticationProviderClass": "edu.emory.cci.bindaas.security.impl.OAuthProvider",
"authenticationProtocol": "jwt",
```
NOTE: A properties file is created with default values when Bindaas starts up. To use a different configuration, create a new file (overwrite if one exists) with the same format as above and add your own values.  