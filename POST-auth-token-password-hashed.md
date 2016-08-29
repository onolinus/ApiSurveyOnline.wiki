#Description:
This endpoint to generate access token using hashed password.

### PRIVILEGE
`public`

##POST Data
- client_id: integer
- secret_code : string
- user_id: integer, required
- hashed_password: string, required

##Validation
This endpoint will validate the:
- client_id: required
- secret_code : required, must be a valid combinantion with `client_id`
- user_id: required, a valid `user_id`, already registered in database
- hashed_password: required

##Path Routing:
auth/token/passwordhashed

##Response sample:
### Success
```json
{
  "code": 200,
  "access_token": "12092e0132c2c9ee0fb754b81253eb6614717624625595",
  "refresh_token": "aff7507f6c5c654063635e7ff5236deb14717624625595",
  "user_id": 1,
  "user_type": "admin",
  "hashed_password": "9b79e92d83ee62f05f5b0ac6957497fd596fe4a4",
  "token_type": "bearer",
  "expires_in": 304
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

### Error : Invalid User Id
```json
{
  "error": {
    "code": "GEN-INTERNAL-ERROR",
    "http_code": 500,
    "message": [
      "Kolom user id yang dipilih tidak valid."
    ]
  }
}
```

### Error : Invalid Password
```json
{
  "error": {
    "code": "GEN-WRONG-ARGS",
    "http_code": 400,
    "message": [
      "invalid password"
    ]
  }
}
```