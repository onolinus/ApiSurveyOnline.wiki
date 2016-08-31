#Description:
This endpoint to get detail data of a respondent.

### PRIVILEGE
`admin` `validator` `guest`

##Segment
- {user_id} : integer, `user_id` of correspondent 

##Path Routing:
* admin/correspondent/{user_id}

##Response sample:
### Success
```json
{
  "data": {
    "name": "Harry Osmar Sitohang",
    "nip": "198503302003121003",
    "role": "bawahan",
    "telephone_number": "081387654637",
    "handphone_number": "+62189765434",
    "approved_by": {
      "name": "Robin Valentino",
      "nip": "198503302003121004",
      "role": "Pimpinan",
      "lembaga": {
        "id": 5,
        "name": "Lembaga Penerbangan dan Antariksa Nasional - LAPAN",
        "type": "LPNK"
      },
      "puslit": "Biomaterial",
      "alamat": "Pusat Data dan Informasi Iptekdikti Gedung II BPP Teknologi Lt. 18. Jl. MH Thamrin 8, Jakarta 10340",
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
      }
    },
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
            "data respondent tidak ditemukan"
        ]
    }
}
```