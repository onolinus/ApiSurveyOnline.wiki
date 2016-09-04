#Description:
This endpoint used to get data survey specified  for selected `answers number`.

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
`admin` `validator`

##Segment 
- answers_id: integer

##Path Routing:
* survey/{answers_id}/{answers number}

##Response sample:
### Success
```json
{
    "data": {
        "id": 3,
        "status": "diterima",
        "comment": "",
        "data": {
            "total": 21908993653,
            "percentage": 96
        }
    }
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