# Lesson 1 — What is Splunk?
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 1
> **Tipe:** Video 4:44 bersubtitle (sumber catatan: transkrip caption + visual video)

### Cakupan kursus
Apa itu Splunk → antarmuka Splunk Web → menjalankan search dan command → membuat report dan dashboard → knowledge object untuk memperkaya data.

![Course Goals](img/01-01_course-goals.jpg)

Kursus ini titik awal untuk tiga jalur: admin Splunk Enterprise, user search/dashboard di Splunk Cloud, atau solusi premium seperti **Enterprise Security** dan **Splunk SOAR**.

### Skenario: Buttercup Games
- Perusahaan game fiktif, kantor di **San Francisco, Boston, London**; jualan lewat vendor di seluruh dunia dan toko online.
- Data yang masuk ke Splunk: penjualan online & retail, log game, firewall, web security appliance, badge reader, dan kredensial Active Directory.
- **Cara lama:** keluhan pelanggan dilempar dari satu orang ke orang lain, semua berhenti kerja untuk diagnosa manual.
- **Dengan Splunk:** tiket otomatis ke application support → Cesar mencari event pembelian yang error → cocokkan dengan pengalaman pelanggan → event terhubung ke query database → dikorelasikan dengan slow query log → eskalasi ke admin dalam hitungan menit.
- **Lebih baik lagi:** alert saat transaksi gagal, **sebelum** pelanggan menelepon.

![Masalah data log tersebar](img/01-02_log-data-problem.jpg)

### Splunk untuk ITOps, DevOps, SecOps
Splunk memposisikan diri sebagai *unified data platform* yang menjaga sistem digital tetap aman dan andal, untuk tim IT Ops, DevOps, dan SecOps.

### Fitur utama
![Fungsi Splunk](img/01-03_splunk-functions.jpg)

| Ikon | Fitur | Gunanya |
|---|---|---|
| splunk> INDEX | **Index** | Inti Splunk; berisi data mesin dari server, perangkat jaringan, aplikasi web |
| Kaca pembesar | **Search** | Query di search bar, mencari event lintas sumber data, statistik dengan SPL |
| REPORT | **Report** | Hasil search yang disimpan; dipakai ulang dan bisa menjadi sumber panel dashboard |
| Panel grafik | **Dashboard** | Kumpulan panel yang ditenagai report/search |
| Data Model | **Data model** | Knowledge yang disusun jadi dataset terstruktur |
| Tabel + panah | **Pivot** | Visualisasi dari data model **tanpa menulis search** |
| ⚠ | **Alert** | Trigger kustom untuk notifikasi dan respons insiden |

### Proses indexing (analogi pabrik)
![Indexing & sourcetype](img/01-04_indexing-sourcetype.jpg)

Indexer = pabrik, data = bahan mentah. Urutannya:
1. "Inspektur" memeriksa data yang masuk untuk menentukan cara memprosesnya.
2. Kalau cocok, data diberi label **sourcetype** (contoh: `access_combined`).
3. Sourcetype dipakai untuk **memecah data menjadi event** satu per satu.
4. **Timestamp** dikenali dan dinormalisasi ke format seragam.
5. Data masuk index dan siap dicari.

### Catatan Senior Engineer (di luar materi video)
- **Sourcetype salah = semuanya salah.** Pemecahan event dan pembacaan timestamp bergantung pada sourcetype. Kalau salah, event terpotong atau tercatat di jam yang keliru, dan memperbaikinya berarti ingest ulang.
- **Schema-on-read.** Kebanyakan field Splunk diekstrak saat search. Kontras dengan ArcSight ESM/SmartConnector yang mem-parsing ke CEF sebelum disimpan (schema-on-write).
- **Lisensi dihitung dari volume ingest (GB/hari)** atau workload di Splunk Cloud. Memilih log yang masuk adalah keputusan biaya.
- **Regulasi perbankan Indonesia:** Splunk Cloud berarti log bisa disimpan di luar negeri; cek terhadap aturan OJK soal penempatan sistem elektronik. Banyak bank memilih Splunk Enterprise on-prem.
- **Skenario Cesar adalah korelasi lintas sumber** (log aplikasi → database → slow query log). Itu kekuatan utama SIEM/log platform, dan hanya jalan kalau timestamp antar sumber konsisten.

### Cek Pemahaman
1. Urutkan: timestamp dinormalisasi, data dipecah jadi event, data diberi sourcetype.
2. Report dan Alert sama-sama search yang disimpan. Bedanya apa?
3. Pivot dibangun di atas objek apa, dan apa keuntungannya bagi user?

---
[⬆ Daftar lesson](../README.md) · [Lesson 2 ➡](../02-Using-Splunk-Web/)
