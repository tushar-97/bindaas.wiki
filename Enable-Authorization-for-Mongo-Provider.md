The token used for authentication when running queries has a role attribute which is used for authorization. At the moment only auth0 based login returns access tokens with a role attribute. To enable authorization , the user needs to specify the collection to be used to look up the scopes of the user. Furthermore the collection must be in the following format (the name of the collection can be anything):

```
> db.authorizationRules.find()
{"projectName" : "sepsis-all", "roles" : "admin,dev,user" }
{"projectName" : "sepsis-admin", "roles" : "admin" }

```

Additionally the collection which is being queried must have the `project` attribute. For example
```
> db.patientData.find()
{"patientId" : "EH101", "name" : "John Doe", "project" : "sepsis-all"}
{"patientId" : "EH102", "name" : "Joe Shmoe", "project" : "sepsis-admin"}
```

Authorization can be toggled from the data provider's configuration. As an example the user should enter `authorizationRules` as the `Authorization Rules Collection Name` when creating a new provider. An empty string will mean that authorization has not been enabled. Projects prior to Bindaas 4.0.0 will have authorization disabled by default.  

![mongo-authorization](https://user-images.githubusercontent.com/19520011/63184760-b9a7cf80-c075-11e9-9ca2-ec2c13dc6e75.png)