# Lesson 5 — Using Search Terms
> **Sumber:** Splunk Education → Intro to Splunk (eLearning) → Lesson 5
> **Tipe:** Video 1:41 bersubtitle (sumber catatan: transkrip caption + visual video)

![Search terms](img/05-01_search-terms-overview.jpg)

### Aturan search term ⭐
| Aturan | Contoh | Hasil |
|---|---|---|
| **Wildcard `*`** | `fail*` | Semua yang diawali `fail`: fail, failure, failed, dst. |
| **Tidak case sensitive** | `FAILED` = `failed` = `Failed` | Semua cocok |
| **Boolean harus HURUF BESAR**: `AND`, `OR`, `NOT` | `failed NOT password` | Ada "failed", tidak ada "password" |
| | `failed OR password` | Ada salah satunya |
| **Tanpa boolean = AND** | `failed password` | Ada keduanya (di mana saja dalam event) |
| **Frasa persis: tanda kutip** | `"failed password"` | Dua kata itu berurutan |
| **Escape kutip: backslash** | `info="user \"chrisV4\" not in database"` | Mencari teks yang memuat tanda kutip |

### Urutan evaluasi boolean ⭐⭐
**NOT → OR → AND**

Pakai **tanda kurung** untuk mengatur urutan. Contoh dari video:

```
failed NOT (success OR accepted)
```
Isi kurung (`success OR accepted`) dievaluasi dulu, lalu di-NOT, lalu di-AND dengan `failed`.

### Catatan Senior Engineer (di luar materi video)
- **Urutan NOT → OR → AND berbeda dari kebanyakan bahasa pemrograman** (biasanya AND lebih kuat dari OR). Contoh jebakan: `failed OR error login` dibaca Splunk sebagai `(failed OR error) AND login`. Kalau maksudmu lain, pakai kurung. Biasakan selalu pakai kurung di rule deteksi; jangan bergantung pada urutan default.
- **Boolean huruf kecil dianggap kata biasa.** `failed not password` mencari event yang mengandung kata "not". Kesalahan klasik yang diam-diam menghasilkan nol hasil atau hasil salah.
- **Hindari wildcard di depan (`*fail`)**. Splunk tidak bisa memakai index-nya secara efisien untuk itu, jadi lambat dan berat. Wildcard di akhir (`fail*`) aman.
- **Case-insensitive berlaku untuk search term dan nilai field**, tapi **nama field case-sensitive** (`src_ip` ≠ `SRC_IP`). Ini akan terasa di lesson tentang field.
- **Contoh `failed NOT (success OR accepted)` itu pola SOC nyata**: cari kegagalan tanpa diikuti keberhasilan. Tapi hati-hati, ini per-event, bukan per-user. Untuk "gagal berkali-kali lalu berhasil" (brute force sukses) butuh `stats` per user/IP, yang dibahas di lesson command.

### Cek Pemahaman
1. Bagaimana Splunk membaca `failed password` (tanpa kutip, tanpa boolean)?
2. Urutkan evaluasi boolean di Splunk dari yang pertama.
3. Apa yang terjadi kalau kamu menulis `failed not password` dengan huruf kecil?

---
[⬅ Lesson 4](../04-Exploring-Events/) · [⬆ Daftar lesson](../README.md) · [Lesson 6 ➡](../06-What-are-Commands/)
