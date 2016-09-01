#Description:
This endpoint used to get list of survey data which is handled by validator, for all survey `status`.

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
            "id": 3,
            "status": "diterima",
            "correspondent": {
                "id": "68"
            },
            "timestamp": {
                "created": {
                    "date": "2016-08-22 15:40:40",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Mon, Aug 22, 2016 3:40 PM",
                "updated": {
                    "date": "2016-09-01 10:31:38",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Sep 1, 2016 10:31 AM"
            },
            "links": {
                "self": "http://api.survey.dev/validator/survey/68"
            },
            "relationships": {
                "correspondent": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/68"
                    }
                }
            }
        },
        {
            "id": 7,
            "status": "prosesvalidasi",
            "correspondent": {
                "id": "73"
            },
            "timestamp": {
                "created": {
                    "date": "2016-08-25 09:46:26",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Thu, Aug 25, 2016 9:46 AM",
                "updated": {
                    "date": "2016-09-01 10:32:37",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Sep 1, 2016 10:32 AM"
            },
            "links": {
                "self": "http://api.survey.dev/validator/survey/73"
            },
            "relationships": {
                "correspondent": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/73"
                    }
                }
            }
        },
        {
            "id": 14,
            "status": "ditolak",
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
            "total": 3,
            "count": 3,
            "per_page": 10,
            "current_page": 1,
            "total_pages": 1,
            "links": []
        }
    }
}
```