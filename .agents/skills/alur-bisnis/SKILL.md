---
name: alur-bisnis
description: >-
  Memodelkan alur/proses bisnis secara lengkap sebelum jadi kode: aktor, pemicu,
  langkah normal, titik keputusan, jalur pengecualian, aturan bisnis bernomor,
  dan data yang berpindah. Menghasilkan diagram Mermaid + tabel aturan + daftar
  asumsi yang bisa langsung dipakai untuk menulis PRD atau memeriksa kebenaran
  sistem. Gunakan saat xcode bilang "buat alur bisnis", "petakan proses",
  "bagaimana proses X berjalan", "alur pendaftaran/pembayaran/cetak laporan",
  "business process", "process flow", "SOP ini jadi aplikasi", atau saat sebuah
  fitur menyentuh lebih dari satu aktor dan lebih dari satu keputusan.
  BUKAN untuk user flow UI (pakai user-flow-diagram), BUKAN untuk peta empati
  atau journey pelanggan (pakai journey-map), BUKAN untuk review code.
license: MIT
---

# Alur Bisnis

Memodelkan **bagaimana pekerjaan berjalan di dunia nyata**, bukan bagaimana layar
bekerja. Keluarannya harus bisa dipakai untuk dua hal sekaligus: dibaca manusia, dan
diterjemahkan jadi kode tanpa tafsir ulang.

## Kapan dipakai

Dipakai kalau memenuhi **minimal dua** dari ini:

- ada lebih dari satu aktor (pemohon, penyetuju, operator, sistem lain);
- ada keputusan yang mengubah jalan (setuju/tolak, lengkap/tidak lengkap);
- ada uang, nilai resmi, atau dokumen yang harus dipertanggungjawabkan;
- ada kemungkinan gagal di tengah jalan (berkas kurang, waktu habis, data ganda).

Kalau hanya satu aktor dan tanpa keputusan, ini bukan alur bisnis — cukup user flow.

## Kontrak keluaran

Tidak ada "selesai" tanpa **lima** artefak ini:

1. Diagram Mermaid (`flowchart TD`) — jalur normal **dan** jalur gagal.
2. Tabel aturan bisnis bernomor (`R1`, `R2`, …).
3. Tabel data: langkah → field → siapa boleh mengubah.
4. Daftar asumsi terbuka (hal yang belum diputuskan manusia).
5. Daftar pengecualian yang **belum** ditangani, kalau ada.

## Langkah kerja

### Langkah 1 — Aktor dan tujuan

Tulis sebagai daftar, bukan paragraf:

```
- Aktor: <nama> — <perannya> — <apa yang ia inginkan dari alur ini>
- Pemicu: <kejadian yang menyalakan alur>
- Hasil akhir: <keadaan yang menandakan alur selesai>
- Batas: <kapan alur ini dimulai dan kapan berhenti>
```

Tujuan harus satu kalimat, terukur. "Mempermudah administrasi" bukan tujuan.
"SPP terbit dan tercatat lunas dalam 1 hari kerja" baru tujuan.

### Langkah 2 — Jalur normal

Urutkan langkah. Tiap langkah wajib punya **masukan** dan **keluaran**.

| # | Langkah | Aktor | Masukan | Keluaran |
|---|---|---|---|---|
| 1 | … | … | … | … |

Aturan: satu langkah = satu pekerjaan yang bisa diselesaikan satu orang dalam satu
duduk. Kalau satu baris berisi "dan", pecah.

### Langkah 3 — Titik keputusan

Tiap keputusan harus punya **kondisi yang bisa dievaluasi mesin**, bukan kata sifat.

```
- D1: <pertanyaan keputusan>
  - ya  → <langkah tujuan>
  - tidak → <langkah tujuan atau jalur pengecualian>
  - kondisi: <ekspresi yang bisa diperiksa, mis. total > 5.000.000>
```

"Jika perlu" / "jika dianggap layak" = **bukan kondisi**. Tandai sebagai asumsi.

### Langkah 4 — Jalur pengecualian (wajib)

Minimal empat ini harus dijawab. Kalau belum ada jawaban, tulis "BELUM DIPUTUSKAN"
dan masukkan ke daftar asumsi — jangan dikarang.

