#Description:
This endpoint to get detail data survey of an respondent.

### PRIVILEGE
`validator`

##Segment
- {correspondent_id} : integer 

##Path Routing:
* correspondent/{correspondent_id}/survey/detail

##Method:
**GET**

##Response sample:
### Success
```json
{
    "data": {
        "id": 1,
        "status": "terkirim",
        "correspondent": {
            "id": "2"
        },
        "detail": {
            "answer1": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": {
                    "total": 500000000,
                    "percentage": 95
                },
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers1",
                    "approve": "http://api.survey.dev/survey/1/answers1/approve",
                    "reject": "http://api.survey.dev/survey/1/answers1/reject"
                }
            },
            "answer2": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": {
                    "jumlah": 400000000
                },
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers2",
                    "approve": "http://api.survey.dev/survey/1/answers2/approve",
                    "reject": "http://api.survey.dev/survey/1/answers2/reject"
                }
            },
            "answer3": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": {
                    "dipa_danapemerintah": 50000000,
                    "dipa_pnbp_perusahaanswasta": 50000000,
                    "dipa_pnbp_instansipemerintah": 100000000,
                    "dipa_pnbp_swastanonprofit": 100000000,
                    "dipa_pnbp_luarnegeri": 50000000,
                    "dipa_phln": 20000000,
                    "nondipa_insentif_ristekdikti": 30000000,
                    "nondipa_insentif_dalamnegeri": 0,
                    "nondipa_insentif_researchgrant": 0
                },
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers3",
                    "approve": "http://api.survey.dev/survey/1/answers3/approve",
                    "reject": "http://api.survey.dev/survey/1/answers3/reject"
                }
            },
            "answer4": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": {
                    "belanja_pegawai_upah": 100000000,
                    "belanja_modal_properti": 100000000,
                    "belanja_modal_mesin": 100000000,
                    "belanja_operasional_maintenance": 100000000
                },
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers4",
                    "approve": "http://api.survey.dev/survey/1/answers4/approve",
                    "reject": "http://api.survey.dev/survey/1/answers4/reject"
                }
            },
            "answer5": {
                "id": 2,
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 2,
                        "code": "01.01",
                        "percentage": 20,
                        "links": {
                            "researchfields": "http://api.survey.dev/researchfields/01.01"
                        }
                    },
                    {
                        "id": 1,
                        "code": "01.02",
                        "percentage": 80,
                        "links": {
                            "researchfields": "http://api.survey.dev/researchfields/01.02"
                        }
                    }
                ],
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers5",
                    "approve": "http://api.survey.dev/survey/1/answers5/approve",
                    "reject": "http://api.survey.dev/survey/1/answers5/reject"
                }
            },
            "answer6": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 1,
                        "code": "01.05",
                        "percentage": 80,
                        "links": {
                            "socioeconomics": "http://api.survey.dev/socioeconomics/01.05"
                        }
                    },
                    {
                        "id": 3,
                        "code": "02.01",
                        "percentage": 0,
                        "links": {
                            "socioeconomics": "http://api.survey.dev/socioeconomics/02.01"
                        }
                    },
                    {
                        "id": 2,
                        "code": "02.05",
                        "percentage": 20,
                        "links": {
                            "socioeconomics": "http://api.survey.dev/socioeconomics/02.05"
                        }
                    }
                ],
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers6",
                    "approve": "http://api.survey.dev/survey/1/answers6/approve",
                    "reject": "http://api.survey.dev/survey/1/answers6/reject"
                }
            },
            "answer7": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": {
                    "penelitian_dasar": 200000000,
                    "penelitian_terapan": 100000000,
                    "pengembangan_eksperimental": 100000000
                },
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers7",
                    "approve": "http://api.survey.dev/survey/1/answers7/approve",
                    "reject": "http://api.survey.dev/survey/1/answers7/reject"
                }
            },
            "answer8": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 1,
                        "institusi": "Perguruan Tinggi",
                        "jumlah_dana": 100000000
                    },
                    {
                        "id": 2,
                        "institusi": "Industri",
                        "jumlah_dana": 100000000
                    }
                ],
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers8",
                    "approve": "http://api.survey.dev/survey/1/answers8/approve",
                    "reject": "http://api.survey.dev/survey/1/answers8/reject"
                }
            },
            "answer9a": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": {
                    "total_pegawai": 10
                },
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers9a",
                    "approve": "http://api.survey.dev/survey/1/answers9a/approve",
                    "reject": "http://api.survey.dev/survey/1/answers9a/reject"
                }
            },
            "answer9b": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": {
                    "peneliti_fungsional_peneliti_s1_l": 2,
                    "peneliti_fungsional_peneliti_s1_p": 2,
                    "peneliti_fungsional_peneliti_s1_fte_l": 0.8,
                    "peneliti_fungsional_peneliti_s1_fte_p": 0.2,
                    "peneliti_fungsional_peneliti_s2_l": 1,
                    "peneliti_fungsional_peneliti_s2_p": 1,
                    "peneliti_fungsional_peneliti_s2_fte_l": 2,
                    "peneliti_fungsional_peneliti_s2_fte_p": 1,
                    "peneliti_fungsional_peneliti_s3_l": 1,
                    "peneliti_fungsional_peneliti_s3_p": 1,
                    "peneliti_fungsional_peneliti_s3_fte_l": 1,
                    "peneliti_fungsional_peneliti_s3_fte_p": 1.5,
                    "peneliti_fungsional_nonpeneliti_s1_l": 2,
                    "peneliti_fungsional_nonpeneliti_s1_p": 2,
                    "peneliti_fungsional_nonpeneliti_s1_fte_l": 1,
                    "peneliti_fungsional_nonpeneliti_s1_fte_p": 1,
                    "peneliti_fungsional_nonpeneliti_s2_l": 2,
                    "peneliti_fungsional_nonpeneliti_s2_p": 2,
                    "peneliti_fungsional_nonpeneliti_s2_fte_l": 1,
                    "peneliti_fungsional_nonpeneliti_s2_fte_p": 1,
                    "peneliti_fungsional_nonpeneliti_s3_l": 2,
                    "peneliti_fungsional_nonpeneliti_s3_p": 3,
                    "peneliti_fungsional_nonpeneliti_s3_fte_l": 1,
                    "peneliti_fungsional_nonpeneliti_s3_fte_p": 1,
                    "peneliti_nonfungsional_s1_l": 2,
                    "peneliti_nonfungsional_s1_p": 2,
                    "peneliti_nonfungsional_s1_fte_l": 0.8,
                    "peneliti_nonfungsional_s1_fte_p": 0.7,
                    "peneliti_nonfungsional_s2_l": 2,
                    "peneliti_nonfungsional_s2_p": 2,
                    "peneliti_nonfungsional_s2_fte_l": 0.9,
                    "peneliti_nonfungsional_s2_fte_p": 0.7,
                    "peneliti_nonfungsional_s3_l": 2,
                    "peneliti_nonfungsional_s3_p": 2,
                    "peneliti_nonfungsional_s3_fte_l": 0.8,
                    "peneliti_nonfungsional_s3_fte_p": 0.6,
                    "teknisi_s1_l": 2,
                    "teknisi_s1_p": 2,
                    "teknisi_s1_fte_l": 0.9,
                    "teknisi_s1_fte_p": 1,
                    "teknisi_d3_l": 2,
                    "teknisi_d3_p": 2,
                    "teknisi_d3_fte_l": 0.8,
                    "teknisi_d3_fte_p": 1,
                    "teknisi_belowd3_l": 2,
                    "teknisi_belowd3_p": 2,
                    "teknisi_belowd3_fte_l": 0.8,
                    "teknisi_belowd3_fte_p": 0.6,
                    "staffpendukung_s1_l": 2,
                    "staffpendukung_s1_p": 2,
                    "staffpendukung_s1_fte_l": 1,
                    "staffpendukung_s1_fte_p": 4,
                    "staffpendukung_d3_l": 2,
                    "staffpendukung_d3_p": 2,
                    "staffpendukung_d3_fte_l": 1,
                    "staffpendukung_d3_fte_p": 1,
                    "staffpendukung_belowd3_l": 2,
                    "staffpendukung_belowd3_p": 2,
                    "staffpendukung_belowd3_fte_l": 1,
                    "staffpendukung_belowd3_fte_p": 1
                },
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers9b",
                    "approve": "http://api.survey.dev/survey/1/answers9b/approve",
                    "reject": "http://api.survey.dev/survey/1/answers9b/reject"
                }
            },
            "answer9c": {
                "id": 2,
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 2,
                        "s1_l": 0,
                        "s1_p": 0,
                        "s2_l": 0,
                        "s2_p": 0,
                        "s3_l": 0,
                        "s3_p": 4,
                        "code": "1199",
                        "links": {
                            "bidangilmu": "http://api.survey.dev/bidangilmu/1199"
                        }
                    },
                    {
                        "id": 1,
                        "s1_l": 6,
                        "s1_p": 6,
                        "s2_l": 5,
                        "s2_p": 5,
                        "s3_l": 5,
                        "s3_p": 2,
                        "code": "1203",
                        "links": {
                            "bidangilmu": "http://api.survey.dev/bidangilmu/1203"
                        }
                    }
                ],
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers9c",
                    "approve": "http://api.survey.dev/survey/1/answers9c/approve",
                    "reject": "http://api.survey.dev/survey/1/answers9c/reject"
                }
            },
            "answer10": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": {
                    "jumlah_peneliti_pemerintah": 5,
                    "jumlah_peneliti_perguruantinggi": 0,
                    "jumlah_peneliti_industri": 5,
                    "jumlah_peneliti_lembagaswadaya": 0,
                    "jumlah_peneliti_asing": 0
                },
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers10",
                    "approve": "http://api.survey.dev/survey/1/answers10/approve",
                    "reject": "http://api.survey.dev/survey/1/answers10/reject"
                }
            },
            "answer11": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 1,
                        "code": "01.01",
                        "nama_jurnal": "Jurnal A",
                        "jumlah": "20",
                        "links": {
                            "researchfields": "http://api.survey.dev/researchfields/01.01"
                        }
                    },
                    {
                        "id": 2,
                        "code": "02.02",
                        "nama_jurnal": "Jurnal B",
                        "jumlah": "10",
                        "links": {
                            "researchfields": "http://api.survey.dev/researchfields/02.02"
                        }
                    }
                ],
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers11",
                    "approve": "http://api.survey.dev/survey/1/answers11/approve",
                    "reject": "http://api.survey.dev/survey/1/answers11/reject"
                }
            },
            "answer12": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 1,
                        "code": "02.04",
                        "nama_jurnal": "Jurnal A",
                        "jumlah": "5",
                        "links": {
                            "researchfields": "http://api.survey.dev/researchfields/02.04"
                        }
                    },
                    {
                        "id": 2,
                        "code": "02.04",
                        "nama_jurnal": "Jurnal B",
                        "jumlah": "3",
                        "links": {
                            "researchfields": "http://api.survey.dev/researchfields/02.04"
                        }
                    }
                ],
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers12",
                    "approve": "http://api.survey.dev/survey/1/answers12/approve",
                    "reject": "http://api.survey.dev/survey/1/answers12/reject"
                }
            },
            "answer13": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 1,
                        "nama_peneliti": "Peneliti A",
                        "nama_seminar": "Seminar A",
                        "negara_penyelenggara_seminar": "Korea"
                    },
                    {
                        "id": 2,
                        "nama_peneliti": "Peneliti B",
                        "nama_seminar": "Seminar B",
                        "negara_penyelenggara_seminar": "Amerika"
                    }
                ],
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers13",
                    "approve": "http://api.survey.dev/survey/1/answers13/approve",
                    "reject": "http://api.survey.dev/survey/1/answers13/reject"
                }
            },
            "answer14": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 1,
                        "nama_penerima_award": "Peneliti A",
                        "nama_award": "Award A",
                        "institusi_pemberi_award": "Institusi A"
                    },
                    {
                        "id": 2,
                        "nama_penerima_award": "Peneliti B",
                        "nama_award": "Award B",
                        "institusi_pemberi_award": "Institusi B"
                    }
                ],
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers14",
                    "approve": "http://api.survey.dev/survey/1/answers14/approve",
                    "reject": "http://api.survey.dev/survey/1/answers14/reject"
                }
            },
            "answer15a": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 1,
                        "nama_barang": "Barang A",
                        "terkomersialisasi": 0,
                        "tahun": 2013
                    },
                    {
                        "id": 2,
                        "nama_barang": "Barang B",
                        "terkomersialisasi": 1,
                        "tahun": 2014
                    },
                    {
                        "id": 3,
                        "nama_barang": "Barang C",
                        "terkomersialisasi": 1,
                        "tahun": 2015
                    }
                ],
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers15a",
                    "approve": "http://api.survey.dev/survey/1/answers15a/approve",
                    "reject": "http://api.survey.dev/survey/1/answers15a/reject"
                }
            },
            "answer15b": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 1,
                        "nama_jasa": "Jasa A",
                        "pengguna_jasa": "Pengguna A",
                        "tahun": 2013
                    },
                    {
                        "id": 2,
                        "nama_jasa": "Jasa B",
                        "pengguna_jasa": "Pengguna B",
                        "tahun": 2014
                    },
                    {
                        "id": 3,
                        "nama_jasa": "Jasa C",
                        "pengguna_jasa": "Pengguna C",
                        "tahun": 2015
                    }
                ],
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers15b",
                    "approve": "http://api.survey.dev/survey/1/answers15b/approve",
                    "reject": "http://api.survey.dev/survey/1/answers15b/reject"
                }
            },
            "answer16a": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 1,
                        "usulan_paten": 1,
                        "usulan_patensederhana": 1,
                        "disetujui_paten": 1,
                        "disetujui_patensederhana": 1,
                        "terkomersialisasi_paten": 1,
                        "terkomersialisasi_patensederhana": 1
                    },
                    {
                        "id": 2,
                        "usulan_paten": 2,
                        "usulan_patensederhana": 2,
                        "disetujui_paten": 2,
                        "disetujui_patensederhana": 2,
                        "terkomersialisasi_paten": 1,
                        "terkomersialisasi_patensederhana": 1
                    },
                    {
                        "id": 3,
                        "usulan_paten": 2,
                        "usulan_patensederhana": 2,
                        "disetujui_paten": 2,
                        "disetujui_patensederhana": 1,
                        "terkomersialisasi_paten": 1,
                        "terkomersialisasi_patensederhana": 0
                    }
                ],
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers16a",
                    "approve": "http://api.survey.dev/survey/1/answers16a/approve",
                    "reject": "http://api.survey.dev/survey/1/answers16a/reject"
                }
            },
            "answer16b": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": {
                    "jumlah_patenluarnegeri": 2
                },
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers16b",
                    "approve": "http://api.survey.dev/survey/1/answers16b/approve",
                    "reject": "http://api.survey.dev/survey/1/answers16b/reject"
                }
            },
            "answer17": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 1,
                        "lisensi": 0,
                        "tahun": 2013,
                        "nilai": 200000000
                    },
                    {
                        "id": 2,
                        "lisensi": 0,
                        "tahun": 2014,
                        "nilai": 100000000
                    },
                    {
                        "id": 3,
                        "lisensi": 0,
                        "tahun": 2015,
                        "nilai": 100000000
                    }
                ],
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers17",
                    "approve": "http://api.survey.dev/survey/1/answers17/approve",
                    "reject": "http://api.survey.dev/survey/1/answers17/reject"
                }
            },
            "answer18": {
                "id": 1,
                "status": "terkirim",
                "comment": "",
                "data": {
                    "comment": "Komentar "
                },
                "links": {
                    "self": "http://api.survey.dev/survey/1/answers18",
                    "approve": "http://api.survey.dev/survey/1/answers18/approve",
                    "reject": "http://api.survey.dev/survey/1/answers18/reject"
                }
            }
        },
        "timestamp": {
            "created": {
                "date": "2016-08-21 06:11:58",
                "timezone_type": 3,
                "timezone": "Asia/Jakarta"
            },
            "created_string": "Sun, Aug 21, 2016 6:11 AM",
            "updated": {
                "date": "2016-08-21 06:11:58",
                "timezone_type": 3,
                "timezone": "Asia/Jakarta"
            },
            "updated_string": "Sun, Aug 21, 2016 6:11 AM"
        },
        "links": {
            "self": "http://api.survey.dev/correspondent/2/survey/detail"
        },
        "relationships": {
            "correspondent": {
                "links": {
                    "related": "http://api.survey.dev/admin/correspondent/2"
                }
            }
        }
    }
}
```

### Error : User not found
```json
{
    "error": {
        "code": "GEN-NOT-FOUND",
        "http_code": 404,
        "message": [
            "data user tidak ditemukan"
        ]
    }
}
```