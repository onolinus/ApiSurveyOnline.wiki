#Description:
This endpoint used to post a `comment` survey specified for selected `answers number`.

### List of availables answers number
* answers1
* answers2
* answers3
* answers4
* answers5
* answers6
* answers7
* answers8
* answers9a
* answers9b
* answers9c
* answers10
* answers11
* answers12
* answers13
* answers14
* answers15a
* answers15b
* answers16a
* answers16b
* answers17
* answers18

### PRIVILEGE
`validator`

##Segment 
- answers_id: integer

##Path Routing:
* PUT survey/{answers_id}/answers1/comment

##Response sample:
### Success
```json
{
    "code": 200,
    "message": "komentar survei berhasil disimpan."
}
```

### Example of not found response
```json
{
    "error": {
        "code": "GEN-NOT-FOUND",
        "http_code": 404,
        "message": [
            "Jawaban survei 1 tidak ditemukan."
        ]
    }
}
```