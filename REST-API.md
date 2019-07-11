# GENERAL
* Request Header should contain `Accept: application/json`
* `Authorization: Bearer` with the token from login has to be set to use the API - except register/login.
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
    Status Code: 200
  
    {
      "username": "?",
      "expires_in": 3600,
      "roles":["?"],
      "token_type":"Bearer",
      "access_token": "?",
      "refresh_token": "?"
    }

    Status Code: 401  

    -

# REFRESH TOKEN ![](http://icons.iconarchive.com/icons/oxygen-icons.org/oxygen/32/Actions-dialog-ok-apply-icon.png)
## Request 
    POST ./oauth/access_token
### Query String Parameters:
    grant_type=refresh_token
    refresh_token="?"
## Response
see LOGIN
  
# LOGOUT
## Request 
    GET ./logoff  
![](http://icons.iconarchive.com/icons/oxygen-icons.org/oxygen/32/Actions-dialog-close-icon.png) should be a POST, not a GET.
## Response
![](http://icons.iconarchive.com/icons/oxygen-icons.org/oxygen/32/Actions-dialog-close-icon.png) No Response, instead we get redirected to /.

# REGISTER ![](http://icons.iconarchive.com/icons/oxygen-icons.org/oxygen/32/Actions-dialog-close-icon.png)
## Request
    {
      "username": "?",
      "email":"?",
      "password":"?",
      "password2":"?"
    }
## Response
    Status Code: 200
  
    Status Code: 400
  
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

