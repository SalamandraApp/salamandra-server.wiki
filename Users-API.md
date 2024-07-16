## Overview
- [Get user](#get-usersuser_id)
- [Search User](#get-usersusername)
- [Create User](#post-users)

## Detailed Endpoints

#### GET /users/{user_id}
_(Authenticated)_ Return user with corresponding id
- Path Parameters
	- `user_id` UUID format
- Response
	- Success
		- 200 OK
		- `application/json` [User](#user)
	- Errors
		- 400 BAD REQUEST
		- 404 NOT FOUND
		- 500 INTERNAL SERVER ERROR


#### GET /users?username=
_(Authenticated)_ Return list of condensed user information given search the term
- Query Parameters
	- `username` username of the user to search for
- Response
	- Success
		- 200 OK
		- `application/json` List[[UserInfo](#userinfo)]
	- Errors
		- 400 BAD REQUEST
		- 500 INTERNAL SERVER ERROR
	

#### POST /users
_(Authenticated)_ Create a new user in the system using the information provided. Note: The user must have been previously registered in authentication service
- Body Parameters
	- `CreateUserRequest` [CreateUserRequest](#createuserrequest)
- Response
	- Success
		- 201 CREATED
		- `application/json` [User](#user)
	- Error
		- 400 BAD REQUEST
		- 401 UNAUTHORIZED
		- 403 FORBIDDEN
		- 500 INTERNAL SERVER ERROR 


### Definitions
#### User
```json
{
  "id": "string (UUID format)",
  "username": "string",
  "display_name": "string",
  "date_joined": "string (YYYY-MM-DD format)",
  "date_of_birth": "string (YYYY-MM-DD format) or null",
  "height": "integer or null",
  "weight": "number (float) or null",
  "gender": "integer or null",
  "fitness_goal": "integer or null",
  "fitness_level": "integer or null"
}
```
#### UserInfo
```json
{
  "id": "string (UUID format)",
  "username": "string",
  "display_name": "string",
}
```
#### CreateUserRequest
```json
{
  "uuid": "string (UUID format)",
  "username": "string",
  "date_joined": "string (YYYY-MM-DD format)"
}