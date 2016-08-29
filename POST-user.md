#Description:
This endpoint to store a new user.

### PRIVILEGE
`admin`

##POST Data
- type: string, required
- email: string, required
- password: string, required
- confirm_password: string, required
- registration_token: string, required(only if field `type` value is `correspondent`)

##Validation
This endpoint will validate the:
- type: must be one of these option ('admin','correspondent','validator','guest')
- email: a valid email address
- password: min length 5 characters
- confirm_password: must be equal with the `password` field
- registration_token: string, required(only if field `type` value is `correspondent`), 6 digits token

##Path Routing:
* user

##Method:
**POST**

##Response sample:
### Success
```json
{
  "code": 200,
  "message": [
    "data user berhasil disimpan"
  ]
}
```

### Error : validation false
```json
{
  "error": {
    "code": "GEN-INTERNAL-ERROR",
    "http_code": 500,
    "message": [
      "Kolom type harus diisi.",
      "Kolom email harus berisi alamat email yang valid.",
      "Kolom confirm password dan password harus sesuai."
    ]
  }
}
```

### Error : validation false, when user `type` value is `correspondent`
```json
{
  "error": {
    "code": "GEN-INTERNAL-ERROR",
    "http_code": 500,
    "message": [
      "Kolom registration token harus diisi."
    ]
  }
}
```