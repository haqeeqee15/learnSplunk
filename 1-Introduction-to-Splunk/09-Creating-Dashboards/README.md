# Lesson 9 — Creating Dashboards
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
- ⭐ `top` **default menampilkan 20 nilai** teratas; diubah ke `limit=10` supaya pie chart mudah dibaca.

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
1. `top` secara default menampilkan berapa nilai, dan bagaimana mengubahnya?
2. Quick report "Top values by time" menambahkan command apa?
3. Sebutkan 4 cara menambah panel lewat Edit → Add Panel.

---
[⬅ Lesson 8](../08-Creating-Reports/) · [⬆ Daftar lesson](../README.md) · [Lesson 10 ➡](../10-Dashboard-Studio/)
