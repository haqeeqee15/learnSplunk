# Lesson 3 — Using Search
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

---
[⬅ Lesson 2](../02-Using-Splunk-Web/) · [⬆ Daftar lesson](../README.md) · [Lesson 4 ➡](../04-Exploring-Events/)
