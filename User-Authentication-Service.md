## Authentication Service
### Login
#### POST /authentication/login
	Req: {
        username: String
        password: String
    Res: {
	    studentId: long
    }

### Logout
#### GET /authentication/logout/{id}
	res : redirect to Login page
