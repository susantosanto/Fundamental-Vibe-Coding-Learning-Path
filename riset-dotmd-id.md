# Riset: `https://www.dotmd.id/` — perbandingan dengan alur Bab 27

> **Tanggal:** 29 November 2026 (WIB)
> **Sumber:** situs resmi dotMD (homepage, `/upgrade`, `/templates`, `/terms`, `sitemap.xml`,
> `robots.txt`), HTML + aset JavaScript Next.js yang disajikan situs itu, lalu dibandingkan
> dengan `architecture-planner/MATERI-PECAHAN/27-Panduan-EndToEnd-Semua-Skill.md` dan
> `SKILL.md` pipeline di `~/.agents/skills/`. **Bukan** blog, SEO, atau konten AI.
> **Status:** riset + analisis celah selesai → **xcode menyetujui P1–P3 → sudah
> diimplementasikan 29 Nov 2026**. Bukti hasil: §11. Bagian §6–§9 sengaja dipertahankan
> sebagai jejak rencana sebelum implementasi.

---

## 1. Kesimpulan cepat

- dotMD itu **bukan workflow end-to-end**. Ia adalah **generator paket dokumen proyek**:
  ide → PRD (`AGENTS.md`) + `SKILLS.md` + Flow Diagram → ZIP. Tugasnya selesai di situ.
- Bab 27 xcode jauh lebih luas: **23 skill, 6 tahap, gate, bukti, acceptance, security,
  deploy, monitoring pasca-rilis, dan mode belajar**. Jangan "menyamakan" keduanya.
- Yang **benar-benar celah** dan layak ditambal ke Bab 27: 5 hal (§6).
- Yang **jangan diadopsi**: pemilih model (tabrakan `MODEL-POLICY.md`), harga/promo, dan
  klaim "kompatibel semua AI tool" (ekspor nyata cuma 3 target).

---

## 2. Bukti dari situs resmi

- `sitemap.xml` hanya 4 URL: `/`, `/templates`, `/upgrade`, `/terms`.
- `robots.txt` menutup `/backoffice/`, `/dashboard/`, `/projects/`, `/create/`, `/auth/`,
  `/login/reviewer`, `/api/` — jadi alur generator tidak terdokumentasi publik.
- Homepage, teks asli:
  > "Tulis ide project lalu dotMD akan buatkan paket Project Vibe Coding berisi PRD
  > (AGENTS.md), Skills, dan Flow Aplikasi. Minta AI agent-mu membacanya, dan dia langsung
  > paham apa yang harus dikerjakan sampai beres."
- Keunggulan yang diklaim: konteks lengkap sebelum koding, hemat token & bebas slop,
  format Markdown untuk "Cursor, Windsurf, Claude Code, Cline, dan GitHub".
- Logo agent di homepage: Claude · Claude Code · OpenAI · OpenCode · Cursor · Gemini ·
  Copilot · Windsurf · Cline. **Ini klaim kompatibilitas, bukan daftar target ekspor.**
- Angka "1.000+ Vibe Coders" dan "200+ Projects dibuat" = **klaim marketing**, tidak
  diverifikasi, dan tidak dipakai sebagai dasar rekomendasi.
- `/templates`: "Fitur katalog template sedang dalam tahap pengembangan dan akan segera hadir."
- `/upgrade` (29 Nov 2026):
  - Gratis `Rp0/bln` — 1× coba rancang ide/PRD/Flow, Flow Diagram Editor, **1 skill**,
    export ZIP, 1× download gratis.
  - Pro `Rp29.900/bln` (coretan `Rp49.900`) — 5 project/bln, hingga 5 skill, panduan prompt
    ke AI agent, revisi AI & struktur hemat token, prioritas model.
  - ProMax `Rp99.900/bln` (coretan `Rp249.900`) — unlimited project & skill.
  - Harga memakai countdown promo → **bukan harga tetap**; jangan ditulis ke Bab 27 sebagai
    fakta permanen.
