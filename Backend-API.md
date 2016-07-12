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

# User Handling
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
  "UserPermission": int (?) // Instructor or student
}
```

## User creation
Endpoint: backend_create_user.php

Internal - for testing purposes

**Expects**

GET

 - username
 - password
 - permission

**Returns**

Standard response object

# Exam Handling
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

# Question Handling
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

## Exam Results
## Result Creation
Endpoint: results.php

**Expects**

POST

 - StudentID
 - QuestionID
 - Score
 - StudentAnswer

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
    ID [optional]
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

## Result Editing
Endpoint: results.php

**Expects**

PATCH
    ID
    Question [optional]
    Answer [optional]

**Returns**

Standard response object

## Result Deletion
Endpoint: results.php

**Expects**

DELETE
    ID

**Returns**

Standard response object

GetExamResults
Expects
POST
    ExamID [optional]
    StudentID [optional]
    Must pass at least one
Returns
    [QuestionID, Question, StudentAnswer, CorrectAnswer, Score, Feedback]


