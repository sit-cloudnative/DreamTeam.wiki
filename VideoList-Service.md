## Browse videos in a subject.  O(n) ยิง history แปะ checkpoint กลับมา
### Get /videolist/{subjectId}
	Res: {
		Videolist: [{
		videoId: int   
		videoName: String
		Lecturer: String
		videoThumnail: String
        }]
    }
## Click to watch the video.
### Get /video/{videoId}
	
	Res: {
        avgTime: int
        watched: int
        lecturer: String
        videoName: String
        room: String
        period: String
        videoPath: String
    }