| Pengecualian | Pertanyaan yang harus dijawab |
|---|---|
| Data tidak lengkap | siapa diberi tahu, boleh diperbaiki berapa kali, apa yang terjadi setelah batas |
| Tidak ada respons | berapa lama menunggu, siapa yang mengambil alih |
| Waktu habis | apakah batal otomatis, apakah bisa diperpanjang, siapa berwenang |
| Data ganda | apa yang dianggap benar, bagaimana menggabungkan, siapa memutuskan |

Tambahan sesuai domain: pembatalan, koreksi setelah disetujui, aktor berhalangan,
sistem lain mati.

### Langkah 5 — Aturan bisnis bernomor

Pisahkan aturan dari gambar. Aturan harus bisa diuji sendiri.

```
R1: <pernyataan yang bisa benar/salah>
    sumber: <dokumen/pewawancara/keputusan xcode>
R2: …
```

Kalau sebuah aturan tidak punya sumber, itu **asumsi**, bukan aturan.

### Langkah 6 — Data yang berpindah

| Field | Diisi di langkah | Boleh diubah oleh | Setelah disetujui |
|---|---|---|---|

Kolom terakhir memaksa jawaban soal penguncian data. Ini tempat bug produksi lahir.

### Langkah 7 — Gambar

```mermaid
flowchart TD
  A([Pemicu]) --> B[Langkah 1]
  B --> C{Keputusan}
  C -- ya --> D[Langkah 2]
  C -- tidak --> E[Jalur gagal]
  D --> F([Hasil akhir])
  E --> F
```

Aturan gambar:

- jalur gagal **selalu** digambar, bukan dicatat di bawah;
- label cabang ditulis sebagai kondisi, bukan "ya/tidak" saja kalau kondisinya penting;
- nama simpul memakai kata kerja + objek ("Verifikasi berkas", bukan "Berkas");
- satu diagram maksimal ~20 simpul; lebih dari itu pecah per sub-proses.

### Langkah 8 — Periksa sebelum menyerahkan

- [ ] Setiap langkah punya masukan dan keluaran.
- [ ] Setiap keputusan punya kondisi yang bisa dievaluasi.
- [ ] Empat pengecualian wajib terjawab atau tercatat sebagai asumsi.
- [ ] Setiap aturan punya sumber.
- [ ] Setiap field punya pemilik dan aturan ubah.
- [ ] Diagram dan tabel tidak saling bertentangan.
- [ ] Asumsi terbuka ditulis, bukan disimpulkan diam-diam.

**Kalau ada satu saja yang gagal: alur belum selesai.** Laporkan apa yang kurang.

## Batas

- Tidak memilih teknologi, database, atau framework.
- Tidak menulis kode.
- Tidak memutuskan nilai bisnis (batas nominal, lama tunggu, siapa berwenang).
  Kalau belum ada → tanya, jangan isi sendiri.
- Tidak menggambar UI.

## Anti-pola

| Salah | Benar |
|---|---|
| Diagram dulu, aturan belakangan | aturan dulu, diagram sebagai ringkasan |
| Hanya jalur bahagia | jalur gagal sama pentingnya |
| Mencampur "cara bisnis" dan "cara sistem" | satu diagram satu kebenaran; sistem jadi diagram terpisah |
| Kondisi "jika perlu" | kondisi yang bisa dievaluasi, atau ditandai asumsi |
| Istilah karangan tanpa definisi | definisi di baris pertama pemakaian |

## Dasar

- **BPMN 2.0** (OMG, `formal/11-01-03`, Des 2010) — pemisahan alur, gateway, dan event;
  dirancang agar bisa diterjemahkan jadi komponen perangkat lunak.
- **Event Storming** (Brandolini) — empat gaya: *Improve* (bedah alur bisnis yang ada),
  *Envision*, *Explore*, *Design* (perilaku sistem kritis).
- **C4 model** (Simon Brown) — konteks → container → komponen → kode; untuk membedakan
  "alur bisnis" dari "alur sistem".
- **Service Blueprint** (Shostack, HBR 1984) — lima lajur: bukti fisik, aksi pengguna,
  frontstage, backstage, proses pendukung.

Detail tiap standar tidak perlu dihafal; yang dipakai hanya pemisahan alur/aturan/gateway.
