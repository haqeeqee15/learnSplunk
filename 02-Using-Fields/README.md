# Modul 2 — Using Fields

> **Splunk Core Certified Power User Study Path** → Modul 2 · Kursus: Using Fields (eLearning) · 6 lesson (Rise 360) + Activity 2

## Daftar Lesson
| # | Lesson | Durasi | Inti |
|---|---|---|---|
| 1 | [Using Fields](#lesson-1) | 0:44 | Pengantar: field di SPL & UI, index time vs search time, persistent vs temporary, knowledge object |
| 2 | Using the Fields Sidebar | – | ⏳ |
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
