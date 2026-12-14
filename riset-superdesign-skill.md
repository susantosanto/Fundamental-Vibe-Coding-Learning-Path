# Riset: `superdesigndev/superdesign-skill`

> **Tanggal riset:** 13 November 2026 (WIB)
> **Sumber:** repo resmi via `gh api` + registry npm + situs resmi. **Bukan** blog/SEO/konten AI.
> **Status:** riset selesai → **xcode sudah memutuskan** → **integrasi dijalankan 13 Nov 2026**.
> §10 adalah *snapshot dry-run sebelum keputusan*; **hasil nyata ada di §12**. Ringkasan:
> `/superdesign` menggantikan `/pen-design` + `/stitch-design` (keduanya NONAKTIF), daftar
> workflow 24 → **23 skill**, sebar hanya ke **4 agent**, dan model **tidak dipilih agent**.

---

## 1. Kesimpulan cepat

- Ini **bukan** skill biasa yang langsung jalan offline. Ini **skill + layanan cloud + CLI**.
  Skill-nya MIT & gratis; **layanan yang dijalankannya** butuh akun `superdesign.dev`,
  login browser, dan **kredit** untuk setiap hasil desain.
- Fungsinya: memberi "selera desain" pada coding agent → membuat/memperbaiki mockup UI,
  design system, presentasi, dan grafis di **canvas tak terbatas di browser**.
- **Live preview = canvas cloud**, bukan `localhost`. Link `canvas:` / `preview:` dikembalikan
  CLI; tambah `?live=1` supaya draft muncul saat sedang digenerate. Detail §6.
- 🔴 **Bertabrakan dengan `MODEL-POLICY.md`**: skill menyuruh agent menjalankan `list-models`
  lalu **memilih model sendiri**. Aturan repo: agent **DILARANG** memilih model. Detail §8.
- 🔴 **Halaman harga resmi tidak dapat diverifikasi** (§7). Jangan klaim "gratis".
- ⚠️ Cocok sebagai **alternatif ke-3 di slot mockup Tahap 2** — bukan tahap baru. Keputusan
  penempatan tetap di tangan xcode.

---

## 2. Bukti repo (diambil 13 Nov 2026)

Sumber: `gh api repos/superdesigndev/superdesign-skill` + `.../git/trees/main?recursive=1`.

| Fakta | Nilai |
|---|---|
| Repo | `github.com/superdesigndev/superdesign-skill` |
| Deskripsi resmi | "The design skill for Claude Code, Cursor and any coding agent. Stop shipping AI-slop UI" |
| Lisensi | **MIT** |
| ⭐ / fork / issue terbuka | **998 / 79 / 7** |
| Kontributor | **4** |
| Release GitHub | **0** (versi hanya di manifest: `0.6.0`) |
| Dibuat | 2026-01-21 |
| Commit terakhir | **2026-08-21** (`fix(plugin): limit default prompts`) |
| Homepage | `https://superdesign.dev` |
| Jumlah berkas di tree | **32 blob** |
|Perintah install resmi | `npx skills add superdesigndev/superdesign-skill` |

> ⚠️ README menegaskan: **bukan** ekstensi VS Code lama `superdesigndev/superdesign`
> (sudah diarsipkan). Yang diriset di sini adalah **skill + produk web** yang masih dipelihara.

**CLI yang digerakkan skill** — `@superdesign/cli` dari registry npm:

- versi `0.14.0`, terbit `2026-08-31`, lisensi MIT, `bin: superdesign`, butuh Node `>=18`.
- `npx --yes @superdesign/cli@latest` dipanggil **on demand** tiap sesi (preflight + cek auth).
- `npm install -g @superdesign/cli@latest` adalah alternatif di README, tapi **tidak perlu**
  kalau memakai pola `npx` bawaan skill.

**Isi `skills/superdesign/`** (yang sebenarnya disalin ke agent):

```
SKILL.md                    16.532 B  — frontmatter name: superdesign + 9 skenario + SOP
INIT.md / SUPERDESIGN.md     forwarder usang → references/ (jangan dihapus)
agents/openai.yaml           metadata tampilan untuk Codex/ChatGPT
references/
  SUPERDESIGN.md  48.403 B  — alur desain utama + COMMAND CONTRACT
  RESUME.md       21.554 B  — lanjut antar-sesi (resume.json)
  GRAPHIC.md      16.510 B  — poster / aset marketing
  PRESENTATION.md 13.362 B  — slide deck, outline wajib disetujui
  INIT.md          8.379 B  — analisis repo → 6 berkas konteks UI
  ASSET_GENERATION.md        — gambar/video (quote → confirm)
  COMPONENTS.md / WEBSITE.md / design-with-your-model.md
```

