#Description:
This endpoint to get list of respondents.

### PRIVILEGE
`admin` `validator` `guest`

##GET query
- page: integer, optional, default value 1
- include: string, values separated by `,`, available values [`approved_by`]

##Path Routing:
* admin/correspondent
* admin/correspondent?page=2
* admin/correspondent?page=2&include=approved_by

##Response sample:
### Success
```json
{
  "data": [
    {
      "user_id": 2,
      "name": "Harry Osmar Sitohang",
      "nip": "198503302003121003",
      "role": "bawahan",
      "telephone_number": "081387654637",
      "handphone_number": "+62189765434",
      "approved_by": 2,
      "timestamp": {
        "created": {
          "date": "2016-08-16 23:39:42",
          "timezone_type": 3,
          "timezone": "Asia/Jakarta"
        },
        "created_string": "Tue, Aug 16, 2016 11:39 PM",
        "updated": {
          "date": "2016-08-16 23:39:42",
          "timezone_type": 3,
          "timezone": "Asia/Jakarta"
        },
        "updated_string": "Tue, Aug 16, 2016 11:39 PM"
      },
      "links": {
        "self": "http://api.survey.dev/admin/correspondent/2"
      },
      "relationships": {
        "user": {
          "links": {
            "related": "http://api.survey.dev/user/2"
          }
        },
        "approved_by": {
          "links": {
            "related": "http://api.survey.dev/admin/correspondent/2"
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

### Pagination : you can see the pagination info in the `meta` response
```json
"meta": {
    "pagination": {
      "total": 18,
      "count": 10,
      "per_page": 10,
      "current_page": 1,
      "total_pages": 2,
      "links": {
        "next": "http://api.esurvei.ristekdikti.go.id/admin/correspondent?page=2"
      }
    }
  }
```

### Empty response
```json
{
  "error": {
    "code": "GEN-NOT-FOUND",
    "http_code": 404,
    "message": [
      "tidak ada data respondent"
    ]
  }
}
```