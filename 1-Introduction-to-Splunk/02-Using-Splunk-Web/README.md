# Lesson 2 — Using Splunk Web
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

---
[⬅ Lesson 1](../01-What-is-Splunk/) · [⬆ Daftar lesson](../README.md) · [Lesson 3 ➡](../03-Using-Search/)
