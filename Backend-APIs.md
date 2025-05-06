## Users
### POST /users/signup
_Registers a new user, job seekers and employers_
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
***
### GET /users/profile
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