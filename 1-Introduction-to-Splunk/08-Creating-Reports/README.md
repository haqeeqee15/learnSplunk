# Lesson 8 — Creating Reports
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

---
[⬅ Lesson 7](../07-What-are-Knowledge-Objects/) · [⬆ Daftar lesson](../README.md) · [Lesson 9 ➡](../09-Creating-Dashboards/)
