## Overview
- [Get user](#get-usersuser_id)
- [Search users](#get-usersusername)
- [Create user](#post-users)
- [Patch user](#patch-usersuser_id)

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
		- 401 UNAUTHORIZED, didn't include correct auth header (which should have been already validated)
		- 403 FORBIDDEN, `sub` claim in JWT doesn't match with `user_id` in payload
		- 409 CONFLICT, there already exists a user with the given id
		- 500 INTERNAL SERVER ERROR

#### PATCH /users/{user_id}
_(Protected)_ Change certain values of an already existing user profile
- Path Parameters
	- `user_id` UUID format
- Body Parameters
	- `UncompleteUser` [UncompleteUser](#uncompleteuser)

- Response
	- Success
		- 200 OK
		- `application/json` [User](#user)
	- Errors:
		- 304 NOT_MODIFIED, no changes were made
		- 400 BAD REQUEST, incorrect payload format
		- 401 UNAUTHORIZED, didn't include correct auth header (which should have been already validated)
		- 403 FORBIDDEN, `sub` claim in JWT doesn't match with `user_id` in payload
		- 404 NOT FOUND, no user exists with given id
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
```
#### UncompleteUser
Any combination of User attributes without id and username (neither can me modified)
```json
{
  "display_name": "string or null",
  "date_joined": "string (YYYY-MM-DD format) or null",
  "date_of_birth": "string (YYYY-MM-DD format) or null",
  "height": "integer or null",
  "weight": "number (float) or null",
  "gender": "integer or null",
  "fitness_goal": "integer or null",
  "fitness_level": "integer or null"
}