- Backend yang dipakai UI (dari aset JS resmi): `https://dotmd-be.onrender.com`, endpoint
  `/api/v1/generate/prd`, `/api/v1/generate/feature-map`, `/api/v1/generate/revise`,
  `/api/v1/skills`, plus `/api/v1/admin/prompts` dan `/api/v1/admin/skills`.
  Artinya: **SaaS client–server**, prompt dan katalog skill disimpan di server, bukan di repo.

---

## 3. Arsitektur alur dotMD (dari aset JS situsnya, bukan dugaan)

**Langkah 1 — Input ide.** `Input Prompt Ide Project` → `Generate`. Ada guard
"Prompt Tidak Relevan" dengan pesan:
> "Prompt tidak relevan dengan perancangan arsitektur software dan sistem aplikasi."

**Langkah 2 — 4 pertanyaan pilihan ganda** (id `q1`–`q4`, teks asli):

- `q1` "Siapa target pengguna utamanya?" → Pelajar/mahasiswa · UMKM · Developer · Pengguna umum
- `q2` "Fitur paling penting yang wajib ada di versi pertama?" → Manajemen data dasar ·
  Autentikasi & profil · Pembayaran · Laporan/dashboard
- `q3` "Rencana deploy & skalanya?" → VPS sederhana · Vercel/serverless · Belum dipikirkan
- `q4` "Apakah perlu integrasi layanan eksternal?" → Tidak perlu · Payment gateway · Email/notifikasi

UI: "Pilih jawaban singkat atau klik [Generate]". Bisa di-"Generate Ulang".

**Langkah 3 — Feature map / Flow Diagram.** Editor node bertipe `module`, `entity`,
`integration`; tiap edge punya label relasi. Outputnya:

- Mermaid: `## Diagram Arsitektur & Relasi Fitur (Mermaid)` + blok `mermaid`.
- Fitur "Generate Mind Map & Tasks" dan "Flow Diagram Editor & Export Diagram".
- Contoh representasi edge: ``- ${a} —${label||"relasi"}→ ${t}``.

**Langkah 4 — PRD otomatis, 7 bagian** (template asli):

1. `## 1. Ringkasan`
2. `## 2. Target Pengguna`
3. `## 3. Fitur Utama` (diambil dari node `module`)
4. `## 4. Relasi Fitur` (diambil dari edge)
5. `## 5. Data Model (konsep)` (diambil dari node `entity`)
6. `## 6. Infrastruktur & Integrasi` (frontend/backend/database/deploy + `q4`)
7. `## 7. List Tugas` — checklist: Setup project & repository → Implementasi data model →
   `Implementasi <fitur>` per module → Testing & deploy awal.

Default arsitektur bila dipilih AI: *"rekomendasi: fullstack Next.js + PostgreSQL, deploy
Vercel"*. Debug flag: mode `ai` → arsitektur dipilih AI. ⚠️ Ini **pemilihan arsitektur oleh
AI**, masih perlu dibenturkan ke aturan xcode.

**Langkah 5 — Pilih skill.** Katalog dari `/api/v1/skills`, tiap item punya
`slug · name · description · requires`. Filter: `all` · `free` · `frontend` · `backend` ·
`quality`. Kuota: gratis 1, Pro 5, ProMax tanpa batas. Pesan UI:
> "Paket Gratis dapat memilih maksimal ${L} skill dasar. Upgrade ke Pro untuk membuka semua skill."

**Langkah 6 — Export per target agent** (tiga target nyata):

| id | folder skill | catatan |
|---|---|---|
| `generic` | `.agents/skills` | "Format standar yang kompatibel untuk semua AI Agents" |
| `claude` | `.claude/skills` | "Menyertakan CLAUDE.md tipis dengan import `@AGENTS.md`" |
| `opencode` | `.opencode/skills` | "Struktur folder bawaan untuk AI Agent OpenCode" |

**Langkah 7 — Isi ZIP** (dari fungsi `ev`, teks asli README):

- `AGENTS.md` dan `<project>-AGENTS.md` (isi PRD yang sama)
- `.agents/AGENTS.md`
- `.agents/skills/SKILL.md` — berisi:
  > `# Agent Rules & Guidelines: <Project>` · `## Standar Koding & Anti-Slop` ·
  > 1. Tulis kode modular, teruji, dan langsung ke inti logika.
  > 2. Hindari boilerplate yang tidak diperlukan.
  > 3. Pertahankan tipe data statis dan validasi input yang ketat.
