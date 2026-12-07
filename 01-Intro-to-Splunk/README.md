# Modul 1 — Intro to Splunk

> **Splunk Core Certified Power User Study Path** → Modul 1 · Kursus: Intro to Splunk (eLearning) · 11 lesson (Rise 360) + Activity 2 (assessment)

## Daftar Lesson
| # | Lesson | Durasi | Inti |
|---|---|---|---|
| 1 | [What is Splunk?](#lesson-1) | 4:44 | Data mesin → index (sourcetype → event → timestamp) → search, report, dashboard, pivot, alert |
| 2 | [Using Splunk Web](#lesson-2) | 4:05 | Apps & roles, Home app, 8 komponen Search & Reporting, host/source/sourcetype |
| 3 | [Using Search](#lesson-3) | 5:28 | Time range wajib, search job, tab hasil, job lifetime 10 mnt vs shared 7 hari, export, Fast/Smart/Verbose, timeline |
| 4 | [Exploring Events](#lesson-4) | 1:47 | Event terbaru di atas, tampilan waktu ikut time zone user, add/exclude/new search dari klik teks, detail field |
| 5 | [Using Search Terms](#lesson-5) | 1:41 | Wildcard, case-insensitive, AND/OR/NOT huruf besar, urutan NOT→OR→AND, kutip & escape |
| 6 | [What are Commands?](#lesson-6) | 3:55 | 5 komponen SPL, pipe, stats by, search di pipeline, nilai di command case-sensitive, 6 best practice |
| 7 | [What are Knowledge Objects?](#lesson-7) | 2:50 | 5 kategori KO (interpretation, classification, enrichment, normalization, data models), peran Knowledge Manager |
| 8 | [Creating Reports](#lesson-8) | 6:30 | iplocation & geostats, 4 quick reports, Save As Report, naming convention, Display For & Run As, scheduling |
| 9 | [Creating Dashboards](#lesson-9) | 7:26 | top (quick report: limit=20; default command: 10) & timechart, Save As Dashboard, Classic vs Studio, Add Panel, edit mode, drilldown |
| 10 | [Dashboard Studio](#lesson-10) | 2:51 | Clone in Dashboard Studio, Absolute vs Grid, edit mode (JSON, data sources), drag-resize panel |
| 11 | [Additional Resources](#lesson-11) | Bacaan | Training & Certification, How-To YouTube, Docs, Lantern |
| – | Activity 2 (assessment) | – | ⏳ |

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

---

<a id="lesson-4"></a>

## Lesson 4 — Exploring Events
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 4
> **Tipe:** Video 1:47 bersubtitle (sumber catatan: transkrip caption + visual video)

### Event list
- Teks yang dicari **di-highlight**.
- Event ditampilkan **reverse chronological**: yang **terbaru di atas**. ⭐
- Event yang dikembalikan bisa dipakai untuk memperluas search dan berinteraksi dengan data.

### Timestamp vs time zone user ⭐
![Time zone display](img/04-01_timezone-display.jpg)

- Di index, waktu sudah **dinormalisasi** ke format seragam.
- Timestamp yang **ditampilkan** mengikuti **time zone di akun user**.
- Contoh di video: event yang sama tampil 9:55:46 PM untuk user Eastern dan 6:55:46 PM untuk user Pacific (beda 3 jam).
- Perhatikan: **teks raw event tidak berubah** (`21:55:46` di kedua tampilan); hanya kolom *Time* yang menyesuaikan.

### Selected fields
Di bawah tiap event tampil **selected fields**. Default-nya: **host, source, sourcetype**.

### Klik teks di event ⭐
![Klik teks](img/04-02_click-text-actions.jpg)

Arahkan kursor ke teks → teks di-highlight → klik untuk:

| Aksi | Efek |
|---|---|
| **Add to search** | Tambahkan teks ke search yang sedang berjalan |
| **Exclude from search** | Buang event yang mengandung teks itu |
| **New search** | Mulai search baru dengan teks itu |

- Tiap aksi punya ikon ↗ untuk membuka search yang sudah diubah di **jendela browser baru**.
- Di video: `password` ditambahkan → search bar ter-update → event baru dikembalikan.
- Klik teks yang sudah ditambahkan lagi untuk **menghapusnya** dari search.

### Detail event (tombol info `>`)
![Event details](img/04-03_event-details-fields.jpg)

- Menampilkan **semua field yang diekstrak** dari event; selected fields diberi centang.
- Ada dropdown **Event Actions** dan link **field actions** (kolom Actions).
- Pengelompokan field di panel: **Selected** (host, source, sourcetype), **Event** (action, app, dest, src_ip, user, ...), **Time** (`_time`), **Default** (index, linecount, punct, splunk_server).

### Catatan Senior Engineer (di luar materi video)
- **Raw tetap, tampilan berubah.** Kalau tim SOC tersebar di beberapa zona waktu (atau vendor MSSP di luar negeri), samakan setting time zone, atau selalu sebut zona waktunya saat melapor. Banyak salah paham kronologi insiden berasal dari sini.
- **Lihat lagi event di screenshot:** `Failed password for djohnson from 10.3.10.46`, tanpa kata *invalid user*. Artinya `djohnson` **akun yang valid**. IP internal yang sama juga mencoba `varnish`, `admin`, `irc`, `yp`. Brute force yang berhasil menebak username valid adalah sinyal eskalasi; cek apakah ada `Accepted password for djohnson`.
- **Nama field seperti `action`, `src_ip`, `dest`, `user`** adalah gaya **CIM (Common Information Model)**. Splunk Enterprise Security bergantung pada nama-nama standar ini. Di ArcSight padanannya field CEF (`sourceAddress`, `destinationUserName`); konsepnya sama: normalisasi nama field supaya satu rule bisa jalan lintas vendor.
- **Add/Exclude dari klik itu enak untuk eksplorasi**, tapi hasilnya search berbasis teks mentah. Untuk deteksi, ganti dengan filter field (`user=djohnson`, `action=failure`) yang lebih presisi.
- **`punct`** (pola tanda baca event) berguna untuk menemukan format log yang aneh atau baru di satu sourcetype.

### Cek Pemahaman
1. Event terbaru muncul di atas atau di bawah event list?
2. Dua user di zona waktu berbeda melihat event yang sama. Apa yang berbeda dan apa yang sama?
3. Sebutkan tiga aksi yang muncul saat mengklik teks di event.

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-5"></a>

## Lesson 5 — Using Search Terms
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 5
> **Tipe:** Video 1:41 bersubtitle (sumber catatan: transkrip caption + visual video)

![Search terms](img/05-01_search-terms-overview.jpg)

### Aturan search term ⭐
| Aturan | Contoh | Hasil |
|---|---|---|
| **Wildcard `*`** | `fail*` | Semua yang diawali `fail`: fail, failure, failed, dst. |
| **Tidak case sensitive** | `FAILED` = `failed` = `Failed` | Semua cocok |
| **Boolean harus HURUF BESAR**: `AND`, `OR`, `NOT` | `failed NOT password` | Ada "failed", tidak ada "password" |
| | `failed OR password` | Ada salah satunya |
| **Tanpa boolean = AND** | `failed password` | Ada keduanya (di mana saja dalam event) |
| **Frasa persis: tanda kutip** | `"failed password"` | Dua kata itu berurutan |
| **Escape kutip: backslash** | `info="user \"chrisV4\" not in database"` | Mencari teks yang memuat tanda kutip |

### Urutan evaluasi boolean ⭐⭐
**NOT → OR → AND**

Pakai **tanda kurung** untuk mengatur urutan. Contoh dari video:

```
failed NOT (success OR accepted)
```
Isi kurung (`success OR accepted`) dievaluasi dulu, lalu di-NOT, lalu di-AND dengan `failed`.

### Catatan Senior Engineer (di luar materi video)
- **Urutan NOT → OR → AND berbeda dari kebanyakan bahasa pemrograman** (biasanya AND lebih kuat dari OR). Contoh jebakan: `failed OR error login` dibaca Splunk sebagai `(failed OR error) AND login`. Kalau maksudmu lain, pakai kurung. Biasakan selalu pakai kurung di rule deteksi; jangan bergantung pada urutan default.
- **Boolean huruf kecil dianggap kata biasa.** `failed not password` mencari event yang mengandung kata "not". Kesalahan klasik yang diam-diam menghasilkan nol hasil atau hasil salah.
- **Hindari wildcard di depan (`*fail`)**. Splunk tidak bisa memakai index-nya secara efisien untuk itu, jadi lambat dan berat. Wildcard di akhir (`fail*`) aman.
- **Case-insensitive berlaku untuk search term dan nilai field**, tapi **nama field case-sensitive** (`src_ip` ≠ `SRC_IP`). Ini akan terasa di lesson tentang field.
- **Contoh `failed NOT (success OR accepted)` itu pola SOC nyata**: cari kegagalan tanpa diikuti keberhasilan. Tapi hati-hati, ini per-event, bukan per-user. Untuk "gagal berkali-kali lalu berhasil" (brute force sukses) butuh `stats` per user/IP, yang dibahas di lesson command.

### Cek Pemahaman
1. Bagaimana Splunk membaca `failed password` (tanpa kutip, tanpa boolean)?
2. Urutkan evaluasi boolean di Splunk dari yang pertama.
3. Apa yang terjadi kalau kamu menulis `failed not password` dengan huruf kecil?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-6"></a>

## Lesson 6 — What are Commands?
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 6
> **Tipe:** Video 3:55 bersubtitle (sumber catatan: transkrip caption + visual video)

### 5 komponen Splunk Search Language ⭐⭐
| Komponen | Peran |
|---|---|
| **Search terms** | Fondasi query: apa yang dicari |
| **Commands** | Apa yang mau dilakukan terhadap hasil: membuat chart, menghitung statistik, format |
| **Functions** | *Bagaimana* chart/hitung/evaluasi dilakukan |
| **Arguments** | Variabel yang diberikan ke function |
| **Clauses** | Bagaimana hasil dikelompokkan atau didefinisikan |

### Anatomi query
![Anatomi SPL](img/06-01_spl-anatomy.jpg)

```
index=network sourcetype=cisco_wsa_squid usage=Violation    ← search terms
| stats count(usage) as Visits                               ← command | function(argument) clause
```
| Potongan | Komponen |
|---|---|
| `index=network sourcetype=cisco_wsa_squid usage=Violation` | Search terms |
| `stats` | Command |
| `count` | Function |
| `usage` | Argument |
| `as` | Clause |
| `\|` (pipe) | Meneruskan hasil saat ini ke komponen berikutnya |

**Arti query:** data web security appliance (Cisco WSA) di index `network`, hitung kunjungan ke situs terlarang dari lingkungan kita selama 30 hari terakhir, simpan hitungannya di field `Visits`.

### Clause `by` dan command `search` di pipeline
![stats by + search](img/06-02_stats-by-search-pipeline.jpg)

```
index=network sourcetype=cisco_wsa_squid usage=Violation
| stats count(usage) as Visits by cs_username
| search Visits > 1
```
- `by cs_username` memecah hitungan **per karyawan**.
- Command **`search`** bisa dipakai di mana saja dalam pipeline; perilakunya **sama persis** dengan search terms sebelum pipe pertama.
- Di sini dipakai pada field `Visits` (hasil `stats`) untuk menemukan karyawan yang melanggar kebijakan web **lebih dari sekali** bulan ini (hasil: 2 user).
- ⭐ Tapi: **kalau bisa filter sebelum pipe pertama, lakukan di sana**.

### Case sensitivity ⭐
| Hal | Case sensitive? |
|---|---|
| Search terms | Tidak |
| Nama command, clause, function | Tidak |
| **Nilai spesifik yang dirujuk command** | **Ya** |

![Case sensitive values](img/06-03_case-sensitive-values.jpg)

`| replace www1 with server1 in host` ✅ berhasil; `| replace WWW1 with server1 in host` ❌ tidak cocok, karena nilai host-nya `www1`.

### Best practice search ⭐⭐
| # | Praktik | Contoh |
|---|---|---|
| 1 | **Waktu** adalah filter paling efisien | Data makin sedikit, Splunk makin cepat |
| 2 | Setelah waktu: field default **index, source, host, sourcetype** | Diekstrak **saat indexing**, jadi tidak perlu diekstrak tiap search |
| 3 | Makin spesifik makin baik | `"failed password"` lebih baik dari `password` |
| 4 | **Inklusi lebih baik dari eksklusi** | `"access denied"` lebih baik dari `NOT "access granted"` |
| 5 | Pakai **OR atau IN** daripada wildcard | `host IN (www1, www2)` daripada `host=www*` |
| 6 | Pasang command filter **sedini mungkin** | Event lebih sedikit, manipulasi berikutnya lebih cepat |

### Catatan Senior Engineer (di luar materi video)
- **Pola `stats ... by` + filter ambang adalah tulang punggung deteksi.** Contoh brute force dari lesson 3–4:
  ```
  index=security sourcetype=linux_secure action=failure
  | stats count as attempts dc(user) as users by src_ip
  | where attempts > 20
  ```
  `where` lebih umum dipakai daripada `search` untuk perbandingan angka dan ekspresi; dua-duanya bisa untuk kasus sederhana.
- **"Inklusi lebih baik dari eksklusi" itu soal performa, tapi di security juga soal blind spot.** Daftar `NOT` yang panjang untuk meredam noise (whitelist) adalah tempat favorit penyerang bersembunyi. Review exclusion list secara berkala.
- **Field default diekstrak saat indexing** menegaskan lesson 1: hampir semua field lain diekstrak saat search (schema-on-read). Itu sebabnya `index=` dan `sourcetype=` jauh lebih murah daripada filter field lain.
- **Contoh pelanggaran web policy = use case insider/HR.** Di bank, pemantauan per karyawan seperti ini butuh dasar kebijakan internal yang jelas dan alur ke HR/Legal; jangan dikirim mentah-mentah ke atasan karyawan.
- **Mapping ke ArcSight:** `stats count by` mirip aggregation di query/trend ESM, dan `| search`/`| where` setelahnya mirip filter di atas hasil query. Bedanya, di Splunk semua dirangkai dalam satu pipeline teks.

### Cek Pemahaman
1. Di `| stats count(usage) as Visits`, mana command, function, argument, dan clause?
2. Kenapa `replace WWW1 with server1 in host` gagal padahal search term tidak case sensitive?
3. Setelah waktu, field apa yang paling efisien untuk filter, dan kenapa?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-7"></a>

## Lesson 7 — What are Knowledge Objects?
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 7
> **Tipe:** Video 2:50 bersubtitle (sumber catatan: transkrip caption + visual video)

### Apa itu knowledge object
Alat yang membantu kamu dan user lain **menemukan dan menganalisis** data.

Kenapa berguna:
- Bisa **dibuat satu user lalu di-share** ke user lain sesuai permission.
- Bisa **disimpan dan dipakai ulang** oleh banyak orang atau di banyak app.
- Bisa **dipakai di dalam search**.

### Knowledge Manager
Bertanggung jawab mengawasi pembuatan dan pemakaian knowledge object di sebuah deployment:
- menerapkan **naming convention**,
- **menormalisasi** event data,
- membuat **data model** untuk user Pivot,
- menjaga "kotak perkakas" tetap rapi dan efisien.

### 5 kategori knowledge object ⭐⭐
![Kategori KO](img/07-01_ko-categories-interpretation-classification-models.jpg)

| Kategori | Knowledge object | Fungsi |
|---|---|---|
| **Data interpretation** | **Fields**, **Field extractions** | Sebagian field otomatis diekstrak berdasarkan sourcetype; field tambahan bisa diekstrak manual |
| | **Calculated fields** | Ditambahkan **saat search**, menghitung dari nilai field yang sudah ada |
| **Data classification** | **Event types** | Mengkategorikan event berdasarkan **search terms** |
| | **Transactions** | Kelompok event yang berhubungan secara konsep dan **membentang waktu** |
| **Data enrichment** | **Lookups** | Menambah field dan nilai yang **tidak ada di data ter-index** |
| | **Workflow actions** | Link di dalam event untuk berinteraksi dengan resource eksternal atau mempersempit search |
| **Data normalization** | **Tags** | Nama deskriptif untuk pasangan **key=value**; "label" untuk data |
| | **Field aliases** | Menormalisasi data dari **banyak sumber**; satu atau lebih alias untuk field yang diekstrak, juga bisa untuk field dari lookup |
| **Data models** | **Data models** | Dataset **terstruktur hierarkis** yang bisa berisi events, searches, dan/atau transactions |

![Normalisasi: tags & field aliases](img/07-02_ko-normalization-tags-aliases.jpg)

### Pasangan yang gampang tertukar ⭐
| A | B | Bedanya |
|---|---|---|
| Event type | Tag | Event type = kategori dari **search**; tag = label untuk **field=value** |
| Tag | Field alias | Keduanya *normalization*. Tag memberi **label**; alias memberi **nama lain untuk field** |
| Calculated field | Lookup | Calculated = dihitung dari field **yang sudah ada**; lookup = data **dari luar** index |
| Event type | Transaction | Event type mengelompokkan event **satu per satu**; transaction menggabungkan **beberapa event lintas waktu** |

### Catatan Senior Engineer (di luar materi video)
- **Padanan di ArcSight ESM:** lookup ≈ **Active List** (daftar IoC, aset, VIP), event type ≈ **Filter**, tag ≈ **kategorisasi** CEF, data model ≈ struktur normalisasi yang dipakai rule. Konsepnya sama; bedanya Splunk melakukannya **saat search**, ArcSight lebih banyak saat ingest.
- **Lookup adalah knowledge object paling berharga untuk SOC.** Contoh: CMDB (IP → nama server, pemilik, kritikalitas), daftar IoC threat intel, daftar akun privileged. Alert yang menyertakan "server ini core banking, owner tim X" jauh lebih cepat di-triage.
- **Tag + field alias + data model = fondasi CIM** yang dipakai Splunk Enterprise Security. Contoh: semua log login (Linux, Windows, VPN) diberi `tag=authentication` dan field-nya di-alias ke `user`, `src`, `action`, lalu satu rule brute force bisa jalan untuk semua sumber.
- **`transaction` itu mahal.** Untuk kebanyakan kasus (misalnya menghitung durasi sesi), `stats` dengan `min(_time)`/`max(_time)` lebih cepat. Pakai `transaction` hanya kalau benar-benar perlu urutan event.
- **Workflow action ke layanan eksternal** (misalnya "cek IP ini di VirusTotal") nyaman, tapi di bank pastikan tidak mengirim IP/hostname internal atau data nasabah ke pihak luar.
- **KO yang dibuat sembarangan = utang teknis.** Ratusan saved search dan field extraction tanpa naming convention membuat search lambat dan susah diaudit. Itu kenapa peran Knowledge Manager ada.

### Cek Pemahaman
1. Sebutkan 5 kategori knowledge object.
2. Lookup dan workflow action masuk kategori apa?
3. Tags dan field aliases sama-sama kategori normalisasi. Apa bedanya?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-8"></a>

## Lesson 8 — Creating Reports
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 8
> **Tipe:** Video 6:30 bersubtitle (sumber catatan: transkrip caption + visual video)

### Kenapa report
Search yang perlu dijalankan lagi atau dibagikan ke orang lain lebih rapi disimpan sebagai **report**, daripada dicatat atau dikirim lewat email.

### Skenario: dari search ke peta
Satu-dua login gagal bisa jadi salah ketik; banyak login gagal bisa jadi insiden. Tim ingin tahu **dari mana** percobaan itu datang.

```
index=security sourcetype=linux_secure host!=mail* "Failed password" src_ip=*
| iplocation src_ip
```
- **`iplocation`** menambah konteks geografis dari `src_ip` (field baru seperti `Country`, `City`).

![Field window & quick reports](img/08-01_field-window-quick-reports.jpg)

Klik field `Country` di sidebar: **top 10 values**, jumlah event, dan persentase. Di bagian atas ada **4 quick reports** ⭐:

| Quick report | Isi |
|---|---|
| **Top values** | Menambahkan command `top`; bisa divisualisasikan bar/column chart |
| **Top values by time** | Nilai teratas sepanjang waktu |
| **Rare values** | Nilai paling jarang |
| **Events with this field** | Event yang memiliki field tersebut |

Untuk melihat tren lokasi, `top` diganti **`geostats`**, yang memakai konteks dari `iplocation` untuk menggambar **cluster map** atau **choropleth map**:

```
... | iplocation src_ip
| geostats count by Country
```
![Geostats map](img/08-02_iplocation-geostats-map.jpg)

### Menyimpan report
**Save As → Report**.

![Save As Report](img/08-03_save-as-report.jpg)

| Isian | Keterangan |
|---|---|
| Title | Nama report |
| Description | Opsional |
| Content | Visualisasi + tabel / visualisasi saja / tabel saja |
| Time Range Picker | Tampilkan atau tidak |

**Naming convention** ⭐: tentukan dulu di organisasi. Contoh di video: **grup – jenis objek – deskripsi** → `Security_Report_FailedSshAttempts`.

- Report yang dijalankan selalu mengembalikan **hasil baru**.
- Semua report ada di tab **Reports** di app bar; klik judul untuk menjalankan, atau **Open in Search**.
- Panah di samping nama report menampilkan detail: pembuat, app, setting schedule/acceleration, permission.
- **Edit** menu: edit description, permissions, schedule, acceleration; **clone, embed, delete** (sesuai permission).

### Permission ⭐⭐
![Edit permissions](img/08-04_edit-permissions-run-as.jpg)

| Display For | Siapa yang lihat |
|---|---|
| **Owner** | Default saat report dibuat: hanya pembuatnya |
| **App** | Semua user app tempat report dibuat (di sini Search & Reporting) |
| **All apps** | Secara default **hanya tersedia untuk role admin** |

- Role **power** mendapat izin **read dan write** atas report.

| Run As | Data yang dikembalikan |
|---|---|
| **Owner** | Data sesuai akses **pemilik** report. Kalau report berisi data sensitif, user lain bisa ikut melihatnya |
| **User** | Hanya data yang **user yang menjalankan** boleh akses |

### Scheduling ⭐
![Edit schedule](img/08-05_edit-schedule.jpg)

- Manfaat: mengurangi beban dari search ad hoc berulang, terutama kalau report dibagikan ke banyak user atau **dipasang di dashboard**.
- Interval: setiap **jam, hari, minggu, bulan**, atau **cron schedule**.
- ⚠️ Peringatan saat scheduling: **Run As berubah dari User ke Owner**, dan **time range picker dihapus** dari tampilan report.
- Bisa diatur **Time Range** dan **Schedule Window** (kelonggaran waktu kalau banyak search terjadwal berjalan bersamaan).
- **Trigger actions**: kirim hasil lewat **email**, **webhook** ke URL eksternal, atau **custom script**.

### Catatan Senior Engineer (di luar materi video)
- **Perhatikan "18 Values, 53.204% of events"** di screenshot field Country. Hampir separuh event tidak punya lokasi, karena `iplocation` tidak bisa memetakan **IP privat** (10.x, 172.16–31.x, 192.168.x). Artinya separuh percobaan login gagal berasal dari **dalam jaringan**, dan itu sering lebih berbahaya (lateral movement) daripada yang dari luar negeri. Peta hanya menunjukkan separuh cerita.
- **Geolokasi IP itu perkiraan.** VPN, proxy, dan cloud provider membuat "China" atau "US" belum tentu lokasi penyerang sebenarnya. Pakai sebagai petunjuk, bukan bukti atribusi.
- **Run As Owner + scheduled = jalur kebocoran data yang nyata.** Report terjadwal milik admin yang di-share ke App akan menampilkan data sesuai akses admin ke semua user app itu. Di bank, buat report terjadwal dengan pemilik **akun layanan berhak minimum**, dan cek siapa saja user di app tersebut.
- **Trigger email = data keluar dari Splunk.** Pastikan penerima internal, isinya sesuai klasifikasi data, dan jangan mengirim hasil mentah berisi data nasabah.
- **Pakai naming convention dari hari pertama**, misalnya `SOC_Report_...`, `SOC_Alert_...`, `SOC_Dash_...`. Setelah ratusan objek, tanpa konvensi tidak ada yang tahu mana yang masih dipakai.
- **Schedule Window** penting di lingkungan sibuk: tanpa window, search yang terlambat bisa dilewati. Untuk report non-kritis, beri window supaya scheduler bisa menggeser waktunya.

### Cek Pemahaman
1. Sebutkan 4 quick report yang muncul saat membuka sebuah field.
2. Apa dua hal yang berubah otomatis saat sebuah report dijadwalkan?
3. Report berisi data sensitif dibagikan ke App. Run As mana yang lebih aman, dan kenapa?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-9"></a>

## Lesson 9 — Creating Dashboards
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 9
> **Tipe:** Video 7:26 bersubtitle (sumber catatan: transkrip caption + visual video)

### Visualisasi
- **Search apa pun yang menghasilkan nilai statistik bisa ditampilkan sebagai chart.**
- Tab **Visualization** untuk memilih jenis chart; menu **Format** untuk kustomisasi.
- Arahkan kursor ke segmen chart untuk melihat statistiknya.

### Panel 1: akun yang paling sering gagal login (pie chart)
![Top users pie chart](img/09-01_top-users-pie-chart.jpg)

```
index=security sourcetype=linux_secure host!=mail* "Failed password" src_ip=*
| top limit=10 user
```
- Quick report **Top values** pada field `user` menambahkan command **`top`**.
- Quick report menghasilkan `top limit=20 user` (20 nilai); di video diubah ke `limit=10` supaya pie chart mudah dibaca.
- ⚠️ **Koreksi:** narasi video menyebut `top` "default 20". Menurut [Splunk Search Reference](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Top), **default `limit` command `top` adalah 10**; angka 20 datang dari quick report yang menulis `limit=20` secara eksplisit. Kalau soal kuis menanyakan versi video, ingat sumber angkanya.

### Save As → Dashboard
![Save Panel to New Dashboard](img/09-02_save-panel-new-dashboard.jpg)

| Isian | Keterangan |
|---|---|
| Dashboard Title | Nama dashboard (ID dibuat otomatis) |
| Description | Opsional |
| Permissions | Dibiarkan **Private** selama masih dikembangkan |
| Framework ⭐ | **Classic Dashboards** atau **Dashboard Studio** |
| Panel Title | Judul panel |
| Visualization Type | Visualisasi atau tabel statistik |
| Advanced Panel Settings | Panel ditenagai **inline search**; **drilldown** belum aktif |

**Drilldown** membuat dashboard interaktif: user bisa menjelajah data di luar tampilan default. Bisa diatur di dashboard editor setelah dashboard dibuat.

### Panel 2: tren login sepanjang waktu (line chart)
![Timechart by action](img/09-03_timechart-by-action.jpg)

```
index=security sourcetype=linux_secure host!=mail* src_ip=*
| timechart count by action limit=10
```
- Syarat `"Failed password"` dihapus: **lonjakan login yang berhasil juga bisa menandakan insiden**.
- Field `action` sekarang berisi failure dan success.
- Quick report **Top values by time** menambahkan command **`timechart`**.
- **Format menu berbeda per jenis visualisasi.** Contoh: column chart punya **stack mode**; line chart punya setting umum, sumbu X/Y, **chart overlay**, dan legend. Di video: legend dipindah ke kiri, nilai min/max ditampilkan.
- Disimpan ke **existing dashboard**.

### Menambah panel ⭐
**Edit → Add Panel**:

| Opsi | Keterangan |
|---|---|
| **New** | Visualisasi baru tanpa kembali ke halaman search |
| **New from Report** | Panel dari report yang sudah ada (di video: cluster map dari lesson 8) |
| **Clone from Dashboard** | Menyalin panel dari dashboard lain |
| **Add Prebuilt Panel** | Panel siap pakai |

Panel dari report menampilkan preview, detail report, dan search yang menenagainya; panel baru ditambahkan **di bawah** dashboard.

### Edit mode
![Dashboard edit layout](img/09-04_dashboard-edit-layout.jpg)

- Panel bisa **dipindah** (cluster map dipindah ke sebelah pie chart) dan **diganti judulnya**.
- Opsi edit mode: lihat/edit **XML source**, **tambah input**, **dark theme**.
- Tool per panel: edit search, ganti visualisasi, ubah format, dan aksi lain.

![Dashboard XML source](img/09-05_dashboard-xml-source.jpg)

### Drilldown editor ⭐
![Drilldown editor](img/09-06_drilldown-editor.jpg)

On Click: **No action · Link to search · Link to dashboard · Link to report · Link to custom URL · Manage tokens on this dashboard**.

Di video: pie chart di-link ke search. Klik satu irisan → jendela search terbuka berisi event user itu, **dengan user sudah terisi** di search.

Semua dashboard ada di tab **Dashboards**.

### Catatan Senior Engineer (di luar materi video)
- **Baca datanya:** `djohnson` adalah akun dengan login gagal terbanyak (43). Itu akun **valid** yang kita lihat di lesson 4. Di line chart, saat failure melonjak sekitar pukul 18.00, **success ikut naik**. Pola "banyak gagal lalu ada yang berhasil" adalah indikasi brute force yang sukses. Langkah lanjut: cari `action=success` dari `src_ip` yang sama dengan yang gagal.
- **Inline search vs panel dari report.** Panel inline dijalankan ulang **setiap kali dashboard dibuka**, oleh setiap viewer. Dashboard SOC yang dibuka banyak orang di layar NOC sebaiknya pakai panel dari **report terjadwal** (lesson 8) supaya tidak membebani search head.
- **Pie chart dengan 10+ irisan sulit dibandingkan.** Untuk "user mana paling banyak", bar chart lebih jujur dan cepat dibaca. Pie cocok hanya untuk 3–5 kategori bagian-dari-keseluruhan.
- **Classic dashboard = Simple XML** (terlihat di Source). Bisa di-version control di Git dan di-review seperti kode. Dashboard Studio (lesson berikutnya) memakai JSON.
- **Drilldown ke custom URL bisa membawa nilai token** (IP, username) ke sistem luar. Di bank, pastikan tujuan URL internal atau sudah disetujui.
- **Permission Private dulu, share belakangan** itu kebiasaan yang benar. Dashboard setengah jadi yang terlanjur dilihat manajemen sering dikira angka final.

### Cek Pemahaman
1. Berapa default `limit` command `top` menurut dokumentasi, berapa yang ditulis quick report "Top values", dan bagaimana mengubahnya?
2. Quick report "Top values by time" menambahkan command apa?
3. Sebutkan 4 cara menambah panel lewat Edit → Add Panel.

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-10"></a>

## Lesson 10 — Dashboard Studio
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 10
> **Tipe:** Video 2:51 bersubtitle (sumber catatan: transkrip caption + visual video)

### Dua framework dashboard
**Classic Dashboards** dan **Dashboard Studio**. Lesson ini memakai dashboard dari lesson 9 untuk melihat fitur Studio.

### Clone in Dashboard Studio
Tab **Dashboards** → buka dashboard → menu kanan atas → **Clone in Dashboard Studio**.

![Clone in Dashboard Studio](img/10-01_clone-in-dashboard-studio.jpg)

- Opsi sama seperti classic: nama, deskripsi opsional, **permissions**.
- Pilih **layout mode** ⭐:

| Layout | Ciri |
|---|---|
| **Absolute** | Penempatan **pixel perfect**, kontrol penuh |
| **Grid** | **Snap-to** otomatis, cepat mengatur panel ke dalam baris |

- Di video dipilih **Grid** → **Convert & Save**.
- Catatan di dialog: sebagian format dan konfigurasi kustom **bisa hilang** saat clone/konversi; dashboard asli **tidak terpengaruh**.

### Edit mode Dashboard Studio
![Studio edit mode](img/10-02_studio-edit-mode.jpg)

Ikon di atas ⭐:
| Ikon | Fungsi |
|---|---|
| Add visualization | Tambah visualisasi baru |
| Add inputs | Tambah input |
| Markdown | Tambah teks markdown |
| Configuration panel | Tampilkan/sembunyikan panel konfigurasi |
| Data sources | Konfigurasi sumber data |
| Source `</>` | Edit **definisi JSON** dashboard |

- Opsi di configuration panel **berbeda per jenis visualisasi**.
- ⭐ Classic: lebar/tinggi panel diatur lewat **XML source**. Studio: cukup **drag batas panel**; di grid mode, panel tetangga **menyesuaikan otomatis**.

### Absolute vs Grid ⭐⭐
![Absolute vs Grid](img/10-03_absolute-vs-grid.jpg)

| Opsi | Absolute | Grid |
|---|---|---|
| Charts | ✅ | ✅ |
| Background color kustom | ✅ | – |
| Ukuran canvas kustom | ✅ | Hanya tinggi baris & lebar visualisasi |
| Visualisasi tak terbatas | ✅ | Jumlah per baris tergantung lebar visualisasi |
| Shapes (persegi, garis, elips) | ✅ | – |
| Icons (bawaan & kustom) | ✅ | – |
| Images | **Sampai 16 MB** | – |

Ringkasnya: **Grid** = cepat dan mudah, banyak chart, kustomisasi canvas terbatas. **Absolute** = canvas sangat kustom, pixel perfect, background warna/gambar, shapes, icons, gambar sampai 16 MB.

### Penutup kursus
Sumber lanjutan yang disebut: **Splunk Lantern** (getting started & tips), dokumentasi, channel YouTube **Splunk How-To**, dan kursus lain di Splunk Education.

### Catatan Senior Engineer (di luar materi video)
- **Peringatan "format bisa hilang" terbukti di video:** setelah konversi, cluster map yang tadinya menampilkan dunia berubah zoom ke California. Selalu cek ulang setiap panel setelah clone ke Studio; jangan langsung hapus versi classic.
- **Classic = Simple XML, Studio = JSON.** Keduanya bisa disimpan di Git. Studio adalah arah pengembangan Splunk ke depan; classic masih banyak dipakai di app lama dan Splunkbase.
- **Kapan pakai yang mana di SOC:** Grid untuk dashboard operasional harian (cepat dibuat, mudah dirawat). Absolute untuk tampilan "video wall" NOC/SOC atau dashboard eksekutif dengan peta jaringan, logo, dan layout tetap.
- **Data Sources di Studio memisahkan search dari visualisasi.** Satu data source (misalnya report terjadwal) bisa memberi makan beberapa panel sekaligus. Ini cara paling efisien untuk dashboard yang dibuka banyak orang.
- **Gambar sampai 16 MB di absolute layout** memperberat loading. Untuk layar SOC yang refresh terus-menerus, pakai gambar kecil atau SVG.

### Cek Pemahaman
1. Apa beda utama layout Absolute dan Grid?
2. Di Dashboard Studio, definisi dashboard disimpan dalam format apa, dan di classic dalam format apa?
3. Fitur apa yang hanya ada di Absolute layout? Sebutkan minimal tiga.

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-11"></a>

## Lesson 11 — Additional Resources
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 11
> **Tipe:** Bacaan (sumber catatan: teks halaman)

### Sumber lanjutan dari Splunk
| Sumber | Kegunaan |
|---|---|
| [Splunk Training & Certification](https://www.splunk.com/en_us/training.html) | Katalog kursus dan jalur sertifikasi |
| [Splunk How-To YouTube channel](https://www.youtube.com/channel/UCjwOFZzLPnji1EstaVyyvAw) | Video tutorial singkat per fitur |
| [Splunk Documentation](https://docs.splunk.com/) | Referensi resmi (Search Reference untuk semua command SPL) |
| [Splunk Lantern Customer Success Center](https://lantern.splunk.com/) | Panduan getting started, use case, dan tips produk |

### Catatan Senior Engineer (di luar materi)
- **Bookmark yang paling sering dipakai di kerjaan:** *Search Reference* di Splunk Docs (sintaks dan contoh setiap command: `stats`, `timechart`, `iplocation`, `top`, dst.). Lebih cepat daripada menebak.
- **Lantern punya bagian use case security** (misalnya deteksi brute force, akses tidak wajar) yang bisa langsung dibandingkan dengan rule yang sudah ada di SIEM kantor.
- **Latihan hands-on lebih penting dari video.** Pasang Splunk Enterprise di lab (trial atau lisensi free dengan batas ingest harian kecil), lalu ulangi semua search dari kursus ini dengan data sendiri. Dataset **Boss of the SOC (BOTS)** dari Splunk tersedia publik di GitHub dan cocok untuk latihan investigasi.
- **Jangan latihan dengan log produksi kantor di instance pribadi/cloud.** Di bank, itu pelanggaran klasifikasi data. Pakai dataset publik atau log lab.
- **Urutan belajar yang masuk akal setelah kursus ini:** field & knowledge object lebih dalam → `stats`/`eval`/`timechart` → report & alert terjadwal → CIM & data model → (opsional) Enterprise Security. Cek katalog Splunk Education untuk nama kursus dan sertifikasi yang berlaku saat ini (misalnya Splunk Core Certified User).

[⬆ Kembali ke daftar lesson](#daftar-lesson)
