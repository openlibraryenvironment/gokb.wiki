# GENERAL
* Authorization: Bearer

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
         }
      ]
    }

