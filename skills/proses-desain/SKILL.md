---
name: proses-desain
description: >-
  Proses desain 5 langkah dengan 2 gerbang berhenti wajib, dijalankan SEBELUM
  menulis UI atau kode: (1) kunci masalah + JTBD dari problem brief yang sudah
  ada [GERBANG 1], (2) audit layar nyata dan codebase hari ini ke kanvas,
  (3) benchmark konvensi aplikasi lain ke kanvas, (4) telusuri arah struktural
  berbeda + tabel trade-off [GERBANG 2], (5) petakan design system, catat
  celahnya, serahkan eksekusi. Gunakan saat xcode bilang "desain fitur ini",
  "redesign halaman X", "rancang UI", "kenapa halaman ini terasa salah",
  "buat mockup", atau saat sebuah permukaan UI butuh keputusan struktur — bukan
  sekadar perbaikan piksel. BUKAN untuk memperbaiki bug visual (langsung
  perbaiki), BUKAN untuk membuat kode (itu /ai-coding-coach), BUKAN untuk
  memetakan arsitektur (itu /birdview), BUKAN untuk proses bisnis (itu
  alur-bisnis).
license: MIT
---

# Proses Desain

Memaksa berpikir **kenapa** sebelum menyentuh piksel. Design system menjawab
"komponen ini bentuknya apa"; proses ini menjawab "kita sedang menyelesaikan
masalah siapa, dan apakah struktur ini benar".

Dua gerbang berhenti wajib ada di sini karena manusia yang memegang kemudi —
bukan agent yang merasa sudah cukup pintar.

## Kapan dipakai

Dipakai kalau memenuhi **minimal dua** dari ini:

- ada permukaan UI yang harus diputuskan **strukturnya** (bukan warnanya);
- permukaan itu muncul di lebih dari satu tempat (kartu, modal, panel, setting,
  empty state, error state);
- ada aplikasi yang sudah berjalan dan harus dilihat dulu sebelum diubah;
- pengguna sudah punya kebiasaan dari aplikasi lain yang mirip.

Kalau hanya salah satu — dan itu perbaikan piksel/token — **lewati skill ini**,
langsung perbaiki. Jalankan Langkah 0 saja untuk memastikan.

## Kontrak keluaran

Tidak ada "selesai" tanpa **lima** artefak ini:

1. **Problem Brief** 5 baris (pengguna, masalah, JTBD, tanda berhasil, non-goal)
   — dikonfirmasi manusia di GERBANG 1.
2. **Audit hari ini**: daftar permukaan yang terpengaruh + temuan ketidakcocokan.
3. **Benchmark**: 4–8 rujukan dengan sumber, plus 3–5 kesimpulan struktural.
4. **Tabel trade-off** arah yang ditelusuri + rekomendasi 2 kalimat
   — arah dipilih manusia di GERBANG 2.
5. **Daftar celah design system** + serah terima tertulis ke pembangun.

Semua artefak diletakkan di kanvas (bagian bernomor) **dan** diringkas di chat.
Ringkasan di chat saja tidak sah — rujukan tanpa gambar adalah klaim.

## Langkah kerja

### Langkah 0 — Prasyarat: brief dan kanvas

Dua hal harus ada sebelum mulai. Kalau belum, **berhenti dan tanya**.

```
- Problem brief : dari /idea-clarifier. Kalau belum ada → jalankan itu dulu.
                  JANGAN mewawancarai ulang dari nol.
- Kanvas        : /superdesign (satu-satunya jalur aktif di repo ini).
                  Kalau xcode MENYEBUT tool lain secara eksplisit
                  (Figma, Paper, pen.dev, ...), ikuti itu — tapi catat
                  satu baris: tool mana, kemampuan apa yang tidak ada.
```

Baca dulu skema tool yang benar-benar terpasang sebelum memanggilnya. Jangan
mengarang nama perintah dari ingatan.

Kalau kanvas tidak bisa dipakai (tanpa login, tanpa internet, proyek berisi
rahasia) → pakai HTML statis satu halaman sebagai kanvas darurat, dan **katakan**
itu kanvas darurat, bukan preview.

### Langkah 1 — Kunci masalah (GERBANG 1)

Brief yang ada biasanya ditulis untuk fitur, bukan untuk desain. Lengkapi lima
hal ini — **hanya** yang belum terjawab:

