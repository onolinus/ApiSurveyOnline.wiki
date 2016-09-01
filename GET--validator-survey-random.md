#Description:
This endpoint used to get a random available survey data to be validated. Condition survey `status` `terkirim` and `validator_id` is `NULL`.

This endpoint will update the survey `status` to `prosesvalidasi`

### Rules
This endpoint will always return, the same `survey id` until the validator finished validated that `survey id`. When validator finished the validation, survey status will be updated from `prosesvalidasi` to `diterima` or `ditolak`

### PRIVILEGE
`validator`

##Path Routing:
* validator/survey/random

##Method:
**GET**

##Response sample:
### Success
```json
{
    "data": {
        "id": 21,
        "status": "prosesvalidasi",
        "correspondent": {
            "id": "56"
        },
        "timestamp": {
            "created": {
                "date": "2016-08-30 10:50:36",
                "timezone_type": 3,
                "timezone": "Asia/Jakarta"
            },
            "created_string": "Tue, Aug 30, 2016 10:50 AM",
            "updated": {
                "date": "2016-09-01 09:57:19",
                "timezone_type": 3,
                "timezone": "Asia/Jakarta"
            },
            "updated_string": "Thu, Sep 1, 2016 9:57 AM"
        },
        "links": {
            "self": "http://api.survey.dev/validator/survey/56"
        },
        "relationships": {
            "correspondent": {
                "links": {
                    "related": "http://api.survey.dev/admin/correspondent/56"
                }
            }
        }
    }
}
```

### Error : There is no more survey data to be validated
```json
{
  "error": {
    "code": "GEN-NOT-FOUND",
    "http_code": 404,
    "message": [
      "Tidak ada lagi data yang bisa divalidasi."
    ]
  }
}
```