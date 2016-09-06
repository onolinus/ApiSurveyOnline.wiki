#Description:
This endpoint used to approve a survey.

### PRIVILEGE
`validator`, `admin`

##Segment 
- answers_id: integer

##Path Routing:
* PUT survey/{answers_id}/approve

##Response sample:
### Success
```json
{
    "code": 200,
    "message": "Survei berhasil disetujui."
}
```

### Example of not found response
```json
{
    "error": {
        "code": "GEN-NOT-FOUND",
        "http_code": 404,
        "message": [
            "Jawaban survei tidak ditemukan."
        ]
    }
}
```

### Forbidden Access
```json
{
    "error": {
        "code": "GEN-FORBIDDEN",
        "http_code": 403,
        "message": [
            "Anda tidak diizinkan mengakses data jawaban survey ini."
        ]
    }
}
```