```
- Pengguna   : <persona persis + konteks pemakaian>
- Masalah    : <kebingungan/gesekan nyata, bukan gejala yang dilaporkan>
- JTBD       : <keputusan atau tindakan yang terjadi setelah ia paham>
- Berhasil   : <keadaan yang bisa diperiksa, bukan "terasa lebih baik">
- Non-goal   : <yang sengaja TIDAK dikerjakan di putaran ini>
```

Aturan: jangan menelan permintaan apa adanya. "Tambahkan label untuk X" adalah
**usulan solusi**, bukan masalah. Tanyakan masalahnya.

> **GERBANG 1 — BERHENTI.** Tampilkan Problem Brief 5 baris, lalu tanya:
> *"Apakah rumusan ini sudah sesuai, atau perlu diubah sebelum saya mengaudit
> layar yang ada?"* **Jangan lanjut ke Langkah 2 tanpa jawaban eksplisit.**

🔴 **Gerbang ini TIDAK bisa dilewati oleh mode cepat.** Mode cepat
(`/idea-clarifier` langkah 4b) hanya mengizinkan jawaban "Generate" dicatat
sebagai ASUMSI — bukan izin melompati konfirmasi. Brief tetap ditampilkan,
persetujuan tetap diminta. Kalau xcode menolak mengonfirmasi, tulis
`GERBANG 1: TIDAK DIKONFIRMASI` dan berhenti di situ.

### Langkah 2 — Audit keadaan hari ini

Jangan mendesain dari teks tiket.

1. **Cari semua tempat konsep ini muncul** di aplikasi dan kode: kartu, modal,
   panel, halaman setting, empty state, error state. Daftar permukaan + catat
   ketidakcocokan penamaan, hierarki, atau perilaku.
2. **Taruh layar nyata di kanvas** pada bagian `01 · Keadaan Sekarang` —
   screenshot atau impor HTML. Desain terjadi **di sebelah** yang benar-benar
   dilihat pengguna, bukan di ruang kosong.
3. **Baca design system yang ada**: token warna, tipografi, spasi, komponen,
   font yang tersedia. Ini bahan Langkah 5; tanpa ini Langkah 5 akan mengarang.
4. **Tandai kaitan tersembunyi**: data atau kontrol yang sama diduplikasi,
   bertentangan, atau diformat berbeda antar layar.

Keluarkan ringkasan audit 3–5 butir sebelum lanjut.

### Langkah 3 — Benchmark konvensi

Cari bagaimana produk yang sudah dipakai pengguna menyelesaikan pekerjaan yang
sama — lalu taruh rujukannya **di kanvas**, bukan hanya diceritakan.

1. Ambil 4–8 layar/alur yang paling relevan (aplikasi yang dikenal pengguna,
   bukan aplikasi yang populer di dunia desain).
2. Taruh di bagian `02 · Pembanding` sebagai grid tinggi seragam. Tiap gambar
   diberi keterangan: nama aplikasi, nama layar, platform, tautan sumber.
3. **Ambil konvensinya, bukan kulitnya**: di mana kontrol berada, berapa
   informasi tampil saat diam vs saat dibuka, istilah apa yang sudah dikenali.
4. Beri catatan 3–5 butir kesimpulan di kanvas + ulangi di chat.

Kalau tidak ada akses ke pustaka rujukan berbayar, pakai pencarian web dan
screenshot resmi. **Sebutkan** bahwa itu jalur cadangan — jangan berpura-pura
sudah memakai pustaka.

### Langkah 4 — Arah struktural + trade-off (GERBANG 2)

Buat arah yang **berbeda strukturnya**, bukan tiga variasi warna dari layout
yang sama. Letakkan di `03 · Arah`, di samping karya asli — jangan menimpa.

🔴 **Jumlah arah = keputusan xcode**, bukan default skill ini. Tanyakan, lalu
pakai angkanya. Tiap variasi di `/superdesign` memakai kredit.

Uji tiap arah terhadap **semua permukaan** dari Langkah 2, lalu tulis:

| Arah | Gagasan | Yang didapat | Yang dikorbankan | Cocok di semua permukaan? |
|---|---|---|---|---|
| A | … | … | … | Ya / Sebagian / Tidak |
| B | … | … | … | Ya / Sebagian / Tidak |

Tutup dengan **rekomendasi 2 kalimat**: mengapa satu arah menang di permukaan
yang nyata — bukan mengapa ia paling enak dilihat.