- `.agents/flow/app-flow.md` + `.agents/flow/app-flow.png`
- `<project>-flow.png` (hanya bila ada PNG)
- `README.md` dengan instruksi: *"Salin folder `.agents/` atau file `AGENTS.md` ke root
  repository proyek kamu…"*

**Langkah 8 — Prompt pertama** (disalin ke clipboard, teks asli):
> "Baca file AGENTS.md, docs/prd.md, dan semua skills di folder .agents/skills/. Mari kita
> mulai membangun tahap 1 sesuai alur fitur yang ada."

⚠️ Inkonsistensi: prompt menyebut `docs/prd.md`, tetapi ZIP di atas **tidak membuat** file
itu — yang dibuat adalah `AGENTS.md`. Ini bukan masalah xcode, tapi bukti bahwa "paket siap
pakai" dotMD belum sepenuhnya konsisten.

**Langkah 9 — Revisi instan.** Tombol "Kirim Revisi" → POST `/api/v1/generate/revise`
dengan `{prd, instruction, model}`. UI: "Fitur instruksi revisi instan dengan AI hanya aktif
untuk pengguna [berbayar]". Prompt/skill admin bisa diubah lewat `/api/v1/admin/*`.

---

## 4. Keadaan Bab 27 sekarang (untuk perbandingan adil)

- **27.1** — Lapis 1 pipeline 13 skill berurutan; Lapis 2 pendukung 5; Lapis 3 otentik 4;
  alat produksi `/sentry`; Lapis 0 router `/materi-reference`. 23 skill aktif.
- **27.3** — 6 tahap: 1 Persiapan → 2 Discovery & Visualisasi → 3 Architect Pack →
  4 Handoff & Dry Run → 5 Build → 6 Verifikasi/Keamanan/Deploy → loop produksi.
- **Artefak:** `DOMAIN.MD`, `QUESTIONS.MD`, `DECISIONS.MD`, `STATE.MD`, `CONSTRAINTS.md`,
  `BLUEPRINT.MD`, `ACCEPTANCE.MD`, `HANDOFF-PROMPT.MD`, `DRYRUN-REPORT.MD`,
  `architecture.json`, `constraints.reviewed.json`, `activity.jsonl/html`.
- **Gate (27.4c):** Task Gate (DoD mesin lint+type+test per task), Bootstrap command,
  DSA Gate untuk hot path, cross-artifact check, dry-run → approve → build.
- **Bukti:** `/acceptance-runner` di fresh context; `/browser-skill` screenshot nyata;
  "bukan klaim" (AGENTS.MD §4).
- **Handoff (27.7):** checklist tutup/buka sesi; 27.7.4 menyebut penyalinan folder skill ke
  `.opencode/skills/ · .claude/skills/ · .agents/skills/` — tapi **tanpa pemetaan deterministik**.
- **27.8** jalur adopsi proyek existing; **27.9 + Bab 28** mode belajar.
- **Model:** agent DILARANG memilih model (`MODEL-POLICY.md`); override `/superdesign` di 27.4.

---

## 5. Perbandingan berdampingan

