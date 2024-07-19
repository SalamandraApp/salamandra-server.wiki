## Overview
- [Get user](#get-usersuser_id)
- [Search users](#get-usersusername)
- [Create user](#post-users)

## Detailed Endpoints

#### GET /users/{user_id}
Return user with corresponding id
- Path Parameters
	- `user_id` UUID format
- Response
	- Success
		- 200 OK
		- `application/json` [User](#user)
	- Errors:
		- 400 BAD REQUEST, `user_id` doesn't follow UUID format
		- 404 NOT FOUND, no user exists with given id
		- 500 INTERNAL SERVER ERROR

#### GET /users?username=
Return list of condensed user information given search the term
- Query Parameters
	- `username` username of the user to search for
- Response
	- Success
		- 200 OK
		- `application/json` List[[UserInfo](#userinfo)]
	- Errors:
		- 400 BAD REQUESTS, didn't include correct query parameters
		- 500 INTERNAL SERVER ERROR
	

#### POST /users
_(Protected)_ Create a new user in the system using the information provided. Note: The user must have been previously registered in authentication service
- Body Parameters
	- `CreateUserRequest` [CreateUserRequest](#createuserrequest)
- Response
	- Success
		- 201 CREATED
		- `application/json` [User](#user)
	- Error: 
		- 400 BAD REQUEST, invalid payload format
		- 401 UNAUTHORIZED, request doesn't include correct authorization header (which should have been validate by API Gateway)
		- 403 FORBIDDEN, `sub` claim in JWT doesn't match with `user_id` in payload
		- 409 CONFLICT, there already exists a user with the given id
		- 500 INTERNAL SERVER ERROR

## Definitions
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