**Manifest plugin di repo yang sama** (bukan salinan skill, tapi pembungkus):
`.claude-plugin/` (Claude Code) · `.codex-plugin/` (ChatGPT/Codex) ·
`.cursor-plugin/` (Cursor) · `dsh/` + `package.json` (DeepSeek Harness).

---

## 3. Apa itu, dijelaskan dari nol

Bayangkan begini.

- Coding agent (opencode, WorkBuddy, dst.) jago menulis kode, tapi sering menghasilkan
  tampilan yang "gitu-gitu saja": layout generik, warna ungu gradasi, komponen default.
  README menyebutnya **"AI-slop UI"**.
- Superdesign menambahkan **satu berkas aturan** (`SKILL.md` + `references/`) yang dibaca agent.
  Aturan itu menyuruh agent: *jangan langsung menulis CSS; baca dulu kode yang ada, kumpulkan
  referensi gaya, tanya user, lalu buat draf desain di canvas*.
- Agent **tidak menggambar sendiri**. Ia menjalankan perintah CLI. CLI mengirim konteks ke
  server `superdesign.dev`; server yang menghasilkan draf HTML; hasilnya muncul di canvas web.
- Manusia melihat canvas, memberi masukan ("yang gelap saja", "tambah variasi"), lalu agent
  menjalankan `iterate-design-draft` untuk memperbaiki / bercabang.

**Lima hal yang bisa dibuat** (dari README): desain/perbaiki UI · presentasi · grafis
(poster, cover, iklan) · design system · gambar/video pendukung.

**Yang membedakan dari "ganti tema"**: skill ini membaca kode proyek dulu. Ia menulis
`.superdesign/design-system.md` (warna, tipografi, spasi, motion, komponen) supaya semua
draf berikutnya konsisten. Untuk halaman yang sudah ada, ia membuat **replica HTML**
di `.superdesign/replica_html_template/<nama>.html` — tiruan tampilan *sekarang*, bukan
rancangan baru — supaya server punya konteks visual.

**Berkas yang ditulis ke dalam proyek** (penting buat repo xcode):

```
.superdesign/init/         6 berkas: components.md, layouts.md, routes.md,
                           theme.md, pages.md, extractable-components.md
.superdesign/design-system.md
.superdesign/replica_html_template/<halaman>.html
.superdesign/resume.json   — ingatan antar-sesi (projectId, draftId, konteks)
```

---

## 4. Alur kerja ringkas (SOP resmi)

```
0. preflight  → npx --yes @superdesign/cli@latest   (cek CLI + baris auth:)
1. login      → superdesign login  (browser OAuth) — kalau belum authenticated
2. init       → analisis repo → .superdesign/init/ (3–5 menit, sekali saja)
3. design system → .superdesign/design-system.md (ekstrak ATAU buat baru; TANYA user)
4. tanya      → "Mau desain apa?" (satu pertanyaan terbuka, jangan usulkan opsi)
5. tanya lagi → "Desain di Superdesign ATAU langsung implementasi UI?"
6. replica    → HTML tiruan halaman saat ini (kalau mendesain di atas aplikasi existing)
7. create-project --template <replica>   → dapat draftId + canvas: URL
8. iterate-design-draft --mode branch -p "..." -p "..."  → 2+ variasi
9. serahkan canvas:/preview: URL → user memberi masukan → ulang 8
```

Aturan batin yang sering menggigit (dari `references/SUPERDESIGN.md`):

- `create-design-draft` hanya menerima **satu** `-p`; `-p` tambahan **dibuang diam-diam**.
  Variasi hanya lewat `iterate-design-draft --mode branch`.
- Setiap variasi **memakai kredit**. Default **2** variasi; jumlahnya **keputusan user**,
  bukan agent ("VARIANT COUNT RULE").
- Kalau payload ke server terlalu besar (HTTP 400), **pangkas file ke rentang baris bagian
  render**, jangan mengurangi konteks sampai model mengarang halaman generik.
- Koreksi kecil yang hasilnya sudah pasti (teks, link, spasi) → `get-design --output` +
  `import-design-draft --into`: **tanpa kredit**, bisa di-revert.

---

