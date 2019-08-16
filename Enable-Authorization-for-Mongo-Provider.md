The token used for authentication when running queries has a role attribute which is used for authorization. At the moment only auth0 based login returns access tokens with a role attribute. To enable authorization , the user needs to specify the collection to be used to look up the scopes of the user. Furthermore the collection must be in the following format:

```
> db.authorizationRoles.find()
{"project":"user"}
```

Additionally the collection which is being queried must have the `project` attribute. For example
```
> db.patientData.find()
{"name":"sds","project":"sepsis-all"}
```

From the above example enter `authorizationRoles` as the `<<>>` when creating a new provider. An empty string means that authorization has not been enabled.

//add picture
