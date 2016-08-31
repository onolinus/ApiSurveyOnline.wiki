#Description:
This endpoint to get data of a user.

### PRIVILEGE
`admin` `validator` `guest`

##Segment
- {user_id} : integer 

##Path Routing:
* user/{user_id}

##Response sample:
### Success
```json
{
  "data": {
    "id": 2,
    "type": "correspondent",
    "email": "example19@gmail.com",
    "timestamp": {
      "created": {
        "date": "2016-08-15 06:10:44",
        "timezone_type": 3,
        "timezone": "Asia/Jakarta"
      },
      "updated": {
        "date": "2016-08-15 06:10:44",
        "timezone_type": 3,
        "timezone": "Asia/Jakarta"
      }
    }
  }
}
```

### Empty response
```json
{
  "error": {
    "code": "GEN-NOT-FOUND",
    "http_code": 404,
    "message": [
      "data user tidak ditemukan"
    ]
  }
}
```