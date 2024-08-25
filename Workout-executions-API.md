## Overview
- [Get workout-execution](#endpoint-heading)

## Detailed Endpoints

#### GET /users/{user_id}/workout-execution/{workout_execution_id}
_(Protected)_ Return a detailed description of a given execution for a given user
- Path Parameters
	- `workout_execution_id` UUID format
	- `user_id` UUID format
- Query Parameters
	- `full` true or false (default)
- Response
	- Success
		- 200 OK
		- if `full` = true `application/json` [WorkoutExecutionFull](#workoutexecutionfull)
		- else `application/json` [WkExecutionWithElements](#wkexecutionwithelements)
	- Error: 
		- 401 UNAUTHORIZED, didn't include correct auth header (which should have been already validated)
		- 403 FORBIDDEN, `sub` claim in JWT doesn't match with given `user_id`
		- 404 NOT FOUND, no workout-execution exists with given id (for this user)
		- 500 INTERNAL SERVER ERROR

## Definitions
#### WkExecutionWithElements
```json
{
  "id": "string (UUID format)",
  "workout_template_id": "string (UUID format)",
  "survey": "unsigned integer",
  "date": "string (YYYY-MM-DD format)",
  "elements": [
    {
      "id": "string (UUID format)",
      "workout_execution_id": "string (UUID format)",
      "exercise_id": "string (UUID format)",
      "position": "unsigned int",
      "reps": "unsigned int",
      "set_number": "unsigned int",
      "weight": "float or null",
      "rest": "unsigned int",
      "super_set": "integer or null"
      "time": "integer",
    }
  ]
}
```
#### WorkoutExecutionFull
```json
{
  "id": "string (UUID format)",
  "workout_template_id": "string (UUID format)",
  "survey": "unsigned integer",
  "date": "string (YYYY-MM-DD format)",
  "elements": [
    {
      "id": "string (UUID format)",
      "workout_execution_id": "string (UUID format)",
      "exercise_id": "string (UUID format)",
      "position": "unsigned int",
      "reps": "unsigned int",
      "set_number": "unsigned int",
      "weight": "float or null",
      "rest": "unsigned int",
      "super_set": "integer or null"
      "time": "integer",
      "exercise_name": "string",
      "main_muscle_group": "integer or null",
      "secondary_muscle_group": "integer or null",
      "necessary_equipment": "integer or null",
      "exercise_type": "integer or null"
    }
  ]
}
```