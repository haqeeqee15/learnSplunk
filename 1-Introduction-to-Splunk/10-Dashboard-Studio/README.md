# Lesson 10 — Dashboard Studio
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

---
[⬅ Lesson 9](../09-Creating-Dashboards/) · [⬆ Daftar lesson](../README.md) · [Lesson 11 ➡](../11-Additional-Resources/)