| Aspek | dotMD | Bab 27 xcode | Verdict |
|---|---|---|---|
| Tujuan | Generator paket dokumen proyek | Workflow ide → produksi + belajar | Beda kelas, bukan kalah/menang |
| Input ide | 1 prompt + 4 opsi klik | `/idea-clarifier` 4–6 pertanyaan Socratic + reflect back | xcode lebih dalam; dotMD lebih cepat |
| PRD | 7 bagian ringkas dari graf | User stories + API surface + data + NFR + metrik + out-of-scope + self-review | **PRD xcode lebih lengkap** |
| Graf fitur | `module/entity/integration` + edge berlabel → Mermaid, PRD, tugas | `/module-planner` dan `/entity-modeler` terpisah; `/birdview` memvisualkan **setelah** pack | **Celah nyata** (§6.1) |
| Data model | Node `entity` → `## 5. Data Model (konsep)` | `/entity-modeler` + `docs/DATA-MODEL` | xcode lebih rinci |
| Skill | Katalog server, 1/5/unlimited, `SKILL.md` generik | 23 skill kurasi + riset + atribusi, disinkronkan ke 11/4 lokasi | xcode jauh lebih kuat |
| Manifest proyek | `SKILLS.md` + `SKILL.md` di `.agents/skills/` | Tidak ada daftar skill aktif per proyek | **Celah** (§6.2) |
| Prompt pertama | "Salin Prompt Pertama" ke clipboard | `HANDOFF-PROMPT.MD` baru di Tahap 4, per sprint | **Celah** (§6.2) |
| Export per agent | 3 target eksplisit | 27.7.4: "mis." 3 folder, bukan aturan | **Celah kecil** (§6.2) |
| Revisi PRD pra-build | "Kirim Revisi" + instruksi | 27.6 mengatur revisi **fitur saat development**, bukan PRD pra-build | **Celah** (§6.3) |
| Gate eksekusi | Tidak ada | Task Gate + DSA Gate + Bootstrap + dry-run approve | xcode menang telak |
| Bukti & acceptance | Tidak ada | Fresh context + screenshot + output test | xcode menang telak |
| Security/deploy | Tidak ada | `/security-dependency-auditor` + `/deploy-production-gate` | xcode menang telak |
| Monitoring | Tidak ada | Sentry + observability + loop insiden | xcode menang telak |
| Mode belajar | Tidak ada | 27.9 + Bab 28 + pedagogi riset | xcode menang telak |
| Model | UI "Konfigurasi AI Provider & Model", AI memilih arsitektur | DILARANG memilih model | **Konflik — jangan diadopsi** |
| Biaya | Gratis / Rp29.900 / Rp99.900 per bulan | Skill lokal, gratis (biaya infra opsional) | Keputusan xcode, bukan celah Bab 27 |

---

## 6. Yang perlu ditambal — prioritas

### P1.1 — Satu graf fitur sebagai sumber tunggal Sebelum PRD

Tambahkan di **Tahap 2/3** (sebelum langkah 8 `/prd-generator`) satu artefak graf:
node `module` · `entity` · `integration`, edge berlabel, lalu **PRD, daftar tugas, dan
blok Mermaid diambil dari graf itu**. Sekarang xcode membuat modul (3.4), data (3.3), dan
peta (3.5–4) terpisah; `cross-artifact check` baru memeriksa keselarasan di akhir.

- **Kenapa ini celah:** dotMD membuktikan satu graf cukup untuk 4 bagian PRD sekaligus;
  di Bab 27 hubungan itu hanya diperiksa, tidak di-*generate*.
- **Batas:** jangan menggantikan `/entity-modeler` atau `/module-planner`. Graf dipakai
  untuk **konsistensi**, detail tetap di skill pemiliknya.
- **Bukti:** chunk `050e9whykkds6.js` (template PRD), `21reqaaz-n1-0.js` (Mermaid injection).

### P1.2 — Paket proyek: prompt pertama + `SKILLS.md` + pemetaan agent

Tambahkan ke **Tahap 1** (scaffolder) atau **Tahap 3** (sprint-planner) tiga artefak ringan:

1. `SKILLS.md` — daftar skill yang **aktif untuk proyek ini** (bukan daftar global 23).
2. Satu baris **prompt pertama proyek** yang disalin ke chat builder, misalnya:
   "Baca AGENTS.MD, STATE.MD, DECISIONS.MD, SKILLS.MD, lalu planning/sprints/sprint-001/HANDOFF-PROMPT.MD."
3. Tabel pemetaan target agent yang deterministik: `.agents/skills` · `.claude/skills`
   (+ `CLAUDE.md` berisi `@AGENTS.MD`) · `.opencode/skills` — menggantikan kata "mis."
   di 27.7.4.

- **Kenapa ini celah:** Bab 27 punya `HANDOFF-PROMPT.MD` **per sprint**, tapi tidak ada
  prompt pembuka **per proyek**; 27.7.4 juga belum deterministik.
- **Batas:** jangan duplikasi `SINKRONISASI-SKILL.md` (itu level sistem, ini level proyek).

### P2.3 — Jalur cepat 4 pertanyaan untuk ide sederhana

