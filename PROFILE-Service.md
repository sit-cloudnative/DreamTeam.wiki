# PROFILE Service

## Click to show my favorite subjects.
### GET /profile/favorite/{id}
	 Res: {
		 Favoritesubject: [{
			 subjectId:String
			 subjectName: String
        }]
    }   

## Click to subscribe subject.
### POST /profile/favorite  
	* Req: {
		* subjectId: Sring
		* studentId: long
		* subjectName: String
    }
## Unsubscribe the subject.
### DELETE /profile/favorite
	* Req: {
		* subjectId: String
		* studentId: long
    }
