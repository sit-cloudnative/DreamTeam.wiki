## View all materials
### GET /material/{subjectId}
	Res: {
		Material: [{
			materialName: String
			materialPath: String
			materialId: long
        }]
    }

## Upload a material.
### POST /material/{subjectId}
	Res: {
        uploader: String
        materialPath: String
        materialName: String
    }

### DELETE /material/{materialId}
    Res: redirect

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