Di `/idea-clarifier`, sediakan mode opsional "4 pertanyaan pilihan ganda" seperti `q1`–`q4`
dotMD, **tanpa menghapus** interview Socratic 4–6 pertanyaan untuk proyek kompleks.
Ini mempercepat proyek kecil tanpa menurunkan standar proyek besar.

### P2.4 — Revisi PRD pra-build dengan artefak dan approval

Sebelum sprint disusun, revisi PRD boleh dilakukan lewat satu instruksi tertulis, lalu
**diff ditunjukkan dan disetujui**. Sekarang 27.6 mengatur revisi *fitur saat development*;
tidak ada jalur resmi untuk "PRD salah, tapi belum mulai build".
Selaras dengan AGENTS.MD §4: "DILARANG mengubah requirements tanpa persetujuan".

### P3.5 — Mind map/task visualization (opsional)

"Generate Mind Map & Tasks" dotMD tumpang tindih dengan `/birdview` + `/sprint-planner`.
**Jangan tambahkan skill baru**; kalau dipakai, cukup satu render dari graf di P1.1.

---

## 7. Yang sudah lebih baik di Bab 27 — jangan dikurangi

- Acceptance di **fresh context** + bukti browser + output test (dotMD tidak punya).
- Task Gate, DSA Gate, Bootstrap, cross-artifact check, dry-run → approve → build.
- Security audit, deploy gate, rollback plan, Sentry + loop insiden pasca-rilis.
- Jalur adopsi proyek existing (27.8) dan handoff antar agent (27.7).
- Mode belajar + dasar pedagogis (PRIMM, Parsons, tracing) — dotMD tidak punya.
- Kebijakan model: agent tidak memilih model.
- PRD xcode lebih dalam daripada PRD 7-bagian dotMD.

---

## 8. Konflik, risiko, dan hal yang sengaja TIDAK disarankan

1. **Model & arsitektur dipilih AI** di dotMD. Bab 27: `MODEL-POLICY.md` melarang agent
   memilih model; stack diputuskan `/tech-stack-advisor` + ADR di `DECISIONS.MD`.
   → **Jangan impor** "dipilih AI" sebagai aturan.
2. **Biaya berlangganan.** Rp29.900 / Rp99.900 per bulan dengan promo countdown. Ini
   keputusan uang nyata xcode, bukan celah dokumen.
3. **Data ke pihak ketiga.** PRD/feature map dikirim ke `dotmd-be.onrender.com`. Repo xcode
   memuat kunci nyata (MEMORY.md §7) — jangan mengirim konteks repo ke sana.
4. **Klaim "kompatibel semua AI tool"** tidak sesuai target ekspor (3 target).
5. **Inkonsistensi internal dotMD:** prompt pertama menyebut `docs/prd.md`, ZIP tidak
   membuat file itu. Jangan dijadikan contoh "paket siap pakai" tanpa verifikasi.
6. **`/templates` belum tersedia**, angka pengguna tidak diverifikasi, issue stabilitas
   backend tidak bisa dinilai dari situs publik.

---

## 9. Rencana kalau xcode menyetujui

**MULAI:** xcode memilih mana dari §6 yang masuk Bab 27 (boleh cuma satu).

**SELESAI** — kriteria yang bisa diperiksa:
1. Bab 27 menyebut nomor bagian baru (mis. 27.3 langkah 7b / 27.4d) **dan** aturannya
   masuk ke `SKILL.md` pemiliknya (bukan cuma di dokumen — preseden kegagalan mode DRY RUN).
2. `python tools/sync-skill-workflow.py --check` tetap
   `OK: 23 skill workflow, 246 pasangan skill×lokasi identik.` bila skill diubah.
3. Contoh artefak nyata (graf + `SKILLS.md` + prompt pertama) dibuat di **satu proyek uji**,
   bukan di repo materi.
4. Tidak ada perubahan pada `MODEL-POLICY.md`, harga, atau 23 daftar skill tanpa
   keputusan terpisah.

**Belum saya lakukan:** mendaftar akun dotMD (tidak perlu untuk alur ini).

---

## 10. Sumber

