## Overview
- [Create workout-template](#endpoint-heading)


## Detailed Endpoints

#### POST /users/{user_id}/workout-templates
_Protected_ reates a new workout-template for an existing user
- Path Parameters
	- `user_id` UUID format
- Body Parameters
	- `CreateWkTemplateRequest` [CreateWkTemplateRequest](#createwktemplaterequest)
- Response
	- Success
		- 201 CREATED
		- `application/json` [WorkoutTemplate](#workouttemplate)
	- Error: `List of error codes`


## Definitions
#### Name
`json description`
