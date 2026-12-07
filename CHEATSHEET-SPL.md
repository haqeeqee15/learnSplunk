# Cheat Sheet SPL — Command + Analogi

> Ringkasan command Splunk Search Processing Language (SPL) yang paling sering dipakai, masing-masing dengan analogi sehari-hari dan contoh dari dunia SOC.
> Kolom **Modul** menunjuk modul Power User Path tempat command itu dibahas (✅ = sudah dipelajari, ⏳ = modul berikutnya).
> Contoh memakai data kursus (Buttercup Games): `linux_secure`, `access_combined`, `cisco_wsa_squid`.

## 0. Cara membaca pipeline

```
index=security sourcetype=linux_secure "Failed password"     ← AMBIL bahan dari gudang (search terms)
| stats count by src_ip                                       ← OLAH di stasiun kerja 1
| where count > 20                                            ← SORTIR di stasiun kerja 2
| sort - count                                                ← SUSUN untuk dikirim
```
**Analogi:** jalur produksi pabrik. Bagian sebelum `|` pertama mengambil bahan dari gudang; tiap `|` adalah stasiun kerja berikutnya. Sortir bahan sedini mungkin supaya stasiun setelahnya kerja lebih ringan.

| Jenis command | Artinya | Analogi | Contoh |
|---|---|---|---|
| **Generating** | Menghasilkan data di awal pipeline | Truk yang datang membawa bahan | `search` (implisit), `inputlookup`, `makeresults`, `tstats` |
| **Streaming** | Memproses event satu per satu, event tetap event | Petugas yang mencap setiap paket lewat | `eval`, `rex`, `rename`, `fields`, `where`, `iplocation` |
| **Transforming** | Mengubah event jadi **tabel** (tab Statistics/Visualization) | Juru rekap yang mengubah tumpukan struk jadi tabel laporan | `stats`, `top`, `rare`, `chart`, `timechart`, `geostats` |

---

## 1. Mencari & menyaring

| Command | Fungsi | Analogi | Contoh SOC | Modul |
|---|---|---|---|---|
| *(search terms)* | Filter awal sebelum pipe pertama | Memilih rak gudang + tanggal sebelum membongkar | `index=security sourcetype=linux_secure action=failure` | ✅ 1 |
| `search` | Filter teks/field **di tengah** pipeline | Satpam kedua di tengah jalur | `... \| stats count as Visits by cs_username \| search Visits>1` | ✅ 1 |
| `where` | Filter dengan **ekspresi** (perbandingan, fungsi) | Satpam yang bisa berhitung | `... \| where count > 20 AND dc_user > 5` | ⏳ 5 |
| `IN` | Salah satu dari daftar nilai | "Tamu dengan nama di daftar undangan" | `status IN ("500","503","505")` | ✅ 1, 2 |
| `!=` vs `NOT` | `!=` hanya event yang **punya** field; `NOT` ikut event **tanpa** field itu | `!=` = "tamu yang bawa undangan tapi bukan VIP"; `NOT` = "semua orang yang bukan VIP, termasuk yang tidak bawa undangan" | `status!=200` vs `NOT status=200` | ✅ 2 |
| `dedup` | Buang duplikat, simpan kemunculan pertama | Menghapus kontak ganda di HP | `... \| dedup src_ip` | ⏳ 6 |
| `head` / `tail` | Ambil N pertama / terakhir (default 10) | Membaca 10 baris teratas koran | `... \| head 20` | ⏳ 6 |

⚠️ `search` **tidak** case sensitive untuk nilai; `where` **case sensitive** untuk perbandingan string. Pakai `where lower(user)="admin"` kalau ragu.

## 2. Membentuk tampilan

