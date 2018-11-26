## GET /subject/{subjectId}/videos
### Use to list all videos by specific subject id
	Res: {
		videolist: [{
		        videoId: int   
		        videoName: String
		        lecturer: String
		        videoThumnail: String
               }]
        }
## Get /video/{videoId}
### Use to show video by specific video
	Res: {
                avgTime: int
                watched: int
                lecturer: String
                videoName: String
                room: String
                period: String
                videoPath: String
        }
