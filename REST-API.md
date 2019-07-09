# LOGIN
## Request 
POST ./rest/login
### Request Payload:
`{
  "username": "?",
  "password": "?"
}`
## Response
{
  "username":"?",
  "roles":[?],
  "token_type":"Bearer",
  "access_token": "?"
}

# REFRESH TOKEN

# LOGOFF
url logoff

# REGISTER

# PROFILE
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