## 5. Cara pasang & pemetaan 4 agent xcode

### 5.1 Dua jalur resmi

- **Jalur A — `npx skills add`** (dokumentasi `INSTALL.md`), memakai
  [`vercel-labs/skills`](https://github.com/vercel-labs/skills):
  ```
  npx skills add superdesigndev/superdesign-skill -g -a <slug> -y
  ```
  README `vercel-labs/skills` menyebut "OpenCode, Claude Code, Codex, Cursor, and 75 more";
  `INSTALL.md` menyebut "70+ coding agents".
- **Jalur B — manual** (fallback resmi di `INSTALL.md`): salin **seluruh** folder
  `skills/superdesign/` (termasuk `references/` dan 2 forwarder) ke folder `superdesign/`
  di direktori skill agent.

### 5.2 Pemetaan yang sebenarnya di sistem xcode

Sumber: `docs/agents.md` di `vercel-labs/skills` + `SINKRONISASI-SKILL.md` + inspeksi lokal
13 Nov 2026.

| Agent xcode | Slug `npx skills` | Path asli di sistem | Verdict |
|---|---|---|---|
| **opencode** | `opencode` ✅ | `~/.config/opencode/skills/` | Cocok. `opencode.json` → `skills.paths = ["C:/Users/Acer/.config/opencode/skills"]` ✅ terverifikasi |
| **agy** | `antigravity` → `~/.gemini/config/skills/`; `gemini-cli` → `~/.gemini/skills/` | `~/.gemini/config/skills/` = **junction per skill** → `~/.agents/skills/` | ⚠️ Jangan pakai `gemini-cli` (menulis ke **lokasi hantu**). Jangan `cp -R` ke junction. Cukup salin ke `.agents` + buat junction |
| **freebuff** | ❌ tidak ada | `~/.agents/skills/` | **Manual**. Tidak terdaftar di `vercel-labs/skills` |
| **WorkBuddy** | ❌ tidak ada. Ada `codebuddy`, tapi → `~/.codebuddy/skills/` | `~/.workbuddy-ai/skills/` | **Manual**. Slug `codebuddy` **salah alamat** |

**Kesimpulan integrasi:** satu folder sumber → salin per-file ke 4 path di atas; agy lewat
junction. `npx skills add` hanya aman untuk **opencode**. Mencampur keduanya berisiko
membuat salinan ganda yang membeku (jebakan yang sudah tercatat di `SINKRONISASI-SKILL.md` §1.5).

### 5.3 Yang harus ada supaya benar-benar jalan

1. `SKILL.md` + `references/` + forwarder + `agents/openai.yaml` (salin utuh).
2. CLI: cukup `npx --yes @superdesign/cli@latest` (tidak perlu global, tidak mencemari repo).
3. **Login**: `superdesign login` (browser). Alternatif headless: `login --no-browser`, atau
   env `SUPERDESIGN_TOKEN`. Konfigurasi tersimpan di `~/.superdesign`
   (bisa dipindah via `SUPERDESIGN_CONFIG_DIR`).
4. Telemetri pemakaian CLI aktif secara default (anonim: nama command + kode gagal).
   Matikan dengan `DO_NOT_TRACK=1` / `SUPERDESIGN_TELEMETRY_DISABLED=1`.
5. **Jangan** jalankan `superdesign init` (perintah CLI) untuk analisis repo — menurut
   COMMAND CONTRACT, itu perintah **instalasi skill**, bukan analisis. Analisis repo dilakukan
   agent dengan membaca `references/INIT.md`.

---

## 6. Live preview — like apa sebenarnya

Ini bagian yang paling mudah tertukar. **Live preview di sini BUKAN localhost.**

**Tiga hal yang berbeda:**

1. **`canvas:` link** — `https://superdesign.dev/teams/<teamId>/projects/<projectId>`.
   Halaman proyek di web. Semua draf berkumpul di sini. `create-project` **membuka browser
   otomatis**; `--no-open` hanya untuk CI/headless.
2. **`preview:` link** — `https://superdesign.dev/preview/draft/<draftId>`.
   Tautan langsung ke satu draf.
3. **`?live=1`** ditambahkan ke URL canvas → **tampilan live**: draf bermunculan **saat sedang
   digenerate**, tanpa refresh. Ini yang dimaksud "live preview" di skill.

Aturan resmi (`SKILL.md` §"Surface the canvas URL"): **baca** `canvas:` / `preview:` dari output
CLI — **jangan** dirakit sendiri, karena id-nya dibuat server. Agent wajib menyerahkan URL
itu ke user sebagai tautan bisa diklik selepas `create-project`, `iterate-design-draft`, dan
`execute-flow-pages`.

**Jadi alurnya:**
```
agent jalankan CLI  →  server bikin draf  →  output CLI memuat canvas:/preview:
                                          →  browser xcode menampilkan hasilnya
                                          →  xcode komentar  →  agent iterasi
```

**Yang BUKAN live preview:**

- `get-design --draft-id <id> --output ./design.html` → **ekspor HTML statis** ke disk.
  Bisa dibuka di preview lokal WorkBuddy, tapi **tidak更新 sendiri** dan tidak ada canvas.
- `import-design-draft` → memasukkan HTML buatan sendiri (model pilihan xcode) ke canvas,
  **tanpa AI generation dan tanpa kredit**. Ini jalur "gratis" yang paling cocok dengan
  kebiasaan xcode memakai model gratis.

**Konsekuensi praktis:** tanpa internet + akun login, skill tetap bisa dibaca agent tapi
**tidak bisa menghasilkan preview**. Beda dengan preview HTML lokal / Stitch yang bisa
disimpan sebagai berkas.

---

## 7. Biaya & kredit — temuan jujur

**Yang terdokumentasi resmi:**

- Setiap variasi `iterate-design-draft --mode branch` **memakai kredit generasi**
  ("every variation spends the user's generation credits").
- Gambar/video: `generate-image` / `generate-video` memberi **quote gratis** (harga, saldo,
  kedaluwarsa, perintah konfirmasi). **Hanya** `confirm-generation <id> --credits <N>` yang
  memotong kredit, dan **wajib** ada persetujuan eksplisit user di percakapan yang sama.
  Idempoten: timeout → ulang perintah yang sama / `get-generation <id> --wait`, jangan quote
  ulang (tidak double-charge).
- Koreksi deterministik (`get-design --output` + `import-design-draft --into`) **tanpa kredit**.
- `import-design-draft` (HTML buatan model sendiri) **tanpa kredit**.

**Yang TIDAK berhasil diverifikasi:**

- Halaman `/pricing`, `/plans`, `/billing`, `/faq`, `/docs/pricing`, `/docs/credits` semuanya
  mengembalikan shell SPA / "Page Not Found"; **tidak ada daftar harga publik** yang bisa
  dikutip. Flag `fixed-ai-action-pricing` terlihat di HTML, tapi tidak memberi angka.
- Issue repo tidak memuat pengumuman kuota gratis.
- README/INSTALL/CHANGELOG **tidak pernah** menyebut kata "free plan" atau jumlah kredit awal.

🔴 **Kesimpulan:** jangan menulis "gratis". Yang benar: **skill-nya gratis (MIT), pemakaian
layanan berbasis kredit; besar kuota/harga hanya bisa dilihat setelah login** (saldo muncul
di quote CLI). Perlu keputusan xcode sebelum membuat akun.

---

## 8. Konflik dengan aturan repo — WAJIB diputuskan xcode

| # | Aturan repo | Isi skill | Status |
|---|---|---|---|
| 1 | `MODEL-POLICY.md`: **DILARANG memilih model**, tidak ada default, STOP & TANYA | `SKILL.md` skenario 3: "run `list-models`, **select a model** suited to the task"; `SUPERDESIGN.md`: "choose a model ... and briefly tell the user what you picked and why"; docs quickstart menyarankan Gemini → Claude | ✅ **Override tertulis** di Bab 27 (§12) |
| 2 | AGENTS.MD §4: **bukti, bukan klaim** | Skill menutup tiap generasi dengan "offer to go further" dan self-review visual | ⚠️ Perlu pembatas |
| 3 | §1.1 MEMORY.md: **tanya dulu** sebelum struktur besar | `INSTALL.md` menyuruh agent menjalankan semua langkah **otomatis** dan "MUST finish by generating a first design" | ⚠️ Perlu override |
| 4 | Repo = materi belajar, bukan aplikasi | Skill menulis `.superdesign/` (init, design-system, replica, resume) **ke dalam proyek** | ⚠️ Perlu aturan folder |
| 5 | `SINKRONISASI-SKILL.md`: 24 skill × 11 lokasi identik | Menambah skill = 25; mengubah `SKILLS` di `tools/sync-skill-workflow.py`, `AGENTS.MD` §5, `SINKRONISASI-SKILL.md` | ✅ Diputuskan: tetap 23 skill, `superdesign` 4 lokasi via `SKILL_LOCS` (§12) |

**Catatan:** tabrakan #1 **tidak bisa** diselesaikan agent sendiri. `MODEL-POLICY.md` melarang
agent mengusulkan model sekalipun. Pilihan yang mungkin: simpan skill verbatim + tulis
**override tertulis** di Bab 27 ("agent tidak menjalankan `list-models`/`--model`; pakai default
backend; kalau xcode ingin model tertentu, xcode yang menyebut namanya").

**Hasil keputusan xcode (13 Nov 2026):** "gunakan model yg sedang digunakan, atau user
mengganti manual model saja jika di perlukan". Override sudah ditulis di Bab 27 aturan
batin `/superdesign`: **DILARANG** `list-models` maupun `--model`; pakai model yang sedang
dipakai; hanya xcode yang mengganti MANUAL. Skill disimpan **verbatim** (tidak diubah isinya).

---

## 9. Risiko lain yang ditemukan

- **Isu terbuka #51** (28 Okt 2026, masih `open`): CLI resmi `0.14.0` bisa login & membaca
  proyek, tapi `POST /v1/external/drafts/<id>/versions` dan `/flow/execute` **gagal HTTP 403**
  karena Cloudflare WAF (bukan error auth). Artinya: menyimpan versi draf & membuat flow
  halaman bisa gagal di luar kendali user.
- **Repo skill terakhir diubah 21 Agu 2026** (~3 bulan), **0 release GitHub**, **4 kontributor**,
  **7 issue terbuka**. Versi hanya ditandai di manifest plugin (`0.6.0`).
- **Semua konteks desain dikirim ke server pihak ketiga** (kode komponen, token, `--context-file`).
  Untuk repo yang memuat kunci nyata (lihat MEMORY.md §7), ini perlu keputusan sadar.
- **Telemetri** aktif default (§5.3).
- `INSTALL.md` melarang memasang **dua salinan** skill (plugin + `npx skills add`) di agent yang
  sama karena `name:` ganda bisa dimuat dua kali.
- Skill ini **tumpang tindih** dengan `/pen-design`, `/stitch-design`, `/taste`, `/impeccable`
  di Bab 27 — semuanya bergerak di ranah "tampilan tidak boleh slop".

---

## 10. Rencana integrasi (DRY RUN — snapshot SEBELUM keputusan)

> ℹ️ **Catatan 13 Nov 2026:** bagian ini sengaja **dibiarkan apa adanya** sebagai jejak
> keputusan. Keempat pertanyaan di bawah **sudah dijawab xcode** dan rencananya **sudah
> dijalankan**. Lihat **§12** untuk bukti hasilnya.

**MULAI:** riset selesai + 4 keputusan xcode di bawah terkunci.

**SELESAI:** kriteria yang bisa diperiksa:
1. Bab 27 memuat aturan kapan `/superdesign` dipakai, kapan tidak, dan siapa yang memilih model.
2. `riset-superdesign-skill.md` ada di root (berkas ini).
3. Folder `skills/superdesign/` ada di sumber repo **dan** di path ke-4 agent;
   `python tools/sync-skill-workflow.py --check` → `HILANG=0, BEDA=0`.
4. Junction agy menunjuk ke `.agents/skills/superdesign` (dicek `readlink`).
5. Tidak ada salinan ganda / folder di lokasi hantu.
6. Penjelasan live preview diberikan dengan contoh link nyata (bukan klaim).

**Empat keputusan yang dibutuhkan:**

1. **Bentuk di Bab 27** — alternatif ke-3 di slot Tahap 2 / bab alat terpisah (seperti Bab 29
   Sentry) / tahap baru.
2. **Masuk daftar 24 skill atau tidak** — kalau ya, `SKILLS` jadi 25 dan 3 dokumen aturan ikut
   berubah; kalau tidak, skill tetap tersebar tapi di luar jaminan sinkronisasi.
3. **Cakupan sebar** — hanya 4 agent yang disebut, atau semua 11 lokasi.
4. **Override `MODEL-POLICY`** — bentuk aturan tertulisnya.

**Yang belum bisa dikerjakan tanpa xcode:** `superdesign login` (butuh klik browser + akun),
dan verifikasi kuota kredit (butuh akun). Keduanya **tidak** akan diklaim selesai.

---

## 11. Sumber

- `gh api repos/superdesigndev/superdesign-skill` — metadata, kontributor, release, issue #51,
  commit (13 Nov 2026).
- `gh api -H "Accept: application/vnd.github.raw+json" .../contents/<path>` — `README.md`,
  `INSTALL.md`, `CHANGELOG.md`, `DESIGN.md`, `AGENTS.md`, `skills/superdesign/SKILL.md`,
  `references/SUPERDESIGN.md`, `references/ASSET_GENERATION.md`, manifest plugin, `package.json`.
- `https://registry.npmjs.org/@superdesign%2Fcli` — versi `0.14.0`, `bin`, `engines`, README
  (auth, telemetri, quote→confirm, `import-design-draft`).
- `gh api repos/vercel-labs/skills/contents/docs/agents.md` — tabel 80 slug + path global.
- `https://superdesign.dev`, `/docs/quickstart`, `/pricing`, `/docs/pricing` — shell SPA;
  **tidak ada angka harga yang dapat dikutip**.
- Lokal: `SINKRONISASI-SKILL.md`, `tools/sync-skill-workflow.py`,
  `architecture-planner/MATERI-PECAHAN/27-Panduan-EndToEnd-Semua-Skill.md`,
  `~/.config/opencode/opencode.json`, `readlink ~/.gemini/config/skills/*`.

---

## 12. Hasil integrasi — TERJALANKAN 13 November 2026

**MULAI:** empat keputusan xcode terkunci (empat pertanyaan di §10 sudah dijawab).

**SELESAI** — kriteria yang bisa diperiksa:

| # | Kriteria dari §10 | Bukti nyata |
|---|---|---|
| 1 | Bab 27 memuat aturan `/superdesign` + siapa memilih model | 13 penggantian tepat; `60069 → 64706 chars`. Aturan batin 27.4: DILARANG `list-models` / `--model` |
| 2 | `riset-superdesign-skill.md` ada di root | berkas ini |
| 3 | `skills/superdesign/` ada di repo + 4 agent; `--check` bersih | `OK: 23 skill workflow, 246 pasangan skill×lokasi identik.` |
| 4 | Junction agy benar | 23 junction dibuat; agy → `.agents/skills/superdesign` |
| 5 | Tidak ada salinan ganda / lokasi hantu | `SKILL_LOCS = {"superdesign": FOUR_AGENTS}`; hantu tetap tidak disinkronkan |
| 6 | Penjelasan live preview + contoh link | Bab 27 (diagram alur) + §6 berkas ini |

**Empat keputusan xcode yang dipakai:**

1. **Bentuk di Bab 27** → `/superdesign` **menggantikan** skill desain; bukan alternatif,
   bukan bab terpisah.
2. **Daftar skill** → menggantikan `/pen-design` **+** `/stitch-design`; keduanya **NONAKTIF**
   dan **dikeluarkan dari skrip sync**. 24 → **23 skill**. Folder **tidak dihapus**.
3. **Cakupan sebar** → **hanya 4 agent**: freebuff · agy · opencode · WorkBuddy. Skrip diubah
   agar mendukung **lokasi per skill** (`SKILL_LOCS` + `locs_of()`), bukan 11 lokasi rata.
4. **Model** → pakai model yang sedang dipakai; agent tidak memilih; xcode ganti **manual**.

**Berkas yang berubah:**
`architecture-planner/MATERI-PECAHAN/27-Panduan-EndToEnd-Semua-Skill.md` ·
`tools/sync-skill-workflow.py` · `SINKRONISASI-SKILL.md` · `AGENTS.MD` §5 ·
`skills/superdesign/` (12 berkas, clone commit `f9f05cd988c247dce6c072eaf9ac6b162f2ffc4b`).

**Backup sebelum tindakan:** `_backup/memory/MEMORY-20261113.md` ·
`_backup/sync-skills-20261113-162529/` (245 folder skill).

**Yang BELUM selesai — sengaja tidak diklaim selesai:**

- `superdesign login` (OAuth browser + akun) **belum dijalankan**. Tanpa ini canvas tidak bisa
  dibuat dan live preview **belum terbukti langsung** di sistem xcode.
- **Harga / kuota kredit belum diverifikasi** (butuh akun; halaman pricing cuma shell SPA).
- Isu #51 (Cloudflare WAF HTTP 403) masih `open`.
- Semua berkas di atas **belum di-commit** (lihat `MEMORY.md` §8.4).
