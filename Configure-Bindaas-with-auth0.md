1. Sign up on auth0 and create a new account. You will be prompted to setup a tenant domain. For example we have set the tenant as `bindaas-demo` below which gives us the domain as `bindaas-demo.auth0.com`.
// add picture
2. Auth0 supports multiple identity providers. The following steps are for signing in via Google. Other providers can be configured in a similar manner.
3. Go to Google's [API Console](https://console.developers.google.com) and from the top left corner create a new project. After creating the project click on OAuth consent screen and specify an application name. In the authorized domains section add `auth0.com`. Other fields can be filled as per your preference.
//add picture
4. Then select credentials from the left hand menu, click on New Credentials, then select `OAuth client ID`. Select application type as `Web Application` and give it a name.
5. In the authorized java script origins section, add `http://<BINDAAS_DOMAIN>`. For example if you are running bindaas locally add `http://localhost:8080`
6. In the authorized redirect URIs section, add `https://<AUTH0_DOMAIN>/login/callback`. Using the domain from step 1, we add the uri as `https://bindaas-demo.auth0.com/login/callback`.
// add picture
7. Now go to the auth0 dashboard and then Connections -> Social -> Google. Update client id and secret as per the credentials created in step 6. Click on TRY to test your connection.
// add picture.
8. From the auth0 dashboard, select Applications -> Create Application. Enter the application name and set type as `Single Page Web Applications`.
9. Now click on Settings Tab and add the following urls:  
Allowed Callback URLs: `http://<BINDAAS_DOMAIN>`  
Allowed Web Origins: `http://<BINDAAS_DOMAIN>`  
Allowed Logout URLs: `http://<BINDAAS_DOMAIN>/dashboard/`  
If you are running locally then the <BINDAAS_DOMAIN> is `localhost:8080`.
// add picture
10. Now go to the Connections tab and ensure that Google Sign In is toggled on.
11. Now from the auth0 dashboard, select APIs -> Create API. Give an appropriate name and set the identifier as `http://bindaas.com`. The identifier can be any string but a URL is recommended.
12. The token expiration time can be set from Settings -> Token Settings -> Token Expiration (Seconds). You can also enable Role Based Access Control from Settings -> RBAC Settings -> Enable RBAC.
// add picture 

