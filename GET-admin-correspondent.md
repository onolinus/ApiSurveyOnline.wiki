#Description:
This endpoint to list of respondents.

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
            "name": "Martinus Helmiawan",
            "nip": "199005312014011001",
            "role": "Editor",
            "telephone_number": "021 3140228",
            "handphone_number": "085283868674",
            "approved_by": 1,
            "timestamp": {
                "created": {
                    "date": "2016-08-15 09:26:56.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Mon, Aug 15, 2016 9:26 AM",
                "updated": {
                    "date": "2016-08-15 09:26:56.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Mon, Aug 15, 2016 9:26 AM"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/user/1"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/admin/correspondent/1"
                    }
                }
            }
        },
        {
            "name": "Probo Herawani",
            "nip": "198602132010122001",
            "role": "Pengolah Data",
            "telephone_number": "021 3102046",
            "handphone_number": "08562696555",
            "approved_by": 2,
            "timestamp": {
                "created": {
                    "date": "2016-08-15 10:24:02.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Mon, Aug 15, 2016 10:24 AM",
                "updated": {
                    "date": "2016-08-15 10:24:02.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Mon, Aug 15, 2016 10:24 AM"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/user/2"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/admin/correspondent/2"
                    }
                }
            }
        },
        {
            "name": "Agus Widodo",
            "nip": "197108021990121001",
            "role": "Kabag Progam dan Anggaran",
            "telephone_number": "02175791390",
            "handphone_number": "08129263261",
            "approved_by": 3,
            "timestamp": {
                "created": {
                    "date": "2016-08-15 10:53:33.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Mon, Aug 15, 2016 10:53 AM",
                "updated": {
                    "date": "2016-08-15 10:53:33.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Mon, Aug 15, 2016 10:53 AM"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/user/3"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/admin/correspondent/3"
                    }
                }
            }
        },
        {
            "name": "Yayan Hikmayani",
            "nip": "196710041999032001",
            "role": "Kabid Perencana dan Kerjasama",
            "telephone_number": "64711583",
            "handphone_number": "08128723840",
            "approved_by": 4,
            "timestamp": {
                "created": {
                    "date": "2016-08-15 10:48:36.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Mon, Aug 15, 2016 10:48 AM",
                "updated": {
                    "date": "2016-08-15 10:48:36.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Mon, Aug 15, 2016 10:48 AM"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/user/4"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/admin/correspondent/4"
                    }
                }
            }
        },
        {
            "name": "Argoposo Cahyo Nugroho",
            "nip": "198805132015031007",
            "role": "Pengolah Data dan Informasi",
            "telephone_number": "0213101835",
            "handphone_number": "081392777557",
            "approved_by": 6,
            "timestamp": {
                "created": {
                    "date": "2016-08-15 11:50:44.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Mon, Aug 15, 2016 11:50 AM",
                "updated": {
                    "date": "2016-08-15 11:50:44.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Mon, Aug 15, 2016 11:50 AM"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/user/6"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/admin/correspondent/6"
                    }
                }
            }
        },
        {
            "name": "sukarman",
            "nip": "198002292009121001",
            "role": "Kasie Tata Operasional",
            "telephone_number": "0217520482",
            "handphone_number": "081382610429",
            "approved_by": 7,
            "timestamp": {
                "created": {
                    "date": "2016-08-15 14:53:48.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Mon, Aug 15, 2016 2:53 PM",
                "updated": {
                    "date": "2016-08-15 14:53:48.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Mon, Aug 15, 2016 2:53 PM"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/user/7"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/admin/correspondent/7"
                    }
                }
            }
        },
        {
            "name": "Rudi Hartono",
            "nip": "197304301999031001",
            "role": "Kasi KSPP",
            "telephone_number": "073623030",
            "handphone_number": "081367792207",
            "approved_by": 8,
            "timestamp": {
                "created": {
                    "date": "2016-08-15 14:26:23.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Mon, Aug 15, 2016 2:26 PM",
                "updated": {
                    "date": "2016-08-15 14:26:55.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Mon, Aug 15, 2016 2:26 PM"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/user/8"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/admin/correspondent/8"
                    }
                }
            }
        },
        {
            "name": "Annisa Dieni Lestari",
            "nip": "198602182014012001",
            "role": "Staf Bidang Pengelolaan Diseminasi dan Hasil Penelitian",
            "telephone_number": "021 7560929",
            "handphone_number": "081318755353",
            "approved_by": 9,
            "timestamp": {
                "created": {
                    "date": "2016-08-16 08:16:46.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Tue, Aug 16, 2016 8:16 AM",
                "updated": {
                    "date": "2016-08-16 08:16:46.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Tue, Aug 16, 2016 8:16 AM"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/user/9"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/admin/correspondent/9"
                    }
                }
            }
        },
        {
            "name": "Moch Isa Iskandar Sabana",
            "nip": "196002051993031001",
            "role": "Kepala Bidang Sumber Daya Kelitbangan",
            "telephone_number": "02172784644",
            "handphone_number": "081380857318",
            "approved_by": 10,
            "timestamp": {
                "created": {
                    "date": "2016-08-17 08:32:37.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Wed, Aug 17, 2016 8:32 AM",
                "updated": {
                    "date": "2016-08-17 08:32:37.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Wed, Aug 17, 2016 8:32 AM"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/user/10"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/admin/correspondent/10"
                    }
                }
            }
        },
        {
            "name": "Ir Heru Purwanta",
            "nip": "196601251993121001",
            "role": "Kepala Bagian Program dan Anggaran",
            "telephone_number": "021 7560536 ",
            "handphone_number": "0000000000000000",
            "approved_by": 11,
            "timestamp": {
                "created": {
                    "date": "2016-08-16 09:06:23.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Tue, Aug 16, 2016 9:06 AM",
                "updated": {
                    "date": "2016-08-16 09:07:20.000000",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Tue, Aug 16, 2016 9:07 AM"
            },
            "relationships": {
                "user": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/user/11"
                    }
                },
                "approved_by": {
                    "links": {
                        "related": "http://api.esurvei.ristekdikti.go.id/admin/correspondent/11"
                    }
                }
            }
        }
    ],
    "meta": {
        "pagination": {
            "total": 19,
            "count": 10,
            "per_page": 10,
            "current_page": 1,
            "total_pages": 2,
            "links": {
                "next": "http://api.esurvei.ristekdikti.go.id/admin/correspondent?page=2"
            }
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
    "message": "tidak ada data respondent"
  }
}
```