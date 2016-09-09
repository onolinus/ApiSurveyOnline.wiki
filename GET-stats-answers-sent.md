#Description:
This endpoint used to get report list of respondent, whose already submit the survey, group by lembaga.

### PRIVILEGE
`guest`, `validator`, `admin`

##Path Routing:
* stats/answers/sent

##Method:
**GET**

##Response sample:
### Success
```json
{
    "data": [
        {
            "id": "1",
            "name": "Lembaga Ilmu Pengetahuan Indonesia - LIPI",
            "type": "LPNK",
            "count": "5"
        },
        {
            "id": "3",
            "name": "Badan Tenaga Nuklir Nasional - BATAN",
            "type": "LPNK",
            "count": "2"
        },
        {
            "id": "4",
            "name": "Badan Pengkajian dan Penerapan Teknologi - BPPT",
            "type": "LPNK",
            "count": "6"
        },
        {
            "id": "5",
            "name": "Lembaga Penerbangan dan Antariksa Nasional - LAPAN",
            "type": "LPNK",
            "count": "1"
        },
        {
            "id": "8",
            "name": "Kementerian Riset, Teknologi dan Pendidikan Tinggi - Kemenristekdikti",
            "type": "LPK",
            "count": "1"
        },
        {
            "id": "9",
            "name": "Kementerian Pertanian - Kementan",
            "type": "LPK",
            "count": "8"
        },
        {
            "id": "10",
            "name": "Kementerian Kesehatan - Kemenkes",
            "type": "LPK",
            "count": "2"
        },
        {
            "id": "11",
            "name": "Kementerian Lingkungan Hidup dan Kehutanan - Kemen LHK",
            "type": "LPK",
            "count": "3"
        },
        {
            "id": "13",
            "name": "Kementerian Kelautan dan Perikanan - KKP",
            "type": "LPK",
            "count": "2"
        },
        {
            "id": "16",
            "name": "Kementerian Perindustrian - Kemenperin",
            "type": "LPK",
            "count": "2"
        }
    ]
}
```