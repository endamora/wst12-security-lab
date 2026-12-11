# LAPORAN PRAKTIK KEAMANAN — PERTEMUAN 12

**Nama:** [Muhammad Enda Mora]  
**NIM:** [12523034]  
**Repository GitHub:** [Diisi setelah repository dibuat]

---

## 1. Dependency Audit

**Perintah yang dijalankan:**

```powershell
bun install
bun audit
```

**Hasil asli:**

Hasil `bun install`:

```text
bun install v1.4.5
No packages! Deleted empty lockfile
[484.00ms] done
```

Hasil `bun audit`:

```text
error: missing lockfile, nothing to audit
note: run 'bun install' first
```

**Analisis:**

Berdasarkan pemeriksaan `package.json`, project belum memiliki deklarasi `dependencies` maupun `devDependencies`.

Ketika menjalankan `bun install`, Bun tidak menemukan package yang perlu dipasang sehingga lockfile kosong dihapus. Akibatnya, ketika menjalankan `bun audit`, pemeriksaan tidak dapat dilakukan karena lockfile tidak tersedia.

Kondisi tersebut tidak dapat dijadikan bukti bahwa seluruh project bebas dari kerentanan.

**Tindakan:**

Tidak menambahkan dependency buatan hanya untuk memenuhi proses audit. Hasil pemeriksaan dicatat sesuai kondisi sebenarnya.

**Bukti pemeriksaan ulang:**

Pemeriksaan `bun audit` menghasilkan pesan `missing lockfile, nothing to audit`. Audit dependency belum dapat diselesaikan karena tidak tersedia lockfile.

---

## 2. Konfigurasi Rahasia

**Temuan:**

Ditemukan konfigurasi contoh `.env.example` serta file `.env` yang digunakan untuk konfigurasi lokal.

Selain itu, terdapat `config/demo-credentials.txt` yang berisi kredensial dummy dan sengaja ditempatkan dalam repository untuk kebutuhan praktikum.

**Bukti:**

Pemeriksaan file `.env`:

```powershell
git check-ignore -v .env
```

Hasil:

```text
.gitignore:1:.env .env
```

Pemeriksaan kredensial demo:

```powershell
git check-ignore -v config/demo-credentials.txt
```

Hasil:

```text
.gitignore:9:/config/demo-credentials.txt config/demo-credentials.txt
```

**Perbaikan:**

Menambahkan aturan berikut ke dalam `.gitignore`:

```gitignore
# Kredensial demo untuk latihan, jangan masukkan ke Git
/config/demo-credentials.txt
```

Aturan konfigurasi sebelumnya tetap dipertahankan:

```gitignore
.env
.env.*
!.env.example
```

File `.env` dibuat dengan menyalin `.env.example` untuk kebutuhan konfigurasi lokal.

**Verifikasi Git:**

Hasil `git status --short --ignored` menunjukkan:

```text
!! .env
!! config/
```

File `.env.example` tetap dapat dimasukkan ke repository, sedangkan `.env` dan folder kredensial demo diabaikan oleh Git.

Pada saat staging dan commit, file `.env` serta `config/demo-credentials.txt` tidak ditemukan dalam daftar file yang dimasukkan.

---

## 3. Validasi dan Tampilan Web

**Hasil `bun test` sebelum:**

```text
2 pass
8 fail
10 expect() calls
Ran 10 tests across 1 file.
```

**Masalah yang ditemukan:**

1. Nama produk dengan spasi di awal dan akhir belum dinormalisasi.
2. Nama produk kosong masih diterima.
3. Nama produk lebih dari 60 karakter masih diterima.
4. Harga negatif masih diterima.
5. Harga pecahan masih diterima.
6. Harga nol masih diterima.
7. Nilai NaN masih diterima.
8. Harga lebih dari satu miliar masih diterima.

**Perubahan yang dibuat:**

Pada file `src/validation.ts`, dilakukan perbaikan fungsi validasi nama produk dan harga.

Validasi nama produk:
- Memastikan input berupa string.
- Menggunakan `trim()` untuk menghapus spasi di awal dan akhir.
- Menolak nama kosong.
- Membatasi panjang nama maksimal 60 karakter.

