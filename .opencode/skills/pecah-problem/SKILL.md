---
name: pecah-problem
description: >-
  Memecah satu masalah besar menjadi pohon isu yang saling lepas dan tuntas,
  lalu mengubah daunnya menjadi tugas yang bisa diperiksa selesai-tidaknya.
  Menyertakan klasifikasi domain (jelas/rumit/kompleks/kacau) karena cara memecah
  berbeda, uji MECE, grafik ketergantungan, daftar di luar lingkup, dan gerbang
  keputusan lanjut / perjelas / batalkan. Gunakan saat xcode bilang "pecah masalah
  ini", "bagi jadi langkah", "buat pohon isu", "ini terlalu besar, mulai dari mana",
  "break down this problem", "issue tree", "MECE", atau saat sebuah permintaan
  terlalu besar untuk dikerjakan dalam satu sesi. BUKAN untuk menulis rencana
  implementasi setelah spec ada (pakai writing-plans), BUKAN untuk memunculkan ide
  dari nol (pakai brainstorming), BUKAN untuk membagi tugas ke subagent
  (pakai task-delegator).
license: MIT
---

# Pecah Problem

Satu pekerjaan: mengubah **masalah kabur yang besar** menjadi **daun-daun yang bisa
dikerjakan dan diperiksa**. Bukan menghasilkan rencana panjang. Bukan menghasilkan daftar
topik.

## Kapan dipakai

- permintaan tidak muat dalam satu sesi;
- belum jelas harus mulai dari mana;
- sudah ada beberapa usulan solusi tapi belum jelas masalah mana yang dijawab;
- sebuah ide perlu dinilai **layak dikerjakan atau tidak** sebelum jadi rencana.

Kalau spec sudah ada dan tinggal dijadikan langkah teknis → `writing-plans`.
Kalau idenya masih kosong sama sekali → `brainstorming` / `idea-clarifier` dulu.

## Kontrak keluaran

1. Pernyataan masalah **satu kalimat**.
2. Kriteria selesai yang bisa diperiksa.
3. Klasifikasi domain + konsekuensinya pada cara memecah.
4. Pohon isu maksimal **3 lapis**.
5. Hasil uji MECE per level.
6. Daftar daun = tugas, masing-masing dengan kriteria selesai sendiri.
7. Grafik ketergantungan (mana memblokir mana).
8. Daftar **di luar lingkup**.
9. Keputusan: `lanjut` / `perjelas` / `batalkan`.

## Langkah kerja

### Langkah 1 — Pernyataan masalah

Satu kalimat, bentuk: **"<siapa> tidak bisa <melakukan apa> karena <sebab yang teramati>."**

Contoh: "Operator sekolah tidak bisa menutup laporan bulanan tepat waktu karena rekap
kehadiran masih disalin manual dari tiga berkas."

Kalau kalimat ini tidak bisa dibuat, masalahnya belum jelas → berhenti di sini dan
kembalikan ke `idea-clarifier`. Jangan memecah masalah yang belum dirumuskan.

### Langkah 2 — Kriteria selesai

Tulis 1–3 butir, masing-masing bisa diperiksa orang lain tanpa bertanya:

```
- [ ] <keadaan yang bisa dilihat/diukur>
- [ ] <keadaan yang bisa dilihat/diukur>
```

"Lebih rapi" bukan kriteria. "Rekap bulanan keluar dalam < 5 menit tanpa salin manual"
kriteria.

### Langkah 3 — Klasifikasi domain (menentukan cara memecah)

| Domain | Ciri | Cara memecah |
|---|---|---|
| **Jelas** | sebab-akibat terlihat, sudah pernah dikerjakan | jadi SOP/langkah baku |
| **Rumit** | butuh keahlian, tapi bisa dianalisis | jadi paket kerja berurutan |
| **Kompleks** | hasil baru terlihat setelah dicoba | jadi **percobaan kecil yang aman gagal**, bukan rencana besar |
| **Kacau** | tidak ada pola, sedang terjadi | hentikan pendarahan dulu, baru pecah |
| **Belum tahu** | belum bisa ditentukan | pecah dulu sampai domainnya jelas |

Konsekuensi yang harus dinyatakan: kalau **kompleks**, jangan menulis rencana 20 langkah —
tulis 2–3 percobaan dengan batas waktu dan cara mengukur. Rencana besar untuk masalah
kompleks adalah jebakan.

### Langkah 4 — Pohon isu

Simpul = **pertanyaan yang harus dijawab**, bukan topik.

```
Masalah: <pernyataan langkah 1>
├── Q1: <pertanyaan> ?
│   ├── Q1.1: <pertanyaan> ?
│   └── Q1.2: <pertanyaan> ?
├── Q2: <pertanyaan> ?
└── Q3: <pertanyaan> ?
```

