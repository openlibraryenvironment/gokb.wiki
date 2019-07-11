# Introduction
The REST API has been established for the new [GOKb Client](https://github.com/openlibraryenvironment/gokb-ui)
and covers all needed services to implement this SPA.

# General
* request header should contain `Accept: application/json`
* add `Authorization: Bearer` to the request header with the token from login has to be set to use
the API - except LOGIN/REGISTER
* ![](http://icons.iconarchive.com/icons/oxygen-icons.org/oxygen/32/Actions-dialog-ok-apply-icon.png) marks implemented methods
* ![](http://icons.iconarchive.com/icons/oxygen-icons.org/oxygen/32/Actions-dialog-close-icon.png) marks not yet implemented or wrong implemented methods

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
### Query String Parameters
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
### Query String Parameters
    format=json
![](http://icons.iconarchive.com/icons/oxygen-icons.org/oxygen/32/Actions-dialog-close-icon.png)
We should check, if we could get rid of this parameter simply by using the json header.    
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

