#Description:
This endpoint to get list survey data which is handled by validator, for all survey `status`.

### PRIVILEGE
`validator`

##Path Routing:
* validator/survey

##Method:
**GET**

##Response sample:
### Success
```json
{
    "data": [
        {
            "id": 14,
            "status": "prosesvalidasi",
            "correspondent": {
                "id": "59"
            },
            "timestamp": {
                "created": {
                    "date": "2016-08-29 11:15:07",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Mon, Aug 29, 2016 11:15 AM",
                "updated": {
                    "date": "2016-09-01 10:26:13",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Sep 1, 2016 10:26 AM"
            },
            "links": {
                "self": "http://api.survey.dev/validator/survey/59"
            },
            "relationships": {
                "correspondent": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/59"
                    }
                }
            }
        }
    ],
    "meta": {
        "pagination": {
            "total": 1,
            "count": 1,
            "per_page": 10,
            "current_page": 1,
            "total_pages": 1,
            "links": []
        }
    }
}
```