| Command | Fungsi | Analogi | Contoh SOC | Modul |
|---|---|---|---|---|
| `table` | Tampilkan field tertentu sebagai tabel | Memilih kolom yang mau dicetak di Excel | `... \| table _time src_ip user action` | ⏳ 2 |
| `fields` | Pertahankan (`+`, default) / buang (`-`) field | Membuang kolom yang tidak perlu **sebelum** diproses, supaya ringan | `... \| fields src_ip user` | ✅ 2 |
| `rename` | Ganti nama field (pisah koma untuk banyak field) | Memberi label kolom dalam bahasa manusia | `... \| rename src_ip AS "IP Sumber", count AS Jumlah` | ✅ 2 |
| `sort` | Urutkan (`-` = menurun) | Mengurutkan ranking kelas | `... \| sort - count` | ⏳ 6 |
| `fillnull` | Isi nilai kosong | Menulis "0" di kolom absen yang kosong | `... \| fillnull value=0` | ⏳ 6 |

⚠️ `sort` default hanya mengembalikan **10.000** hasil; pakai `sort 0 - count` kalau perlu semua.

## 3. Menghitung & meringkas (transforming)

| Command | Fungsi | Analogi | Contoh SOC | Modul |
|---|---|---|---|---|
| `stats` | Agregasi: `count`, `dc`, `sum`, `avg`, `min`, `max`, `values` | Rekap absensi per kelas | `... \| stats count dc(user) as users by src_ip` | ✅ 1 / ⏳ 4 |
| `top` | Nilai **paling sering** + count + persen (default **10**) | "10 lagu terpopuler minggu ini" | `... \| top limit=10 user` | ✅ 1 |
| `rare` | Nilai **paling jarang** | "Siapa yang jarang masuk kelas?" — anomali | `... \| rare process` | ✅ 1 |
| `chart` | Tabel 2 dimensi (`over` × `by`) | Tabel silang di Excel (pivot) | `... \| chart count over host by action` | ⏳ 4 |
| `timechart` | Statistik **per waktu** (default maks. 10 seri + OTHER) | Grafik detak jantung per menit | `... \| timechart span=1h count by action` | ✅ 1 |
| `eventstats` | Hitung agregat **tanpa** membuang event | Menulis rata-rata kelas di samping nilai tiap siswa | `... \| eventstats avg(bytes) as avg_bytes by user` | ⏳ 4 |
| `streamstats` | Agregat **berjalan** (kumulatif) | Saldo berjalan di buku tabungan | `... \| streamstats count by src_ip` | ⏳ 4 |
| `bin` | Kelompokkan waktu/angka ke ember | Memasukkan struk ke amplop per jam | `... \| bin _time span=5m` | ⏳ 3 |

`count` = jumlah event; `dc(field)` = jumlah nilai **unik** (distinct count). Untuk brute force: banyak `count` + banyak `dc(user)` dari satu IP = tebak-tebakan username.

## 4. Membuat & mengubah field

| Command | Fungsi | Analogi | Contoh SOC | Modul |
|---|---|---|---|---|
| `eval` | Buat field baru (temporary) atau timpa field yang ada | Rumus kolom baru di Excel | `... \| eval MB=round(Bytes/1024/1024,2)` | ✅ 2 / ⏳ 5 |
| `eval` + `if`/`case` | Kategorisasi | Memberi nilai A/B/C dari angka ujian | `eval risk=case(count>100,"high",count>20,"medium",true(),"low")` | ⏳ 5 |
| `rex` | Ekstrak field pakai regex named group (default `field=_raw`) | Menggunting bagian tertentu dari kalimat | `... \| rex "for (invalid user )?(?<user>\S+) from"` | ✅ 2 |
| `erex` | Splunk membuatkan regex dari contoh nilai | Memberi contoh tanda tangan ke petugas lalu minta dicarikan yang mirip | `... \| erex Character fromfield=_raw examples="pixie, Kooby"` | ✅ 2 |
| `replace` | Ganti nilai (case sensitive) | Koreksi ejaan nama di daftar | `... \| replace www1 WITH server1 IN host` | ✅ 1 |
| `spath` | Ambil field dari JSON/XML | Membuka kotak bersusun dan mengambil isi tertentu | `... \| spath path=user.name` | ⏳ 2 |

## 5. Memperkaya data

