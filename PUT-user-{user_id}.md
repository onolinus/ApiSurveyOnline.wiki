#Description:
This endpoint to update data of a user.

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