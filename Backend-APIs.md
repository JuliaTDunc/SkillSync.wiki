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
  "skills": [
      { "id": "skillId", "name": "skillName", "years_experience": "integer" },
      { "id": "skillId", "name": "skillName", "years_experience": null }
    ],
}
```
* RES 401 - Unauthorized
```json
{
  "error": "Unauthorized"
}
```
### GET /users/applications
_Returns all active applications of the authenticated user, job seekers only._
* RES 200 - Success OK
```json
[
    {
      "id": "applicationId1",
      "job_id": "jobId",
      "seeker_id": "userId",
      "apply_date": "YYYY-MM-DDTHH:MM:SS.SSSZ",
      "job": {
        "id": "jobId",
        "title": "Job Title",
      }
    },
    {
      "id": "applicationId",
      "job_id": "jobId",
      "seeker_id": "userId",
      "apply_date": "YYYY-MM-DDTHH:MM:SS.SSSZ",
      "job": {
        "id": "jobId",
        "title": "Job Title",
      }
    }
  ]
```
* RES 401 - Unauthorized
```json
{
"error" : "Unauthorized"
}
```
* RES 403 - Forbidden
```json
{
"error": "Only job seekers can access their applications."
}
```
***
## Jobs
### POST /jobs
_Creates a new job posting, employers only._
* RES 201 - Success Created
```json
{
"message": "Job posted successfully",
  "jobId": "jobId"
}
```
* RES 401 - Unauthorized
```json
"error": "Unauthorized"
```
* RES 400 - Bad Request
```json
{
  "error": "Validation error",
  "details": {
    "title": "Title is required",
    "description": "Description must be at least 50 characters",
    "location": "Location cannot be empty",
    "skills": "Skills cannot be empty"
  }
}
```
***
### GET /jobs
_Receives a list of all job postings with query parameters, job seekers only._
* RES 200 - Success OK
```json
[
 {
  "jobId": "jobId",
  "title": "jobTitle",
  "description": "jobDescription",
  "location": "jobLocation",
  "skills": [
      { "id": "skillId", "name": "skillName", "years_experience": "integer" },
      { "id": "skillId", "name": "skillName", "years_experience": null }
    ],
 },
 {
  "jobId": "jobId",
  "title": "jobTitle",
  "description": "jobDescription",
  "location": "jobLocation",
  "skills": [
      { "id": "skillId", "name": "skillName", "years_experience": "integer" },
      { "id": "skillId", "name": "skillName", "years_experience": null }
    ],
 }
]
```
* RES 401 - Unauthorized
```json
"error": "Unauthorized"
```
***
### GET /jobs/:id
_Retrieves details for a specific job posting._
RES 200 - Success OK
```json
{
  "jobId": "jobId",
  "title": "jobTitle",
  "description": "jobDescription",
  "location": "jobLocation",
  "skills": [
       { "id": "skillId", "name": "skillName", "years_experience": "integer" },
       { "id": "skillId", "name": "skillName", "years_experience": null }
    ],
}
```
* RES 404 - Error Not Found
```json
{
 "error": "Job not found"
}
```
* RES 401 - Unauthorized
```json
{
 "error": "Unauthorized"
}
```
***
***
## Skills
### POST /skills
_Creates a new skill._
* RES 201 - Success Created
```json
{
 "id": "skillId",
 "name": "skillName"
}
```
* RES 409 - Conflict Error
```json
{
 "error": "Skill already exists"
}
```
* RES 400 - Bad Request
```json
{
 "error": "Validation error",
 "details" : {
      "name": "Skill name is required"
   } 
}
```
### GET /skills
_Retrieves all skills._
* RES 200 - OK
```json
{
 [
    {
      "id": "skillId",
      "name": "skillName"
    },
    {
      "id": "skillId",
      "name": "skillName"
    },
  ]
}
```
### DELETE /skills/:skillId
_Deletes an existing skill._
* RES 200 - Success OK
```json
{
 "message": "Skill deleted successfully"
}
```
* RES 401 - Unauthorized
```json
{
 "error": "Unauthorized"
}
```
* RES 404 - Not Found
```json
  {
    "error": "Skill not found"
  }
```
***
## Applications

### POST /applications/:jobId
_Creates a new job application, job seekers only._
* RES 201 - Created
```json
 {
  "message": "Application submitted",
  "applicationId": "applicationId"
 }
```
* RES 401 - Unauthorized
```json
 {
  "error": "Unauthorized"
 }
```
* RES 409 - Error Conflict
```json
 {
  "error": "You have already applied for this job"
 }
```
***
### GET /applications/:jobId
_Retrieves all applications for a job posting, employers only._
* RES 200 - Success OK
```json
{
 "id": "applicationId",
 "job_id": "jobId",
 "seeker_id": "userId",
 "apply_date": "YYYY-MM-DDTHH:MM:SS.SSSZ",
 "coverLetter": "string or null",
 "resumeUrl": "string or null",
 "job": {
    "id": "jobId",
    "title": "Job Title",
    "description": "jobDescription",
    "location": "jobLocation",
    "skills": [
      { "id": "skillId", "name": "Skill Name", "years_experience": 
       "integer"
      }
    ]
  }
}
```
* RES 401 - Unauthorized
```json
{
 "error": "Unauthorized"
}
```
* RES 404 - Not Found
```json
{
 "error": "Application not found"
}
```