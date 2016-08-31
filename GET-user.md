#Description:
This endpoint to get list of respondents.

### PRIVILEGE
`admin` `validator` `guest`

##GET query
- page: integer, optional, default value 1
- filter : string, optional, available values 'correspondent', 'guest', 'validator', 'admin'

##Path Routing:
* user
* user?page=2
* user?filter=validator
* user?page=2&filter=validator

##Response sample:
### Success
```json
{
  "data": [
    {
      "id": 4,
      "type": "correspondent",
      "email": "example15@gmail.com",
      "timestamp": {
        "created": {
          "date": "2016-08-16 09:00:22",
          "timezone_type": 3,
          "timezone": "Asia/Jakarta"
        },
        "updated": {
          "date": "2016-08-16 09:00:22",
          "timezone_type": 3,
          "timezone": "Asia/Jakarta"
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
      "total": 1,
      "count": 1
      "per_page": 10,
      "current_page": 1,
      "total_pages": 1,
      "links": {
        "next": "http://api.esurvei.ristekdikti.go.id/user?page=2"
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
      "tidak ada data user"
    ]
  }
}
```