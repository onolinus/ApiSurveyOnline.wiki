#Description:
This endpoint used to get list of survey data which is handled by validator, for all survey `status`.

### PRIVILEGE
`validator`

##Path Routing:
* validator/survey
* validator/survey?include=correspondent
* validator/survey?include=correspondent,approvedby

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

### Success : with param include `correspondent`
```json
{
    "data": [
        {
            "id": 3,
            "status": "terkirim",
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
                    "date": "2016-08-22 15:40:40",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Mon, Aug 22, 2016 3:40 PM"
            },
            "links": {
                "self": "http://api.survey.dev/correspondent/68/survey/detail"
            },
            "relationships": {
                "correspondent": {
                    "user_id": 68,
                    "name": "Drh. Aulia Evi Susanti, M.Sc",
                    "nip": "198304022008012016",
                    "role": "Peneliti Muda / Plh. Kepala Seksi Kerjasama dan Pelayanan Pengkajian",
                    "telephone_number": "0711 410155",
                    "handphone_number": "081315265391",
                    "timestamp": {
                        "created": {
                            "date": "2016-08-22 09:55:07",
                            "timezone_type": 3,
                            "timezone": "Asia/Jakarta"
                        },
                        "created_string": "Mon, Aug 22, 2016 9:55 AM",
                        "updated": {
                            "date": "2016-08-24 11:41:32",
                            "timezone_type": 3,
                            "timezone": "Asia/Jakarta"
                        },
                        "updated_string": "Wed, Aug 24, 2016 11:41 AM"
                    }
                }
            }
        },
        {
            "id": 34,
            "status": "terkirim",
            "correspondent": {
                "id": "55"
            },
            "timestamp": {
                "created": {
                    "date": "2016-09-01 10:33:21",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Thu, Sep 1, 2016 10:33 AM",
                "updated": {
                    "date": "2016-09-01 10:33:21",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Sep 1, 2016 10:33 AM"
            },
            "links": {
                "self": "http://api.survey.dev/correspondent/55/survey/detail"
            },
            "relationships": {
                "correspondent": {
                    "user_id": 55,
                    "name": "Irfan Ansori",
                    "nip": "198401062014021002",
                    "role": "Staf",
                    "telephone_number": "021 75875944",
                    "handphone_number": "087780754908",
                    "timestamp": {
                        "created": {
                            "date": "2016-08-18 14:22:47",
                            "timezone_type": 3,
                            "timezone": "Asia/Jakarta"
                        },
                        "created_string": "Thu, Aug 18, 2016 2:22 PM",
                        "updated": {
                            "date": "2016-08-18 14:22:47",
                            "timezone_type": 3,
                            "timezone": "Asia/Jakarta"
                        },
                        "updated_string": "Thu, Aug 18, 2016 2:22 PM"
                    }
                }
            }
        }
    ],
    "meta": {
        "pagination": {
            "total": 2,
            "count": 2,
            "per_page": 10,
            "current_page": 1,
            "total_pages": 1,
            "links": []
        }
    }
}
```

