# Bayu Rasya — DKV Portfolio

Website portofolio satu halaman (single page) untuk Bayu Rasya, XII DKV 1.
Dibuat dengan HTML + Tailwind CSS (CDN), tanpa proses build.

## Isi folder

```
index.html      <- halaman utama (jangan di-rename)
assets/         <- semua gambar
  hero-bayu.png
  nirmana-kuda.jpg
  nirmana-bulan.jpg
  arsir.jpg
  3d-mobil.jpg
  3d-meja.jpg
  poster-1.jpg
  poster-2.jpg
  poster-3.jpg
README.md
```

Semua gambar sudah lokal, jadi tidak ada gambar yang bergantung pada link luar.

## Cara upload ke GitHub (lewat web, tanpa Git)

1. Buka <https://github.com> dan login.
2. Klik tombol **+** (kanan atas) → **New repository**.
3. Isi **Repository name**, misalnya `portfolio-bayu`.
   - Pilih **Public** (wajib, GitHub Pages gratis hanya untuk repo publik).
   - Jangan centang "Add a README file" (sudah ada di folder ini).
   - Klik **Create repository**.
4. Di halaman repo, klik **Add file** → **Upload files**.
5. Buka folder `github-upload` di komputer, **blok semua isinya**
   (`index.html`, folder `assets`, `README.md`), lalu **drag ke halaman upload**.
   > Penting: yang di-upload adalah **isi** folder, bukan foldernya.
   > Pastikan `index.html` berada di halaman paling depan repo, bukan di dalam subfolder.
6. Scroll ke bawah, klik **Commit changes**.
7. Aktifkan website-nya: **Settings** → menu kiri **Pages**.
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` + folder `/ (root)` → **Save**.
8. Tunggu 1–3 menit, lalu buka:

   ```
   https://USERNAME.github.io/portfolio-bayu/
   ```

   (ganti `USERNAME` dengan username GitHub kamu)

### URL yang lebih singkat (opsional)

Kalau nama repo dibuat `USERNAME.github.io` (contoh: `bayurasya.github.io`),
situs langsung tampil di `https://USERNAME.github.io` tanpa tambahan nama repo.

### Kalau muncul 404

- Pastikan nama file tepat `index.html` (huruf kecil semua).
- Pastikan file ada di root repo, bukan di dalam folder lain.
- Cek **Settings → Pages** bahwa branch sudah `main` dan folder `/ (root)`.
- Tunggu beberapa menit lalu refresh (proses build pertama agak lama).

## Cara mengganti gambar

Ganti file di dalam `assets/` dengan nama file yang sama, lalu upload ulang.
Tidak perlu mengedit `index.html`.

| File | Dipakai di |
|---|---|
| `hero-bayu.png` | Foto utama (PNG transparan) |
| `nirmana-kuda.jpg` | Kartu karya 1 + banner slide 3 |
| `3d-mobil.jpg` | Kartu karya 2 |
| `3d-meja.jpg` | Kartu karya 3 |
| `nirmana-bulan.jpg` | Banner slide 1 |
| `arsir.jpg` | Banner slide 2 |
| `poster-1.jpg` | Poster ITS 1 |
| `poster-2.jpg` | Poster ITS 2 |
| `poster-3.jpg` | Poster ITS 3 |

## Catatan teknis

- Tailwind CSS dan Google Fonts dimuat dari internet (CDN), jadi halaman
  butuh koneksi saat dibuka. Gambar tetap aman karena sudah lokal.
- Supaya lebih cepat dan bisa offline sepenuhnya, Tailwind bisa di-compile
  menjadi satu file CSS (butuh Node.js). Untuk portofolio sekolah, versi CDN
  ini sudah cukup.
- Halaman sudah responsif (mobile, tablet, desktop). Menu kategori di header
  muncul mulai lebar layar 1024px.

## Kontak

- WhatsApp: [+62 852-3613-3152](https://wa.me/6285236133152)
- Instagram: [@r4vsya](https://instagram.com/r4vsya)
- Email: [bayurasya01@gmail.com](mailto:bayurasya01@gmail.com)