> **GERBANG 2 — BERHENTI.** Sajikan tabel + rekomendasi, lalu tanya arah mana
> (atau campuran) yang dikunci. **Jangan memoles atau menulis kode produksi
> sebelum manusia memilih.**

### Langkah 5 — Design system, celah, serah terima

Baru setelah arah dikunci:

1. **Petakan ke komponen dan aturan yang sudah ada** — token, tipografi, spasi,
   aturan penempatan kontrol, state, aksesibilitas. Pakai nilai nyata dari
   Langkah 2, bukan nilai karangan.
2. **Catat celah**: token/varian/pola yang belum ada. Tulis daftar
   `Celah Design System` — apa yang kurang, usulan tambahan, alasannya. Jangan
   mengarang diam-diam; celah yang tidak dicatat akan jadi utang yang tak
   terlihat.
3. **Rapikan layar terpilih** di `04 · Final` untuk semua state penting
   (diam, hover/fokus, terbuka, kosong, kasus tepi) dan ukuran frame yang
   diminta — **ditata ulang per ukuran**, bukan diregangkan.
4. **Serahkan, jangan bangun.** Eksekusi kode milik `/ai-coding-coach`
   (Bab 27 Tahap 5). Draf kanvas = **spesifikasi**, bukan implementasi.
   Yang diserahkan: tautan frame, tabel trade-off, daftar celah, dan satu
   paragraf keputusan.

### Langkah 6 — Periksa sebelum menyerahkan

- [ ] Problem Brief dikonfirmasi eksplisit (bukan diasumsikan).
- [ ] Setiap permukaan dari Langkah 2 punya jawaban di arah terpilih.
- [ ] Arah yang ditelusuri berbeda **struktur**, bukan warna.
- [ ] Rujukan benchmark punya sumber dan ada di kanvas.
- [ ] Design system memakai token nyata; celah tercatat.
- [ ] Semua state penting digambar (termasuk kosong dan gagal).
- [ ] Tautan kanvas benar-benar ada di output tool — bukan dirakit sendiri.
- [ ] Tidak ada kode produksi yang ditulis di sini.

**Kalau ada satu saja gagal: proses belum selesai.** Laporkan apa yang kurang.

## Batas

- Tidak menulis kode aplikasi dan tidak mengubah file sumber.
- Tidak memilih model dan tidak mengirim opsi model (`MODEL-POLICY.md`).
- Tidak menentukan jumlah variasi atau menghabiskan kredit tanpa angka dari
  xcode.
- Tidak menimpa, memindahkan, atau menghapus frame/pages/token milik xcode.
  Kalau perlu bersih-bersih: hanya draf sendiri.
- Tidak memutuskan nilai yang harus diputuskan manusia (nama fitur, prioritas,
  cakupan rilis).
- Tidak menjanjikan "lebih baik" tanpa kriteria yang bisa diperiksa.

## Anti-pola

| Salah | Benar |
|---|---|
| Langsung buka kanvas dan menata komponen | Kunci masalah dulu (GERBANG 1) |
| Mewawancarai ulang dari nol | Baca brief yang sudah ada, isi yang kurang |
| Desain dari teks tiket | Lihat layar nyata dan kode dulu |
| 3 variasi warna dari layout yang sama | 3 struktur berbeda + trade-off |
| Melompati gerbang "supaya cepat" | Gerbang tetap; yang dipercepat adalah isinya |
| Mengarang token baru diam-diam | Catat sebagai celah design system |
| Menyerahkan kode jadi | Menyerahkan spesifikasi + tautan + celah |
| Menyebut "live preview jalan" tanpa tautan | Tautan nyata dari output tool, atau katakan belum |

## Dasar

- **Diadaptasi** dari skill `design-process` (`julianromli/ai-skills`), yang
  menyebut dirinya turunan proses desain agentik Putri Karunia. Repo sumber
  **tidak punya berkas LICENSE**, jadi skill ini **ditulis ulang** dalam Bahasa
  Indonesia — bukan salinan — dan disesuaikan dengan aturan repo ini.
- **Dua gerbang** mengikuti aturan repo: `AGENTS.MD` §4 "dry run dulu → tunggu
  approve → baru build", dan `MODEL-POLICY.md` (manusia yang memutuskan).
- **Kanvas tunggal** mengikuti keputusan xcode 13 Nov 2026 (Bab 27 §27.4):
  `/superdesign` satu-satunya jalur mockup aktif.
