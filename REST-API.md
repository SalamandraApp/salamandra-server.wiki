## Intro
The API is made to work under an authentication layer, in our case its [AWS API Gateway](https://aws.amazon.com/api-gateway/) with [AWS Cognito](https://aws.amazon.com/cognito/), no authentication is done in the server. 

We assume every call that reaches the business logic has been previously authenticated. The JWT is only accessed to check the `sub` field; the signature is not verified

## Endpoints
- [[Users API]]
- [[Exercises API]]
- [[Workout templates API]]
- [[Workout executions API]]

---

### Template for API Docs
```markdown
## Overview
{
- [Endpoint name](#endpoint-heading)
}

## Detailed Endpoints
{
#### `Method` `uri`
`Protected or not` `Description of endpoint`
- Body Parameters
- Path Parameters
- Query Parameters
- Response
	- Success
		- `Success code`
		- `type` `content`
	- Error: `List of error codes`
}

## Definitions
{
#### Name
`json description`
}
```