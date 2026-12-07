# Modul 2 — Using Fields

> **Splunk Core Certified Power User Study Path** → Modul 2 · Kursus: Using Fields (eLearning) · 6 lesson (Rise 360) + Activity 2

## Daftar Lesson
| # | Lesson | Durasi | Inti |
|---|---|---|---|
| 1 | [Using Fields](#lesson-1) | 0:44 | Pengantar: field di SPL & UI, index time vs search time, persistent vs temporary, knowledge object |
| 2 | [Using the Fields Sidebar](#lesson-2) | 1:41 | Selected vs Interesting (≥20%), `a` vs `#`, field window, selected field bertahan, All Fields |
| 3 | [Fields in Search Queries](#lesson-3) | 4:02 | Nama field case sensitive, operator = != < >, wildcard & CIDR, != vs NOT, IN, fields +/-, rename |
| 4 | [Fields in Search Results](#lesson-4) | 7:04 | Index-time vs search-time fields, persistent vs temporary, `eval`, field extractor, `erex` vs `rex` |
| 5 | [Enriching Data with Knowledge Objects](#lesson-5) | 3:01 | Calculated field, field alias, lookup, urutan operasi search time |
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
- **Persistent vs temporary** (terkonfirmasi di [lesson 4](#lesson-4)): persistent = field yang diekstrak otomatis atau lewat field extractor, muncul di setiap search; temporary = field yang dibuat di dalam satu search lewat `eval`, `erex`, atau `rex`.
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

---

<a id="lesson-3"></a>

## Lesson 3 — Fields in Search Queries
> **Sumber:** Splunk Education → Using Fields (eLearning) → Lesson 3
> **Tipe:** Video 4:02 bersubtitle (sumber catatan: transkrip caption + visual video)

Memakai field di dalam search membuat hasil lebih tepat dan search lebih efisien. Contoh awal: dari tiga sourcetype, batasi ke `sourcetype=linux_secure` saja.

### Aturan dasar ⭐⭐
| Aturan | Keterangan |
|---|---|
| **Nama field case sensitive** | `user` ≠ `User` |
| **Nilai field tidak case sensitive** | `action=FAILURE` = `action=failure` |
| `=` dan `!=` | Untuk nilai **angka maupun string** |
| `>`, `>=`, `<`, `<=` | Hanya untuk nilai **angka** |
| Wildcard | Boleh di field search: `host!="mail*"` |
| Boolean | Bisa dipakai dengan pasangan field=value, termasuk tanda kurung: `NOT (host="mail*" OR host=www1)` |
| **IP & CIDR** | Wildcard untuk field IP **sadar subnet/CIDR**, mis. `src_ip=10.1.0.0/16` |

Field juga bisa ditambahkan ke search dengan **mengklik nilai di field window** (lesson 2).

### `!=` vs `NOT` ⭐⭐ (sering keluar di kuis)
![!= vs NOT](img/03-01_not-equal-vs-NOT.jpg)

| Search | Hasil di video | Yang dikembalikan |
|---|---|---|
| `(index=web OR index=security) status!=200` | **2.310 event** | Hanya event yang **punya** field `status` dan nilainya bukan 200 |
| `(index=web OR index=security) NOT status=200` | **21.955 event** | Semua event yang **tidak** punya `status=200`, **termasuk event yang tidak punya field `status` sama sekali** |

### Operator `IN`
Alternatif dari merangkai banyak `OR`: nama field, lalu `IN`, lalu daftar nilai dalam kurung.
```
index=web status IN ("500", "503", "505")
```

### Command `fields`
- Menyertakan (`+`) atau membuang (`-`) field dari search.
- **Default-nya inklusi**: tanpa operator, field yang disebut akan **disertakan**.
- Taruh **sedini mungkin**, sebelum command seperti `stats` (best practice filter early).

### Command `rename`
- Mengganti nama field supaya lebih mudah dipahami pembaca.
- Sintaks: `rename <field> as "<nama baru>"`; pakai kutip kalau nama baru berupa frasa.
- Beberapa field sekaligus dipisah **koma**.

![IN, fields, stats, rename](img/03-02_in-fields-stats-rename.jpg)

```
index=web status IN ("500", "503", "505")
| fields status
| stats count by status
| rename status as "HTTP Status", count as "Number of Events"
```

### Catatan Senior Engineer (di luar materi video)
- **`!=` vs `NOT` adalah sumber false negative klasik di deteksi.** Contoh: rule "login dari user selain service account" ditulis `user!=svc_*` akan **melewatkan** event yang field `user`-nya gagal diekstrak. Untuk security, sering lebih aman `NOT user=svc_*`, lalu cek terpisah event yang tidak punya `user` (`NOT user=*`), karena event tanpa field yang diharapkan sering justru anomali.
- **Kebalikannya untuk laporan:** kalau menghitung "berapa request yang error", `status!=200` yang benar; `NOT status=200` ikut menghitung event dari index lain yang memang tidak punya `status` (selisih 2.310 vs 21.955 di video).
- **CIDR di field IP sangat berguna untuk SOC:** `src_ip=10.0.0.0/8` untuk internal, `NOT src_ip IN (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)` untuk eksternal. Bandingkan dengan lesson 8 Modul 1: IP privat tidak punya lokasi di `iplocation`.
- **`fields` sebelum `stats` di contoh ini manfaatnya kecil**, karena Splunk sudah otomatis hanya mengambil field yang dibutuhkan `stats` (optimasi bawaan). `fields` paling terasa di pipeline panjang, sebelum command non-transforming, atau di Verbose mode. Tetap biasakan, karena membuat niat search jelas.
- **`rename` sebaiknya di akhir pipeline.** Setelah di-rename, command berikutnya harus memakai nama baru (dengan kutip kalau ada spasi), yang mudah bikin salah ketik.

### Cek Pemahaman
1. Apa beda hasil `status!=200` dan `NOT status=200`?
2. Operator mana yang hanya bisa dipakai untuk field angka?
3. Tanpa `+` atau `-`, apakah `fields src_ip user` menyertakan atau membuang field?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-4"></a>

## Lesson 4 — Fields in Search Results
> **Sumber:** Splunk Education → Using Fields (eLearning) → Lesson 4
> **Tipe:** Video 7:04 bersubtitle (sumber catatan: transkrip caption + visual video) · Notes: link video Regex Overview dan dokumentasi Splunk

### Index time vs search time ⭐⭐
![Field index time](img/04-01_index-time-fields.jpg)

| Waktu | Field | Keterangan |
|---|---|---|
| **Index time** (saat data masuk) | Metadata: **host, source, sourcetype**; internal: **`_time`** (timestamp) dan **`_raw`** (data mentah asli) | Jumlahnya sedikit dan otomatis |
| **Search time** (saat search) | Field hasil **field discovery** | Diekstrak otomatis berdasarkan **sourcetype** dan **pasangan key=value** yang ditemukan di data |

### Persistent vs temporary ⭐⭐
| Jenis | Asal | Sifat |
|---|---|---|
| **Persistent** | Ekstraksi otomatis saat search time, dan field dari **field extractor** | Diekstrak **setiap kali** search dengan istilah yang sama dijalankan, kecuali kamu menyuruh Splunk tidak menampilkannya |
| **Temporary** | Dibuat ad hoc di dalam search: **`eval`**, **`erex`**, **`rex`** | Hanya hidup selama search itu |

### `eval`: menghitung dan mengubah nilai field
- Hasil `eval` bisa ditulis ke **field baru** (temporary) atau **menimpa** nilai field yang ada.
- Contoh: bos ingin tahu pemakaian bandwidth internet per kategori penggunaan (kebijakan web baru).

![eval bandwidth](img/04-02_eval-bandwidth.jpg)

```
index=network sourcetype=cisco_wsa_squid
| stats sum(sc_bytes) as Bytes by usage
| eval bandwidth = Bytes/1024/1024
```
Karena `bandwidth` belum ada, `eval` membuat field baru berisi nilai dalam megabyte (1 MB = 1024² byte).

### Mengekstrak field yang belum ada
- **Field extractor** (utility di UI): ekstrak field yang tidak terekstrak otomatis untuk sourcetype-nya. Hasilnya **persistent**.
- **Command** berbasis **regex** untuk ekstraksi **temporary**: `erex` dan `rex`.

### `erex`: regex dari contoh
![erex](img/04-03_erex-command.jpg)

```
index=games sourcetype=SimCubeBeta
| erex Character fromfield=_raw examples="pixie, Kooby"
```
| Argumen | Fungsi |
|---|---|
| `Character` | Nama field hasil ekstraksi |
| `fromfield=` | Field sumber yang dicocokkan |
| `examples=` | Daftar contoh nilai |

- Splunk **membangun regex** dari contoh, mencocokkannya ke data mentah, lalu mengisi field `Character`.
- Kelemahan sama dengan ekstraksi otomatis: **hanya tahu apa yang dicontohkan**. Cek yang terlewat dengan `| where isnull(Character)`; tambah contoh untuk memperbaiki.
- Regex yang dihasilkan bisa dilihat di **menu Job**, lengkap dengan saran memakai `rex`:

![erex learned regex](img/04-04_erex-learned-regex.jpg)

### `rex`: regex named capture group
- Mengekstrak nilai saat search time dengan **named capture group** `(?<nama>...)`.
- Bisa dipakai pada **nilai field** atau **data mentah**; bisa banyak grup sekaligus (banyak field).
- **Default field-nya `_raw`** kalau argumen `field=` tidak diberikan.
- ⚠️ `rex` pada `_raw` bisa **berdampak ke performa**. Kalau sudah ada field yang terekstrak, pakai field itu.

![rex named groups](img/04-05_rex-named-groups.jpg)

Contoh di video mengekstrak `User` (alamat email) dan `Character` sekaligus:
```
index=games sourcetype=SimCubeBeta
| rex field=_raw "^[^'\n]*'(?P<User>[a-zA-Z0-9_.-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9.]+)'\s[a-zA-Z:]+'(?P<Character>[a-zA-Z0-9.-]+)"
```

### `erex` vs `rex` ⭐⭐
![erex vs rex](img/04-06_erex-vs-rex.jpg)

| | `erex` | `rex` |
|---|---|---|
| Perlu paham regex? | **Tidak** | **Ya** |
| Perlu contoh data? | **Ya** (`examples=`) | Tidak |
| Regex | **Dibuatkan** Splunk | Ditulis sendiri; bisa memakai hasil `erex` sebagai titik awal |
| Rekomendasi | Untuk hasil cepat | **Pakai `rex` bila memungkinkan** |

### Catatan Senior Engineer (di luar materi video)
- **Hasil `erex` wajib diperiksa.** Regex yang dipelajari di screenshot, `(?i) CharacterName:'(?P<Character>[^']+)`, berhenti di tanda kutip. Nama karakter yang mengandung `'` akan terpotong. Itu juga celah **log injection**: penyerang yang bisa mengontrol isi log (username, user-agent) bisa menyisipkan delimiter supaya field terpotong dan rule deteksi meleset. Untuk rule deteksi, uji regex dengan data aneh, bukan hanya contoh bersih.
- **`rex` itu sementara.** Kalau regex-nya dipakai berulang di banyak search/alert, jadikan **field extraction permanen** (Modul 10) supaya konsisten dan tidak di-copy-paste dengan versi berbeda-beda.
- **`1024/1024` menghasilkan MiB**, dan angkanya panjang (`7.345049858093262`). Untuk laporan, bulatkan: `eval bandwidth_MB=round(Bytes/1024/1024,2)`.
- **Nama field hasil `stats ... as Bytes` case sensitive.** `eval` berikutnya harus menulis `Bytes`, bukan `bytes` (lesson 3).
- **Data contoh berisi alamat email user.** Di bank, email/ID nasabah adalah data pribadi. `rex mode=sed` bisa menyamarkan tampilan saat search, tapi masking yang sebenarnya harus dilakukan **sebelum** indexing (mis. `SEDCMD` di konfigurasi ingest), karena `_raw` di index tetap berisi data asli.
- **Padanan ArcSight:** `rex` ≈ menulis regex di **FlexConnector** parser; bedanya `rex` berlaku seketika untuk data lama dan baru, tanpa redeploy connector.

### Cek Pemahaman
1. Sebutkan field yang diekstrak saat index time.
2. Field yang dibuat dengan `eval` termasuk persistent atau temporary?
3. Kapan memilih `erex`, kapan `rex`? Field apa yang dipakai `rex` kalau `field=` tidak ditulis?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-5"></a>

## Lesson 5 — Enriching Data with Knowledge Objects
> **Sumber:** Splunk Education → Using Fields (eLearning) → Lesson 5
> **Tipe:** Video 3:01 bersubtitle (sumber catatan: transkrip caption + visual video) · Notes: link modul lanjutan dan dokumentasi

Masalah dari lesson 4: field `bandwidth` hasil `eval` bersifat **temporary**, jadi `eval` harus diketik ulang setiap kali. Knowledge object membuatnya otomatis.

### Calculated field
![Calculated field](img/05-01_calculated-field.jpg)

- Menyimpan **ekspresi `eval`** sebagai knowledge object; Splunk membuat field-nya **otomatis saat search time** setiap kali search memuat field sumbernya.
- ⚠️ ⭐ **Calculated field hanya bisa merujuk field yang sudah ada di event yang dikembalikan search.** Di contoh lesson 4, `Bytes` dibuat oleh `stats ... as Bytes`, bukan field asli di event. Calculated field harus merujuk field yang **sudah terekstrak** (di data ini: `sc_bytes`).

### Field alias
![Field aliases](img/05-02_field-aliases.jpg)

- Memberi **nama alternatif** untuk field. Contoh: `User` dan `Username` dari sourcetype berbeda, isinya mirip → keduanya di-alias ke `Employee`, sehingga semua nilai bisa dicari sekaligus lewat satu nama.
- ⭐ Field alias **tidak mengganti dan tidak menghapus** nama field asli. Kamu tetap bisa mencari dengan nama asli **atau** alias.

### Lookup
![Lookup](img/05-03_lookup-definition.jpg)

- Menambahkan field dan nilai yang **tidak ada di data ter-index**.
- Bisa dikonfigurasi **otomatis** menempel ke event saat search time untuk memberi konteks.
- Contoh di slide: tabel `http_status` (kode 100, 200, 404, …) → input `code` dicocokkan ke field `status`, output `Code` dan `Description`.

### Urutan operasi search time ⭐⭐
![Search time operations order](img/05-04_search-time-operations-order.jpg)

**Field Extractions → Field Aliases → Calculated Fields → Lookups → Event Types → Tags**

Konsekuensinya:
| Bisa | Tidak bisa |
|---|---|
| Calculated field memakai field hasil **ekstraksi** atau **alias** | **Field alias** memakai nilai dari **lookup** (lookup dievaluasi belakangan) |
| Lookup memakai field hasil alias atau calculated field sebagai input | Calculated field memakai output lookup |

Pembuatan knowledge object di luar cakupan modul ini (dibahas di Modul 8–10 path).

### Catatan Senior Engineer (di luar materi video)
- **Hafalkan urutannya dengan singkatan E-A-C-L-E-T** (Extract, Alias, Calc, Lookup, Eventtype, Tag). Ini jawaban untuk banyak pertanyaan "kenapa field saya kosong?": biasanya karena knowledge object merujuk field yang baru dibuat **setelah** gilirannya.
- **Slide calculated field sendiri memakai `Bytes/1024/1024`**, padahal narasi memperingatkan `Bytes` bukan field asli. Bentuk yang benar untuk data Cisco WSA: `sc_bytes/1024/1024`. Contoh "salah" di slide ini kemungkinan sengaja; pastikan kamu menangkap peringatannya.
- **Field alias adalah cara Splunk mencapai normalisasi ala CEF.** Di CIM (Common Information Model), nama standarnya `user`, bukan `Employee`. Kalau organisasi kamu nanti memakai Enterprise Security, alias harus mengikuti nama CIM, bukan nama bebas.
- **Hati-hati opsi "Overwrite field values"** di dialog alias/lookup. Kalau dicentang, nilai field yang sudah ada bisa tertimpa, dan bukti asli di hasil search berubah tanpa disadari analis.
- **Calculated field dan automatic lookup berjalan di setiap search untuk sourcetype itu.** Ekspresi berat atau lookup besar akan memperlambat semua orang. Untuk lookup besar, pertimbangkan KV Store atau lookup yang dipanggil manual hanya saat perlu.
- **Padanan ArcSight:** automatic lookup ≈ **Active List** yang dipakai di rule/variable untuk enrichment; calculated field ≈ **global variable**. Bedanya, di Splunk enrichment terjadi saat search, jadi tabel lookup yang diperbarui langsung berlaku untuk data lama.

### Cek Pemahaman
1. Urutkan: Lookups, Field Extractions, Tags, Calculated Fields, Event Types, Field Aliases.
2. Kenapa calculated field `Bytes/1024/1024` dari contoh lesson 4 tidak akan bekerja?
3. Setelah membuat alias `Username = Employee`, apakah `Username=jdoe` masih bisa dipakai di search?

[⬆ Kembali ke daftar lesson](#daftar-lesson)
