
# Table of Contents

 - [**Details**](https://github.com/jflexlanoue/CS490/wiki/Backend-API#api-details)
 - [**Users**](https://github.com/jflexlanoue/CS490/wiki/Backend-API#users)
 - [**Exams**](https://github.com/jflexlanoue/CS490/wiki/Backend-API#exams)
 - [**Questions**](https://github.com/jflexlanoue/CS490/wiki/Backend-API#questions)
 - [**Results**](https://github.com/jflexlanoue/CS490/wiki/Backend-API#results)
 
# API Details
Root URL: https://web.njit.edu/~glh4/

All endpoints return JSON

At a minimum, all endpoints return the following JSON object (referred to below as the 'standard response object'):

```js
{
  "success": bool // True if action was successful, false if there was an error
  "error": string, optional // If an error occurred, this text describes the error. Unset otherwise.
  "result": object // Result of the query
}
```

The return types specified below are not quite accurate. My objects are serializing somewhat oddly - particularly for arrays. Array results look like the following snippet, rather than the standard notation used in the documentation below.

```js
{
  "success": true,
  "result": {
    "1": {
      "id": "1",
      "question": "What is Java",
      "answer": "Java is a programming language"
    }
  }
}
```

## Request Method Overriding
While the API prefers POST for object creation, PATCH for editing, and DELETE for deletion, all of these may be overridden by setting the `method` parameter. For example, rather than using a PATCH to edit a user, one may call the following endpoint: `https://web.njit.edu/~glh4/user.php?method=patch&id=5&permission=instructor`.

All DELETE methods expect the ID parameter in the URL rather than the body (eg exam.php?id=40). POST and PATCH methods both expect their parameters in the body.

## API Key
There are some instances where privileged actions must be taken on behalf of a student. A good example is exam grading. For these cases, the request parameter `APIKEY` is supported on all backend endpoints. Set this parameter to a valid API key to gain instructor-level permissions for a single request. The API key is currently hardcoded to the value `kX7mMZkMOvSYOCWyjI6jPUEtGuquNsKBPHkY0UR6M56N2iLtk3U4Qrb4G20HWIH`.

# Users
## Authentication
Endpoint: backend_login.php

Creates a session that may be inspected using the `session_info.php` endpoint.

*Test username and password: admin, admin*

**Expects**

POST

 - username
 - password

**Returns**

```js
{
  "authenticated": bool // True if the username and password were correct, false otherwise
  "permission": string // "instructor" or "student"
}
```

## User creation
Endpoint: user.php

**Expects**

POST

 - username: string
 - password: string
 - permission: string - "student" or "instructor"

**Returns**

Standard response object

## Current user
Endpoint: user.php

**Expects**

GET

**Returns**

```js
{
    "id": int
    "username": string
    "permission": string
}
```

## User list
Endpoint: user.php

**Expects**

GET

 - all = true

**Returns**

Array of users (see Current user function above)

## Specific user
Endpoint: user.php

**Expects**

GET

 - id

**Returns**

User (see Current user function above)

## User editing
Endpoint: user.php

**Expects**

PATCH

 - id: int
 - password: string [optional]
 - permission: string [optional] - "student" or "instructor"

**Returns**

Standard response object

## User deletion
Endpoint: user.php

**Expects**

DELETE

 - id: int

**Returns**

Standard response object


## Session testing
Endpoint: session_info.php

Internal - for testing purposes

**Expects**

GET

**Returns**
```js
{
	"username": string,
	"authenticated": bool,
	"permission": string
}
```

# Exams
## Exam Creation
Endpoint: exam.php

**Expects**

POST

 - title: string
 - questionIDs: [questionID:points] [optional] // Comma-separated array of question IDs and point overrides. QuestionID and points should be separated by a colon. Points is optional and may be omitted. Eg `questionIDs = 32:10,39,34:20` sets the point override for question id 32 to 10, does not set an override for question id 39, and uses a point value of 20 for question id 34.
 - released: bool

Returns
```js
{
    id
}
```

## Exam Retrieval
Endpoint: exam.php

**Expects**

GET

 - id [optional]

Returns
```js
{
	[ // Array of Exam objects
		"id": int,
		"title": string,
		"ownExamquestion": [{
			"points": int, // score override
			"question": question // question object with question, answer, points fields 
			}]
		"released": boolean,
	]
}
```

## Exam Editing
Endpoint: exam.php

**Expects**

PATCH

 - id
 - title [optional]
 - questionIDs: [questionID:points] [optional] // Comma-separated array of question IDs and point overrides. QuestionID and points should be separated by a colon. Points is optional and may be omitted. For example, see exam creation function.
 - released [optional]

**Returns**

Standard response object

## Exam Deletion
Endpoint: exam.php

**Expects**

DELETE
 - id

**Returns**

Standard response object

# Questions
## Question Creation
Endpoint: question.php

**Expects**

POST
 - question
 - answer
 - [test cases] // Comma separated list of test cases; each test case is a semicolon separated list of strings (eg 0,0;2,4;200,400)
 - points
 - properties [optional] // Comma separated list of strings

Returns

```js
{
    id
}
```

## Question Retrieval
Endpoint: question.php

**Expects**

GET

 - id [optional]

Returns
```js
{
	[ // Array of Question objects
		"id": int,
		"question": string,
		"answer": string,
		"properties": [string],
		"testcases": [[string]],
		"points": int
	]
}
```

## Question Filtering
Endpoint: question.php

**Expects**

GET

 - minPoints [optional]
 - maxPoints [optional]
 - search [optional]
 - orderby [optional] // Can be any question field (id, question, answer, points)
 - order [optional] // Can be asc, desc

Returns
```js
{
	[ // Array of Question objects
		"id": int,
		"question": string,
		"answer": string,
		"properties": [string],
		"testcases": [[string]],
		"points": int
	]
}
```

## Question Editing
Endpoint: question.php

**Expects**

PATCH

 - id
 - question [optional]
 - answer [optional]
 - [test cases] // Comma separated list of test cases; each test case is a semicolon separated list of strings
 - points [optional]
 - properties [optional] // Comma separated list of strings

**Returns**

Standard response object

## Question Deletion
Endpoint: question.php

**Expects**

DELETE
 - id

**Returns**

Standard response object

# Results
## Result Creation
Endpoint: result.php

**Expects**

POST

 - studentID
 - examID
 - questionID
 - score [optional]
 - studentAnswer
 - feedback [optional]
 - executionResult [optional]

Returns

```js
{
    id
}
```

## Result Retrieval
Endpoint: result.php

**Expects**

GET

 - id [optional]
 - expand [optional]
	 - Bool. If set to true, return object will also include the full Question and CorrectAnswer text

Returns
```js
{
	[ // Array of Result objects
		"id": int,
		"studentID": int,
		"questionID": int,
		"score": float?,
		"studentAnswer": string,
		"feedback": string,
		"executionResult": string,

		// Only set if *Expand* was set to true
		"question": string,
		"correctAnswer": string,
	]
}
```

## Result Retrieval
Endpoint: result.php

**Expects**

GET

Requires at least one ID from the following list:

 - studentID [optional]
 - questionID [optional]
 - examID [optional]
 - expand [optional]
	 - Bool. If set to true, return object will also include the full Question and CorrectAnswer text

Returns
```js
{
	[ // Array of Result objects
		"id": int,
		"studentID": int,
		"questionID": int,
		"score": float?,
		"studentAnswer": string,
		"feedback": string,
		"executionResult": string,

		// Only set if *Expand* was set to true
		"question": string,
		"correctAnswer": string,
	]
}
```

## Result Editing
Endpoint: result.php

**Expects**

PATCH

 - id
 - studentID [optional]
 - examID [optional]
 - questionID [optional]
 - score [optional]
 - studentAnswer [optional]
 - feedback [optional]
 - executionResult [optional]

**Returns**

Standard response object

## Result Deletion
Endpoint: result.php

**Expects**

DELETE

 - id

**Returns**

Standard response object

