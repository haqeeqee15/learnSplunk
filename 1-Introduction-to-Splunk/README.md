# 1. Introduction to Splunk

> **Splunk Education (STEP)** · Intro to Splunk (eLearning) · 11 lesson (Rise 360) + Activity 2 (assessment)

## Daftar Lesson
| # | Lesson | Durasi | Inti |
|---|---|---|---|
| 1 | [What is Splunk?](#lesson-1) | 4:44 | Data mesin → index (event + timestamp + sourcetype) → search, report, dashboard, pivot, alert |
| 2 | Using Splunk Web | – | ⏳ |
| 3 | Using Search | – | ⏳ |
| 4 | Exploring Events | – | ⏳ |
| 5 | Using Search Terms | – | ⏳ |
| 6 | What are Commands? | – | ⏳ |
| 7 | What are Knowledge Objects? | – | ⏳ |
| 8 | Creating Reports | – | ⏳ |
| 9 | Creating Dashboards | – | ⏳ |
| 10 | Dashboard Studio | – | ⏳ |
| 11 | Additional Resources | – | ⏳ |

## Ringkasan Satu Kalimat
> Splunk menelan data mesin dari mana saja, memecahnya jadi event yang ber-timestamp dan berlabel sourcetype di dalam index, lalu semua yang lain (search, report, dashboard, pivot, alert) dibangun di atas index itu.

---

<a id="lesson-1"></a>

## Lesson 1 — What is Splunk?
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 1
> **Tipe:** Video 4:44 tanpa subtitle (sumber catatan: visual/slide video; narasi tidak tersedia)

### Course Goals
![Course Goals](img/01-01_course-goals.jpg)

| Goal | Dibahas di lesson |
|---|---|
| Exploring Splunk Web | 2 |
| Running searches | 3–5 |
| Using commands | 6 |
| Creating reports | 8 (+ dashboard 9–10) |

### Skenario: Buttercup Games
- Perusahaan fiktif yang dipakai di hampir semua training Splunk: toko game online dengan pelanggan dan lokasi di banyak negara.
- Beberapa persona (IT, security, developer, manajer, sales) masing-masing butuh jawaban dari data yang sama.
- Masalahnya: data mesin (log aplikasi, database, file `.log`) tersebar di banyak sistem dan format. Ketika ada insiden (ikon ⚠), orang harus menggali manual satu per satu.

![Masalah data log tersebar](img/01-02_log-data-problem.jpg)

### Splunk untuk ITOps, DevOps, SecOps
Satu platform yang sama dipakai tiga tim: operasional IT (uptime, performa), DevOps (debug aplikasi, release), dan SecOps (deteksi & investigasi).

### Fungsi utama Splunk
![Fungsi Splunk](img/01-03_splunk-functions.jpg)

| Ikon | Fungsi | Gunanya |
|---|---|---|
| splunk> INDEX | **Index data** | Menelan & menyimpan data mesin |
| Kaca pembesar | **Search & investigate** | Mencari event dengan SPL |
| REPORT | **Report** | Menyimpan search untuk dipakai ulang / dijadwalkan |
| Panel grafik | **Dashboard** | Kumpulan visualisasi dari banyak search |
| Data Model | **Data model** | Struktur data yang sudah dinormalisasi (dasar Pivot) |
| Tabel + panah | **Pivot** | Membuat laporan dari data model tanpa menulis SPL |
| ⚠ | **Alert** | Memicu aksi ketika hasil search memenuhi kondisi |

### Proses indexing (analogi pabrik)
![Indexing & sourcetype](img/01-04_indexing-sourcetype.jpg)

1. Data mentah (bongkahan batu) masuk ke "pabrik" processing.
2. Splunk mengenali **sourcetype**-nya (di video: `access_combined`, format log web server Apache/NCSA combined).
3. Data dipecah jadi **event** satu per satu (`user login`, `login error`).
4. Tiap event diberi **timestamp** (stempel `03:12 am`).
5. Event disimpan ke **index**, siap dicari.

### Catatan Senior Engineer (di luar materi video)
- **Sourcetype salah = semuanya salah.** Line-breaking dan ekstraksi timestamp ditentukan saat indexing; kalau salah, event terpotong atau tercatat di jam yang salah, dan memperbaikinya berarti re-ingest.
- **Schema-on-read.** Kebanyakan field Splunk diekstrak saat search, bukan saat ingest. Kontras dengan ArcSight ESM/SmartConnector yang mem-parsing ke CEF di depan (schema-on-write): Splunk lebih fleksibel, tapi kualitas search sangat bergantung pada knowledge object.
- **Lisensi dihitung per volume ingest (GB/hari)** atau per workload di Splunk Cloud. Di dunia nyata, keputusan "log apa yang masuk" adalah keputusan biaya.
- **Regulasi perbankan Indonesia:** kalau pakai Splunk Cloud, lokasi penyimpanan data log nasabah/transaksi harus dicek terhadap aturan penempatan sistem elektronik di luar negeri (POJK terkait TI bank). Banyak bank memilih Splunk Enterprise on-prem karena ini.
- **Alert ≠ deteksi yang bagus.** Alert hanya search terjadwal + kondisi; kualitasnya sepenuhnya tergantung search-nya.

### Cek Pemahaman
1. Tiga hal apa yang ditempelkan Splunk ke data saat proses indexing di animasi?
2. Bedanya Report dan Alert apa, kalau keduanya sama-sama search yang disimpan?
3. Pivot dibangun di atas objek apa?

[⬆ Kembali ke daftar lesson](#daftar-lesson)
