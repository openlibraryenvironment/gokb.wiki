# Introduction
The REST API is implemented for the new [GOKb Client](https://github.com/openlibraryenvironment/gokb-ui)
and covers all needed services to implement the Application as a Single Page Application (SPA).

# General
* request header should contain `Accept: application/json`
* add `Authorization: Bearer` to the request header with the token from login has to be set to use
the API - except LOGIN/REGISTER
* use status code 200 to mark that the operation has been successful,
  400 to mark a bad request, 401 for authorization failure
* use method GET to request a resource, POST to create a resource, 
  PUT/PATCH to update a resource and DELETE to delete a resource
implemented methods

<!--------------------------------------------------------------------------------------------------------------------->
# LOGIN
## Request 
    POST ./rest/login
### Request Payload
````sear
{
  "username": "?",
  "password": "?"
}
````
## Response
````
Status Code: 200
{
  "username": "?",
  "expires_in": 3600,
  "roles":["?"],
  "token_type":"Bearer",
  "access_token": "?",
  "refresh_token": "?"
}
````
````
Status Code: 401  
-
````
# Refresh
## Request 
````
POST ./oauth/access_token
````

### Query String Parameters
````
grant_type=refresh_token
refresh_token="?"
````

## Response
see LOGIN

<!--------------------------------------------------------------------------------------------------------------------->  
# Load Profile
## Request 
````
GET ./rest/profile
````
### Header Settings
````
accept : application/json
authorization : Bearer <valid_access_token>
````

## Response
````
Status Code: 200
{
  "id": ?,
  "email": "?",
  "curatoryGroups": [
     {
       "name": "?",
       "id": ?,
       "uuid": "?"
     }, ...
  ]
}
````

# Update Profile
## Request 
````
PUT ./home/profile/<id>
````
### Query String Parameters
````
format=json
````
### Request Payload
````
{
  "email": "?",
  "curatoryGroups": [
     {
       "id": ?
     }, ...
  ]
}
````
## Response
````
Status Code: 200
````
<!--------------------------------------------------------------------------------------------------------------------->
# Load User
## Request 
````
GET ./rest/users/<id>
````
## Response
````
Status Code: 200
{
}
````
# Create User
## Request 
````
POST ./rest/users
````
### Request Payload
````
````
## Response
````
Status Code: 201
Location: ./rest/users/<id>
````
# Update User 
## Request 
````
PUT ./rest/users/<id>
````
### Request Payload
````
````
## Response
````
Status Code: 200
````

<!--------------------------------------------------------------------------------------------------------------------->
# Load Package
## Request 
````
GET ./rest/packages/<id>
````
## Response
````
Status Code: 200
````
# Create Package
## Request 
````
POST ./rest/packages
````
### Request Payload
````
````
## Response
````
Status Code: 201
Location: ./rest/packages/<id>
````
# Update Package
## Request 
````
PUT ./rest/packages/<id>
````
### Request Payload
````
````
## Response
````
Status Code: 200
````
<!--------------------------------------------------------------------------------------------------------------------->

<!--------------------------------------------------------------------------------------------------------------------->
# Load Identifier
## Request 
````
GET ./rest/identifiers/<id>
````
## Response
````
Status Code: 200
````
# Create Identifier
## Request 
````
POST ./rest/identifiers
````
### Request Payload
````
````
## Response
````
Status Code: 201
Location: ./rest/identifiers/<id>
````
# Update Identifier
## Request 
````
PUT ./rest/identifiers/<id>
````
### Request Payload
````
````
## Response
````
Status Code: 200
````
<!--------------------------------------------------------------------------------------------------------------------->

Provider
Platform
Title
Package
TitleInstancePackagePlatform (TIPP)
Review
Curatory Group