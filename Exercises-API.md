## Overview
- [Get exercise](#get-exercisesexercise_id)
- [Search exercises](#get-exercisesname)


## Detailed Endpoints
#### GET /exercises/{exercise_id}
Return exercise with corresponding id
- Path Parameters
	- `exercise_id` UUID format
- Response
	- Success
		- 200 OK
		- `application/json` [Exercise](#exercise)
	- Error:
		- 400 BAD REQUEST, `exercise_id` doesn't follow UUID format
		- 404 NOT FOUND, no exercise exists with given id
		- 500 INTERNAL SERVER ERROR

#### GET /exercises?name=
Return list of exercises given search term
- Query Parameters
	- `name` name of the exercise to search for
- Response
	- Success
		- 200 OK
		- `application/json` List[[Exercise](#exercise)]
	- Error:
		- 400 BAD REQUESTS, didn't include correct query parameters
		- 500 INTERNAL SERVER ERROR

## Definitions
#### Exercise
```json
{
  "id": "string (UUID format)",
  "name": "string",
  "main_muscle_group": "integer or null",
  "secondary_muscle_group": "integer or null",
  "necessary_equipment": "integer or null",
  "exercise_type": "integer or null"
}
```
