### GET /comment/{videoId}
	**Res** 
: 
        comment: [{
		    commentId: int
	    	content: String
		    postUserInt: long
         }]
### POST /comment
	Req: {
		Content: String
		postUserId: long
		videoId: int
        }
### DELETE /comment
	Req: {
		commentId:int
		postUserId:int
        }
	Res {
		commentId:int
		deleteStatus:boolean
        }
