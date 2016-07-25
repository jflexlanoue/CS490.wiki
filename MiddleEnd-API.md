# MiddleEnd API

## MiddleEnd Base URL
https://web.njit.edu/~jl366/

## index.php

Required PARAMETER: GET p
Example: https://web.njit.edu/~jl366/?p=exam.php

Forwards All GET and POST Parameters to backend API
https://web.njit.edu/~glh4/{{GET p}}

## Grade.php

Required PARAMETER: GET examid
Example: https://web.njit.edu/~jl366/grade.php?examid=1

Fetch all the student answers from the BackEnd, Applies grading algorithm to calculate a score and update the entry with Feedback/Score.

Update Exam with flag released=true


