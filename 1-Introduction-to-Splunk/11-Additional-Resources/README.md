# Lesson 11 — Additional Resources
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

---
[⬅ Lesson 10](../10-Dashboard-Studio/) · [⬆ Daftar lesson](../README.md)
