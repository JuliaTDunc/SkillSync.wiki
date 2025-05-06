## Users
### POST /users/signup
_Registers a new user, job seekers and employers._
* RES 201 - Success Created
```json
{
  "message": "User registered successfully",
  "userId": "userId"
}
```
* RES 400 - Bad Request
``` json
{
  "error": "Email already exists"
}
```
***

### POST /users/login
_Logs in an existing user._
* RES 200 - Success OK
```json
{
  "message": "Login successful",
  "token": "authToken"
}
```
* RES 401 - Unauthorized 
```json
{
  "error": "Invalid credentials"
}
```
***
### GET /users/profile
_Retrieves the profile information of the authenticated user, job seekers and employers._
* RES 200 - Success OK
```json
{
  "userId": "userId",
  "userType": "seeker",
  "email": "example@email.com",
  "name": "User Name",
}
```
* RES 401 - Unauthorized
```json
{
  "error": "Unauthorized"
}
```
***
## Jobs
### POST /jobs
***
### GET /jobs
***
### GET /jobs/:id
***
## Applications

### POST /applications/:jobId
***
### GET /applications/:jobId