Validasi harga:
- Memastikan input berupa angka.
- Menggunakan `Number.isFinite()` untuk menolak nilai tidak valid seperti NaN dan Infinity.
- Menggunakan `Number.isInteger()` untuk memastikan harga merupakan bilangan bulat.
- Menolak harga nol dan negatif.
- Membatasi harga maksimal satu miliar.

Pada file `public/index.html`, penggunaan `innerHTML` diganti menjadi `textContent` untuk menampilkan data produk sebagai teks biasa sehingga input pengguna tidak diproses sebagai HTML.

File pengujian `tests/validation.test.ts` tidak diubah.

**Hasil `bun test` setelah:**

```text
10 pass
0 fail
10 expect() calls
Ran 10 tests across 1 file.
```

Seluruh 10 pengujian berhasil dijalankan.

**Penjelasan keamanan query database:**

Pada file `src/index.ts`, proses penyimpanan produk menggunakan parameterized query:

```typescript
await db`
  INSERT INTO products (name, price)
  VALUES (${name}, ${price})
`;
```

Pendekatan ini memisahkan nilai input dari struktur perintah SQL. Dengan demikian, input pengguna diperlakukan sebagai data, bukan sebagai bagian dari perintah SQL.

Hal ini membantu mencegah SQL Injection dibandingkan dengan menyusun query menggunakan penggabungan string secara langsung.

---

## 4. GitHub Actions

**URL workflow run:**

Belum tersedia. Repository GitHub belum dihubungkan dengan repository lokal.

**Status dan langkah yang diperiksa:**

File `.github/workflows/security.yml` telah tersedia di project.

Workflow dikonfigurasi untuk berjalan ketika terdapat `push` dan `pull_request`.

Langkah pemeriksaan yang tercantum:
1. Checkout repository.
2. Menyiapkan Bun.
3. Menjalankan `bun install`.
4. Menjalankan `bun test`.
5. Menjalankan `bun audit`.

**Bukti perbaikan jika pernah gagal:**

Belum tersedia karena workflow GitHub Actions belum dijalankan.

---

## 5. Penggunaan Bantuan AI

**Alat:**

ChatGPT (GPT-6).

**Pertanyaan/perintah yang diberikan:**

Meminta bantuan untuk menganalisis struktur project, memahami kesalahan pada fungsi validasi, menjelaskan hasil pengujian, serta memberikan arahan perbaikan keamanan aplikasi.

**Bagian yang digunakan:**

Bantuan digunakan untuk menganalisis kode `src/validation.ts`, memberikan saran perubahan validasi, memperbaiki penyajian data pada `public/index.html`, serta memahami konfigurasi `.gitignore` dan hasil pemeriksaan Git.

**Cara saya memverifikasi:**

Setiap perubahan diperiksa melalui kode sumber dan dijalankan kembali pada lingkungan lokal.

Hasil pengujian `bun test` setelah perbaikan menunjukkan 10 pengujian berhasil dan tidak ada pengujian yang gagal.

Pemeriksaan konfigurasi rahasia juga dilakukan menggunakan `git check-ignore` dan `git status`.

---

## Kesimpulan

Praktikum ini memberikan pemahaman mengenai pentingnya pemeriksaan dependency, pengelolaan konfigurasi rahasia, validasi input, perlindungan XSS, penggunaan parameterized query, serta otomatisasi pemeriksaan melalui GitHub Actions.

Pengujian otomatis membantu memastikan fungsi aplikasi memenuhi skenario yang telah ditentukan. Namun, keberhasilan seluruh pengujian tidak berarti aplikasi sepenuhnya bebas dari kerentanan karena pengujian hanya mencakup skenario yang telah disediakan.

Audit dependency juga memiliki keterbatasan. Pada project ini, pemeriksaan tidak dapat diselesaikan karena tidak tersedia lockfile dan tidak terdapat dependency yang dideklarasikan dalam package manifest.

Pengujian integrasi aplikasi dengan MySQL melalui Docker belum dilakukan karena keterbatasan sumber daya laptop. Oleh karena itu, fungsi integrasi database dan pengujian langsung melalui browser belum dapat dinyatakan berhasil.

GitHub Actions juga masih menunggu proses pengiriman repository ke GitHub.