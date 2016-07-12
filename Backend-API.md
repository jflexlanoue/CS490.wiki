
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
}
```

All DELETE methods expect the ID parameter in the URL (eg exam.php?id=40).

**All parameters should be lowercase.**

# Users
## Authentication
Endpoint: backend_login.php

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
Endpoint: backend_create_user.php

Internal - for testing purposes

**Expects**

GET/POST

 - username: string
 - password: string
 - permission: string - "student" or "instructor"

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

 - Title
 - QuestionIDs[]

Returns
```js
{
    ID
}
```

## Exam Retrieval
Endpoint: exam.php

**Expects**

GET

 - ID [optional]

Returns
```js
{
	[ // Array of Exam objects
		"ID": int,
		"Title": string,
		"QuestionIDs": int[],
		"Released": boolean,
	]
}
```

## Exam Editing
Endpoint: exam.php

**Expects**

PATCH

 - ID
 - Title [optional]
 - QuestionIDs[] [optional]
 - Released [optional]

**Returns**

Standard response object

## Exam Deletion
Endpoint: exam.php

**Expects**

DELETE
 - ID

**Returns**

Standard response object

# Questions
## Question Creation
Endpoint: question.php

**Expects**

POST
 - Question
 - Answer

Returns

```js
{
    ID
}
```

## Question Retrieval
Endpoint: question.php

**Expects**

GET

 - ID [optional]

Returns
```js
{
	[ // Array of Question objects
		"ID": int,
		"Question": string,
		"Answer": string,
	]
}
```

## Question Editing
Endpoint: question.php

**Expects**

PATCH

 - ID
 - Question [optional]
 - Answer [optional]

**Returns**

Standard response object

## Question Deletion
Endpoint: question.php

**Expects**

DELETE
 - ID

**Returns**

Standard response object

# Results
## Result Creation
Endpoint: results.php

**Expects**

POST

 - StudentID
 - ExamID
 - QuestionID
 - Released
 - Score
 - StudentAnswer
 - Feedback

Returns

```js
{
    ID
}
```

## Result Retrieval
Endpoint: results.php

**Expects**

GET

 - StudentID [optional]
 - QuestionID [optional]
 - ExamID [optional]
 - Expand [optional]
	 - Bool. If set to true, return object will also include the full Question and CorrectAnswer text

*Requires at least one argument*

Returns
```js
{
	[ // Array of Result objects
		"ID": int,
		"StudentID": int,
		"QuestionID": int,
		"Score": float?,
		"StudentAnswer": string,
		"Feedback": string,

		// Only set if *Expand* was set to true
		"Question": string,
		"CorrectAnswer": string,
	]
}
```

## Result Editing
Endpoint: results.php

**Expects**

PATCH

 - ID
 - StudentID [optional] **Should we allow editing this?**
 - ExamID [optional] **Should we allow editing this?**
 - QuestionID [optional] **Should we allow editing this?**
 - Score [optional]
 - StudentAnswer [optional]
 - Feedback [optional]

**Returns**

Standard response object

## Result Deletion
Endpoint: results.php

**Expects**

DELETE

 - ID

**Returns**

Standard response object

