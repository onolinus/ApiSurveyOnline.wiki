#Description:
This endpoint to generate access token.

### PRIVILEGE
`public`


##POST Data
- client_id: integer
- secret_code : string
- email: string, required
- password: string, required, must be a valid combination with email

##Validation
This endpoint will validate the:
- client_id: required
- secret_code : required, must be a valid combinantion with client_id
- email: required, a valid email address, already registered in database
- password: required, must be a valid combination with email

##Path Routing:
auth/token/password

##Response sample:
### Success
```json
{
  "code": 200,
  "access_token": "97d1366123b81723ffd18e71d41a01e714713933682617",
  "refresh_token": "3ce8887b9ac2f79eee6294fe7829265e14713933682618",
  "user_id": 13,
  "user_type": "admin",
  "hashed_password": "9b79e92d83ee62f05f5b0ac6957497fd596fe4a4",
  "token_type": "bearer",
  "expires_in": 2728
}
```
#### you will need to add access token value in the next api request
```
"access_token": "97d1366123b81723ffd18e71d41a01e714713933682617"
```

### Error : Invalid Client ID or Secret Code
```json
{
    "error": {
        "code": "GEN-WRONG-ARGS",
        "http_code": 400,
        "message": [
            "invalid api client or secret code value"
        ]
    }
}
```

### Error : Invalid Email
```json
{
  "error": {
    "code": "GEN-INTERNAL-ERROR",
    "http_code": 500,
    "message": [
      "Kolom email yang dipilih tidak valid."
    ]
  }
}
```

### Error : Invalid Password
```json
{
  "error": {
    "code": "GEN-NOT-FOUND",
    "http_code": 404,
    "message": [
      "Tolong cek username atau password Anda"
    ]
  }
}
```