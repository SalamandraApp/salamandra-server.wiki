## Overview
- [Create workout-template](#post-usersuser_idworkout-templates)
- [Delete workout-template](#delete-usersuser_idworkout-templatesworkout_template_id)
- [Get all workout-template](#get-usersuser_idworkout-templates)
- [Get workout-template](#get-usersuser_idworkout-templatesworkout_template_id)

## Detailed Endpoints

#### POST /users/{user_id}/workout-templates
_(Protected)_ Creates a new workout-template for an existing user
- Path Parameters
	- `user_id` UUID format
- Body Parameters
	- `CreateWkTemplateRequest` [CreateWkTemplateRequest](#createwktemplaterequest)
- Response
	- Success
		- 201 CREATED
		- `application/json` [WkTemplateWithElements](#wktemplatewithelements)
	- Error: 
		- 400 BAD REQUEST, invalid payload format
		- 401 UNAUTHORIZED, didn't include correct auth header (which should have been already validated)
		- 403 FORBIDDEN, `sub` claim in JWT doesn't match with given `user_id`
		- 404 NOT FOUND, at least one exercise referenced in payload doesn't exist
		- 500 INTERNAL SERVER ERROR

#### DELETE /users/{user_id}/workout-templates/{workout_template_id}
_(Protected)_ Delete a user's workout template with corresponding user id and template id
- Path Parameters
	- `workout_template_id` UUID format
	- `user_id` UUID format
- Response
	- Success
		- 204 NO CONTENT
	- Error: 400, 404, 500
		- 400 BAD REQUEST, at least one id doesn't follow UUID format
		- 404 NOT FOUND, no workout-template exists with given id (for this user)
		- 500 INTERNAL SERVER ERROR

#### GET /users/{user_id}/workout-templates
_(Protected)_ Return a summary of all templates for a given user
- Path Parameters
	- `user_id` UUID format
- Response
	- Success
		- 200 OK
		- `application/json` [GetAllTemplatesResponse](#getalltemplatesresponse)
	- Error:
		- 400 BAD REQUEST, `user_id` doesn't follow UUID format
		- 401 UNAUTHORIZED, didn't include correct auth header (which should have been already validated)
		- 403 FORBIDDEN, `sub` claim in JWT doesn't match with given `user_id`
		- 404 NOT FOUND, no user exists with given id
		- 500 INTERNAL SERVER ERROR

#### GET /users/{user_id}/workout-templates/{workout_template_id}
_(Protected)_ Return a detailed description of a given template for a given user
- Path Parameters
	- `workout_template_id` UUID format
	- `user_id` UUID format
- Query Parameters
	- `full` true or false (default)
- Response
	- Success
		- 200 OK
		- if `full` = true `application/json` [WorkoutTemplateFull](#workouttemplatefull)
		- else `application/json` [WkTemplateWithElements](#wktemplatewithelements)
	- Error: 
		- 400 BAD REQUEST, at least one id doesn't follow UUID format
		- 401 UNAUTHORIZED, didn't include correct auth header (which should have been already validated)
		- 403 FORBIDDEN, `sub` claim in JWT doesn't match with given `user_id`
		- 404 NOT FOUND, no workout-template exists with given id (for this user)
		- 500 INTERNAL SERVER ERROR


## Definitions
#### WorkoutTemplate
```json
{
  "id": "string (UUID format)",
  "user_id": "string (UUID format)",
  "name": "string",
  "description": "string or null",
  "date_created": "string (YYYY-MM-DD format)"
}
```
#### CreateWkTemplateRequest
The `elements` array must follow specific rules for the structure to be valid. The position of the exercises should range from 1 to n, without any missing spots or repetitions. Superset values should range from 1 to m, with at least two exercises sharing the same superset value. All values for sets and reps must be above 0. Additionally, for a given superset value, all exercises must have sequential position values.
```json
{
  "name": "string",
  "description": "string or null",
  "date_created": "string (YYYY-MM-DD format)",
  "elements": [
    {
      "exercise_id": "string (UUID format)",
      "position": "unsigned int",
      "reps": "unsigned int",
      "sets": "unsigned int",
      "weight": "float",
      "rest": "unsigned int",
      "super_set": "integer or null"
    }
  ]
}
```
#### GetAllTemplatesResponse 
```json
{
  "count": "integer",
  "templates": [
    {
      "id": "string (UUID format)",
      "user_id": "string (UUID format)",
      "name": "string",
      "description": "string or null",
      "date_created": "string (YYYY-MM-DD format)"
    }
  ]
}
```
#### WkTemplateWithElements
```json
{
  "id": "string (UUID format)",
  "user_id": "string (UUID format)",
  "name": "string",
  "description": "string or null",
  "date_created": "string (YYYY-MM-DD format)",
  "elements": [
    {
      "id": "string (UUID format)",
      "workout_template_id": "string (UUID format)",
      "exercise_id": "string (UUID format)",
      "position": "unsigned int",
      "reps": "unsigned int",
      "sets": "unsigned int",
      "weight": "float",
      "rest": "unsigned int",
      "super_set": "integer or null"
    }
  ]
}
```
#### WorkoutTemplateFull
```json
{
  "id": "string (UUID format)",
  "user_id": "string (UUID format)",
  "name": "string",
  "description": "string or null",
  "date_created": "string (YYYY-MM-DD format)",
  "elements": [
    {
      "id": "string (UUID format)",
      "workout_template_id": "string (UUID format)",
      "exercise_id": "string (UUID format)",
      "position": "unsigned int",
      "reps": "unsigned int",
      "sets": "unsigned int",
      "weight": "float",
      "rest": "unsigned int",
      "super_set": "integer or null",
      "exercise_name": "string",
      "main_muscle_group": "integer or null",
      "secondary_muscle_group": "integer or null",
      "necessary_equipment": "integer or null",
      "exercise_type": "integer or null"
    }
  ]
}
```
