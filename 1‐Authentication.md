We are using bearer token for authentication. The token must be included in the header of every request Please use Login method with your user credential for getting token.

# Login Example
``` js
var _actionFields = new ActionFields
{
   Token = "",
   ServerAddress = "yourServerAddress"
};

var loginRequest = new LoginRequest
{
   Agency = "agencyCode",
   User = "username",
   Password = "password"
};

var loginResponse = await AuthenticationAction.Login(loginRequest,_actionFields);



```





