### Get /exercise/question/{exerciseId}/{stuId}
	Req: {
		questionList: [{
			questionId: in
			Question: String
			Choice: {[a,b,c,d]}
				: {[ ]}
			trueAnswer: int
        }]
    }

### Get /exercise/answer/{exerciseId}/{studentId}
	Res: {
		questionAndAnswerList: {[
			questionId: int
			question: String
			Choice: String[]
			studentId: long
			trueAnswer: int
			answer: String
            answerId: int
		}]
    }

### Post /exercise/
	Req: {
		name: String
		Description: String
		openDate: timeStamp
		duedate:timeStamp
		questionList: [{
			questionId: in
			Question: String
			Choice: {[a,b,c,d]}
				: {[ ]}
			trueAnswer: int
        }]
    }

### Put /exercise/answer/
	Req: {
 		AnswerId: int
		Answer: String
		studentId: long
    }
    Res: {
        answerId: int
        Status: boolean
    }

### GET /exercise/{subjectId}
	Req: {
		studentId: long
    }
    Res: {
	exerciseList: [{
		exerciseId: int
		exerciseName: String
		isDone: boolean
		dueDate: timestamp
		openDate:timestamp
		subjectId: int
        }]
    }
