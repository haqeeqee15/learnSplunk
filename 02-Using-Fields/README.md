# Modul 2 — Using Fields

> **Splunk Core Certified Power User Study Path** → Modul 2 · Kursus: Using Fields (eLearning) · 6 lesson (Rise 360) + Activity 2

## Daftar Lesson
| # | Lesson | Durasi | Inti |
|---|---|---|---|
| 1 | [Using Fields](#lesson-1) | 0:44 | Pengantar: field di SPL & UI, index time vs search time, persistent vs temporary, knowledge object |
| 2 | [Using the Fields Sidebar](#lesson-2) | 1:41 | Selected vs Interesting (≥20%), `a` vs `#`, field window, selected field bertahan, All Fields |
| 3 | Fields in Search Queries | – | ⏳ |
| 4 | Fields in Search Results | – | ⏳ |
| 5 | Enriching Data with Knowledge Objects | – | ⏳ |
| 6 | Additional Resources | – | ⏳ |

## Ringkasan Satu Kalimat
> *(diisi setelah modul selesai)*

---

<a id="lesson-1"></a>

## Lesson 1 — Using Fields
> **Sumber:** Splunk Education → Using Fields (eLearning) → Lesson 1
> **Tipe:** Video 0:44 bersubtitle (sumber catatan: transkrip caption + visual video)

![Pengantar modul](img/01-01_module-intro.jpg)

### Yang akan dipelajari di modul ini
| # | Topik | Kenapa penting |
|---|---|---|
| 1 | Memakai field di **SPL** dan di **UI** untuk memfilter data | Filter berbasis field jauh lebih presisi daripada kata kunci |
| 2 | Field yang diekstrak saat **index time** vs **search time** | Menentukan mana yang murah dan mana yang mahal untuk dicari |
| 3 | Field **persistent** vs **temporary** | Mana yang tersimpan dan bisa dipakai semua orang, mana yang hanya hidup di satu search |
| 4 | Memperkaya data dengan **knowledge object** | Lanjutan dari lesson 7 Modul 1 |

Pengajar: Chris dan Jessica (Splunk Education). Contoh di slide: `index=sales sourcetype=vendor_sales`.

### Catatan Senior Engineer (di luar materi video)
- **Index time vs search time** sudah muncul di Modul 1: `index`, `host`, `source`, `sourcetype` (dan `_time`) ditentukan saat indexing; hampir semua field lain diekstrak saat search (schema-on-read). Modul ini akan memperdalam konsekuensinya.
- **Persistent vs temporary** kemungkinan besar membedakan field yang didefinisikan sebagai knowledge object (tersimpan, dipakai ulang) dengan field yang dibuat di dalam satu search (misalnya lewat `eval` atau `rex`). Konfirmasi di lesson berikutnya.
- **Padanan ArcSight:** di ESM, hampir semua field sudah "persistent" sejak connector mem-parsing ke CEF. Di Splunk, kamu bisa membuat field sementara kapan saja di dalam search, lalu menyimpannya jadi permanen kalau terbukti berguna.

### Cek Pemahaman
1. Sebutkan empat topik yang dibahas modul ini.
2. Dari Modul 1, field apa saja yang sudah pasti diekstrak saat index time?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Using the Fields Sidebar
> **Sumber:** Splunk Education → Using Fields (eLearning) → Lesson 2
> **Tipe:** Video 1:41 bersubtitle (sumber catatan: transkrip caption + visual video)

Fields sidebar menampilkan **semua field yang diekstrak saat search time**, dibagi dua daftar.

### Selected vs Interesting fields ⭐⭐
| Daftar | Isi | Tampil di mana |
|---|---|---|
| **Selected Fields** | Field yang paling penting bagimu. Default: **host, source, sourcetype** | Paling atas di sidebar **dan** di bawah setiap event |
| **Interesting Fields** | Field yang punya nilai di **minimal 20% event** | Di sidebar |

### Simbol tipe field ⭐
| Simbol | Tipe |
|---|---|
| **`a`** | String (teks) |
| **`#`** | Angka |

### Klik sebuah field
![Field window: eventtype](img/02-01_field-window-eventtype.jpg)

Muncul: **daftar nilai**, **jumlah** tiap nilai, dan **persentase event** yang memuat nilai itu. Dari sini kamu bisa:
- **Menambahkan pasangan field=value ke search** dengan mengklik nilainya.
- Menjalankan **quick report** (jenisnya tergantung nilai yang ada). Klik salah satu → terbentuk **transforming search** dan hasil tampil sebagai data statistik.
- Menambahkan field ke **Selected Fields** (Selected: Yes/No).

### Field yang dipilih (selected)
![Selected field action](img/02-02_selected-field-action.jpg)

- Tampil **di event yang memilikinya**.
- ⭐ **Tetap bertahan (persist) untuk search-search berikutnya.**

### All Fields
![Select Fields](img/02-03_all-fields-select-fields.jpg)

Buka lewat link **All Fields** (atas sidebar) atau **more fields** (bawah sidebar). Di sini bisa: filter field, lihat **jumlah nilai**, **coverage** (% event), **tipe**, dan menambahkan field ke Selected Fields. Ada juga link **+ Extract New Fields**.

### Catatan Senior Engineer (di luar materi video)
- **Persentase di field window bisa lebih dari 100% kalau dijumlah.** Di screenshot `eventtype`, satu event bisa punya beberapa event type sekaligus (`nix-all-logs`, `sshd_authentication`, `failed_login`), jadi ini **field multivalue**. Hati-hati saat menghitung `stats count by eventtype`: satu event bisa terhitung beberapa kali.
- **`action = failure failure`** di screenshot: nilai yang sama muncul dua kali di satu event. Biasanya tanda field yang sama diekstrak dua kali (misalnya oleh dua add-on atau dua aturan ekstraksi). Bagi Knowledge Manager ini bau kurang rapi: `stats count by action` tetap benar per event, tapi `values()`/`mvcount()` bisa menyesatkan.
- **Nama field case sensitive, terlihat nyata di All Fields:** ada `User` (2.29%, dari log Windows) dan `user` (dari log Linux). Search `user=admin` tidak akan menemukan event Windows. Inilah alasan field alias/CIM (Modul 1 lesson 7) ada.
- **Batas 20% "Interesting Fields"** berarti field langka tidak muncul di sidebar, padahal di security field langka sering yang penting (misalnya field yang hanya ada di event error atau event admin). Selalu cek **All Fields** dengan filter coverage diturunkan.
- **Selected field yang bertahan antar search** itu setting per user. Kalau terlalu banyak, tampilan event jadi berat dan bertele-tele; pilih seperlunya.

### Cek Pemahaman
1. Apa syarat sebuah field masuk daftar Interesting Fields?
2. Apa arti simbol `a` dan `#` di samping nama field?
3. Apa yang terjadi pada sebuah field setelah ditambahkan ke Selected Fields?

[⬆ Kembali ke daftar lesson](#daftar-lesson)