| Command | Fungsi | Analogi | Contoh SOC | Modul |
|---|---|---|---|---|
| `iplocation` | Tambah lokasi dari IP (Country, City, lat/lon) | Melihat kode pos di amplop | `... \| iplocation src_ip` | ✅ 1 |
| `geostats` | Statistik untuk peta | Menancapkan pin di peta dinding | `... \| geostats count by Country` | ✅ 1 |
| `lookup` | Cocokkan field dengan tabel luar | Mencocokkan NIK dengan buku telepon kantor | `... \| lookup asset_list ip AS src_ip OUTPUT owner criticality` | ⏳ 9 |
| `inputlookup` | Baca isi lookup (generating) | Membuka buku telepon itu sendiri | `\| inputlookup ioc_ip.csv` | ⏳ 9 |
| `outputlookup` | Tulis hasil ke lookup | Menambah nama ke buku telepon | `... \| outputlookup new_admins.csv` | ⏳ 9 |

⚠️ `iplocation` tidak bisa memetakan IP privat (10.x, 172.16–31.x, 192.168.x); event itu tidak punya Country (lihat lesson 8: hanya 53% event yang punya lokasi).

## 6. Menghubungkan event

| Command | Fungsi | Analogi | Contoh SOC | Modul |
|---|---|---|---|---|
| `transaction` | Gabungkan event terkait jadi satu | Menyatukan struk-struk satu kunjungan pelanggan | `... \| transaction user maxspan=10m` | ⏳ 7 |
| `stats` + `min/max(_time)` | Alternatif `transaction` yang lebih ringan | Mencatat jam datang & jam pulang saja, bukan seluruh CCTV | `... \| stats min(_time) as start max(_time) as end by session_id` | ⏳ 7 |
| `join` | Gabung dengan hasil subsearch | Mencocokkan dua daftar hadir | Hindari kalau bisa; terbatas jumlah hasil dan waktu subsearch | ⏳ 7 |

## 7. Lanjutan (dikenal dulu)

| Command | Fungsi | Analogi | Modul |
|---|---|---|---|
| `tstats` | Statistik super cepat dari field ter-index / data model terakselerasi | Membaca ringkasan rapor, bukan semua lembar ujian | ⏳ 11 |
| `` `macro` `` | Potongan search yang disimpan dan dipanggil ulang | Template surat yang tinggal diisi | ⏳ 9 |
| `makeresults` | Buat event dummy untuk uji coba | Kertas coretan untuk latihan rumus | ⏳ 5 |

---

## Pola siap pakai untuk SOC

**Brute force (banyak gagal dari satu IP):**
```
index=security sourcetype=linux_secure action=failure
| stats count as attempts dc(user) as users values(user) as tried_users by src_ip
| where attempts > 20
| sort - attempts
```

**Gagal berkali-kali lalu berhasil (brute force tembus):**
```
index=security sourcetype=linux_secure (action=failure OR action=success)
| stats count(eval(action="failure")) as fail count(eval(action="success")) as success by src_ip user
| where fail > 10 AND success > 0
```

**Tren login per jam:**
```
index=security sourcetype=linux_secure
| timechart span=1h count by action
```

**Pelanggaran web policy per karyawan (dari kursus):**
```
index=network sourcetype=cisco_wsa_squid usage=Violation
| stats count(usage) as Visits by cs_username
| where Visits > 1
```

---

## Aturan emas (dari Modul 1)

1. **Waktu dulu**, lalu `index`, `sourcetype`, `host`, `source` — field yang diekstrak saat indexing paling murah.
2. **Filter sedini mungkin**; buang field yang tidak perlu dengan `fields` sebelum command berat.
3. **Inklusi > eksklusi**: `"access denied"` lebih baik dari `NOT "access granted"`.
4. **`OR`/`IN` > wildcard**; jangan pernah wildcard di depan (`*fail`).
5. **Boolean huruf besar**; urutan evaluasi **NOT → OR → AND**; pakai kurung di rule deteksi.
6. **Nama command tidak case sensitive, nilai di dalam command case sensitive** (`replace`, `where`).

## Koreksi terhadap materi video

- Video lesson 9 menyebut `top` "default 20 nilai". Menurut [Splunk Search Reference: top](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Top), **default `limit` adalah 10** (`limit=0` = semua nilai). Angka 20 berasal dari quick report "Top values" yang menulis `top limit=20` secara eksplisit.

---
[⬆ Kembali ke README](README.md)
