#Description:
This endpoint used to reject a survey.

### PRIVILEGE
`validator`, `admin`

##Segment 
- answers_id: integer

##Path Routing:
* PUT survey/{answers_id}/reject

##Response sample:
### Success
```json
{
    "code": 200,
    "message": "Survei berhasil ditolak."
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