- `https://www.dotmd.id/` — teks homepage, daftar agent, metrik marketing.
- `https://www.dotmd.id/sitemap.xml` — 4 URL.
- `https://www.dotmd.id/robots.txt` — path tertutup + sitemap.
- `https://www.dotmd.id/upgrade` — paket & harga (29 Nov 2026).
- `https://www.dotmd.id/templates` — status "segera hadir".
- Aset Next.js resmi: `/_next/static/immutable/chunks/050e9whykkds6.js` (template PRD +
  pertanyaan `q1`–`q4`), `21reqaaz-n1-0.js` (ZIP, target agent, prompt pertama, revisi),
  `21_a3s7gokhjf.js` (validasi prompt, UI generator), `19uoxvy9c6fix.js` (ilustrasi alur).
- `architecture-planner/MATERI-PECAHAN/27-Panduan-EndToEnd-Semua-Skill.md` §27.1–27.9.
- `~/.agents/skills/{prd-generator,idea-clarifier,scaffolder}/SKILL.md`.

---

## 11. Hasil implementasi P1–P3 — 29 November 2026

**MULAI:** xcode menyetujui "implementasi P1 s/d P3 hingga tuntas … tampil di semua AI agent
termasuk skill global".

**SELESAI** — bukti yang bisa diperiksa:

| Poin | Perubahan nyata | Bukti |
|---|---|---|
| P1.1 / P3.5 | `prd-generator`: `docs/FEATURE-MAP.MD` (node `module`/`entity`/`integration` + edge berlabel) → PRD, Rencana Tugas Awal, Mermaid dari graf yang sama | 6 bagian baru + 5 item checklist + 2 false positive |
| P1.2 | `scaffolder`: `SKILLS.MD`, `FIRST-PROMPT.MD`, `.agents/skills`, `.claude/skills`, `.opencode/skills`, pemetaan deterministik | `SKILL.md` + `references/scaffold-structure.md` berubah |
| P2.3 | `idea-clarifier`: mode cepat 4 opsi; jawaban `Generate` = ASUMSI | `Step 1b` + 3 item checklist + 2 false positive |
| P2.4 | `prd-generator` + Bab 27.5c: diff → persetujuan → `DECISIONS.MD` | bagian "Revisi PRD pra-build" |
| Bab 27 | 27.2, 27.3 (2b/4b/7b), 27.5c, 27.7.4, changelog | 8 penyuntingan tepat |

**Verifikasi:**

- `python tools/sync-skill-workflow.py` → backup
  `_backup/sync-skills-20261129-081802/` (246 folder), 208 pasangan disalin, 23 junction,
  `OK: 23 skill workflow, 246 pasangan skill×lokasi identik.`
- `python tools/sync-skill-workflow.py --check` → sama, 0 masalah.
- Cek fisik 3 skill × **11 lokasi** (termasuk `~/skills` **global** dan junction agy):
  `SKILL.md` identik semua; `references/scaffold-structure.md` identik di 11 lokasi. **Gagal 0.**
- Uji fungsional 12 kasus (template scaffold tidak kosong, `SKILLS.MD` bukan 23 global,
  prompt pembuka benar, Mermaid PRD = Mermaid map, tugas mencakup entity+module+testing,
  revisi butuh approval, tidak ada `--model`): **Gagal 0**.
- `superdesign` tetap di **4 agent** sesuai keputusan lama; tidak ikut diperlebar.

**Jebakan yang ditemukan dan diperbaiki:** `scaffolder` sumbernya ada di **repo**
`skills/scaffolder/`, bukan `~/.agents/skills/scaffolder/`. Suntingan awal di home kena
timpa sync. Aturan: cek `src_of()` di `tools/sync-skill-workflow.py` dulu — repo `skills/`
didahulukan, home hanya dipakai kalau skill tidak ada di repo (`prd-generator`,
`idea-clarifier`). Setelah dipindahkan ke sumber benar + sinkron ulang, verifikasi bersih.

**Tidak berubah:** daftar 23 skill, `MODEL-POLICY.md`, sebaran 4-agent `superdesign`,
dan akun dotMD (tidak dibuat). Semua berkas masih **belum di-commit**.
