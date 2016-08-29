#Description:
This endpoint to update data of a user.

### PRIVILEGE
`admin`

##PUT Data
- type: string, optional
- email: string, optional
- password: string, optional

##Validation
This endpoint will validate the:
- type: must be one of these option ('admin','correspondent','validator','guest')
- email: a valid email address
- password: min length 5 characters

##Segment
- {user_id} : integer 

##Path Routing:
* user/{user_id}

##Method:
**PUT**

##Response sample:
### Success
```json
{
  "code": 200,
  "message": [
    "data user berhasil di-update"
  ]
}
```

### Error : User not found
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