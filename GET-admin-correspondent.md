#Description:
This endpoint to get list of respondents.

### PRIVILEGE
`admin` `validator` `guest`

##GET query
- page: integer, optional, default value 1
- include: string, values separated by `,`, available values [`approved_by`,`surveystatus`]
- filter: string, values['admin','correspondent','validator','guest']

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
### Response with parameter `include=approved_by,statussurvey`
```json
{
    "data": [
        {
            "user_id": 41,
            "email": "mukh_syaifudin@batan.go.id",
            "name": "Mukh Syaifudin",
            "nip": "196506011989011001",
            "role": "Peneliti Utama",
            "telephone_number": "021 7513906",
            "handphone_number": "085691766720",
            "approved_by": 41,
            "timestamp": {
                "created": {
                    "date": "2016-08-18 11:48:26",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Thu, Aug 18, 2016 11:48 AM",
                "updated": {
                    "date": "2016-08-18 11:48:26",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Aug 18, 2016 11:48 AM"
            },
            "links": {
                "self": "http://api.survey.dev/admin/correspondent/41"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.survey.dev/user/41"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/41"
                    }
                }
            }
        },
        {
            "user_id": 42,
            "email": "pkspusat3@gmail.com",
            "name": "Agnes Putri Apriliani",
            "nip": "19860415201012200",
            "role": "Staf Program dan Kerjasama",
            "telephone_number": "021 42872392",
            "handphone_number": "085717956200",
            "approved_by": 42,
            "timestamp": {
                "created": {
                    "date": "2016-08-18 13:36:08",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Thu, Aug 18, 2016 1:36 PM",
                "updated": {
                    "date": "2016-08-18 13:36:08",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Aug 18, 2016 1:36 PM"
            },
            "links": {
                "self": "http://api.survey.dev/admin/correspondent/42"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.survey.dev/user/42"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/42"
                    }
                }
            }
        },
        {
            "user_id": 43,
            "email": "mardi.wibowo@bppt.go.id",
            "name": "MARDI WIBOWO",
            "nip": "196810071994031005",
            "role": "PENELITI MADYA",
            "telephone_number": "0274586239",
            "handphone_number": "08156896483",
            "approved_by": 43,
            "timestamp": {
                "created": {
                    "date": "2016-08-18 11:39:06",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Thu, Aug 18, 2016 11:39 AM",
                "updated": {
                    "date": "2016-08-18 11:39:06",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Aug 18, 2016 11:39 AM"
            },
            "links": {
                "self": "http://api.survey.dev/admin/correspondent/43"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.survey.dev/user/43"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/43"
                    }
                }
            },
            "survey": {
                "id": 54,
                "status": "terkirim",
                "links": {
                    "detail": "http://api.survey.dev/admin/survey/54",
                    "approve": "http://api.survey.dev/survey/54/approve",
                    "reject": "http://api.survey.dev/survey/54/reject"
                }
            }
        },
        {
            "user_id": 44,
            "email": "anis.herliyanti@bppt.go.id",
            "name": "Dr. Anis Herliyati Mahsunah",
            "nip": "197401101992022001",
            "role": "Kepala Seksi Program dan Penerapan Bioteknologi",
            "telephone_number": "0217560208",
            "handphone_number": "081519860102",
            "approved_by": 44,
            "timestamp": {
                "created": {
                    "date": "2016-09-12 16:13:35",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Mon, Sep 12, 2016 4:13 PM",
                "updated": {
                    "date": "2016-09-12 19:23:25",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Mon, Sep 12, 2016 7:23 PM"
            },
            "links": {
                "self": "http://api.survey.dev/admin/correspondent/44"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.survey.dev/user/44"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/44"
                    }
                }
            },
            "survey": {
                "id": 63,
                "status": "terkirim",
                "links": {
                    "detail": "http://api.survey.dev/admin/survey/63",
                    "approve": "http://api.survey.dev/survey/63/approve",
                    "reject": "http://api.survey.dev/survey/63/reject"
                }
            }
        },
        {
            "user_id": 45,
            "email": "dwiagus@batan.go.id",
            "name": "Dwi Agus Wrihatno S Kom",
            "nip": "196508141986031003",
            "role": "Analisis Publikasi",
            "telephone_number": "021 7560915",
            "handphone_number": "081584645155",
            "approved_by": 45,
            "timestamp": {
                "created": {
                    "date": "2016-08-18 12:49:45",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Thu, Aug 18, 2016 12:49 PM",
                "updated": {
                    "date": "2016-08-18 12:49:45",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Aug 18, 2016 12:49 PM"
            },
            "links": {
                "self": "http://api.survey.dev/admin/correspondent/45"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.survey.dev/user/45"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/45"
                    }
                }
            },
            "survey": {
                "id": 5,
                "status": "terkirim",
                "links": {
                    "detail": "http://api.survey.dev/admin/survey/5",
                    "approve": "http://api.survey.dev/survey/5/approve",
                    "reject": "http://api.survey.dev/survey/5/reject"
                }
            }
        },
        {
            "user_id": 46,
            "email": "pspdl.615012@gmail.com",
            "name": "Paino SE",
            "nip": "196610091994031001",
            "role": "Penyaji Data Keuangan",
            "telephone_number": "0217563114",
            "handphone_number": "08129086720",
            "approved_by": 46,
            "timestamp": {
                "created": {
                    "date": "2016-08-18 13:07:11",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Thu, Aug 18, 2016 1:07 PM",
                "updated": {
                    "date": "2016-08-18 13:07:11",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Aug 18, 2016 1:07 PM"
            },
            "links": {
                "self": "http://api.survey.dev/admin/correspondent/46"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.survey.dev/user/46"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/46"
                    }
                }
            },
            "survey": {
                "id": 15,
                "status": "terkirim",
                "links": {
                    "detail": "http://api.survey.dev/admin/survey/15",
                    "approve": "http://api.survey.dev/survey/15/approve",
                    "reject": "http://api.survey.dev/survey/15/reject"
                }
            }
        },
        {
            "user_id": 47,
            "email": "herinatrisdyani@gmail.com",
            "name": "Herina Trisdyani",
            "nip": "196608131992032002",
            "role": "ANALIS KEPEGAWAIAN MUDA",
            "telephone_number": "02518372096",
            "handphone_number": "087882349075",
            "approved_by": 47,
            "timestamp": {
                "created": {
                    "date": "2016-08-18 13:50:21",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Thu, Aug 18, 2016 1:50 PM",
                "updated": {
                    "date": "2016-08-18 13:50:21",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Aug 18, 2016 1:50 PM"
            },
            "links": {
                "self": "http://api.survey.dev/admin/correspondent/47"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.survey.dev/user/47"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/47"
                    }
                }
            },
            "survey": {
                "id": 36,
                "status": "prosesvalidasi",
                "links": {
                    "detail": "http://api.survey.dev/admin/survey/36",
                    "approve": "http://api.survey.dev/survey/36/approve",
                    "reject": "http://api.survey.dev/survey/36/reject"
                }
            }
        },
        {
            "user_id": 48,
            "email": "bina.restituta@bppt.go.id",
            "name": "Bina Restituta",
            "nip": "198505272008012002",
            "role": "Kepala Seksi Pelayanan Jasa dan Kerjasama",
            "telephone_number": "0217563213",
            "handphone_number": "081319004774",
            "approved_by": 48,
            "timestamp": {
                "created": {
                    "date": "2016-08-18 13:57:27",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Thu, Aug 18, 2016 1:57 PM",
                "updated": {
                    "date": "2016-08-18 13:57:27",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Aug 18, 2016 1:57 PM"
            },
            "links": {
                "self": "http://api.survey.dev/admin/correspondent/48"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.survey.dev/user/48"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/48"
                    }
                }
            }
        },
        {
            "user_id": 49,
            "email": "mirza.wibisono@bppt.go.id",
            "name": "Mirza Wibisono",
            "nip": "196511121994011000",
            "role": "Perekayasa madya IV-A",
            "telephone_number": "021 75791324",
            "handphone_number": "85100552851",
            "approved_by": 49,
            "timestamp": {
                "created": {
                    "date": "2016-08-18 14:11:30",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Thu, Aug 18, 2016 2:11 PM",
                "updated": {
                    "date": "2016-08-18 14:11:30",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Aug 18, 2016 2:11 PM"
            },
            "links": {
                "self": "http://api.survey.dev/admin/correspondent/49"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.survey.dev/user/49"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/49"
                    }
                }
            },
            "survey": {
                "id": 12,
                "status": "terkirim",
                "links": {
                    "detail": "http://api.survey.dev/admin/survey/12",
                    "approve": "http://api.survey.dev/survey/12/approve",
                    "reject": "http://api.survey.dev/survey/12/reject"
                }
            }
        },
        {
            "user_id": 50,
            "email": "ocha.brpl@gmail.com",
            "name": "Ir  Rusmawati Zainy",
            "nip": "196607221999032001",
            "role": "Kepala Seksi Pelayanan Teknis Balai Penelitian Perikanan Laut",
            "telephone_number": "021 6602044",
            "handphone_number": "081310509096",
            "approved_by": 50,
            "timestamp": {
                "created": {
                    "date": "2016-08-18 14:13:21",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Thu, Aug 18, 2016 2:13 PM",
                "updated": {
                    "date": "2016-08-18 14:13:21",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Aug 18, 2016 2:13 PM"
            },
            "links": {
                "self": "http://api.survey.dev/admin/correspondent/50"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.survey.dev/user/50"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.survey.dev/admin/correspondent/50"
                    }
                }
            }
        }
    ],
    "meta": {
        "pagination": {
            "total": 188,
            "count": 10,
            "per_page": 10,
            "current_page": 5,
            "total_pages": 19,
            "links": {
                "previous": "http://api.survey.dev/admin/correspondent?include=surveystatus&page=4",
                "next": "http://api.survey.dev/admin/correspondent?include=surveystatus&page=6"
            }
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