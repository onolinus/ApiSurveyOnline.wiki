#Description:
This endpoint used to get report list of respondent group by lembaga.

### PRIVILEGE
`guest`, `validator`, `admin`

##Path Routing:
* stats/lembaga/countuser

##Method:
**GET**

##Response sample:
### Success
```json
{
    "data": [
        {
            "id": 1,
            "name": "Lembaga Ilmu Pengetahuan Indonesia - LIPI",
            "type": "LPNK",
            "count": 19
        },
        {
            "id": 2,
            "name": "Badan Standarisasi Nasional - BSN",
            "type": "LPNK",
            "count": 1
        },
        {
            "id": 3,
            "name": "Badan Tenaga Nuklir Nasional - BATAN",
            "type": "LPNK",
            "count": 9
        },
        {
            "id": 4,
            "name": "Badan Pengkajian dan Penerapan Teknologi - BPPT",
            "type": "LPNK",
            "count": 22
        },
        {
            "id": 5,
            "name": "Lembaga Penerbangan dan Antariksa Nasional - LAPAN",
            "type": "LPNK",
            "count": 4
        },
        {
            "id": 6,
            "name": "Badan Meteorologi, Klimatologi dan Geofisika - BMKG",
            "type": "LPNK",
            "count": 1
        },
        {
            "id": 7,
            "name": "Badan Pengawas Obat dan Makanan - BPOM",
            "type": "LPNK",
            "count": 1
        },
        {
            "id": 8,
            "name": "Kementerian Riset, Teknologi dan Pendidikan Tinggi - Kemenristekdikti",
            "type": "LPK",
            "count": 8
        },
        {
            "id": 9,
            "name": "Kementerian Pertanian - Kementan",
            "type": "LPK",
            "count": 21
        },
        {
            "id": 10,
            "name": "Kementerian Kesehatan - Kemenkes",
            "type": "LPK",
            "count": 6
        },
        {
            "id": 11,
            "name": "Kementerian Lingkungan Hidup dan Kehutanan - Kemen LHK",
            "type": "LPK",
            "count": 5
        },
        {
            "id": 12,
            "name": "Kementerian Pekerjaan Umum dan Perumahan Rakyat - Kemen PUPR",
            "type": "LPK",
            "count": 1
        },
        {
            "id": 13,
            "name": "Kementerian Kelautan dan Perikanan - KKP",
            "type": "LPK",
            "count": 8
        },
        {
            "id": 14,
            "name": "Kementerian Energi dan Sumber Daya Mineral - Kemen ESDM",
            "type": "LPK",
            "count": 2
        },
        {
            "id": 15,
            "name": "Badan Informasi Geospasial - BIG",
            "type": "LPNK"
        },
        {
            "id": 16,
            "name": "Kementerian Perindustrian - Kemenperin",
            "type": "LPK",
            "count": 4
        },
        {
            "id": 17,
            "name": "Kementerian Pertahanan - Kemenhan",
            "type": "LPK",
            "count": 1
        },
        {
            "id": 18,
            "name": "Kementerian Hukum dan Ham - Kumham",
            "type": "LPK",
            "count": 1
        }
    ]
}
```