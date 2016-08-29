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
  "answer1_total": "500.000.000,00",
  "answer1_percentage": "95",
  "answer2_jumlah": "400.000.000,00",
  "answer3_dipa_danapemerintah": "50.000.000,00",
  "answer3_dipa_pnbp_perusahaanswasta": "50.000.000,00",
  "answer3_dipa_pnbp_instansipemerintah": "100.000.000,00",
  "answer3_dipa_pnbp_swastanonprofit": "100.000.000,00",
  "answer3_dipa_pnbp_luarnegeri": "50.000.000,00",
  "answer3_dipa_phln": "20.000.000,00",
  "answer3_nondipa_insentif_ristekdikti": "30.000.000,00",
  "answer3_nondipa_insentif_dalamnegeri": "0,00",
  "answer3_nondipa_insentif_researchgrant": "0,00",
  "answer4_belanja_pegawai_upah": "100.000.000,00",
  "answer4_belanja_modal_properti": "100.000.000,00",
  "answer4_belanja_modal_mesin": "100.000.000,00",
  "answer4_belanja_operasional_maintenance": "100.000.000,00",
  "answer5_code": {
    "1": "01.01",
    "2": "01.02"
  },
  "answer5_percentage": {
    "1": "20",
    "2": "80"
  },
  "answer6_code": {
    "1": "01.05",
    "2": "02.01",
    "3": "02.05"
  },
  "answer6_percentage": {
    "1": "80",
    "2": "0",
    "3": "20"
  },
  "answer7_penelitian_dasar": "200.000.000,00",
  "answer7_penelitian_terapan": "100.000.000,00",
  "answer7_pengembangan_eksperimental": "100.000.000,00",
  "answer8_institusi": {
    "1": "Perguruan Tinggi",
    "2": "Industri"
  },
  "answer8_jumlah_dana": {
    "1": "100.000.000,00",
    "2": "100.000.000,00"
  },
  "question8_switch": "on",
  "answer9a_total_pegawai": "10",
  "answer9b_total_peneliti_fungsional_s3_l": "1",
  "answer9b_total_peneliti_fungsional_s3_p": "1",
  "answer9b_total_peneliti_fungsional_s3_fte_l": "1.00",
  "answer9b_total_peneliti_fungsional_s3_fte_p": "1.50",
  "answer9b_total_peneliti_fungsional_s2_l": "1",
  "answer9b_total_peneliti_fungsional_s2_p": "1",
  "answer9b_total_peneliti_fungsional_s2_fte_l": "2.00",
  "answer9b_total_peneliti_fungsional_s2_fte_p": "1.00",
  "answer9b_total_peneliti_fungsional_s1_l": "2",
  "answer9b_total_peneliti_fungsional_s1_p": "2",
  "answer9b_total_peneliti_fungsional_s1_fte_l": "0.80",
  "answer9b_total_peneliti_fungsional_s1_fte_p": "0.20",
  "answer9b_total_nonpeneliti_fungsional_s3_l": "2",
  "answer9b_total_nonpeneliti_fungsional_s3_p": "3",
  "answer9b_total_nonpeneliti_fungsional_s3_fte_l": "1.00",
  "answer9b_total_nonpeneliti_fungsional_s3_fte_p": "1.00",
  "answer9b_total_nonpeneliti_fungsional_s2_l": "2",
  "answer9b_total_nonpeneliti_fungsional_s2_p": "2",
  "answer9b_total_nonpeneliti_fungsional_s2_fte_l": "1.00",
  "answer9b_total_nonpeneliti_fungsional_s2_fte_p": "1.00",
  "answer9b_total_nonpeneliti_fungsional_s1_l": "2",
  "answer9b_total_nonpeneliti_fungsional_s1_p": "2",
  "answer9b_total_nonpeneliti_fungsional_s1_fte_l": "1.00",
  "answer9b_total_nonpeneliti_fungsional_s1_fte_p": "1.00",
  "answer9b_total_peneliti_nonfungsional_s3_l": "2",
  "answer9b_total_peneliti_nonfungsional_s3_p": "2",
  "answer9b_total_peneliti_nonfungsional_s3_fte_l": "0.80",
  "answer9b_total_peneliti_nonfungsional_s3_fte_p": "0.60",
  "answer9b_total_peneliti_nonfungsional_s2_l": "2",
  "answer9b_total_peneliti_nonfungsional_s2_p": "2",
  "answer9b_total_peneliti_nonfungsional_s2_fte_l": "0.90",
  "answer9b_total_peneliti_nonfungsional_s2_fte_p": "0.70",
  "answer9b_total_peneliti_nonfungsional_s1_l": "2",
  "answer9b_total_peneliti_nonfungsional_s1_p": "2",
  "answer9b_total_peneliti_nonfungsional_s1_fte_l": "0.80",
  "answer9b_total_peneliti_nonfungsional_s1_fte_p": "0.70",
  "answer9b_total_teknisi_s1_l": "2",
  "answer9b_total_teknisi_s1_p": "2",
  "answer9b_total_teknisi_s1_fte_l": "0.90",
  "answer9b_total_teknisi_s1_fte_p": "1.00",
  "answer9b_total_teknisi_d3_l": "2",
  "answer9b_total_teknisi_d3_p": "2",
  "answer9b_total_teknisi_d3_fte_l": "0.80",
  "answer9b_total_teknisi_d3_fte_p": "1.00",
  "answer9b_total_teknisi_belowd3_l": "2",
  "answer9b_total_teknisi_belowd3_p": "2",
  "answer9b_total_teknisi_belowd3_fte_l": "0.80",
  "answer9b_total_teknisi_belowd3_fte_p": "0.60",
  "answer9b_total_staffpendukung_s1_l": "2",
  "answer9b_total_staffpendukung_s1_p": "2",
  "answer9b_total_staffpendukung_s1_fte_l": "1.00",
  "answer9b_total_staffpendukung_s1_fte_p": "4.00",
  "answer9b_total_staffpendukung_d3_l": "2",
  "answer9b_total_staffpendukung_d3_p": "2",
  "answer9b_total_staffpendukung_d3_fte_l": "1.00",
  "answer9b_total_staffpendukung_d3_fte_p": "1.00",
  "answer9b_total_staffpendukung_belowd3_l": "2",
  "answer9b_total_staffpendukung_belowd3_p": "2",
  "answer9b_total_staffpendukung_belowd3_fte_l": "1.00",
  "answer9b_total_staffpendukung_belowd3_fte_p": "1.00",
  "answer9c_klasifikasi": {
    "1": "1199",
    "2": "1203"
  },
  "answer9c_s1_l": {
    "1": "0",
    "2": "6"
  },
  "answer9c_s1_p": {
    "1": "0",
    "2": "6"
  },
  "answer9c_s2_l": {
    "1": "0",
    "2": "5"
  },
  "answer9c_s2_p": {
    "1": "0",
    "2": "5"
  },
  "answer9c_s3_l": {
    "1": "0",
    "2": "5"
  },
  "answer9c_s3_p": {
    "1": "4",
    "2": "2"
  },
  "question10_switch": "on",
  "answer10_jumlah_peneliti_pemerintah": "5",
  "answer10_jumlah_peneliti_perguruantinggi": "0",
  "answer10_jumlah_peneliti_industri": "5",
  "answer10_jumlah_peneliti_lembagaswadaya": "0",
  "answer10_jumlah_peneliti_asing": "0",
  "answer11_nama_jurnal": {
    "1": "Jurnal A",
    "2": "Jurnal B"
  },
  "answer11_code": {
    "1": "01.01",
    "2": "02.02"
  },
  "answer11_jumlah": {
    "1": "20",
    "2": "10"
  },
  "question11_switch": "on",
  "answer12_nama_jurnal": {
    "1": "Jurnal A",
    "2": "Jurnal B"
  },
  "answer12_code": {
    "1": "02.04",
    "2": "02.04"
  },
  "answer12_jumlah": {
    "1": "5",
    "2": "3"
  },
  "question12_switch": "on",
  "answer13_nama_peneliti": {
    "1": "Peneliti A",
    "2": "Peneliti B"
  },
  "answer13_nama_seminar": {
    "1": "Seminar A",
    "2": "Seminar B"
  },
  "answer13_negara_penyelenggara_seminar": {
    "1": "Korea",
    "2": "Amerika"
  },
  "question13_switch": "on",
  "answer14_nama_penerima_award": {
    "1": "Peneliti A",
    "2": "Peneliti B"
  },
  "answer14_nama_award": {
    "1": "Award A",
    "2": "Award B"
  },
  "answer14_institusi_pemberi_award": {
    "1": "Institusi A",
    "2": "Institusi B"
  },
  "question14_switch": "on",
  "answer15a_nama_barang": {
    "1": "Barang A",
    "2": "Barang B",
    "3": "Barang C"
  },
  "answer15a_terkomersialisasi": {
    "1": "0",
    "2": "1",
    "3": "1"
  },
  "answer15a_tahun": {
    "1": "2013",
    "2": "2014",
    "3": "2015"
  },
  "answer15b_nama_jasa": {
    "1": "Jasa A",
    "2": "Jasa B",
    "3": "Jasa C"
  },
  "answer15b_pengguna_jasa": {
    "1": "Pengguna A",
    "2": "Pengguna B",
    "3": "Pengguna C"
  },
  "answer15b_tahun": {
    "1": "2013",
    "2": "2014",
    "3": "2015"
  },
  "question15_switch": "on",
  "answer16a_tahun": {
    "1": "2013",
    "2": "2014",
    "3": "2015"
  },
  "answer16a_usulan_paten": {
    "1": "1",
    "2": "2",
    "3": "2"
  },
  "answer16a_usulan_patensederhana": {
    "1": "1",
    "2": "2",
    "3": "2"
  },
  "answer16a_disetujui_paten": {
    "1": "1",
    "2": "2",
    "3": "2"
  },
  "answer16a_disetujui_patensederhana": {
    "1": "1",
    "2": "2",
    "3": "1"
  },
  "answer16a_terkomersialisasi_paten": {
    "1": "1",
    "2": "1",
    "3": "1"
  },
  "answer16a_terkomersialisasi_patensederhana": {
    "1": "1",
    "2": "1",
    "3": "0"
  },
  "question16_switch": "on",
  "answer16b_jumlah_patenluarnegeri": "2",
  "answer17_lisensi": {
    "1": "Lisensi A",
    "2": "Lisensi B",
    "3": "Lisensi C"
  },
  "answer17_tahun": {
    "1": "2013",
    "2": "2014",
    "3": "2015"
  },
  "answer17_nilai": {
    "1": "200.000.000,00",
    "2": "100.000.000,00",
    "3": "100.000.000,00"
  },
  "question17_switch": "on",
  "answer18_comment": "Komentar "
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