Aturan:

- maksimal **3 lapis**. Lebih dari itu = belum dipahami, bukan belum dipecah.
- tiap simpul harus bisa dijawab "ya/tidak" atau dengan satu angka/daftar;
- kalau sebuah simpul hanya mengulang induknya dengan kata lain, hapus.

### Langkah 5 — Uji MECE

Untuk **setiap** level, jawab dua pertanyaan:

| Uji | Pertanyaan | Kalau gagal |
|---|---|---|
| **Saling lepas** | ada dua anak yang menjawab hal yang sama? | gabungkan atau pertegas batasnya |
| **Tuntas** | ada bagian dari induk yang tidak tercakup anak mana pun? | tambah anak, atau persempit induk |

Prinsip 100%: jumlah anak harus **persis** sama dengan lingkup induk — tidak kurang,
tidak lebih. Kalau ada anak yang tidak menyumbang ke induk, itu di luar lingkup.

### Langkah 6 — Daun jadi tugas

Tiap daun harus lolos empat syarat:

```
- Tugas: <kata kerja + objek>
  Selesai bila: <kriteria yang bisa diperiksa>
  Perkiraan: <muat 1 sesi?>
  Bergantung pada: <tugas lain atau ->
```

Gagal salah satu → daun itu belum siap; pecah lagi atau kembalikan ke langkah 4.

### Langkah 7 — Ketergantungan

Tulis daftar, bukan gambar rumit:

```
T1 → T2, T3
T2 → T4
T3 → T4
```

Kalau ada lingkaran (T1 → T2 → T1), itu tanda pemecahan belum benar. Perbaiki pohonnya.

### Langkah 8 — Di luar lingkup

Tulis minimal tiga hal yang **sengaja tidak** dikerjakan. Ini yang mencegah pekerjaan
melebar tanpa keputusan.

### Langkah 9 — Keputusan

Pilih satu, dan sebut alasannya dalam satu kalimat:

- **`lanjut`** — masalah jelas, kriteria terukur, daun siap.
- **`perjelas`** — ada simpul yang belum bisa dijawab; sebutkan pertanyaan yang memblokir.
- **`batalkan`** — tidak ada jalur dari masalah ke kriteria, atau biayanya tidak sepadan.
  Membatalkan dengan alasan tertulis adalah hasil yang sah, bukan kegagalan.

## Periksa sebelum menyerahkan

- [ ] Pernyataan masalah satu kalimat dan bisa dibaca orang lain.
- [ ] Kriteria selesai bisa diperiksa tanpa bertanya.
- [ ] Domain dinyatakan, dan cara memecah cocok dengan domain itu.
- [ ] Pohon ≤ 3 lapis, simpul berupa pertanyaan.
- [ ] Uji MECE dijalankan di setiap level, bukan hanya level teratas.
- [ ] Setiap daun punya kriteria selesai sendiri.
- [ ] Tidak ada lingkaran ketergantungan.
- [ ] Daftar di luar lingkup ada.
- [ ] Keputusan akhir disebut eksplisit.

## Batas

- Tidak memilih model, library, atau arsitektur.
- Tidak mengerjakan tugasnya — hanya memecah.
- Tidak mengisi angka yang harus diputuskan manusia (batas waktu, biaya, prioritas).
  Kalau belum ada → tanya.

## Anti-pola

| Salah | Benar |
|---|---|
| Memecah berdasarkan topik/bab | memecah berdasarkan pertanyaan yang harus dijawab |
| Daun "rapikan arsitektur" | daun dengan kriteria yang bisa diperiksa |
| Semua ide jadi proyek | ada jalan `batalkan` |
| Pohon 5 lapis | 3 lapis; kalau perlu lebih, masalahnya belum dipahami |
| Anak tumpang tindih | uji MECE dijalankan |
| Rencana 20 langkah untuk masalah kompleks | 2–3 percobaan kecil dengan batas dan ukuran |

## Dasar

- **Polya, *How to Solve It* (Princeton, 1945)** — empat langkah: pahami masalah, susun
  rencana, jalankan, **periksa ulang**. Langkah 1 dan 4 yang paling sering dilewati.
- **Cynefin** (Snowden & Boone, HBR 2007) — domain menentukan cara memecah; masalah
  kompleks dipecah jadi percobaan, bukan rencana.
- **WBS 100% rule** (PMI, *Practice Standard for WBS*) — anak harus saling lepas dan
  totalnya persis sama dengan induk.
- **GitHub spec-kit** — alur penilaian ide berakhir pada keputusan
  `go` / `needs-clarification` / `kill`; "berhenti dengan alasan" adalah hasil yang sah.