### Success : with param include `correspondent,approvedby`
```json
{
    "data": [
        {
            "id": 3,
            "status": "terkirim",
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
                    "date": "2016-08-22 15:40:40",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Mon, Aug 22, 2016 3:40 PM"
            },
            "links": {
                "self": "http://api.survey.dev/correspondent/68/survey/detail"
            },
            "relationships": {
                "correspondent": {
                    "user_id": 68,
                    "name": "Drh. Aulia Evi Susanti, M.Sc",
                    "nip": "198304022008012016",
                    "role": "Peneliti Muda / Plh. Kepala Seksi Kerjasama dan Pelayanan Pengkajian",
                    "telephone_number": "0711 410155",
                    "handphone_number": "081315265391",
                    "timestamp": {
                        "created": {
                            "date": "2016-08-22 09:55:07",
                            "timezone_type": 3,
                            "timezone": "Asia/Jakarta"
                        },
                        "created_string": "Mon, Aug 22, 2016 9:55 AM",
                        "updated": {
                            "date": "2016-08-24 11:41:32",
                            "timezone_type": 3,
                            "timezone": "Asia/Jakarta"
                        },
                        "updated_string": "Wed, Aug 24, 2016 11:41 AM"
                    },
                    "approved_by": {
                        "name": "Dr. Harmanto, M.Eng",
                        "nip": "196711231993031001",
                        "role": "Kepala BPTP Sumatera Selatan",
                        "lembaga": {
                            "id": 9,
                            "name": "Kementerian Pertanian - Kementan",
                            "type": "LPK"
                        },
                        "puslit": "Balai Pengkajian Teknologi Pertanian Sumatera Selatan",
                        "alamat": "Jl. Kol. H. Barlian No. 83 Km. 6 Palembang 30153",
                        "timestamp": {
                            "created": {
                                "date": "2016-08-22 09:55:07",
                                "timezone_type": 3,
                                "timezone": "Asia/Jakarta"
                            },
                            "created_string": "Mon, Aug 22, 2016 9:55 AM",
                            "updated": {
                                "date": "2016-08-22 09:55:07",
                                "timezone_type": 3,
                                "timezone": "Asia/Jakarta"
                            },
                            "updated_string": "Mon, Aug 22, 2016 9:55 AM"
                        }
                    }
                }
            }
        },
        {
            "id": 34,
            "status": "terkirim",
            "correspondent": {
                "id": "55"
            },
            "timestamp": {
                "created": {
                    "date": "2016-09-01 10:33:21",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "created_string": "Thu, Sep 1, 2016 10:33 AM",
                "updated": {
                    "date": "2016-09-01 10:33:21",
                    "timezone_type": 3,
                    "timezone": "Asia/Jakarta"
                },
                "updated_string": "Thu, Sep 1, 2016 10:33 AM"
            },
            "links": {
                "self": "http://api.survey.dev/correspondent/55/survey/detail"
            },
            "relationships": {
                "correspondent": {
                    "user_id": 55,
                    "name": "Irfan Ansori",
                    "nip": "198401062014021002",
                    "role": "Staf",
                    "telephone_number": "021 75875944",
                    "handphone_number": "087780754908",
                    "timestamp": {
                        "created": {
                            "date": "2016-08-18 14:22:47",
                            "timezone_type": 3,
                            "timezone": "Asia/Jakarta"
                        },
                        "created_string": "Thu, Aug 18, 2016 2:22 PM",
                        "updated": {
                            "date": "2016-08-18 14:22:47",
                            "timezone_type": 3,
                            "timezone": "Asia/Jakarta"
                        },
                        "updated_string": "Thu, Aug 18, 2016 2:22 PM"
                    },
                    "approved_by": {
                        "name": "Rizqon Fajar",
                        "nip": "196611291986121001",
                        "role": "Direktur",
                        "lembaga": {
                            "id": 4,
                            "name": "Badan Pengkajian dan Penerapan Teknologi - BPPT",
                            "type": "LPNK"
                        },
                        "puslit": "Pusat Teknologi Industri dan Sistem Transportasi",
                        "alamat": "Gedung Teknologi II (251), Lt. 3 Kawasan Puspiptek Serpong, Tangerang Selatan",
                        "timestamp": {
                            "created": {
                                "date": "2016-08-18 14:22:47",
                                "timezone_type": 3,
                                "timezone": "Asia/Jakarta"
                            },
                            "created_string": "Thu, Aug 18, 2016 2:22 PM",
                            "updated": {
                                "date": "2016-08-18 15:42:46",
                                "timezone_type": 3,
                                "timezone": "Asia/Jakarta"
                            },
                            "updated_string": "Thu, Aug 18, 2016 3:42 PM"
                        }
                    }
                }
            }
        }
    ],
    "meta": {
        "pagination": {
            "total": 2,
            "count": 2,
            "per_page": 10,
            "current_page": 1,
            "total_pages": 1,
            "links": []
        }
    }
}
```