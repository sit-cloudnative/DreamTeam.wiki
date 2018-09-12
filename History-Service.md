### Get /history/{studentId}
	Res: {
        HistoryList: [{
            videoId: int
            videoName: String
            lecturer: String
            videoThumbnail: String
            checkPoint: int
        }]
    }

### Post /history/checkpoint 
	Req: {	
		videoId: int
		studentId: long
		checkpoint: int
    }
    Res: {
        videoId: int
        updateStatus: boolean
    }

### Put /history/checkpoint  // interval every 10 sec
	Req: {	
		videoId: int
		studentId: long
		checkpoint: int
    }
    Res: {
        videoId: int
        updateStatus: boolean
    }

### Get /history/checkpoint
	Req: {
		studentId: long
		videoId: int
    }
    Res: {
        checkpoint: int
    }

