# 1. Introduction to Splunk

> **Splunk Education (STEP)** · Intro to Splunk (eLearning) · 11 lesson (Rise 360) + Activity 2 (assessment)

## Daftar Lesson
| # | Lesson | Durasi | Inti |
|---|---|---|---|
| 1 | [What is Splunk?](#lesson-1) | 4:44 | Data mesin → index (sourcetype → event → timestamp) → search, report, dashboard, pivot, alert |
| 2 | [Using Splunk Web](#lesson-2) | 4:05 | Apps & roles, Home app, 8 komponen Search & Reporting, host/source/sourcetype |
| 3 | [Using Search](#lesson-3) | 5:28 | Time range wajib, search job, tab hasil, job lifetime 10 mnt vs shared 7 hari, export, Fast/Smart/Verbose, timeline |
| 4 | Exploring Events | – | ⏳ |
| 5 | Using Search Terms | – | ⏳ |
| 6 | What are Commands? | – | ⏳ |
| 7 | What are Knowledge Objects? | – | ⏳ |
| 8 | Creating Reports | – | ⏳ |
| 9 | Creating Dashboards | – | ⏳ |
| 10 | Dashboard Studio | – | ⏳ |
| 11 | Additional Resources | – | ⏳ |

## Ringkasan Satu Kalimat
> Splunk menelan data mesin dari mana saja, memberi label sourcetype, memecahnya jadi event ber-timestamp di dalam index, lalu semua fitur lain (search, report, dashboard, pivot, alert) dibangun di atas index itu; aksesnya diatur lewat app dan role.

---

<a id="lesson-1"></a>

## Lesson 1 — What is Splunk?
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

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Using Splunk Web
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 2
> **Tipe:** Video 4:05 bersubtitle (sumber catatan: transkrip caption + visual video) · Notes: link ke Splunkbase

### Apps
- Setelah login ke Splunk Enterprise, user diarahkan ke **Splunk Home app**.
- **App** = lingkungan siap pakai di atas instance Splunk yang menambah knowledge dan kemampuan; anggap saja *workspace* untuk use case tertentu.
- App yang terlihat ditentukan oleh user dengan role **administrator**.

### Roles (default Splunk Enterprise) ⭐
| Role | Bisa apa |
|---|---|
| **admin** | Paling kuat: install app, ingest data, membuat knowledge object untuk semua user |
| **power** | Membuat dan **share** knowledge object ke semua user sebuah app, menjalankan **real-time search** |
| **user** | Hanya melihat knowledge object miliknya sendiri dan yang di-share ke dia |

Splunk Cloud: **sc_admin**, power, user, plus role khusus Cloud.

### Splunk Home app
![Splunk Home](img/02-01_splunk-home-app.jpg)
- Membuka dan mengelola app lain, mencari dokumentasi, memasang dashboard kustom sebagai default.
- Admin (atau user dengan capability yang sesuai) bisa menambah app dan data dari sini.
- Ratusan app tersedia di **[Splunkbase](https://splunkbase.splunk.com/)**, atau bisa membuat sendiri.

### Search & Reporting app: 8 komponen ⭐
![Search & Reporting](img/02-02_search-reporting-app.jpg)

| # | Komponen | Fungsi |
|---|---|---|
| 1 | **Splunk bar** | Ada di setiap halaman: ganti app, edit akun, pesan sistem, Settings, pantau search job (Activity), Help |
| 2 | **App bar** | Navigasi di dalam app (Search, Analytics, Datasets, Reports, Alerts, Dashboards) |
| 3 | **Search bar** | Ketik search string → Enter atau klik ikon kaca pembesar |
| 4 | **Time range picker** | Ambil event dalam periode tertentu |
| 5 | **How to Search** | Link dokumentasi dan tutorial search |
| 6 | **Data Summary** | Rincian data yang ter-index per host, source, sourcetype |
| 7 | **Table Views** | Eksplorasi dan menyiapkan data lewat UI **tanpa SPL** |
| 8 | **Search History** | Lihat dan jalankan ulang search lama; filter: Today, Last 7 Days, Last 30 Days |

### Data Summary: host, source, sourcetype ⭐
![Data Summary](img/02-03_data-summary.jpg)

| Field | Artinya | Contoh |
|---|---|---|
| **host** | Hostname, IP, atau FQDN mesin asal event | `www1`, `10.1.1.5` |
| **source** | Path file/direktori, port jaringan, atau script asal event | `/var/log/secure`, `udp:514` |
| **sourcetype** | Klasifikasi/format data | `access_combined`, `linux_secure`, `cisco_firewall` |

### Search History
![Search History](img/02-04_search-history.jpg)

### Catatan Senior Engineer (di luar materi video)
- **Pola search yang benar sudah kelihatan di screenshot history:** `index=security sourcetype=linux_secure ...`. Selalu mulai dari `index` + `sourcetype`; tanpa itu Splunk menyisir semua index yang boleh diakses role-mu, lambat dan mahal.
- **Real-time search itu mahal.** Dia memegang resource search head terus-menerus. Di produksi sering dibatasi; pakai scheduled search dengan interval pendek sebagai gantinya.
- **Role = kontrol akses ke data, bukan cuma ke fitur.** Role juga menentukan index mana yang boleh dicari. Di bank, pisahkan index berisi data sensitif (misalnya log core banking) dan batasi role yang bisa membacanya.
- **Capability `delete`** (role `can_delete`) tidak dimiliki admin secara default. Pertahankan begitu: siapa pun yang bisa menghapus event bisa menghapus jejak, dan auditor akan menanyakannya.
- **App Splunkbase = kode pihak ketiga** yang berjalan di search head. Perlakukan seperti supply chain: cek apakah *Splunk Supported* atau komunitas, dan uji di non-prod dulu.
- **Search history menyimpan query apa adanya.** Jangan menaruh nilai sensitif (nomor rekening, NIK) langsung di query kalau bisa dihindari.

### Cek Pemahaman
1. Role default mana yang bisa menjalankan real-time search dan share knowledge object ke semua user app, tapi tidak bisa ingest data?
2. Kalau event berasal dari `udp:514` di mesin `10.1.1.5`, mana yang host dan mana yang source?
3. Komponen mana yang memungkinkan menyiapkan data tanpa SPL?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-3"></a>

## Lesson 3 — Using Search
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 3
> **Tipe:** Video 5:28 bersubtitle (sumber catatan: transkrip caption + visual video)

### Skenario
Cesar dapat kabar ada aktivitas mencurigakan di salah satu server Buttercup Games. Pertanyaannya: apakah ada yang mencoba login dengan kredensial salah dan gagal?

### Menjalankan search
1. Ketik `failed` di search bar. **Search assistant** menampilkan istilah yang cocok, contextual match, dan dokumentasi sintaks.
2. Pilih **Last 7 days** di time range picker.
3. Search dikirim ke Splunk dan menjadi **search job**; halaman New Search terbuka.

> ⭐ **Best practice:** batasi setiap search dengan waktu. Itu kunci hasil yang lebih cepat.

### Halaman hasil search
![Halaman hasil search](img/03-01_search-results-page.jpg)

Komponen baru: **Save As** menu, **search result tabs**, **search action buttons**, **search mode selector**, **timeline**, plus **event list** dan **fields sidebar** (field yang diekstrak).

| Komponen | Fungsi |
|---|---|
| **Save As** | Menyimpan search sebagai **knowledge object** |
| **Events** tab | Event hasil search + field yang diekstrak; default untuk search sederhana |
| **Patterns** tab | Melihat pola dalam data |
| **Statistics** / **Visualization** tab | Terisi kalau search menghasilkan statistik/visual. Kalau tidak, tampil link Pivot, Quick Reports, dokumentasi Search Commands |
| Jumlah event + **Event Sampling** | Total event dan opsi mengambil sampel acak |

> ⭐ Command yang menghasilkan statistik dan visualisasi disebut **transforming commands**: mengubah event menjadi **tabel data**.

### Search job ⭐
| Kontrol | Isi |
|---|---|
| **Job menu** | Edit Job Settings, Send Job to Background, Inspect Job, Delete Job |
| **Ikon** | Pause, Stop, Share, Print, Export |

| Job | Umur | Siapa yang bisa baca |
|---|---|---|
| Biasa | **10 menit** setelah selesai, lalu harus dijalankan ulang | Pemilik |
| **Shared** | **7 hari** | **Everyone**, dan semua melihat hasil yang **persis sama** seperti saat pertama dijalankan |

![Share Job](img/03-02_share-job.jpg)

**Export** format: **Raw, CSV, XML, JSON**.

### Search mode ⭐
![Search modes](img/03-03_search-modes.jpg)

| Mode | Perilaku |
|---|---|
| **Fast** | Field discovery **mati**; hanya default field dan field yang dibutuhkan search |
| **Smart** (default) | Menyesuaikan dengan jenis search: field discovery nyala untuk event search, tidak untuk stats search |
| **Verbose** | Field dan event data sebanyak mungkin, menemukan semua field |

### Timeline
![Timeline selection](img/03-04_timeline-selection.jpg)
- Representasi visual event per segmen waktu; ukuran segmen ditentukan oleh time range (di sini 1 jam per kolom untuk 7 hari).
- Pilih rentang di timeline → event list hanya menampilkan event di rentang itu. Ada link **Zoom Out / Zoom to Selection / Deselect**.

### Catatan Senior Engineer (di luar materi video)
- **Baca eventnya, bukan cuma jumlahnya.** Di screenshot: ribuan `sshd ... Failed password for invalid user <carrie|dbase|proxy|list|mailman|alex> from 174.123.217.162`. Satu IP mencoba banyak username yang tidak ada = brute force/username guessing via SSH (MITRE **T1110**). Kalau ini di SOC, langkah berikutnya: apakah ada `Accepted password` dari IP yang sama?
- **Search `failed` tanpa `index=` itu kebiasaan buruk** yang hanya cocok untuk demo. Dia menyisir semua index default role-mu. Biasakan `index=security sourcetype=linux_secure failed`.
- **Jumlah event bisa berubah selama job berjalan** (screenshot 15,534 → 28,015). Tunggu tanda ✓ sebelum mengutip angka ke laporan.
- **Share job = hasil bisa dibaca *Everyone* selama 7 hari.** Kalau hasilnya berisi data nasabah, itu kebocoran internal. Di bank, cek dulu isi hasil sebelum share; lebih aman share query-nya, bukan job-nya.
- **Export CSV keluar dari kontrol akses Splunk.** File itu bisa tersebar lewat email/USB. Banyak organisasi membatasi capability export atau memantau aktivitas search/export lewat index `_audit`.
- **Verbose mode mahal**; pakai hanya saat eksplorasi. Untuk search produksi atau dashboard, Fast/Smart lebih hemat.

### Cek Pemahaman
1. Search job biasa vs shared job: berapa lama masing-masing bertahan, dan siapa yang bisa melihat shared job?
2. Mode mana yang mematikan field discovery?
3. Apa sebutan untuk command yang mengubah event menjadi tabel data, dan di tab mana hasilnya tampil?

[⬆ Kembali ke daftar lesson](#daftar-lesson)
