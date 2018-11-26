## GET /curriculums
### Use to list all of the curriculums
        Res: {
                Curriculum: [{
                        curriculumId: integer
                        curriculumName: String
                        curriculumCode: String
                        curriculumDescription: String
                }]
        }
## GET /curriculum/{curriculumId}/subjects
### Use to show a list of subjects by specific curriculum id
	Res: {
		Subject: [{
			subjectId: String
			subjectName: String
			isFavorite: boolean
                }]
        }
## GET /subjects
### Use to show a list all of the subjects.  
	Res: {
		Subject: [{
			subjectId: String
			subjectName: String
			isFavorite: boolean
                }]
        }

