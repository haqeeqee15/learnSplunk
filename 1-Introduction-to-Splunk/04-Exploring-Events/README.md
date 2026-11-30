# Lesson 4 — Exploring Events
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

---
[⬅ Lesson 3](../03-Using-Search/) · [⬆ Daftar lesson](../README.md) · [Lesson 5 ➡](../05-Using-Search-Terms/)
