## Create a group
### POST /grouplearning/party
	Req:{
		studentId: long //หัวหน้าห้อง
	}
	Res: {
		roomId: int
		roomPin: int //รหัส
		roomLeader: long
	}
## Join to a group
### POST /grouplearning/party/join
	Req: {
		roomPin: String
		studentId: long
		Name: String
	}
	Res: {
		roomId: int
		roomLeader: long
		Members: [{
		    studentId: long
		    Name: String
		}]	
                redirectUrl: String
	}
## List members in the room
### GET /grouplearning/party/member/{roompin}
	Res: {
		Members: [{
		    studentId: long
		    Name: String
		}]
	}
## Leave from a group
### DELETE /grouplearning/party/member/leave
	Req: {
		StudentId: long
		roomPin: int
	}
## Play/Stop/Forward a video
### POST /grouplearning/video/sync/play [.../stop/forward]
	Req: {
		roomPin: int
		videoTime: int
		videoId: int
		Type: String
	}

### GET /grouplearning/video/sync/{roompin}
	Res: {
		videoTime: int
		videoId: int
	        type: String eg.paused, played
	}
