# GENERAL
* Request Header should contain `Accept: application/json`
* `Authorization: Bearer` with the token from login has to be set to use the API.
* ![](http://icons.iconarchive.com/icons/oxygen-icons.org/oxygen/32/Actions-dialog-ok-apply-icon.png) marks implemented methods.
* ![](http://icons.iconarchive.com/icons/oxygen-icons.org/oxygen/32/Actions-dialog-close-icon.png) marks not yet implemented or wrong implemented methods.

# LOGIN ![](http://icons.iconarchive.com/icons/oxygen-icons.org/oxygen/32/Actions-dialog-ok-apply-icon.png)
## Request 
POST ./rest/login
### Request Payload:
    {
      "username": "?",
      "password": "?"
    }
## Response
    {
      "username":"?",
      "roles":[?],
      "token_type":"Bearer",
      "access_token": "?"
    }

# REFRESH TOKEN

# LOGOUT
GET ./logoff  
![](http://icons.iconarchive.com/icons/oxygen-icons.org/oxygen/32/Actions-dialog-close-icon.png)Should also be a POST, not a GET.
## Response
No Response, instead we get redirected to /.

# REGISTER ![](http://icons.iconarchive.com/icons/oxygen-icons.org/oxygen/32/Actions-dialog-close-icon.png)

# Load Profile
GET ./home/profile
Query String Parameters: format: json
## Response
    {
      "id": ?,
      "username": "?",
      "displayName": "?",
      "email": "?",
      "curatoryGroups": [
         {
           "name": "?",
           "id": ?,
           "uuid": "?"
         }, ...
      ]
    }

