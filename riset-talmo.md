# Riset: Talmo — Code and Chill

**Tanggal:** 2026-11-29 · **Sumber:** halaman produk resmi, halaman lisensi, demo langsung.
**MULAI:** xcode minta riset `https://codeandchill.store/templates/talmo`.
**SELESAI:** penjelasan dari nol + bukti harga, isi paket, lisensi, dan batasan. **Tidak ada pembelian, pemasangan, atau perubahan alur skill.**

---

## 1. Ringkasan 30 detik

| Pertanyaan | Jawaban |
|---|---|
| Apa itu? | **Template aplikasi React** untuk studio arsitektur/interior: menjadwal orang,project, dan file gambar |
| Bukan apa? | Bukan alat monitoring, bukan skill AI, bukan aplikasi sekolah, bukan backend siap pakai |
| Harga | **$97,50 sekali bayar** (normal $130), + pajak, update gratis |
| Bentuk | Source code lengkap, `npm install` → jalan. Hasil build = static site |
| Lisensi | Pakai di project pribadi + **client tanpa batas**; **dilarang jual ulang source** |
| Demo | `https://demo.codeandchill.store/talmo/` — benar-benar berjalan |
| Rilis | v1.0.0, 18 Nov 2026 (first release) |

---

## 2. Dijelaskan dari nol

Bayangkan studio arsitektur punya 7 orang. Tiap hari mereka dibagi ke beberapa project.
Talmo adalah **kalender kerja + papan project + lemari file** dalam satu aplikasi.

Fitur yang bikin dia berbeda: **susunan jadwal saling mengikuti**.

> "every person has a row of sessions from 8:00 to 19:00, you drag a session to a new time (it snaps to 15 minutes) ... and any session booked to follow it moves after it with the link between them redrawn and an Undo"

Artinya: kalau xcode menggeser rapat 09.00 ke 10.00, sesi yang *urutan belakangnya* ikut bergeser otomatis. Garis penghubungnya digambar ulang. Ada tombol Undo.

Di ponsel: sesi ditap lalu dipindah lewat panel.

---

## 3. Apa yang ada di dalam

**Layar utama:**
- Beranda: angka minggu ini, "Next up" dengan hitung mundur (+15 menit), progres project berdasarkan fee, project live, gambar terakhir, siapa punya waktu kosong, file terbaru.
- Planner: strip minggu, agenda, filter disiplin, jumlah jam per hari, kapasitas orang.
- Kalender bulan: kunjungan site, meeting klien, deadline + form tambah event.
- Task board: `To start → Drawing → For review → Signed off`, drag atau tabel sortable.
- Project: kartu stage/progres/fee + panel pindah stage.
- File: tampilan daftar atau dinding preview, upload, versi baru, hapus + Undo.
- People: beban kerja + undang.
- Capacity grid: jam per orang per hari.
- Reports: jam, rasio billable, on-time delivery, fee, grafik, CSV export.
- Settings: export/reset data. Help: form kontak.

**Teknis (dari halaman produk):**
- React + Vite · CSS · GSAP · Vitest
- 4 dependency npm · 42 file utama · 128 KB gzipped
- `npm install` → `npm run dev`; `npm run build` → folder `dist/`
- Deploy ke Vercel, Netlify, atau Cloudflare Pages
- Client-side routes: host selain Vercel butuh rewrite semua path ke `index.html`
- Contoh data untuk satu minggu kerja sudah termasuk
- Tema terang + gelap

**Contoh isi ZIP:** `src/App.tsx`, `src/router.ts`, `src/store.ts`, `src/auth.ts`,
`src/pages/{planner,projects,reports,tasks,team,...}.tsx`, `src/ui/charts.tsx`,
`css/*.css`, `tests/*.test.ts`, README, setup dev.

⚠️ `src/auth.ts` ada, tapi **halaman produk tidak menjelaskan backend/auth sungguhan**.
Jangan mengira ini sistem login multi-user siap produksi tanpa membaca source-nya.

---

## 4. Lisensi — baca ini sebelum beli

Halaman `codeandchill.store/license` (satu layar, bukan legalis):

**Boleh:**
- Pakai di project pribadi & komersial **tanpa batas**
- Pakai di project klien, **sebanyak situs klien apa pun**
- Ubah source sesuka hati, simpan perubahan tetap privat
- Kirim sebagai **bagian** dari produk yang dijual

**Tidak boleh:**
- Jual ulang / sebarkan source sebagai component library
- Upload ke package registry atas nama sendiri
- Masukkan ke template/theme yang dijual **sebagai source**

Lisensi melekat pada pembeli: email + order ditulis ke lisensi, README, dan header file,
dengan license key. **Jangan dihapus** — itu bukti kepemilikan.

Jadi kalimat "Build unlimited client sites with it" **benar**, tapi bukan berarti boleh
menjual kode Talmo-nya lagi.

---

## 5. Perlindungan pembeli

- Garansi **14 hari**: kalau tidak bekerja seperti demo → tulis ke `support@codeandchill.store`.
- Update **gratis selamanya**: link unduhan yang sama selalu dapat versi terbaru.
- Checkout via **Polar**; pajak/VAT ditambahkan.

---

## 6. Jebakan

1. **Ini template UI, bukan sistem.** Tidak ada database/backend yang dijelaskan di halaman produk.
2. **"Unlimited client sites" ≠ unlimited resale source.** Bedanya tipis tapi nyata.
3. **Static site = client-side routing.** Lupa rewrite di Netlify/Cloudflare → halaman 404 saat refresh.
4. **Harga USD, bukan Rupiah.** $97,50 + pajak; regular $130.
5. **v1.0.0 pertama.** Risiko bug lebih tinggi daripada template yang sudah lama.
6. **Tidak ada hubungan dengan Maple, Sentry, gx, atau alur skill Bab 27.** Ini produk terpisah.

---

## 7. Sumber

1. `https://codeandchill.store/templates/talmo` — harga, fitur, isi ZIP, teknis, FAQ
2. `https://codeandchill.store/license` — ketentuan lisensi
3. `https://demo.codeandchill.store/talmo/` — demo live, diverifikasi menampilkan dashboard,
   planner, projects, reports (nama sample seperti Maren, Kofi, Lucía, dll.)
4. Meta `og:title` / `product:price:amount` dari HTML halaman produk — $97,50 USD
