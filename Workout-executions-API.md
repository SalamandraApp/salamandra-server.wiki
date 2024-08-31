## Overview
- [Get workout-execution](#get-usersuser_idworkout-executionsworkout_execution_id)
- [Create workout-execution](#post-usersuser_idworkout-executions)

## Detailed Endpoints


#### POST /users/{user_id}/workout-executions
_(Protected)_ Creates a new workout-execution for an existing user
- Path Parameters
	- `user_id` UUID format
- Body Parameters
	- `CreateWkExecutionRequest` [CreateWkExecutionRequest](#createwkexecutionrequest)
- Response
	- Success
		- 201 CREATED
		- `application/json` [WkExecutionWithElements](#wkexecutionwithelements)
	- Error: 
		- 400 BAD REQUEST, invalid payload format
		- 401 UNAUTHORIZED, didn't include correct auth header (which should have been already validated)
		- 403 FORBIDDEN, `sub` claim in JWT doesn't match with given `user_id`
		- 404 NOT FOUND, at least one exercise referenced in payload doesn't exist
		- 500 INTERNAL SERVER ERROR

#### GET /users/{user_id}/workout-executions/{workout_execution_id}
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

#### CreateWkExecutionRequest
The `elements` array must follow specific rules for the structure to be valid. (Sequential starts at 1)
- The position is sequential without repetitions
- Exercise number is sequential with repetitions. 
- Set number, when sorted by position, should increase without repetitions for each exercise number. Also, when sorted by position, set numbers should never decrease in the same super set
- Superset is sequential, with at least two different values of exercise number sharing the same superset value. Additionally, for a given superset value, all rows must have sequential position values. 
- All values for sets and reps must be above 0. If weight is not none, it also must be above 0.0. No negative values are accepted, all integers are capped at i16 and floats at f32
```json
{
  "workout_template_id": "string (UUID format)",
  "survey": "unsigned integer",
  "date": "string (YYYY-MM-DD format)",
  "elements": [
    {
      "exercise_id": "string (UUID format)",
      "position": "unsigned int",
      "exercise_number": "unsigned int",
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