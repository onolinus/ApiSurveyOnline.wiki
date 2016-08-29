#Description:
This endpoint to delete a user.

### PRIVILEGE
`admin`

##Segment
- {user_id} : integer 

##Path Routing:
* user/{user_id}

##Method:
**DELETE**

##Response sample:
### Success
```json
{
  "code": 200,
  "message": [
    "data user berhasil dihapus"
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