# Lesson 6 — What are Commands?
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

---
[⬅ Lesson 5](../05-Using-Search-Terms/) · [⬆ Daftar lesson](../README.md) · [Lesson 7 ➡](../07-What-are-Knowledge-Objects/)
