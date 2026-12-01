# Lesson 7 — What are Knowledge Objects?
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 7
> **Tipe:** Video 2:50 bersubtitle (sumber catatan: transkrip caption + visual video)

### Apa itu knowledge object
Alat yang membantu kamu dan user lain **menemukan dan menganalisis** data.

Kenapa berguna:
- Bisa **dibuat satu user lalu di-share** ke user lain sesuai permission.
- Bisa **disimpan dan dipakai ulang** oleh banyak orang atau di banyak app.
- Bisa **dipakai di dalam search**.

### Knowledge Manager
Bertanggung jawab mengawasi pembuatan dan pemakaian knowledge object di sebuah deployment:
- menerapkan **naming convention**,
- **menormalisasi** event data,
- membuat **data model** untuk user Pivot,
- menjaga "kotak perkakas" tetap rapi dan efisien.

### 5 kategori knowledge object ⭐⭐
![Kategori KO](img/07-01_ko-categories-interpretation-classification-models.jpg)

| Kategori | Knowledge object | Fungsi |
|---|---|---|
| **Data interpretation** | **Fields**, **Field extractions** | Sebagian field otomatis diekstrak berdasarkan sourcetype; field tambahan bisa diekstrak manual |
| | **Calculated fields** | Ditambahkan **saat search**, menghitung dari nilai field yang sudah ada |
| **Data classification** | **Event types** | Mengkategorikan event berdasarkan **search terms** |
| | **Transactions** | Kelompok event yang berhubungan secara konsep dan **membentang waktu** |
| **Data enrichment** | **Lookups** | Menambah field dan nilai yang **tidak ada di data ter-index** |
| | **Workflow actions** | Link di dalam event untuk berinteraksi dengan resource eksternal atau mempersempit search |
| **Data normalization** | **Tags** | Nama deskriptif untuk pasangan **key=value**; "label" untuk data |
| | **Field aliases** | Menormalisasi data dari **banyak sumber**; satu atau lebih alias untuk field yang diekstrak, juga bisa untuk field dari lookup |
| **Data models** | **Data models** | Dataset **terstruktur hierarkis** yang bisa berisi events, searches, dan/atau transactions |

![Normalisasi: tags & field aliases](img/07-02_ko-normalization-tags-aliases.jpg)

### Pasangan yang gampang tertukar ⭐
| A | B | Bedanya |
|---|---|---|
| Event type | Tag | Event type = kategori dari **search**; tag = label untuk **field=value** |
| Tag | Field alias | Keduanya *normalization*. Tag memberi **label**; alias memberi **nama lain untuk field** |
| Calculated field | Lookup | Calculated = dihitung dari field **yang sudah ada**; lookup = data **dari luar** index |
| Event type | Transaction | Event type mengelompokkan event **satu per satu**; transaction menggabungkan **beberapa event lintas waktu** |

### Catatan Senior Engineer (di luar materi video)
- **Padanan di ArcSight ESM:** lookup ≈ **Active List** (daftar IoC, aset, VIP), event type ≈ **Filter**, tag ≈ **kategorisasi** CEF, data model ≈ struktur normalisasi yang dipakai rule. Konsepnya sama; bedanya Splunk melakukannya **saat search**, ArcSight lebih banyak saat ingest.
- **Lookup adalah knowledge object paling berharga untuk SOC.** Contoh: CMDB (IP → nama server, pemilik, kritikalitas), daftar IoC threat intel, daftar akun privileged. Alert yang menyertakan "server ini core banking, owner tim X" jauh lebih cepat di-triage.
- **Tag + field alias + data model = fondasi CIM** yang dipakai Splunk Enterprise Security. Contoh: semua log login (Linux, Windows, VPN) diberi `tag=authentication` dan field-nya di-alias ke `user`, `src`, `action`, lalu satu rule brute force bisa jalan untuk semua sumber.
- **`transaction` itu mahal.** Untuk kebanyakan kasus (misalnya menghitung durasi sesi), `stats` dengan `min(_time)`/`max(_time)` lebih cepat. Pakai `transaction` hanya kalau benar-benar perlu urutan event.
- **Workflow action ke layanan eksternal** (misalnya "cek IP ini di VirusTotal") nyaman, tapi di bank pastikan tidak mengirim IP/hostname internal atau data nasabah ke pihak luar.
- **KO yang dibuat sembarangan = utang teknis.** Ratusan saved search dan field extraction tanpa naming convention membuat search lambat dan susah diaudit. Itu kenapa peran Knowledge Manager ada.

### Cek Pemahaman
1. Sebutkan 5 kategori knowledge object.
2. Lookup dan workflow action masuk kategori apa?
3. Tags dan field aliases sama-sama kategori normalisasi. Apa bedanya?

---
[⬅ Lesson 6](../06-What-are-Commands/) · [⬆ Daftar lesson](../README.md) · [Lesson 8 ➡](../08-Creating-Reports/)
