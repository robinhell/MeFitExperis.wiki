# API Documentation
# Controllers
## Exercise
***
### GET /exercises
#### Description
Gets a list of all exercises from the database
#### Authentication
A valid user Bearer token is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 404        | The list returned from the database is empty   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 200        | The call functioned correctly and the list of exercises are returned in the body   |
#### DTOs
Input: none  
Output: [ExerciseReadAllDTO](#exercisereadalldto)
***
### POST /exercises
#### Description
Adds a new exercise to the database
#### Authentication
A valid user Bearer token with either the mefit-contributor or mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 403        | The bearer token passed to the endpoint has insufficient RBAC rights to use the endpoint   |
| 201        | The exercise was created, the location and definition of the new exercise is returned in headers and body    |
#### DTOs
Input: [ExerciseAddDTO](#exerciseadddto)  
Output: [ExerciseReadByIdDTO](#exercisereadbyiddto)
***
### GET /exercises/{exercise_id}
#### Description
Gets a specific exercise by id passed through URL
#### Authentication
A valid user Bearer token is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 404        | The exercise with the specified id does not exist in the database   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 200        | The call functioned correctly and the exercise is returned in the body   |
#### DTOs
Input: none  
Output: [ExerciseReadByIdDTO](#exercisereadbyiddto)
***
### PUT /exercises/{exercise_id}
#### Description
Performs a partial update on the exercise specified in the URL using the JSON in the body. Omitted fields are not updated.
#### Authentication
A valid user Bearer token with either the mefit-contributor if the user is updating a resource owned by token bearer, or a mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 403        | The token passed to the endpoint has insufficient rights to manipulate the resource   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 200        | The call functioned correctly and the exercise was updated, a JSON containing the new definition is returned in the HTTP body   |
#### DTOs
Input: none  
Output: [ExerciseReadByIdDTO](#exercisereadbyiddto)
***
### DELETE /exercises/{exercise_id}
#### Description
Deletes the exercise specified with the id in the URL from the database
#### Authentication
A valid user Bearer token with either the mefit-contributor if the user is deleting a resource owned by token bearer, or a mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 404        | The specified exercise does not exist in the database   |
| 403        | The token passed to the endpoint has insufficient rights to manipulate the resource   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 204        | The call functioned correctly and the exercise was deleted   |
#### DTOs
Input: none  
Output: none
***
## Goal
### GET /goals
#### Description
Gets the currently active goal of the token bearer from the database
#### Authentication
A valid user Bearer token is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 404        | The user has no currently active goal   |
| 200        | The goal was fetched successfully and was return in the body of the HTTP response    |
#### DTOs
Input: none  
Output: [UserProfileGoalDTO](#userprofilegoaldto)
***
### POST /goals
#### Description
Adds a new goal to the database
#### Authentication
A valid user Bearer token is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 201        | The goal was created, the location and definition of the new goal is returned in headers and body    |
#### DTOs
Input: [GoalAddDTO](#goaladddto)  
Output: [UserProfileGoalDTO](#userprofilegoaldto)
***
### GET /goals/completed
#### Description
Gets all completed goals of the token bearer from the database
#### Authentication
A valid user Bearer token is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 404        | The user has no completed goals   |
| 200        | The goals were fetched successfully and was returned as a list in the body of the HTTP response    |
#### DTOs
Input: none  
Output: A list of [UserProfileGoalDTO](#userprofilegoaldto)
***
### DELETE /goals/{goal_id}
#### Description
Deletes the goal specified with the id in the URL from the database
#### Authentication
A valid user Bearer token of the owner of the goal , or a token with the mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 404        | The specified goal does not exist in the database   |
| 403        | The token passed to the endpoint has insufficient rights to manipulate the resource   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 204        | The call functioned correctly and the goal was deleted   |
#### DTOs
Input: none  
Output: none
***
### PATCH /goals/{goal_id}
#### Description
Performs a partial update on the goal specified in the URL using the JSON in the body. Omitted fields are not updated.
#### Authentication
A valid user Bearer token of the owner of the goal , or a token with the mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 403        | The token passed to the endpoint has insufficient rights to manipulate the resource   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 404        | The specified goal does not exist in the database   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 200        | The call functioned correctly and the goal was updated, a JSON containing the new definition is returned in the HTTP body   |
#### DTOs
Input: none  
Output: [UserProfileGoalDTO](#userprofilegoaldto)
***
## Profile
### POST /user
#### Description
Register a new user to the application and creates a profile for them in the database
#### Authentication
No authorization
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 400        | A user with that username or email exists in Keycloak   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 204        | The call functioned correctly and the user was registered   |
#### DTOs
Input: none  
Output: none
***
### POST /login
#### Description
Login endpoint, uses password and username in body to fetch a new bearer token from Keycloak
#### Authentication
No authorization
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 401        | The credentials were invalid   |
| 500        | The token that was returned from Keycloak was null   |
| 200        | The login attempt was successful and a bearer token was returned in the body of the HTTP response   |
#### DTOs
Input: none  
Output: none
***
### GET /login
#### Description
Returns user info from Keycloak and the profile stored in the database if the token bearer
#### Authentication
A valid user Bearer token is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 404        | The profile was not found in the database   |
| 401        | The bearer token was absent of invalid   |
| 200        | The user information was fetched successfully and was returned in the body of the response   |
#### DTOs
Input: none  
Output: [ProfileReadDTO](#profilereaddto)
***
### PUT /user/{user_id}/update_password
#### Description
Updates the password of the user specified in the URL, the id used here is the one used in Keycloak
#### Authentication
A valid user Bearer token is needed in the Authorization header. Users can only update their own password.
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 403        | The user tried to update the password of an account that doesn't match the one in the bearer token  |
| 500        | An error occurred when sending the update password request to Keycloak, check backend logs for more information   |
| 401        | The bearer token was absent of invalid   |
| 204        | The users password was changed successfully   |
#### DTOs
Input: none  
Output: none
***
### DELETE /user/{user_id}
#### Description
Deletes the user specified with the id in the URL from the Keycloak server, and their profile from the database
#### Authentication
A valid user Bearer token of the owner of the user account , or a token with the mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 404        | A profile for the user specified does not exist in the database   |
| 403        | The token passed to the endpoint has insufficient rights to manipulate the resource   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 204        | The call functioned correctly and the user was deleted   |
#### DTOs
Input: none  
Output: none
***
### PATCH /user/{user_id}
#### Description
Performs a partial update on the user account specified in the URL using the JSON in the body. Omitted fields are not updated.
#### Authentication
A valid user Bearer token of the owner of the user account , or a token with the mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 403        | The token passed to the endpoint has insufficient rights to manipulate the resource   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 200        | The call functioned correctly and the user was updated, a JSON containing the new definition is returned in the HTTP body   |
#### DTOs
Input: [ProfileUpdateUserDTO](#profileupdateuserdto)  
Output: [ProfileUpdateUserDTO](#profileupdateuserdto)  
***
## Program
***
### GET /programs
#### Description
Returns a list of all programs in the database
#### Authentication
A valid user Bearer token is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 404        | The list returned from the database was empty   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 200        | The call functioned correctly and a list of all programs is returned in the HTTP body   |
#### DTOs
Input: none  
Output: [ProgramReadAllDTO](#programreadalldto)  
***
### POST /programs
#### Description
Adds a new program to the database
#### Authentication
A valid user Bearer token with either the mefit-contributor or mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 403        | The token passed to the endpoint has insufficient rights to create the resource   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 201        | The program was created, the location and definition of the new goal is returned in headers and body    |
#### DTOs
Input: [ProgramAddDTO](#programadddto)  
Output: [ProgramReadByIdDTO](#programreadbyiddto)  
***
### GET /programs/{program_id}
#### Description
Gets a specific program by id passed through URL
#### Authentication
A valid user Bearer token is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 404        | The program with the specified id does not exist in the database   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 200        | The call functioned correctly and the program is returned in the body   |
#### DTOs
Input: none  
Output: [ProgramReadByIdDTO](#programreadbyiddto)
***
### DELETE /programs/{program_id}
#### Description
Deletes the program specified with the id in the URL from the database
#### Authentication
A valid user Bearer token with either the mefit-contributor if the user is deleting a resource owned by token bearer, or a mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 404        | The specified program does not exist in the database   |
| 403        | The token passed to the endpoint has insufficient rights to manipulate the resource   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 200        | The call functioned correctly and the program was deleted   |
#### DTOs
Input: none  
Output: none
***
### PATCH /programs/{program_id}
#### Description
Performs a partial update on the program specified in the URL using the JSON in the body. Omitted fields are not updated.
#### Authentication
A valid user Bearer token with either the mefit-contributor if the user is updating a resource owned by token bearer, or a mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 403        | The token passed to the endpoint has insufficient rights to manipulate the resource   |
| 404        | No program with the specified id exists in the database   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 200        | The call functioned correctly and the program was updated, a JSON containing the new definition is returned in the HTTP body   |
#### DTOs
Input: none  
Output: [ProgramReadByIdDTO](#programreadbyiddto)
***
### POST /programworkout
#### Description
Adds a workout to a program
#### Authentication
A valid user Bearer token with either the mefit-contributor or mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 403        | The token passed to the endpoint has insufficient rights to create the resource   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 200        | The workout was added to the program    |
#### DTOs
Input: [ProgramWorkoutAddDTO](#programworkoutadddto)  
Output: none  
***
### DELETE /programworkout
#### Description
Removes a workout from a program, ids of both are specified in the URL, first program id and then workout id 
#### Authentication
A valid user Bearer token with either the mefit-contributor or mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 403        | The token passed to the endpoint has insufficient rights to create the resource   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 200        | The workout was removed from the program    |
#### DTOs
Input: none  
Output: none  
***
## Workout
### GET /workouts
#### Description
Gets a list of all workouts from the database
#### Authentication
A valid user Bearer token is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 404        | The list returned from the database is empty   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 200        | The call functioned correctly and the list of programs are returned in the body   |
#### DTOs
Input: none  
Output: a list of [WorkoutDetailsDTO](#workoutdetailsdto)
***
### POST /workouts
#### Description
Adds a new workout to the database
#### Authentication
A valid user Bearer token with either the mefit-contributor or mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 403        | The bearer token passed to the endpoint has insufficient RBAC rights to use the endpoint   |
| 201        | The workout was created, the location and definition of the new workout is returned in headers and body    |
#### DTOs
Input: [AddWorkoutDTO](#addworkoutdto)  
Output: [WorkoutDetailsDTO](#workoutdetailsdto)
***
### GET /workouts/{workout_id}
#### Description
Gets a specific workout by id passed through URL
#### Authentication
A valid user Bearer token is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 404        | The workout with the specified id does not exist in the database   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 200        | The call functioned correctly and the workout is returned in the body   |
#### DTOs
Input: none  
Output: [WorkoutDetailsDTO](#workoutdetailsdto)
***
### DELETE /workouts/{workout_id}
#### Description
Deletes the workout specified with the id in the URL from the database
#### Authentication
A valid user Bearer token with either the mefit-contributor if the user is deleting a resource owned by token bearer, or a mefit-admin role is needed in the Authorization header
#### Return codes
| HTTP Code | Cause |
| ---------- | ----- |
| 404        | The specified workout does not exist in the database   |
| 403        | The token passed to the endpoint has insufficient rights to manipulate the resource   |
| 401        | The bearer token passed to the endpoint is invalid or absent   |
| 500        | An error occurred when communicating with the database, check backend logs for more information   |
| 200        | The call functioned correctly and the workout was deleted   |
#### DTOs
Input: none  
Output: none
***
# DTOs
***
## Exercise
***
### ExerciseAddDTO
#### Description
Used to pass values needed to add an exercise to the database
#### Structure
```json
{
  "name": "string",
  "description": "string",
  "targetMuscleGroup": "string",
  "image": "string",
  "vidLink": "string"
}
```
***
### ExerciseReadAllDTO
#### Description
Used to fetch a list of all exercises in the database
#### Structure
```json
[
  {
    "exerciseId": 0,
    "name": "string",
    "image": "string",
    "targetMuscleGroup": "string"
  }
]
```
***
### ExerciseReadByIdDTO
#### Description
Used to fetch a specific exercise from the database
#### Structure
```json
{
 "exerciseId": 0,
 "name": "string",
 "description": "string",
 "targetMuscleGroup": "string",
 "image": "string",
 "vidLink": "string"
}
```
***
### ExerciseUpdateDTO
#### Description
Used to update a specific exercise in the database
#### Structure
```json
{
  "exerciseId": 0,
  "name": "string",
  "description": "string",
  "targetMuscleGroup": "string",
  "image": "string",
  "vidLink": "string"
}
```
***
## Goal
***
### GoalAddDTO
#### Description
Used to pass values needed to add a new goal to the database
#### Structure
```json
{
  "startDate": "2021-09-23T14:28:08.278Z",
  "endDate": "2021-09-23T14:28:08.278Z",
  "completed": true,
  "programId": 0,
  "profileId": 0,
  "goalWorkouts": [
    {
      "workoutId": 0,
      "complete": true
    }
  ]
}
```
***
### GoalUpdateDTO
#### Description
Used to update a specific exercise in the goal
#### Structure
```json
{
  "endDate": "2021-09-23T14:29:38.189Z",
  "completed": true,
  "programId": 0,
  "profileId": 0,
  "goalWorkouts": [
    {
      "workoutId": 0,
      "complete": true
    }
  ]
}
```
***
### UserProfileGoalDTO
#### Description
Used to fetch goal data for the users goal page
#### Structure
```json
[
    {
        "goalId": 0,
        "startDate": "2021-09-23T00:00:00",
        "endDate": "2021-09-30T00:00:00",
        "completed": false,
        "profileId": 0,
        "programId": 0,
        "goalWorkouts": [
            {
                "workoutId": 0,
                "complete": false
            }
        ]
    }
]
```
***
## Profile
***
### ProfileAddDTO
#### Description
Used to pass values needed to register a new user to application
#### Structure
```json
{
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "username": "string",
  "password": "string"
}
```
***
### ProfileChangePasswordDTO
#### Description
Used to pass values needed to change the password of a user
#### Structure
```json
{
  "username": "string",
  "password": "string",
  "newPassword": "string"
}
```
***
### ProfileLoginDTO
#### Description
Used to pass values needed to log in a user
#### Structure
```json
{
  "username": "string",
  "password": "string"
}
```
***
### ProfileReadDTO
#### Description
Used to fetch the user data related to a users profile
#### Structure
```json
[
  {
    "profileId": "string",
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "username": "string",
    "fullName": "string",
    "token": "string",
    "weight": 0,
    "height": 0,
    "medicalConditions": "string",
    "disabilities": "string",
    "fitnessEvaluation": 0,
    "goals": [
      0
    ]
  }
]
```
***
### ProfileUpdateUserDTO
#### Description
Used to pass values needed to update a users profile
#### Structure
```json
{
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "fullName": "string",
  "emailVerified": "string",
  "weight": 0,
  "height": 0,
  "medicalConditions": "string",
  "disabilities": "string",
  "fitnessEvaluation": 0
}
```
***
## Program
***
### ProgramAddDTO
#### Description
Used to pass values needed to create a new program
#### Structure
```json
{
  "name": "string",
  "category": "string",
  "programLevel": 0
}
```
***
### ProgramReadAllDTO
#### Description
Used to fetch a list of all programs in the database
#### Structure
```json
[
  {
    "programId": 0,
    "name": "string",
    "category": "string",
    "programLevel": "string"
  }
]
```
***
### ProgramReadByIdDTO
#### Description
Used to fetch a specific program from the database
#### Structure
```json
{
  "programId": 0,
  "name": "string",
  "category": "string",
  "programLevel": 0,
  "programWorkouts": [
    {
      "programId": 0,
      "workoutId": 0,
      "workout": {
        "workoutId": 0,
        "name": "string",
        "type": "string"
      }
    }
  ]
}
```
***
### ProgramWorkoutAddDTO
#### Description
Used to pass values needed to add a workout to a program
#### Structure
```json
{
  "programId": 0,
  "workoutId": 0
}
```
***
## Workout
***
### AddWorkoutDTO
#### Description
Used to pass values needed to add a new workout to the database
#### Structure
```json
{
  "name": "string",
  "type": "string",
  "workoutLevel": 0,
  "numberOfSets": [
    {
      "exerciseRepititions": 0,
      "exerciseId": 0,
      "workoutId": 0
    }
  ],
  "programWorkouts": [
    {
      "programId": 0,
      "workoutId": 0
    }
  ]
}
```
***
### WorkoutDetailsDTO
#### Description
Used to fetch a specific workout from the database
#### Structure
```json
{
    "workoutId": 0,
    "name": "",
    "type": "",
    "workoutLevel": 0,
    "workoutSets": [
        {
            "exercise": {
                "exerciseId": 0,
                "name": "",
                "description": "",
                "targetMuscleGroup": "",
                "image": "",
                "vidLink": ""
            },
            "exerciseRepititions": 0
        }
    ],
    "programWorkouts": [
        {
            "programId": 0,
            "name": ""
        }
    ]
}
```
***
### PatchWorkoutDTO
#### Description
Used to pass values needed to update workout
#### Structure
```json
{
  "name": "string",
  "type": "string",
  "numberOfSets": [
    {
      "exerciseRepititions": 0,
      "exerciseId": 0
    }
  ]
}
```
***