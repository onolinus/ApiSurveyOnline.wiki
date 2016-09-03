#Description:
This endpoint to get data survey of an user.

### PRIVILEGE
`validator`

##Segment
- {user_id} : integer 

##Path Routing:
* validator/survey/{user_id}

##Method:
**GET**

##Response sample:
### Success
```json
{
    "data": {
        "id": 18,
        "status": "terkirim",
        "correspondent": {
            "id": "1"
        },
        "detail": {
            "answer1": {
                "status": "terkirim",
                "comment": "",
                "data": {
                    "total": 6185345000,
                    "percentage": 99
                }
            },
            "answer2": {
                "status": "terkirim",
                "comment": "",
                "data": {
                    "jumlah": 171010000
                }
            },
            "answer3": {
                "status": "terkirim",
                "comment": "",
                "data": {
                    "dipa_danapemerintah": 171010000,
                    "dipa_pnbp_perusahaanswasta": 0,
                    "dipa_pnbp_instansipemerintah": 0,
                    "dipa_pnbp_swastanonprofit": 0,
                    "dipa_pnbp_luarnegeri": 0,
                    "dipa_phln": 0,
                    "nondipa_insentif_ristekdikti": 0,
                    "nondipa_insentif_dalamnegeri": 0,
                    "nondipa_insentif_researchgrant": 0
                }
            },
            "answer4": {
                "status": "terkirim",
                "comment": "",
                "data": {
                    "belanja_pegawai_upah": 10000000,
                    "belanja_modal_properti": 0,
                    "belanja_modal_mesin": 0,
                    "belanja_operasional_maintenance": 161010000
                }
            },
            "answer5": {
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 54,
                        "code": "07.01",
                        "percentage": 100,
                        "links": {
                            "researchfields": "http://api.survey.dev/researchfields/07.01"
                        }
                    }
                ]
            },
            "answer6": {
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 58,
                        "code": "10.01",
                        "percentage": 100,
                        "links": {
                            "socioeconomics": "http://api.survey.dev/socioeconomics/10.01"
                        }
                    }
                ]
            },
            "answer7": {
                "status": "terkirim",
                "comment": "",
                "data": {
                    "penelitian_dasar": 0,
                    "penelitian_terapan": 171010000,
                    "pengembangan_eksperimental": 0
                }
            },
            "answer9a": {
                "status": "terkirim",
                "comment": "",
                "data": {
                    "total_pegawai": 25
                }
            },
            "answer9b": {
                "status": "terkirim",
                "comment": "",
                "data": {
                    "peneliti_fungsional_peneliti_s1_l": 0,
                    "peneliti_fungsional_peneliti_s1_p": 0,
                    "peneliti_fungsional_peneliti_s1_fte_l": 0,
                    "peneliti_fungsional_peneliti_s1_fte_p": 0,
                    "peneliti_fungsional_peneliti_s2_l": 0,
                    "peneliti_fungsional_peneliti_s2_p": 1,
                    "peneliti_fungsional_peneliti_s2_fte_l": 0,
                    "peneliti_fungsional_peneliti_s2_fte_p": 0.05,
                    "peneliti_fungsional_peneliti_s3_l": 0,
                    "peneliti_fungsional_peneliti_s3_p": 0,
                    "peneliti_fungsional_peneliti_s3_fte_l": 0,
                    "peneliti_fungsional_peneliti_s3_fte_p": 0,
                    "peneliti_fungsional_nonpeneliti_s1_l": 1,
                    "peneliti_fungsional_nonpeneliti_s1_p": 0,
                    "peneliti_fungsional_nonpeneliti_s1_fte_l": 0.05,
                    "peneliti_fungsional_nonpeneliti_s1_fte_p": 0,
                    "peneliti_fungsional_nonpeneliti_s2_l": 0,
                    "peneliti_fungsional_nonpeneliti_s2_p": 0,
                    "peneliti_fungsional_nonpeneliti_s2_fte_l": 0,
                    "peneliti_fungsional_nonpeneliti_s2_fte_p": 0,
                    "peneliti_fungsional_nonpeneliti_s3_l": 0,
                    "peneliti_fungsional_nonpeneliti_s3_p": 0,
                    "peneliti_fungsional_nonpeneliti_s3_fte_l": 0,
                    "peneliti_fungsional_nonpeneliti_s3_fte_p": 0,
                    "peneliti_nonfungsional_s1_l": 1,
                    "peneliti_nonfungsional_s1_p": 0,
                    "peneliti_nonfungsional_s1_fte_l": 0.05,
                    "peneliti_nonfungsional_s1_fte_p": 0,
                    "peneliti_nonfungsional_s2_l": 0,
                    "peneliti_nonfungsional_s2_p": 0,
                    "peneliti_nonfungsional_s2_fte_l": 0,
                    "peneliti_nonfungsional_s2_fte_p": 0,
                    "peneliti_nonfungsional_s3_l": 0,
                    "peneliti_nonfungsional_s3_p": 0,
                    "peneliti_nonfungsional_s3_fte_l": 0,
                    "peneliti_nonfungsional_s3_fte_p": 0,
                    "teknisi_s1_l": 1,
                    "teknisi_s1_p": 0,
                    "teknisi_s1_fte_l": 0.05,
                    "teknisi_s1_fte_p": 0,
                    "teknisi_d3_l": 0,
                    "teknisi_d3_p": 0,
                    "teknisi_d3_fte_l": 0,
                    "teknisi_d3_fte_p": 0,
                    "teknisi_belowd3_l": 0,
                    "teknisi_belowd3_p": 0,
                    "teknisi_belowd3_fte_l": 0,
                    "teknisi_belowd3_fte_p": 0,
                    "staffpendukung_s1_l": 0,
                    "staffpendukung_s1_p": 0,
                    "staffpendukung_s1_fte_l": 0,
                    "staffpendukung_s1_fte_p": 0,
                    "staffpendukung_d3_l": 0,
                    "staffpendukung_d3_p": 0,
                    "staffpendukung_d3_fte_l": 0,
                    "staffpendukung_d3_fte_p": 0,
                    "staffpendukung_belowd3_l": 0,
                    "staffpendukung_belowd3_p": 0,
                    "staffpendukung_belowd3_fte_l": 0,
                    "staffpendukung_belowd3_fte_p": 0
                }
            },
            "answer9c": {
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 63,
                        "s1_l": 1,
                        "s1_p": 0,
                        "s2_l": 0,
                        "s2_p": 1,
                        "s3_l": 0,
                        "s3_p": 0,
                        "code": "1203",
                        "links": {
                            "bidangilmu": "http://api.survey.dev/bidangilmu/1203"
                        }
                    },
                    {
                        "id": 64,
                        "s1_l": 1,
                        "s1_p": 0,
                        "s2_l": 0,
                        "s2_p": 0,
                        "s3_l": 0,
                        "s3_p": 0,
                        "code": "6299",
                        "links": {
                            "bidangilmu": "http://api.survey.dev/bidangilmu/6299"
                        }
                    }
                ]
            },
            "answer11": {
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 30,
                        "code": "08.18",
                        "nama_jurnal": "Jurnal Teknologi Indonesia",
                        "jumlah": "1",
                        "links": {
                            "researchfields": "http://api.survey.dev/researchfields/08.18"
                        }
                    }
                ]
            },
            "answer15a": {
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 24,
                        "nama_barang": "E-Service Penerbitan Ilmiah LIPI Press",
                        "terkomersialisasi": 0,
                        "tahun": 2015
                    }
                ]
            },
            "answer15b": {
                "status": "terkirim",
                "comment": "",
                "data": [
                    {
                        "id": 22,
                        "nama_jasa": "Tidak ada",
                        "pengguna_jasa": "Tidak ada",
                        "tahun": 2015
                    }
                ]
            },
            "answer18": {
                "status": "terkirim",
                "comment": "",
                "data": {
                    "comment": "Beberapa fitur dalam survei online ini masih perlu diperbaiki jika masih akan dterus digunakan untuk kegiatan yang sama di tahun-tahun berikutnya."
                }
            }
        },
        "timestamp": {
            "created": {
                "date": "2016-08-29 14:08:39",
                "timezone_type": 3,
                "timezone": "Asia/Jakarta"
            },
            "created_string": "Mon, Aug 29, 2016 2:08 PM",
            "updated": {
                "date": "2016-08-29 14:08:39",
                "timezone_type": 3,
                "timezone": "Asia/Jakarta"
            },
            "updated_string": "Mon, Aug 29, 2016 2:08 PM"
        },
        "links": {
            "self": "http://api.survey.dev/validator/survey/1"
        },
        "relationships": {
            "correspondent": {
                "links": {
                    "related": "http://api.survey.dev/admin/correspondent/1"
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
}```