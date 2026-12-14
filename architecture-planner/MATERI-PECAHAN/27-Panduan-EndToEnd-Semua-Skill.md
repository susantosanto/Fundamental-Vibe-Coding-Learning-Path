# PANDUAN END-TO-END: Semua Skill dari Ide sampai Aplikasi Siap Production

> **💬 Bayangkan ini:** Bab 25 memetakan 12 skill utama, Bab 26 memberi dasar risetnya, dan folder skill Anda kini berisi pipeline lengkap plus router anti-halusinasi (`materi-reference`). Bab ini adalah **buku panduan operasionalnya**: ritel persis dari ide pertama sampai aplikasi ter-deploy dan dipantau — termasuk **di mana dan kapan** memakai 6 skill pendukung (**superdesign**, **proses-desain**, **birdview**, **taste**, **impeccable**, **browser-skill** — sejak 13 Nov 2026 `/pen-design` & `/stitch-design` **NONAKTIF**, lihat 27.4), 14 skill otentik pihak ketiga (**8 `better-*`** + **2 `transitions-*`** untuk review UI & motion, plus **observability-and-instrumentation**, **debugging-and-error-recovery**, **systematic-debugging**, **constraint-driven-development**), dan 1 **alat produksi** (**Sentry** — logging error + MCP untuk agent, → Bab 29). Membawa **proyek existing** yang belum pernah memakai workflow ini? → mulai dari jalur adopsi di 27.8.

---

## 27.1 Dua Lapis Skill: Pipeline Utama + Lapis Pendukung

```
LAPIS 1 — PIPELINE UTAMA (13 skill, berurutan, punya pemilik tahap)
═══════════════════════════════════════════════════════════════════
/scaffolder → /idea-clarifier → /prd-generator → /tech-stack-advisor
→ /entity-modeler → /module-planner → /sprint-planner
→ /ai-coding-coach (dry run → build)
→ /acceptance-runner → /security-dependency-auditor
→ /deploy-production-gate → /state-keeper ♻️ per sprint

LAPIS 2 — LAPIS PENDUKUNG (6 skill, dipanggil DI DALAM tahap tertentu)
═══════════════════════════════════════════════════════════════════
/proses-desain → PROSEDUR desain 5 langkah + 2 gerbang berhenti (Tahap 2
                 sebelum mockup; redesign besar di Tahap 5). Bukan skill
                 desain baru: kanvasnya /superdesign, eksekusi kodenya
                 /ai-coding-coach. Aturan batin: 27.4 /proses-desain.
/superdesign   → SATU-SATUNYA skill mockup/desain aktif (Tahap 2-3,
                 dan redesign besar di Tahap 5). Canvas cloud + live
                 preview. Aturan batin: 27.4 /superdesign.
                 ⛔ NONAKTIF: /pen-design · /stitch-design — foldernya
                 tetap ada, tapi keluar dari daftar 34 skill workflow.
/birdview      → peta arsitektur + konfirmasi visual scope perubahan
                 (Tahap 3.5-4; dipanggil ulang di 27.6 Kasus B)
/taste         → arah desain anti-slop untuk halaman marketing (Tahap 5)
/impeccable    → kualitas UI semua permukaan + polish/harden (Tahap 5-6)
/browser-skill → bukti visual & verifikasi di browser nyata (Tahap 6)

LAPIS 3 — SKILL OTENTIK PIHAK KETIGA (14 skill, verbatim dari sumber asli,
TANPA modifikasi — atribusi di 27.4b)
═══════════════════════════════════════════════════════════════════
/observability-and-instrumentation → mata produksi: logging/metrics/
                                     tracing/alerting (addyosmani)
/debugging-and-error-recovery      → root-cause saat ada bug
                                     (addyosmani)
/systematic-debugging              → root-cause 4 fase (obra/
                                     superpowers)
/constraint-driven-development     → quality contract CONSTRAINTS.md +
                                     guard bar anti-turun (addyosmani)
/better-interface + 7 better-*     → review UI holistik READ-ONLY:
                                     a11y · layout · writing · typography ·
                                     colors · ui · motion (jakubkrehel, MIT)
/transitions-dev                   → implementasi motion CSS (36 transisi,
                                     token durasi/easing) (transitions.dev)
/transitions-polish                → tuning motion yang sudah ada ke
                                     motion token (transitions.dev)

ALAT PRODUKSI (bukan skill — layanan yang dipasang, dijelaskan di Bab 29)
═══════════════════════════════════════════════════════════════════
/sentry        → logging error produksi: dashboard + alert + MCP untuk
                 agent. Wadah untuk /observability-and-instrumentation.
                 Tahap 5 (instrumentasi) · Tahap 6 (gate) · pasca-rilis.

LAPIS 0 — ROUTER (selalu aktif)
═══════════════════════════════════════════════════════════════════
/materi-reference → WAJIB dikonsultasi setiap skill sebelum bertindak:
                    baca bab sumbernya, kutip verbatim, sitasi (Bab X.Y)
```

**Aturan komposisi:** lapis pendukung TIDAK menggantikan pipeline. Mereka tidak punya tahap sendiri — mereka masuk ke tahap pipeline yang sudah ada (detail di 27.4).

---

## 27.2 Tabel "Di Mana dan Kapan" Semua Skill

| Skill | Tahap | Dipakai kapan | TIDAK dipakai kapan |
|---|---|---|---|
| `/materi-reference` | SEMUA | Sebelum langkah penting skill mana pun — baca bab sumber dulu | — (selalu aktif) |
| `/scaffolder` | Tahap 1 | Proyek baru, sekali jalan; bikin `SKILLS.MD` + `FIRST-PROMPT.MD` + 3 folder skill (P1.2); proyek existing → MODE ADOPS (27.8) | — |
| `/idea-clarifier` | Tahap 2 | Ide masih mentah/ambigu. Mode cepat 4 opsi **hanya** kalau diminta (langkah 4b) | Requirement sudah jelas & teruji |
| `/proses-desain` ⭐ | Tahap 2 (langkah 4c, **sebelum** mockup) + redesign besar Tahap 5 | Saat yang harus diputuskan adalah **struktur** UI, bukan warna: kunci masalah + JTBD (**GERBANG 1**, wajib dikonfirmasi) → audit layar nyata + codebase ke kanvas `01 · Keadaan Sekarang` → benchmark konvensi ke `02 · Pembanding` → arah berbeda + tabel trade-off (**GERBANG 2**) → design system + daftar celah. Wajib bila permukaan muncul di >1 tempat atau aplikasi sudah berjalan | Perbaikan piksel/token (langsung perbaiki); brief belum ada (jalankan `/idea-clarifier` dulu); backend-only; menulis kode (itu `/ai-coding-coach`); peta arsitektur (itu `/birdview`) |
| `/superdesign` ⭐ | Tahap 2–3 + redesign Tahap 5 | **Satu-satunya** jalur mockup aktif — dan **kanvas** yang dipakai `/proses-desain`. Butuh MELIHAT UI sebelum setuju → agent baca kode, tulis design system, kirim ke canvas cloud, serahkan tautan `canvas:`/`preview:`. Output = draf HTML di canvas + `.superdesign/design-system.md` | Aplikasi tanpa UI; perubahan kecil (edit langsung); tanpa akun/login/internet |
| ⛔ `/pen-design` · `/stitch-design` | — | **NONAKTIF sejak 13 Nov 2026** (keputusan xcode). Folder tetap ada di disk, tapi dikeluarkan dari `SKILLS` di `tools/sync-skill-workflow.py` → tidak lagi disinkronkan/diverifikasi | Jangan dipakai di alur baru; riwayatnya ada di changelog bawah dan 27.4 |
| `/birdview` ⭐ | Tahap 3.5–4 + 27.6 Kasus B | Setelah pack selesai (langkah 12b): module map + CONSTRAINTS.md → peta arsitektur HTML ("architect pack visual"); saat DRY RUN (langkah 15b): scope perubahan builder tampil DI PETA → konfirmasi scope lebih awal sebelum MODE BUILD; revisi fitur: comparison view scope vs arsitektur penuh | Skrip sekali pakai / throwaway; bug kecil tanpa module map (27.6.4); BUKAN pengganti acceptance-runner (fresh context) maupun browser-skill (bukti UI) |
| `/prd-generator` | Tahap 3.1 | Setelah brief disetujui; **`docs/FEATURE-MAP.MD` dulu** → PRD + tugas + Mermaid dari graf yang sama (langkah 7b). Revisi pra-build: 27.5c | Tanpa feature map; build sudah jalan (pakai 27.6) |
| `/tech-stack-advisor` | Tahap 3.2 | Setelah PRD; catat ADR ke DECISIONS.MD | Stack sudah terkunci proyek existing |
| `/entity-modeler` | Tahap 3.3 | Setelah stack | Sprint tanpa perubahan data |
| `/module-planner` | Tahap 3.4 | Setelah model data | — |
| `/constraint-driven-development` 📦 | Tahap 3.4b | Setelah module-planner (batas modul & stack sudah terkunci): interview 4 pertanyaan dengan default → CONSTRAINTS.md (Floor + dimensi berangka + command nyata di kolom "Checked by") → gate siap dirujuk ACCEPTANCE. Ulang saat dimensi kualitas berubah atau saat adopsi 27.8 | Skrip sekali pakai, prototipe throwaway, proyek yang sudah punya CONSTRAINTS.md (baca, jangan timpa) |
| `/sprint-planner` | Tahap 3.5 + loop | Rakit pack 4 dokumen (BLUEPRINT: DoD mesin per task; ACCEPTANCE: Task Gate; HANDOFF-PROMPT: blok bootstrap — 27.4c); ulang tiap sprint baru | Bug sekecil typo (langsung fix, catat STATE.MD) |
| `/state-keeper` | Setiap penutup tahap | Sprint selesai, keputusan baru, risiko/pertanyaan baru | — |
| `/ai-coding-coach` | Tahap 4–5 | MODE DRY RUN dulu (bootstrap → rencana → tulis DRYRUN-REPORT.MD → TUNGGU approve) → MODE BUILD; task COMPLETE hanya bila command DoD hijau + output ditempel (27.4c) | Tanpa architect pack (dilarang AGENTS.MD) |
| `/taste` ⭐ | Tahap 5 (UI build) | Halaman **marketing-facing**: landing page, portfolio, redesign, halaman publik. Agent membaca brief → keluarkan satu baris "Design Read" → set 3 dial (VARIANCE/MOTION/DENSITY) → tulis UI yang tidak terlihat template | **Dashboard, data table, product UI multi-step** (di luar scope-nya — di sana pakai `/impeccable` mode Operate) |
| `/impeccable` ⭐ | Tahap 5–6 | **Semua permukaan UI**: product UI, dashboard, form, settings, empty state. Perintah kunci: `shape` (rencana UX), `critique` (review heuristik), `audit` (a11y/perf/responsive), `polish` (final pass), `harden` (error state, i18n, edge case), `adapt` (multi-device), `live` (varian visual di browser) | Backend-only / non-UI |
| `/acceptance-runner` | Tahap 6a | Builder lapor "selesai" — fresh context, jalankan ACCEPTANCE.MD | Review gaya/penyusunan (bukan correctness) |
| `/browser-skill` ⭐ | Tahap 6a, 6c, Discovery | Butuh **bukti dari browser nyata**: screenshot halaman sebagai bukti acceptance, regresi UI setelah PR, validasi halaman live pasca-deploy (`/health`, halaman utama), ambil data dari web untuk Discovery. Siklus wajib: `bsk session start` → observe-act-observe → `bsk session stop` | Tugas tanpa browser; mengekstrak kredensial/cookie (dilarang) |
| `/security-dependency-auditor` | Tahap 6b | Setelah acceptance PASS; wajib ulang jika dependensi berubah | — |
| `/deploy-production-gate` | Sprint akhir | Checklist P1 berbukti → GO/NO-GO | Deploy "sekalian coba-coba" tanpa gate |
| `/constitution` | Awal proyek (opsional tapi disarankan) | Tetapkan aturan proyek + standar keamanan sekali di awal | — |
| `/observability-and-instrumentation` 📦 | Tahap 5 (bersama build) + saat butuh bukti produksi | Fitur punya retry/queue/external call → instrumentasi DIBERSAMA build: 2-4 pertanyaan on-call dulu, log structured + requestId, RED metrics, OTel tracing, alert symptom-based + runbook | Diagnosis bug yang sedang terjadi (itu ranah debugging) |
| `/sentry` 🛠️ | Tahap 5 + Tahap 6 + pasca-rilis | **Alat**, bukan skill. Logging error produksi: dashboard, alert, session replay, dan **MCP** supaya agent bisa membaca error sendiri. Gratis (paket Developer: 5k error/bln). Langkah pemasangan + integrasi MCP: **Bab 29** | Proyek lokal/sekali pakai yang tidak dipakai orang lain; prototipe throwaway |
| `/debugging-and-error-recovery` 📦 | Saat bug/error muncul | Tests gagal, build rusak, "kemarin jalan sekarang error" → root-cause sistematis, BUKAN tebakan | langsung patch tanpa akar masalah |
| `/systematic-debugging` 📦 | Saat bug/error muncul (alternatif/pasangan) | 4 fase root-cause: akar masalah → pola → hipotesis minimal → implement, dengan bukti per fase | — |
| `/better-interface` 📦 | Tahap 6a (sebelum acceptance) — permukaan UI | Review UI holistik **read-only** berbasis bukti: `path:line` + severity HIGH/MEDIUM/LOW + 13 *escalation trigger* + verdict. Merutekan ke 7 domain `better-*`: `better-accessibility` · `better-layout` · `better-writing` · `better-typography` · `better-colors` · `better-ui` · `better-motion` | Mengubah kode (itu `/impeccable` polish/harden atau `/ai-coding-coach`); backend-only; tanpa 7 skill `better-*` (domain ditandai `Not reviewed`) |
| `/transitions-dev` 📦 | Tahap 5 (build UI + motion) | Implementasi transisi CSS siap pakai: 36 transisi (`t-*`), token durasi/easing, guard `prefers-reduced-motion`; perintah `transitions reveal/review/apply/refine` | Halaman tanpa UI; minta "polish timing" saja (itu `/transitions-polish`); motion library eksternal |
| `/transitions-polish` 📦 | Tahap 5–6 (setelah UI beranimasi ada) | Tuning motion yang sudah ada ke skala token: durasi · jarak · skala · blur · easing + aturan open/close, hover in/out, stagger, delay. `transitions review` (lapor) → `transitions polish` (terapkan) | Menambah transisi baru (itu `/transitions-dev`); proyek tanpa motion |

📦 = skill otentik pihak ketiga (verbatim dari repo sumber, atribusi di 27.4b).

⭐ = fokus bab ini (lapis pendukung).

🛠️ = **alat** (layanan pihak ketiga, bukan skill) — cara pakainya di Bab 29.

⛔ = **NONAKTIF** (tidak dipakai di alur baru, file tidak dihapus).

---

## 27.3 Ritel Lengkap: Ide → Production

### TAHAP 1 — Persiapan

```
1. /materi-reference      → baca Bab 06 + 07 (struktur & template file)
2. /scaffolder            → "Buatkan scaffold proyek [NAMA], jenis app [X],
                             builder [Claude Code/Codex/...]"
                             → folder + semua file template siap
2b. PAKET PROYEK (P1.2)   → /scaffolder juga membuat:
                             SKILLS.MD       = skill aktif PROYEK INI (bukan 23 global)
                             FIRST-PROMPT.MD = prompt pembuka chat builder
                             .agents/skills/ · .claude/skills/ · .opencode/skills/
                           ⚠️ Claude: CLAUDE.md tipis berisi @AGENTS.md
                           ⚠️ Jangan salin 34 skill global ke proyek — itu urusan
                              SINKRONISASI-SKILL.md (level sistem)
3. /constitution          → (disarankan) aturan proyek + standar keamanan

   ⚠️ Proyek EXISTING (kode sudah ada, belum pernah pakai workflow)?
   → JANGAN mulai dari /scaffolder proyek baru. Ikuti jalur adopsi
     di 27.8: scaffolder MODE ADOPS + backfill folder + baseline.
```

### TAHAP 2 — Discovery & Visualisasi

```
4. /idea-clarifier        → interview terpandu → problem brief
                             → isi DOMAIN.MD + QUESTIONS.MD
4b. MODE CEPAT (P2.3)     → HANYA kalau xcode minta cepat / ide sudah jelas:
                             4 pertanyaan tertutup (pengguna · fitur v1 · deploy ·
                             integrasi). Jawaban "Generate" ditulis sebagai ASUMSI,
                             bukan keputusan. Tetap lewat reflect back + brief.
                             Proyek uang nyata / multi-user / data sensitif →
                             interview penuh, jangan pakai mode cepat.
4c. /proses-desain ⭐     → PROSEDUR sebelum mockup (aturan batin: 27.4):
                             1) kunci masalah + JTBD → 🔴 GERBANG 1: tampilkan
                                Problem Brief 5 baris, TUNGGU konfirmasi.
                                Mode cepat (4b) TIDAK boleh melewati gerbang ini
                                — ASUMSI ≠ izin melompat.
                             2) audit layar nyata + codebase → taruh di kanvas
                                `01 · Keadaan Sekarang` (semua permukaan: kartu,
                                modal, panel, setting, empty/error state)
                             3) benchmark konvensi aplikasi lain →
                                `02 · Pembanding` + 3–5 kesimpulan struktural
                             4) arah yang beda STRUKTUR + tabel trade-off
                                → 🔴 GERBANG 2: TUNGGU xcode memilih arah.
                                Jumlah arah = keputusan xcode (tiap variasi
                                /superdesign = kredit).
                             5) petakan design system nyata → catat CELAH →
                                serahkan; eksekusi kode tetap di Tahap 5
                             ⚠️ Butuh problem brief dari langkah 4. Belum ada →
                                jalankan /idea-clarifier dulu; JANGAN wawancara
                                ulang dari nol.
                             ⚡ Perbaikan piksel/token (1px, warna salah) →
                                lewati prosedur ini, langsung perbaiki.
5. Mockup /superdesign ⭐ → SAAT INI: user butuh melihat, belum membaca.
                             Kanvas tempat artefak langkah 4c diletakkan.
                             TIDAK ADA lagi pilihan A/B — cuma /superdesign.
                             TANYA DULU: "Mau desain apa?" (satu pertanyaan
                             terbuka, jangan usulkan opsi). Lalu tanya:
                             "Desain di canvas ATAU langsung implementasi UI?"
                             → preflight CLI → login → init → design system
                             → create-project → iterate-design-draft
                             → serahkan tautan canvas:/preview: (27.4)
                             ⚠️ Tidak mengirim --model (MODEL-POLICY.md).
                             ⚠️ Tiap variasi = kredit; jumlahnya xcode yang
                             tentukan, bukan agent.
6. User setuju mockup     → tautan draf + ringkasan arah desain jadi
                             LAMPIRAN wajib BLUEPRINT (audit trail).
                             🔴 Draf canvas = SPESIFIKASI, BUKAN kode.
                             `get-design --output` hanya untuk dibaca;
                             builder tetap yang menulis kode (§27.4).
7. /taste  ⭐ (read only)  → jika ada halaman marketing/landing: minta
                             "Design Read" satu baris sejak sekarang
                             ("Reading this as: ...") → catat di BLUEPRINT
                             agar arah desain terkunci sejak Tahap 3
7b. FEATURE MAP (P1.1)    → /prd-generator bikin docs/FEATURE-MAP.MD LEBIH DULU:
                             node module · entity · integration + edge berlabel
                             → PRD (user story/API/data/tugas) DITURUNKAN dari
                               graf itu; blok Mermaid di PRD = mind map yang SAMA
                             (P3.5 — TANPA skill baru). Node orphan → alasan.
                             🔴 Dilarang mengarang node; ragu → satu pertanyaan.
```

**Mengapa mockup di Tahap 2?** Menyetujui gambar 10x lebih murah daripada memperbaiki kode (OpenSpec: *review specs, not code*). Mockup = spesifikasi visual termurah.

### TAHAP 3 — Architect Pack

```
8.  /prd-generator        → PRD (apa & mengapa)
9.  /tech-stack-advisor   → stack + ADR → DECISIONS.MD
10. /entity-modeler       → model data (+ keputusan storage)
11. /module-planner       → arsitektur + daftar file
11b. /constraint-driven-development 📦 → interview 4 pertanyaan
                             (default tersedia — "tidak tahu" tetap sah)
                             → CONSTRAINTS.md di root proyek: Floor
                             selalu-enforced + dimensi berangka dengan
                             command nyata ("Checked by") + ratchet
                             → gate kualitas siap dirujuk ACCEPTANCE
                             (detail & atribusi: 27.4b)
12. /sprint-planner       → rencana sprint 1..N + pack sprint-001:
                             REQUIREMENTS / BLUEPRINT (+ mockup terpilih
                             + Design Read + DoD mesin per task: command
                             lint+type+test — 27.4c) / ACCEPTANCE (Given-
                             When-Then + command persis + Task Gate) /
                             HANDOFF-PROMPT (+ blok perintah bootstrap)
                             → cross-artifact check WAJIB
12b. /birdview ⭐         → SAAT INI: konversi hasil perencanaan jadi PETA:
                             module map + dependency graph →
                             architecture.json; CONSTRAINTS.md →
                             constraints.reviewed.json → render peta HTML
                             → peta = "architect pack visual": user MELIHAT
                             modul, aturan, dan keterkaitannya sebelum
                             build (paralel /superdesign di Tahap 2, tapi
                             untuk arsitektur — bukan mockup UI)
13. /state-keeper         → catat: perencanaan selesai
```

### TAHAP 4 — Handoff & Dry Run

```
14. Buka builder tool di folder proyek (chat BARU — Bab 14.3)
15. /ai-coding-coach MODE DRY RUN → jalankan dulu blok bootstrap dari
    HANDOFF-PROMPT (init script / dev-server + sanity check — 27.4c)
    → baca pack + AGENTS.MD + STATE.MD
    → laporkan rencana → tulis planning/sprints/sprint-XXX/
    DRYRUN-REPORT.MD → TUNGGU approve
15b. /birdview ⭐         → builder deklarasikan scope perubahan ke
    activity.jsonl → render activity.html: modul/file yang akan
    disentuh tampil DI PETA → user cek cakupan sebelum approve
    (birdview MENAMPILKAN rencana; keputusan tetap lewat chat —
    konfirmasi di peta BUKAN write lock)
16. User review dry run → ubah poin yang salah ATAU "Approved"
    (review PETA birdview + DRYRUN-REPORT.MD berdampingan)
    → /ai-coding-coach MODE BUILD (resmi didefinisikan di SKILL.md
    sejak 18 Sep 2026 — sebelumnya mode hanya hidup di dokumen ini;
    menyimpang dari report yang di-approve = STOP + re-approve)
```

### TAHAP 5 — Build (sinergi dengan lapis pendukung)

```
17. /ai-coding-coach MODE BUILD → kode + test per task BLUEPRINT

18. SAAT MEMBANGUN UI ⭐ — pilih skill desain sesuai JENIS permukaan:
    ┌────────────────────────────────────────────────────────────┐
    │ Landing page / portfolio / halaman publik → /taste          │
    │   (design read → 3 dial → anti-slop, bukan AI-purple)       │
    │ Dashboard / product UI / form / settings → /impeccable      │
    │   mode Operate (scanability & konsistensi > ekspresi)       │
    │ Docs / artikel                              → /impeccable   │
    │   mode Read (struktur untuk pemahaman)                      │
    └────────────────────────────────────────────────────────────┘
    ⚠️ Redesign BESAR (bukan perbaikan kecil) → /proses-desain DULU
       (GERBANG 1 + audit + benchmark + GERBANG 2), lalu /superdesign.
       Cuma /superdesign yang punya canvas.
    Alur impeccable per permukaan: shape (rencana) → build bersama
    coach → critique (review heuristik) → polish → harden.

19. Selama build: screenshot bukti antara (lihat Tahap 6a untuk
    browser-skill) — builder melaporkan BUKTI, bukan klaim.

19b. /observability-and-instrumentation + /sentry 🛠️
    → instrumentasi DIBERSAMA build, bukan sesudah deploy.
      - structured log + requestId (hubungkan Sentry ↔ log server)
      - Sentry: SDK dipasang, DSN di .env, release tag = commit hash
      - ⚠️ Buktikan error tes MASUK dashboard, lalu hapus
    → langkah lengkap: Bab 29 (Langkah 4-6)
    → Fitur tanpa telemetri (retry/queue/external call) = RED FLAG dry run

19c. /transitions-dev 📦 — SAAT MEMBANGUN UI BERMOTION
    → tombol/modal/dropdown/tab/toast/skeleton/badge/checkmark → pilih
      transisi dari Quick reference → tempel CSS + hook HTML + JS
    → WAJIB pertahankan blok @media (prefers-reduced-motion: reduce)
    → tuning timing/easing yang sudah ada → /transitions-polish 📦
      (transitions review → transitions polish; jangan ubah tanpa konfirmasi)

19d. /better-interface 📦 — REVIEW UI SEBELUM ACCEPTANCE (read-only)
    → 8 skill better-*: better-interface merutekan ke 7 domain berurutan
      (accessibility → layout → writing → typography → colors → ui → motion)
    → output: tabel temuan path:line + severity + verdict (review-format.md)
    → TIDAK mengubah kode; perbaikan lewat /ai-coding-coach → ulang review
    → ⚠️ tanpa 7 domain better-* → domain ditandai Not reviewed
```

### TAHAP 6 — Verifikasi, Keamanan, Deploy

```
20. /acceptance-runner (FRESH context) → jalankan ACCEPTANCE.MD
    ├─ Kriteria visual? → /browser-skill ⭐ ambil screenshot nyata
    │   bsk session start → navigate → observe → screenshot
    │   → bsk session stop  → screenshot jadi lampiran bukti
    ├─ PASS  → lanjut
    └─ FAIL/UNTESTED → rework builder (maks 5 putaran → manusia)
20b. /birdview ⭐          → verdict + daftar check yang benar-benar
    dijalankan → catat ke activity.jsonl → tampil di tab Verification
    peta birdview ("hanya hasil check tercatat yang berlaku")

21. /security-dependency-auditor → npm audit + secret scan
    + drift BLUEPRINT + Checklist P1 → CLEAN / temuan
    ⚠️ secret scan WAJIB memeriksa: DSN, SENTRY_ACCESS_TOKEN,
       dan .env tidak ter-commit

22. /deploy-production-gate → ci.yml + /health + Sentry + UptimeRobot
    + .env.example + rollback plan → centang P1 SATU PER SATU
    ├─ Bagian Sentry dari checklist P1 (Bab 29 §29.8):
    │   □ DSN produksi terpasang sebagai env var (bukan di kode)
    │   □ environment = production (bukan development)
    │   □ 🔴 error tes TERBUKTI masuk dashboard → lalu dihapus
    │   □ alert "error baru" aktif + runbook 3 baris ada
    │   □ session replay TIDAK aktif untuk semua orang
    Setelah deploy: /browser-skill ⭐ verifikasi ulang halaman LIVE
    (buka URL produksi, cek /health, screenshot) → bukti GO

23. /state-keeper → STATE/DECISIONS/RISKS/QUESTIONS + commit hash
    + "sprint baru = chat baru"
24. Masih ada sprint? → kembali ke langkah 12 ♻️
25. 🚀 PRODUCTION — dipantau Sentry + UptimeRobot
    → sejak titik ini, alert Sentry yang jadi pemicu loop insiden:
      alert masuk → agent BACA error via MCP Sentry (Bab 29 §29.6)
      → /debugging-and-error-recovery (akar masalah, BUKAN tebakan)
      → fix via /ai-coding-coach → /acceptance-runner
      → perbarui runbook 3 baris
    → cicilan kuota? pantau Stats → Usage (Bab 29 §29.5 Langkah 8)
```

---

## 27.4 Aturan Batin 6 Skill Pendukung (+ 1 Alat Produksi)

> ✅ **Satu skill desain aktif (13 Nov 2026).** `/superdesign` menggantikan
> `/pen-design` **dan** `/stitch-design`. Keduanya **NONAKTIF**: foldernya tetap
> ada di disk, tapi dikeluarkan dari `SKILLS` di `tools/sync-skill-workflow.py`
> (34 skill) dan TIDAK boleh dipanggil di alur baru. Tidak ada lagi "pilih A
> atau B". Yang tetap ditanyakan agent: **apa yang mau didesain** — bukan
> **skill mana**.
>
> 🛠️ Blok terakhir di bagian ini (`/sentry`) adalah **alat**, bukan skill — tapi
> aturannya ditulis dengan bentuk yang sama supaya gampang dirujuk.

### /proses-desain (prosedur desain — 2 gerbang berhenti)

> ➕ **11 Des 2026.** Skill ke-24 (Lapis 2). Diadaptasi dari `design-process`
> (`julianromli/ai-skills`, **tanpa berkas LICENSE** → ditulis ulang dalam Bahasa
> Indonesia, bukan salinan). Bukan skill desain baru: kanvas tetap `/superdesign`,
> kode tetap `/ai-coding-coach`.

```
KAPAN  : Tahap 2 langkah 4c SEBELUM mockup · redesign BESAR di Tahap 5.
         Saat yang harus diputuskan adalah STRUKTUR UI, bukan warna/piksel.
BUTUH  : problem brief dari /idea-clarifier + kanvas. Kanvas = /superdesign;
         kalau xcode menyebut tool lain secara eksplisit, ikuti itu dan
         catat satu baris kemampuan yang tidak ada. Tanpa login/internet →
         kanvas darurat HTML statis, dan KATAKAN itu kanvas darurat.
OUTPUT : 5 artefak — Problem Brief dikonfirmasi · audit keadaan hari ini ·
         benchmark bersumber · tabel trade-off + rekomendasi 2 kalimat ·
         daftar CELAH design system. Di kanvas bagian `01`–`04` + ringkasan
         di chat. Ringkasan chat saja tidak sah.
ATURAN : 🔴 GERBANG 1 TIDAK BOLEH DILEWATI — termasuk oleh mode cepat
         (langkah 4b). ASUMSI ≠ persetujuan. Tanpa konfirmasi eksplisit:
         tulis `GERBANG 1: TIDAK DIKONFIRMASI` lalu BERHENTI.
         🔴 GERBANG 2: jangan memoles atau menulis kode sebelum xcode
         memilih arah (atau campuran arah).
         🔴 Jumlah arah = keputusan xcode. Tiap variasi /superdesign = kredit.
         🔴 Draf kanvas = SPESIFIKASI. Eksekusi kode milik /ai-coding-coach.
         🔴 Jangan menimpa/memindahkan/menghapus frame, pages, atau token
         milik xcode. Bersih-bersih hanya untuk draf sendiri.
LARANG : Jangan dipakai untuk bug visual (1px, token salah) — langsung
         perbaiki; jangan mewawancarai ulang dari nol (baca brief yang ada);
         jangan menggambar arsitektur (itu /birdview); jangan memilih model
         atau mengirim opsi model (`MODEL-POLICY.md`).
BATAL  : Backend-only; satu permukaan tanpa keputusan struktur; perbaikan
         piksel; brief belum ada (jalankan /idea-clarifier dulu).
```

### /superdesign (Superdesign — skill + canvas cloud)

> ➕ **13 Nov 2026.** Menggantikan `/pen-design` **dan** `/stitch-design`.
> Riset: `riset-superdesign-skill.md`. Sumber: `github.com/superdesigndev/superdesign-skill`
> (MIT, plugin `0.6.0`) + `@superdesign/cli` `0.14.0` di registry npm.

```
KAPAN  : Tahap 2 (mockup pra-coding) · Tahap 5 saat redesign BESAR halaman
         existing · presentasi · poster/grafis · menyusun atau mengekstrak
         design system. Dipakai saat user butuh MELIHAT, belum membaca.
BUTUH  : folder skill `skills/superdesign/` (terpasang di freebuff, agy,
         opencode, WorkBuddy) + `npx --yes @superdesign/cli@latest`
         + `superdesign login` (OAuth browser, sekali) + internet.
OUTPUT : draf HTML di canvas cloud + `.superdesign/design-system.md`
         + `.superdesign/init/` (6 berkas) + `.superdesign/resume.json`.
         Tautan `canvas:` dan `preview:` DIBACA DARI OUTPUT CLI — jangan
         dirakit sendiri, karena id-nya dibuat server.
ATURAN : 🔴 Draf canvas = SPESIFIKASI, BUKAN kode. Builder tetap yang
         menulis kode; `get-design --output` hanya untuk dibaca.
         🔴 DILARANG menjalankan `list-models` atau mengirim `--model`.
         Pakai model yang sedang dipakai; kalau perlu ganti, xcode yang
         mengganti MANUAL (`MODEL-POLICY.md`). Draf memang di-generate
         server memakai default backend — agent tidak memilihnya.
         🔴 Setiap variasi `--mode branch` memakai KREDIT. Default 2;
         jumlahnya keputusan xcode. Gambar/video: quote dulu, jalankan
         `confirm-generation` HANYA setelah xcode menyetujui harga.
         🔴 Agent WAJIB tanya "mau desain apa?" (satu pertanyaan terbuka),
         lalu "desain di canvas ATAU langsung implementasi UI?".
LARANG : Jangan taruh di Tahap 3.5 (itu /birdview); jangan menimpa
         /impeccable mode Operate untuk perbaikan UI kecil.
BATAL  : Proyek tanpa UI; perubahan kecil (edit langsung); tanpa akun,
         tanpa login, tanpa internet; proyek berisi rahasia (konteks kode
         dikirim ke server pihak ketiga).
```

**Cara live preview bekerja — dijelaskan dari nol:**

```
Agent (opencode / agy / freebuff / WorkBuddy)
   │  menjalankan CLI
   ▼
server superdesign.dev ── buat draf HTML ──► CANVAS di browser xcode
                                              ▲
   output CLI:  canvas:  https://superdesign.dev/teams/<id>/projects/<id>
                preview: https://superdesign.dev/preview/draft/<id>
                                              │
   tambah ?live=1 pada URL canvas ───────────┘ draf muncul SAAT digenerate
```

- **BUKAN `localhost`.** Tidak ada server lokal yang jalan di komputer xcode.
  Yang "live" adalah halaman web milik Superdesign; `?live=1` membuat draf
  bermunculan tanpa refresh. `create-project` membuka browser otomatis.
- **Yang bisa disimpan lokal:** `get-design --draft-id <id> --output ./design.html`
  = ekspor HTML **statis**. Bisa dibuka di preview lokal, tapi tidak
  memperbarui diri dan bukan canvas.
- **Jalur tanpa kredit:** `import-design-draft` memasukkan HTML yang ditulis
  model xcode sendiri ke canvas. Bisa dipadukan dengan `/impeccable`.
- Belum login → skill tetap bisa DIBACA, tapi **tidak ada preview**. Jangan
  pernah mengklaim "live preview jalan" tanpa tautan nyata dari output CLI.

**Cara agent bertanya (Tahap 2):**

```
"Mau desain apa? (halaman, komponen, atau alur — sebutkan saja)"
   → tunggu jawaban; JANGAN usulkan daftar ide.
"Desain di canvas Superdesign, atau langsung implementasi UI?"
   → tunggu jawaban.
"Mau berapa variasi? (default 2; tiap variasi = kredit)"
   → tunggu angka dari xcode.
```
Tidak ada lagi pertanyaan "pakai skill desain yang mana" — cuma satu yang aktif.

### ⛔ NONAKTIF — `/pen-design` & `/stitch-design`

> Keputusan xcode 13 Nov 2026: **hanya `/superdesign` yang dipakai**. Kedua
> folder skill **tetap ada di disk** (tidak dihapus, tidak diubah), tetapi
> **dikeluarkan dari `SKILLS`** di `tools/sync-skill-workflow.py` sehingga tidak
> lagi disinkronkan maupun diverifikasi. Jangan dipanggil di alur baru.
> Riwayat aturan lama (`.pen` → gambar; HTML Stitch = lampiran BLUEPRINT,
> dilarang memilih `modelId`) tercatat di changelog bawah dan
> `riset-stitch-cli-mcp-sdk.md`. Mengaktifkan lagi = keputusan xcode,
> bukan keputusan agent.

### /taste

```
KAPAN  : Halaman marketing-facing SAAT DIBANGUN (Tahap 5) atau redesign.
AWAL   : Keluarkan "Design Read" satu baris + 3 dial
         (VARIANCE / MOTION / DENSITY) SEBELUM kode apa pun.
LARANG : Default AI — gradasi ungu, hero gelap mesh, 3 kartu fitur sama,
         glassmorphism di mana-mana, Inter + slate-900.
BATAL  : Dashboard, data table, product UI multi-step → pakai /impeccable.
```

### /impeccable

```
KAPAN  : Semua permukaan UI non-marketing + polish/harden SEBELUM
         acceptance (Tahap 5-6).
KUNCI  : shape → critique → polish → harden → adapt
         harden WAJIB untuk sprint terakhir (error state, edge case, i18n).
DISIPLIN: Verifikasi TERBATAS — satu ronde inspeksi (desktop+mobile
         sekaligus), satu batch fix, maks satu ronde konfirmasi.
         Jangan QA tanpa akhir — boros uang user.
BATAL  : Backend-only, non-UI.
```

### /browser-skill

```
KAPAN  : (a) Bukti acceptance untuk kriteria visual,
         (b) regresi UI setelah PR/fix,
         (c) validasi halaman LIVE setelah deploy,
         (d) Discovery: ambil data dari halaman web sumber.
SIKLUS : session start → observe-act-observe (@eN refs, BUKAN CSS)
         → session stop (selalu, juga saat error)
TANGGA : observe → probe-hover → snapshot → get-html → screenshot
         (naik hanya bila perlu — jangan mulai dari screenshot)
AMAN   : Agent Window terisolasi; tab user hanya via tab borrow/return;
         JANGAN ekstrak kredensial/cookie/token.
BATAL  : Tugas tanpa browser.
```

### /birdview

```
KAPAN  : (a) Tahap 3.5: pack selesai → peta arsitektur (architect pack visual);
         (b) Tahap 4: DRY RUN → deklarasi scope ke activity.jsonl →
             peta perubahan tampil → konfirmasi scope sebelum MODE BUILD;
         (c) 27.6 Kasus B: revisi fitur → comparison view (scope vs penuh);
         (d) 27.8: MODE ADOPS → peta arsitektur "as adopted" dari backfill.
KONTRAK: architecture.json ← module-planner (module map + dependency graph);
         constraints.reviewed.json ← CONSTRAINTS.md (Tahap 3.4b);
         activity.jsonl ← ditulis ai-coding-coach MODE DRY RUN (bersama
         DRYRUN-REPORT.MD). Semua artefak di .birdview/ — milik folder
         proyek, ikut diwariskan saat handoff antar agent (27.7).
SIKLUS : konversi → render (scripts/validate.mjs + render.mjs) → buka HTML
         → peta + tab Architecture/Constraints/Verification.
ATURAN : birdview MENAMPILKAN rencana dan hasil check tercatat — ia BUKAN
         pengganti acceptance-runner (fresh context + Iron Law), BUKAN
         security auditor (tool nyata), BUKAN bukti UI (itu browser-skill).
         Konfirmasi tetap lewat CHAT + DRYRUN-REPORT.MD (persetujuan di
         peta bukan write lock — dinyatakan sendiri oleh birdview).
         materi-source belum dipetakan → aturan materi-reference:
         baca file skema di skill birdview dulu, jangan menebak dari ingatan.
BATAL  : Skrip sekali pakai / throwaway; bug kecil tanpa module map
         (jalur 27.6.4); proyek tanpa UI kompleks — jangan birokrasi kosong.
```

### /sentry (alat produksi — BUKAN skill)

> 🛠️ **Alat**, bukan skill: layanan pihak ketiga yang dipasang ke kode.
> Panduan lengkap: **Bab 29**.

```
KAPAN  : Tahap 5 (instrumentasi BERSAMA build), Tahap 6 (bagian checklist
         P1 di deploy gate), dan setiap kali ada bug produksi.
         Pemicu: aplikasi sudah/belum live tapi akan dipakai ORANG LAIN.
BUTUH  : Akun Sentry (paket Developer, GRATIS — 5k error/bln, tanpa kartu
         kredit). DSN sebagai env var. Untuk agent: MCP Sentry
         (https://mcp.sentry.dev/mcp) + User Auth Token.
OUTPUT : Dashboard Sentry + alert email + runbook 3 baris di docs/runbooks/
         + akses MCP supaya agent bisa membaca error sendiri.
ATURAN : 🔴 Sentry = PENUNJUK ARAH, bukan pengganti log server.
         Log lengkap tetap di server, dihubungkan lewat requestId.
         DILARANG memasang Sentry SETELAH deploy — instrumentasi
         DIBERSAMA build, sama seperti aturan observability.
         DILARANG mengaktifkan session replay untuk semua orang
         (kuota gratis hanya 50).
         DILARANG menulis fix sebelum akar masalah terbukti (27.4b).
         DILARANG memilih provider LLM untuk tool pencarian AI Sentry
         (MODEL-POLICY.md) — itu keputusan manusia.
         ⚠️ "1 pengguna" paket gratis = siapa yang buka DASHBOARD,
         bukan berapa orang memakai aplikasi.
         ⚠️ Kuota lewat = data DIBUANG, bukan ditagih — aman dicoba.
BATAL  : Proyek lokal/sekali pakai yang tidak akan dipakai orang lain;
         prototipe throwaway. Self-hosted TIDAK disarankan (butuh 16 GB RAM).
```

---

## 27.4b Skill Otentik Pihak Ketiga (Verbatim, Tanpa Modifikasi)

Empat skill berikut **bukan kreasi materi ini** — diunduh apa adanya dari repo sumber terpercaya dan populer, tersimpan juga di `fundamental-vibe-coding/skills-vendor/` untuk sinkronisasi ulang:

| Skill | Sumber | Peran dalam pipeline | Pemetaan bab |
|---|---|---|---|
| `observability-and-instrumentation` | **addyosmani/agent-skills** (Addy Osmani, Google) | Mata produksi: telemetri sebagai bagian dari definisi selesai. Kunci: pertanyaan on-call dulu → structured logging + correlation ID + entry-point stamping → RED/USE metrics (p99, bukan average; label bebas cardinality bomb) → OpenTelemetry tracing → alert **symptom-based** + **runbook 3 baris** per alert → verifikasi telemetri itu sendiri | Bab 13, 22.5 |
| `debugging-and-error-recovery` | **addyosmani/agent-skills** | Pasangan resmi skill observability: saat ada bug — root-cause sistematis sebelum fix | Bab 12, 17 |
| `systematic-debugging` | **obra/superpowers** (Jesse Vincent) | Root-cause 4 fase dengan bukti per fase; anti-tebakan | Bab 12, 21 |
| `constraint-driven-development` | **addyosmani/agent-skills** (Addy Osmani, Google) | Quality contract: CONSTRAINTS.md — bar kualitas tertulis dengan angka + command nyata per dimensi, ratchet "ukur & tahan", exceptions ber-expires, dan **guard bar**: threshold diturunkan / test di-skip / suppression baru (@ts-ignore, eslint-disable, nosemgrep) / stub = LOUD di diff. Posisi pipeline: **Tahap 3.4b** | Bab 13, 22 |

**Aturan penggunaan (BUG FIX ROUTING — juga terpasang di WORKFLOW.md semua agent):**

```
BUG/ERROR DITEMUKAN
  1. Perlu tahu APA yang terjadi?    → /observability-and-instrumentation
     (cari requestId di log structured, metrics p99, trace)
     └─ produksi sudah live? → BACA ERROR DARI SENTRY dulu:
        via MCP Sentry (Bab 29 §29.6) — agent membaca error sendiri,
        lengkap dengan release, browser, dan requestId
     ⚠️ Membaca error = langkah 1. BUKAN izin langsung fix.
  2. Cari AKAR MASALAH, bukan gejala → /debugging-and-error-recovery
     ATAU /systematic-debugging
  3. Klasifikasi per CHANGE MANAGEMENT (27.6):
     bug kecil + penyebab jelas → fix langsung + log STATE.MD
     selain itu                 → /sprint-planner pack (regression
                                  test GEJALA ASLI wajib di ACCEPTANCE)
  4. Fix via /ai-coding-coach
  5. Verifikasi via /acceptance-runner: "Bug fixed" = test gejala asli
     PASS + red-green dicek — BUKAN "kode sudah diubah"
  6. /state-keeper → catat akar masalah; ada runbook? perbarui runbook

ATURAN: TIDAK BOLEH menulis fix SEBELUM akar masalah terbukti.
```

**Dua tambahan kebiasaan dari skill observability yang masuk ke Tahap 5:**
1. **Telemetri = definisi selesai**: fitur dengan retry/queue/external call tanpa telemetri = RED FLAG di dry run.
2. **Setiap alert punya runbook 3 baris** (artinya → cek pertama → eskalasi ke siapa) di `docs/runbooks/` — diperbarui saat menutup incident.

**Catatan khusus `constraint-driven-development` (Tahap 3.4b):** skill interview — blok Caveman ditempel dengan **Interview Exception O-CDD-1** (tercatat di `skills-vendor/OVERRIDES.md`): interview 4 pertanyaan & verdict block/warn per dimensi selalu ditulis JELAS PENUH; hanya laporan rutin yang terse. Aturan bawaan skill tetap berlaku penuh: *"This file does not get weakened to make a change pass."* CONSTRAINTS.md hanya berubah lewat keputusan manusia. Dependensi wajib: `references/floor-guard.md` (ikut disalin ke semua lokasi). Terdaftar di `skills-lock.json`.

**Tambahan 15 Des 2026 — 10 skill verbatim untuk review UI & motion:**

| Skill | Sumber | Peran dalam pipeline | Pemetaan bab |
|---|---|---|---|
| `better-interface` + 7 domain `better-*` (`better-accessibility` · `better-layout` · `better-writing` · `better-typography` · `better-colors` · `better-ui` · `better-motion`) | **jakubkrehel/skills** (MIT) | Review UI holistik **read-only**: scope → recon (framework, token, standar proyek) → 7 domain berurutan → verifikasi yang bisa diverifikasi → satu tabel temuan `path:line` + severity HIGH/MEDIUM/LOW (13 *escalation trigger* = HIGH otomatis) → verdict. Beda dengan `/impeccable`: impeccable **mengubah** (polish/harden), better-interface **menilai tanpa mengubah** | Tahap 6a (sebelum acceptance), Bab 8, 12 |
| `transitions-dev` | **Jakubantalik/transitions.dev** (lisensi custom) | Implementasi 36 transisi CSS siap pakai (`t-*`, token `--duration-*`/`--ease-*`, guard `prefers-reduced-motion`), 38 file referensi + `_root.css`. Perintah: `transitions reveal` · `review` · `apply` · `refine` | Tahap 5, Bab 8 |
| `transitions-polish` | **Jakubantalik/transitions.dev** (lisensi custom) | Tuning motion yang sudah ada ke skala token (durasi · jarak · skala · blur · easing) + aturan open/close, hover in/out, stagger, delay. `transitions review` (lapor) → `transitions polish` (terapkan) | Tahap 5–6, Bab 8 |

**Aturan pakai (keputusan xcode 15 Des 2026):**
- `better-interface` **wajib 8 skill** — tanpa 7 domain `better-*` ia menandai semua domain `Not reviewed`. `interface-review` (review PR/branch, `disable-model-invocation: true`) **TIDAK diinstal** — langkah 2 better-interface yang merujuknya dilewati; review perubahan dilakukan dengan better-interface pada scope layar yang diminta.
- `transitions-dev` + `transitions-polish` **tidak butuh akun/kredit** — beda dengan `/superdesign`. Keduanya hanya CSS/JS yang ditempel ke proyek; `npx transitions-dev` opsional.
- **Lisensi `transitions.dev`:** gratis untuk proyek personal & komersial, boleh dimodifikasi — **dilarang** mendistribusikan ulang library ini sebagai library/kit pesaing. Disimpan verbatim di `skills-vendor/` (repo privat).
- ⚠️ **`transitions-dev` description 1797 char > batas spec Agent Skills 1024 char.** Validator repo melaporkan **HARD**; agen yang menegakkan batas spec bisa menolak skill diam-diam. **Keputusan xcode: biarkan verbatim** — tidak dipangkas. Jika suatu saat skill tidak termuat, pangkas description di salinan sebar + catat override di `skills-vendor/OVERRIDES.md`.

---

## 27.4c Task Gate & Bootstrap — Hasil Riset Harness Engineering (Sep 2026)

Riset terhadap sumber resmi harness engineering — OpenAI *"Harness engineering: leveraging Codex in an agent-first world"* (Feb 2026), dua artikel engineering Anthropic (*Effective harnesses for long-running agents*, *Harness design for long-running application development*), Martin Fowler *"Harness engineering for coding agent users"*, dan GitHub spec-kit — menemukan dua gap di pipeline ini: verifikasi baru terjadi di gate akhir sprint (Tahap 6), dan builder memulai sesi tanpa perintah setup deterministik. Keduanya kini ditutup oleh aturan berikut (sudah terpasang di `sprint-planner` Step 3–4 dan `ai-coding-coach` Step 2/4/6):

```
ATURAN 1 — TASK GATE (shift-left, Fowler: sensor computational murah
           dijalankan per perubahan, bukan hanya di pipeline akhir):
  - Setiap task di BLUEPRINT.MD wajib punya definition-of-done MESIN:
    command persis lint + type-check + unit test (ambil dari kolom
    "Checked by" / check:task di CONSTRAINTS.md bila ada).
  - Task boleh ditandai COMPLETE hanya bila command itu HIJAU —
    builder menempel output sebagai bukti, bukan klaim
    (konsisten Iron Law acceptance-runner, Bab 12).
  - ACCEPTANCE.MD mendapat section "Task Gate" di atas: kriteria
    sprint baru dinilai setelah DoD per task hijau. Gate akhir
    memverifikasi PERILAKU — tidak menggantikan gate per task.

ATURAN 2 — BOOTSTRAP (Anthropic: init.sh + dev server + sanity check
           di awal sesi menghemat token dan mencegah setup trial-error):
  - HANDOFF-PROMPT.MD wajib memuat blok perintah bootstrap:
    init script ATAU command eksplisit (install → migrate → dev server
    → smoke check). Proyek tanpa init.sh? Tulis command-nya manual
    di prompt — builder tidak boleh membakar konteks mencari cara setup.
  - Builder menjalankan bootstrap SEBELUM dry run (Tahap 4 langkah 15).

ATURAN 3 — DSA GATE (shift-left untuk efisiensi algoritma — saudara
           produksi dari baris SIM-3/SIM-5b di Mode Belajar, Bab 28):
  - Setiap task BLUEPRINT yang menyentuh HOT PATH (endpoint utama,
    handler per-request, loop atas koleksi user, job berkala) wajib
    punya SATU baris DSA:
      "DSA: <struktur data/algoritma utama> — <operasi terpanas>
       <Big-O> — <alasan satu kalimat>"
    Contoh: "DSA: hash map id→objek — lookup per request O(1);
    tanpa ini scan list O(n) per request."
  - ACCEPTANCE.MD (section Task Gate) menambah baris: "□ Baris DSA
    tercantum untuk semua task hot path" — diverifikasi ADA dan
    konsisten dengan BLUEPRINT, BUKAN dinilai optimalnya (optimalnya
    diukur tangga tes/observability, bukan opini review).
  - Task non-hot-path bebas baris DSA — jangan birokrasi kosong.

  BELAJAR-DI-PROYEK (Learn-As-You-Build — proyek nyata = studi kasus
  terbaik untuk developer yang masih belajar arsitektur):
  - Belum paham cara mengisi baris DSA? BOLEH bertanya DI CHAT YANG
    SAMA. Agent menjawab dengan mini-protokol 4 blok ringkas:
    pertanyaan ↔ kenapa penting (2 angka) ↔ analogi ↔ contoh jawaban.
    Batas: MAKS 2 pertanyaan DSA per task — sprint tetap sprint.
  - Catatan belajar singkat → QUESTIONS.MD (file produksi yang sudah
    ada) — DILARANG membuat folder/artefak belajar di repo produksi
    (larangan kontaminasi Bab 28.6 tetap berlaku).
  - Butuh lebih dari 2 pertanyaan atau belajar mendalam → catat di
    QUESTIONS.MD, jadwalkan /teach-dsa atau /dsa-review di workspace
    belajar SETELAH sprint (Bab 28) — konteks terpisah, repo produksi
    tidak disentuh.
  - Gate TETAP KERAS: "belum paham" boleh menunda PENGISIAN selama
    bertanya, tidak pernah MENGHAPUS baris DSA. Bantuan ada untuk
    memahami, bukan untuk melonggarkan gate (satu rumpun dengan
    "This file does not get weakened to make a change pass" — 27.4b).

CHECK BARU di cross-artifact check sprint-planner (Step 4):
  □ Setiap task BLUEPRINT punya command DoD mesin
  □ HANDOFF-PROMPT memuat blok bootstrap
  □ Task hot path punya baris DSA (struktur data + Big-O operasi terpanas)
```

**Mengapa ini standar, bukan bikinan:** OpenAI menegakkan arsitektur secara *mekanis* ("bukan lewat niat"); Anthropic mewajibkan agen memverifikasi lewat tool nyata sebelum menandai fitur selesai dan menyediakan `init.sh` di awal sesi; Fowler: *"Run fast computational sensors before commits; defer expensive inferential checks to pipelines."* CONSTRAINTS.md (Tahap 3.4b) adalah sumber command-nya — Task Gate adalah cara command itu ditegakkan per task.

**Mengapa DSA Gate bergaya begini (ATURAN 3):** sensor murah Fowler berlaku sama untuk efisiensi algoritma — satu baris DSA per hot-path task adalah sensor termurah yang memaksa keputusan struktur data dibuat TERANGKAL saat perencanaan, bukan ditemukan saat produksi. Format barisnya identik dengan SIM-3/SIM-5b Mode Belajar: developer yang lulus jalur belajar (Bab 28) sudah hafal bentuknya — gate produksi hanya meneruskan kebiasaan. Dan karena gate ini bisa menahan developer yang belum paham DSA, jalur Learn-As-You-Build (maks 2 pertanyaan terpandu per task + rujukan /teach-dsa setelah sprint) menjaga gate tetap manusiawi tanpa melonggarkannya.

**Keputusan lanjutan (18 Sep 2026, disetujui pemilik):**
1. **Formalisasi mode ai-coding-coach** — riset menunjukkan industri memisah *fase* plan/build lewat mode (Cline Plan & Act, Claude Code plan mode) ATAU lewat skill terpisah dengan artefak file di antaranya (superpowers `writing-plans`/`executing-plans`, Anthropic planner–generator–evaluator). Dipilih jalur mode (satu skill, dua mode) + artefak file: `MODE DRY RUN` kini resmi didefinisikan di SKILL.md dan **wajib menulis `DRYRUN-REPORT.MD`** ke folder sprint sebelum minta approve; `MODE BUILD` hanya jalan setelah approve dan wajib STOP + re-approve bila menyimpang dari report. Sebelumnya mode ini hanya hidup di dokumen Bab 27 — mismatch dokumen↔skill sudah ditutup.
2. **Caveman diperluas ke skill eksekusi yang belum punya** — blok standar ditempel ke `adversarial-verifier` (verdict PASS/CONDITIONAL/FAIL = gate decision → auto-clarity penuh) dan `google-apps-script`. Skill planning/interview dan skill vendor TIDAK ditempeli (keputusan pemilik; preseden O-CDD-1 tetap tersedia bila nanti dibutuhkan). Dasar riset: repo `juliusbrussee/caveman` — hemat ~65–75% token output dengan auto-clarity untuk keamanan/aksi irreversibel.

---

## 27.5 Cheat Sheet Satu Halaman

```
IDE ──────────────────────────────────────────────► PRODUCTION
 │
 ├─ /materi-reference ................ selalu: baca bab dulu, sitasi
 ├─ proyek existing? ................. jalur adopsi 27.8 dulu (MODE ADOPS)
 ├─ /scaffolder ...................... folder + template
 ├─ /constitution .................... aturan proyek
 ├─ /idea-clarifier .................. problem brief
 ├─ /proses-desain ................... kunci masalah [GERBANG 1] → audit layar
 │                                      nyata → benchmark → arah + trade-off
 │                                      [GERBANG 2] → celah design system
 ├─ /superdesign ..................... canvas + live preview → setuju dulu, kode kemudian
 ├─ /prd-generator / /tech-stack-advisor / /entity-modeler / /module-planner
 ├─ /constraint-driven-development ... quality contract → CONSTRAINTS.md
 │                                      (gate ditegakkan mesin, bukan niat)
 ├─ /sprint-planner .................. pack 4 dokumen (+mockup+design read)
 ├─ /birdview ........................ peta arsitektur + konfirmasi visual
 │                                      scope (Tahap 3.5–4; ulang di 27.6 B)
 ├─ /ai-coding-coach ................. dry run → approve → build
 │    ├─ UI marketing ................ /taste
 │    ├─ UI produk/dashboard ......... /impeccable (shape→critique→polish→harden)
 │    ├─ motion / transisi ........... /transitions-dev (+ /transitions-polish)
 │    └─ instrumentasi ............... /observability-and-instrumentation
 │                                      + /sentry (Bab 29) — DIBERSAMA build
 ├─ /better-interface ............... review UI read-only → temuan path:line + severity
 │                                      (8 skill better-*) sebelum acceptance
 ├─ /acceptance-runner ............... fresh context + bukti
 │    └─ bukti visual ................ /browser-skill
 ├─ /security-dependency-auditor ..... tool nyata, gate severity
 │                                      (+ scan DSN/token Sentry bocor)
 ├─ /deploy-production-gate .......... P1 berbukti → GO/NO-GO
 │    └─ bagian Sentry ................ DSN + error tes terbukti + alert
 │                                      + runbook (Bab 29 §29.8)
 │    └─ verifikasi live ............. /browser-skill (lagi)
 └─ /state-keeper .................... folder ter-update → chat baru ♻️

SEJAK PRODUCTION: alert Sentry = pemicu loop insiden ↓

SAAT ADA BUG:
 /observability-and-instrumentation → lihat APA yang terjadi
   └─ produksi live? → BACA error dari Sentry via MCP (Bab 29 §29.6)
   → /debugging-and-error-recovery atau /systematic-debugging
   → klasifikasi per 27.6 → fix → /acceptance-runner (gejala asli)
   → /state-keeper + perbarui runbook
```

**Empat kesalahan yang paling sering:**
1. Membangun UI tanpa memilih skill desain dulu → hasilnya slop. Pilih `/taste` ATAU `/impeccable` sebelum baris kode pertama.
2. Menyetujui "selesai" tanpa bukti browser → pakai `/browser-skill` untuk kriteria visual, selalu.
3. Draf canvas dianggap kode → draf adalah lampiran BLUEPRINT, bukan implementasi.
4. Melompati GERBANG 1 `/proses-desain` "supaya cepat" → desain yang rapi untuk masalah yang salah. Mode cepat (4b) mengizinkan ASUMSI, **bukan** melewati gerbang.

---

### 27.5b Workflow Perubahan di Tengah Development (Ringkas)

Fitur baru / revisi fitur / ganti fitur JANGAN pernah masuk ke builder
langsung — alur lengkapnya di section 27.6:

```
FITUR BARU      → backlog (state-keeper) → idea-clarifier mini
                  → perencanaan mini → sprint-planner → loop standar
REVISI FITUR    → idea-clarifier mini (KEEP/CHANGE/REMOVE)
                  → cek dampak data (entity-modeler)
                  → sprint-planner + acceptance REGRESI wajib
                  → browser-skill: screenshot SEBELUM vs SESUDAH
GANTI FITUR X→Y → 2 sprint: dekomisi X (pack ringkas) lalu sprint Y
BUG KECIL/TYPEO → fix langsung + log STATE.MD (tanpa sprint)
```

---

### 27.5c Revisi PRD pra-build (P2.4 — 29 Nov 2026)

**MULAI:** xcode memberi instruksi revisi **tertulis** sebelum sprint disusun.

**SELESAI:** kriteria yang bisa diperiksa — diff tertulis + persetujuan eksplisit +
PRD dan `docs/FEATURE-MAP.MD` sinkron + catatan `DECISIONS.MD` + checklist ulang hijau.

```
1. /prd-generator → tampilkan diff  <lama> → <baru>  + alasan satu kalimat.
2. TUNGGU persetujuan eksplisit. Tanpa "setuju" → JANGAN menimpa file apa pun.
3. Setuju → perbarui PRD DAN docs/FEATURE-MAP.MD bila node/edge ikut berubah;
   catat DECISIONS.MD (tanggal / keputusan / alasan / dampak).
4. Ulang verification checklist + cross-artifact check.
```

🔴 **Beda dengan 27.6:** 27.5c = revisi **PRD sebelum build**. 27.6 = revisi **fitur saat
development**. Kalau build sudah jalan → STOP, pakai 27.6.
🔴 DILARANG mengubah requirement diam-diam (AGENTS.MD §4). DILARANG menyertakan `--model`
atau memilih model (`MODEL-POLICY.md`) — revisi tidak pernah menyentuh kebijakan model.

---

## 27.6 Workflow Tambahan: Fitur Baru, Revisi & Ganti Fitur di Tengah Development

Kondisi nyata: proyek sudah jalan, sprint 003 sedang berjalan, lalu muncul
kebutuhan baru. Aturan emasnya (Bab 8.7 Tahap 6.5 + Bab 17 #5):

> **Tidak ada jalur pintas ke builder. Fitur/revisi/ganti fitur = sprint baru
> melalui perencanaan — bukan improvisasi di sprint yang sedang berjalan.**

### 27.6.1 Kasus A — Fitur Baru (belum pernah dibrainstorming)

```
1. JANGAN ganggu sprint aktif
   /state-keeper → catat request ke QUESTIONS.MD/STATE.MD (backlog)
   Selesaikan sprint yang sedang jalan dulu ♻️

2. /idea-clarifier (versi mini)
   Brainstorm fitur itu SAJA: masalah, pengguna, success metric
   → problem brief fitur

3. Perencanaan mini (right-sized — pakai yang relevan saja):
   butuh data baru?          → /entity-modeler
   endpoint/UI baru?         → /tech-stack-advisor + /module-planner
   ada UI?                   → /superdesign dulu; tanya xcode mau desain apa
                               (pen-design & stitch-design NONAKTIF)
   PRD mini (1 halaman cukup)→ /prd-generator

4. /sprint-planner
   → sprint-0XX baru + pack 4 dokumen lengkap + cross-artifact check
   → keputusan teknis baru (mis. perlu Redis) → ADR di DECISIONS.MD

5. Loop standar (sama seperti sprint biasa):
   /ai-coding-coach (dry run → approve → build;
     UI marketing → /taste, UI produk → /impeccable)
   → /acceptance-runner (+ /browser-skill untuk bukti visual)
   → /security-dependency-auditor  ← WAJIB: fitur baru =
     attack surface baru, dependency baru
   → /deploy-production-gate (jika harus rilis)
   → /state-keeper → sprint berikutnya ♻️
```

### 27.6.2 Kasus B — Revisi Fitur (ubah perilaku fitur yang sudah ada)

Revisi lebih berisiko daripada fitur baru: ada perilaku lama yang
**sedang dipakai user**. Karena itu aturan tambahannya:

```
1. /state-keeper → catat permintaan revisi + risiko regersi

2. /idea-clarifier mini → pertanyaan KUNCI: "Perilaku LAMA mana yang
   HARUS tetap (compatibility) dan mana yang BOLEH berubah?"
   → daftar eksplisit: KEEP / CHANGE / REMOVE

3. /entity-modeler → cek dampak data: schema berubah? data lama
   harus dimigrasi? apa yang terjadi pada data user yang sudah ada?

4. /sprint-planner dengan 3 aturan khusus revisi:
   a. ACCEPTANCE.MD WAJIB berisi REGRESI:
      - test untuk perilaku LAMA yang harus tetap jalan (KEEP)
      - test untuk perilaku BARU (CHANGE)
      - bukti perilaku yang dihapus benar-benar hilang (REMOVE)
   b. BLUEPRINT wajib menyebut file lama mana yang disentuh
   c. /browser-skill dijadwalkan sejak awal: tangkap screenshot
      kondisi SEBELUM revisi → bandingkan SESUDAH
   d. /birdview ⭐ → render comparison view: scope revisi
      (KEEP/CHANGE/REMOVE) vs arsitektur penuh —
      konfirmasi visual dampak sebelum build

5. Loop standar dengan fokus regresi:
   build → /acceptance-runner (item regresi diuji DULUAN)
   → /security-dependency-auditor → deploy gate → /state-keeper
```

### 27.6.3 Kasus C — Ganti Fitur (hapus fitur X, jadi fitur Y)

Kasus paling jarang dan paling mahal kalau salah. Dua sprint kecil
lebih aman daripada satu sprint besar:

```
1. /idea-clarifier mini → validasi: kenapa fitur X diganti?
   Siapa yang masih pakai X? (kalau masih ada → pertanyaan ke user,
   JANGAN lanjut — catat di QUESTIONS.MD)

2. /sprint-planner → PISAHKAN jadi dua sprint:
   Sprint A: DEKOMISI fitur X
     - pack ringkas: hapus UI/endpoint X, migrasi data terkait,
       komunikasi ke user (changelog/catatan),
       ACCEPTANCE: X benar-benar hilang + tidak ada jejak broken
       (link mati, error kosong) — dibuktikan via /browser-skill
   Sprint B: FITUR baru Y (mengikuti Kasus A penuh)

3. Antar dua sprint: /state-keeper mencatat transisi, dan
   /security-dependency-auditor sprint B mengecek dependensi yatim
   (library yang hanya dipakai fitur X — kini boleh dibuang)
```

### 27.6.4 Matriks Keputusan Cepat

| Kondisi | Jalur | Pack |
|---|---|---|
| Fitur baru kecil, scope jelas | Kasus A, perencanaan mini | Pack ringkas (goal + blueprint ringkas + 3 acceptance) |
| Fitur baru besar / ganti arsitektur | Kasus A penuh | Pack lengkap 4 dokumen |
| Revisi perilaku fitur existing | Kasus B | Pack lengkap + wajib acceptance regresi (KEEP/CHANGE/REMOVE) |
| Ganti fitur X → Y | Kasus C | 2 sprint: dekomisi X + sprint Y |
| Bug kecil, penyebab jelas | Perbaikan langsung, TANPA sprint | Log ke STATE.MD via /state-keeper |
| Typo / copy change | Langsung fix | Log STATE.MD |

> **Aturan keputusan:** kalau Anda ragu masuk kategori mana — pilih jalur
> yang LEBIH FORMAL. Birokrasi 15 menit lebih murah daripada regersi 3 hari.

---

## 27.7 Workflow Berpindah AI Agent di Tengah Pipeline (Handoff Antar Tool)

Kasus nyata: planning + PRD dibuat di agent A (mis. **zcode**), build dilanjutkan
 di agent B (mis. **opencode**). Dasar aturannya sudah tertulis di Pilar #3 (Bab 6.2):

> **Source of truth = folder proyek, BUKAN chat history.** Agent hanyalah
> "pekerja" yang boleh berganti kapan saja — folder-lah yang diwariskan.

Berpindah agent BUKAN mekanisme khusus — ia adalah handoff Architect ↔ Builder
 biasa (Bab 2.1), hanya kedua ujungnya tool berbeda. Yang dibutuhkan hanya
 disiplin checklist (Bab 14 session hygiene + Bab 7 kontrak file + Bab 8 ritel handoff).

### 27.7.1 Checklist A — Menutup Session di Agent Lama (sebelum pindah)

```
[SEBELUM PINDAH — SEMUA HARUS ✅, GAGAL SATU → JANGAN PINDAH DULU]
═══════════════════════════════════════════════════
1. □ /state-keeper   → STATE.MD, DECISIONS.MD, RISKS.MD,
                       QUESTIONS.MD ter-update (27.3 langkah 23)
2. □ Pack sprint aktif tersimpan lengkap:
     planning/sprints/sprint-XXX/
       ├─ REQUIREMENTS.MD   ├─ BLUEPRINT.MD
       ├─ ACCEPTANCE.MD     └─ HANDOFF-PROMPT.MD
     + salinan di architect-packs/     (Bab 8.5 langkah 4.1)
3. □ Semua keputusan punya entri ADR di DECISIONS.MD
     (keputusan / alasan / dampak — Bab 7.4)
4. □ Pertanyaan terbuka tercatat di QUESTIONS.MD —
     tidak ada keputusan yang hanya hidup di chat (Bab 7.7)
5. □ Commit + catat commit hash di STATE.MD (27.3 langkah 23)
6. □ Chat lama DITUTUP — pindah tool SELALU = chat baru (Bab 14.3)
═══════════════════════════════════════════════════
```

### 27.7.2 Checklist B — Membuka Proyek di Agent Baru

```
[MEMBUKA DI AGENT BARU — zcode → opencode, atau sebaliknya]
═══════════════════════════════════════════════════
1. □ Buka tool DI FOLDER proyek (Bab 8.5 langkah 4.2)
2. □ Chat BARU — jangan impor history chat lama (Bab 14.3:
     konteks bersih > konteks penuh)
3. □ Minta agent membaca file dengan URUTAN (Bab 7.1):
     AGENTS.MD → STATE.MD → DECISIONS.MD → DOMAIN.MD
     → file sprint aktif
4. □ Paste / arahkan ke HANDOFF-PROMPT.MD sprint aktif
5. □ Sesuaikan peran agent baru:
     BUILDER   → /ai-coding-coach MODE DRY RUN: baca pack +
                 AGENTS.MD + STATE.MD → laporkan rencana →
                 TUNGGU approve sebelum coding (27.3 langkah 15–16)
     ARCHITECT → lanjutkan urutan skill 27.3 dari tahap
                 terakhir yang tercatat di STATE.MD
═══════════════════════════════════════════════════
PINDAH DI TAHAP MANA PUN CARANYA SAMA: baca STATE.MD → temukan
posisi di ritel 27.3 → jalankan skill pemilik tahap itu di agent
baru, hormati kontrak folder (tabel 25.4).
```

### 27.7.3 Aturan Wajib Agent Baru (tertulis di AGENTS.MD — Bab 7.1)

```
- DILARANG mulai coding tanpa architect pack (aturan keras AGENTS.MD)
- DILARANG mengubah requirements tanpa persetujuan
- DILARANG pakai library di luar BLUEPRINT.MD (versi pinned — Bab 17.2)
- Dry run dulu → tunggu approve → baru build (27.3 langkah 15–16)
- Bukti, bukan klaim: output test asli + screenshot (27.3 langkah 19)
- Selesai = folder ikut ter-update via /state-keeper — tinggalkan
  jejak yang sama seperti yang dia baca
- JANGAN memutuskan ulang: cek DECISIONS.MD dulu; pertanyaan baru
  → QUESTIONS.MD, bukan asumsi diam-diam
- /acceptance-runner WAJIB di konteks segar / fresh context
  (Bab 12.4) — agent yang baru dibuka justru konteks ideal
- Konsultasi /materi-reference sebelum langkah penting (Lapis 0, 27.1)
```

### 27.7.4 Catatan Khusus Antar Tool

```
1. SKILL = FILE PROMPT, bukan milik satu tool. Pakai pemetaan TETAP (P1.2):
   .agents/skills/ ....... default lintas agent (freebuff, agy, agen .agents lain)
   .claude/skills/ ....... Claude Code; CLAUDE.md tipis berisi `@AGENTS.md`
   .opencode/skills/ ..... OpenCode (struktur bawaan agent itu)
   Bukan "mis.", dan JANGAN salin 34 skill global ke dalam proyek — itu urusan
   SINKRONISASI-SKILL.md di level sistem, bukan manifest proyek.
2. Aturan spesifik tool → file adapter per tool (CLAUDE.MD /
   CODEX.MD, Bab 6.1); AGENTS.MD tetap router lintas-tool.
3. JANGAN "menghidupkan kembali" konteks dengan paste history
   chat lama — cukup folder (Bab 9: the answer is cleaner context).
4. Setelah pindah, ritual fitur baru / revisi / bug tetap ikuti
   27.5b, 27.6, dan routing bug fix 27.4b — pindah tool TIDAK
   mengubah aturan workflow.
```

### 27.7.5 Contoh Ritel: zcode (planning) → opencode (build)

```
DI ZCODE (architect):
 /idea-clarifier → /prd-generator → /tech-stack-advisor
 → /entity-modeler → /module-planner → /sprint-planner
 → /state-keeper → commit → tutup chat

DI OPENCODE (builder):
 cd folder-proyek && opencode   (chat baru)
 "Kamu BUILDER (Bab 7.1). Baca AGENTS.MD, STATE.MD, DECISIONS.MD,
  lalu planning/sprints/sprint-001/HANDOFF-PROMPT.MD.
  Jalankan dry run dan TUNGGU persetujuan. JANGAN coding dulu."
 → dry run dilaporkan → user: "Approved. Mulai coding."
 → build + bukti → /acceptance-runner → dst. (27.3 Tahap 5–6)
```

---

## 27.8 Jalur Adopsi: Masuk ke Proyek Existing yang Belum Pernah Memakai Workflow Ini

Kasus nyata: kode sudah ada, git sudah jalan, mungkin sudah live di
production — tetapi proyek belum pernah memakai pipeline Bab 25–27.
Pertanyaannya: "Apakah saya harus memindah kode, mengganti struktur
folder, atau membuat PRD untuk semua fitur yang sudah rilis?" **Tidak.**

> **Aturan emas adopsi:** workflow ini berlaku MAJU, bukan mundur.
> Sejak titik adopsi, semua kerja BARU mengikuti pipeline penuh 27.3.
> Kode dan fitur lama cukup DIDOKUMENTASIKAN apa adanya (backfill) —
> jangan pernah menambal retroaktif atau memperlakukan proyek existing
> seperti proyek baru.

### 27.8.1 Pilih Jalur Adopsi Dulu

| Kondisi proyek | Jalur | Biaya kira-kira |
|---|---|---|
| Kecil–menengah, 1 tim, bisa alokasi 1 hari onboarding | **A — Onboarding standar** | 1 hari |
| Besar / multi-tim / rilis rutin tidak boleh berhenti | **B — Bertahap per sprint** | 2–4 sprint |
| Sudah kacau & memang akan dirombak besar | **C — Re-baseline (ulang total)** | Seperti proyek baru di atas kode existing |

> Ragu pilih yang mana? Aturan keputusan sama dengan 27.6.4: pilih
> jalur yang LEBIH FORMAL. Jalur A adalah default.

### 27.8.2 Jalur A — Onboarding Standar (default)

```
RITEL ONBOARDING (SEKALI DI AWAL — SEBELUM sprint fitur pertama)
 1. /materi-reference     → baca Bab 06 + 07 (struktur & template file)
 2. /scaffolder MODE ADOPS → "Mode ADOPS: proyek existing [NAMA] —
                             buatkan folder source-of-truth SAJA,
                             JANGAN sentuh kode existing"
                             → AGENTS.MD STATE.MD DECISIONS.MD
                               RISKS.MD QUESTIONS.MD DOMAIN.MD
                               planning/ architect-packs/ docs/runbooks/
                             Kode existing TIDAK dipindah/diubah.
 3. BACKFILL folder dari kondisi AKTUAL (bukan kondisi ideal):
    a. /state-keeper → STATE.MD: "sprint-000 ONBOARDING — titik
       adopsi workflow, commit hash <hash>"
    b. DECISIONS.MD → ADR "as adopted": stack, database, hosting,
       library utama SEBAGAIMANA ADANYA + alasan yang masih
       diketahui (alasannya hilang? tulis jujur: "legacy, belum
       terdokumentasi" — JANGAN menebak)
    c. DOMAIN.MD  → ringkas domain, pengguna, fitur utama saat ini
    d. RISKS.MD + QUESTIONS.MD → isi semua yang sudah diketahui tim
 4. /constitution          → aturan proyek + standar keamanan
                             (untuk kerja MAJU)
 5. AGENTS.MD              → aturan 27.7.3 + satu baris tambahan:
                             "Kode lama: JANGAN refactor di luar
                              cakupan sprint yang disetujui"
 6. /security-dependency-auditor → BASELINE pertama: npm audit +
    secret scan + checklist P1 → hasil dicatat STATE.MD sebagai
    garis awal (temuan belum wajib diperbaiki semua — jadwalkan
    bertahap lewat RISKS.MD)
 7. /deploy-production-gate → kalau sudah live: jalankan checklist
    P1 SEKALI sebagai pengukuran (GO/NO-GO dokumentatif,
    bukan deploy baru)
 8. /observability-and-instrumentation → produksi jalan tanpa
    telemetri? jadwalkan instrumentasi sebagai sprint
    onboarding-001 (mulai dari pertanyaan on-call — 27.4b)
    └─ sudah live DAN ada pengguna nyata? → pasang /sentry lebih
       dulu (paling murah, paling cepat berguna — Bab 29).
       Ia menjawab "apa yang rusak" sebelum "apa yang lambat".

ATURAN: TIDAK ADA sprint fitur sebelum langkah 1–6 selesai.
```

### 27.8.3 Jalur B — Adopsi Bertahap (proyek besar)

Prinsip: adopsi SKILL berurutan dari yang paling murah ke paling
mahal, satu–dua skill per sprint, TANPA menghentikan rilis yang
sedang jalan.

```
Sprint adopsi-1 : /scaffolder MODE ADOPS + backfill /state-keeper
                  + /constitution + aturan AGENTS.MD
                  (langkah 2–5 Jalur A)
Sprint adopsi-2 : /security-dependency-auditor baseline
                  + bug fix routing 27.4b aktif penuh
Sprint adopsi-3 : sprint fitur pertama dengan PIPELINE PENUH
                  (/idea-clarifier → … → /sprint-planner → loop 27.3)
Sprint adopsi-4 : /deploy-production-gate + observability
Setelahnya      : semua kerja baru = pipeline penuh 27.3
```

Catatan: fitur baru / revisi / ganti fitur SELAMA masa adopsi tetap
ikuti 27.5b + 27.6 — jalur perubahan TIDAK menunggu adopsi selesai.

### 27.8.4 Jalur C — Re-baseline (Ulang Total)

Dipakai kalau proyek memang akan dirombak besar dan kondisi existing
sudah tidak layak jadi dasar. Perlakukan sebagai PROYEK BARU yang
kebetulan punya kode lama:

```
1. /idea-clarifier     → kondisi existing = "kondisi awal",
                         BUKAN requirement baru
2. /prd-generator      → PRD untuk kondisi yang DIINGINKAN
3. /tech-stack-advisor → boleh menilai ulang stack lama (ADR baru;
                         stack lama tetap tercatat di DECISIONS.MD)
4. /entity-modeler     → model data aktual vs target (+ migrasi)
5. /module-planner + /sprint-planner → rencana migrasi bertahap;
                         penggantian/pemusnahan komponen lama
                         mengikuti pola dekomisi 27.6.3
6. Lanjut pipeline penuh 27.3 — backfill langkah 3 Jalur A untuk
   bagian kode lama yang TIDAK diubah
```

### 27.8.5 DO & DON'T Adopsi

```
DO
 - Adopsi berlaku MAJU — sejak titik adopsi semua kerja baru pakai
   pipeline penuh (ritel 27.3)
 - Backfill dari kondisi AKTUAL — folder adalah peta kondisi
   nyata, bukan harapan
 - Keputusan lama → ADR "as adopted" tanpa menghakimi; alasan
   yang hilang ditulis jujur "legacy"
 - Baseline keamanan DULU sebelum sprint fitur pertama
 - Tandai titik adopsi: sprint-000 + commit hash di STATE.MD

DON'T
 - DILARANG memindahkan/menimpa struktur kode existing agar
   "cocok" dengan scaffold — folder source-of-truth MELENGKAPI
   kode, bukan menggantikannya
 - DILARANG membuat PRD retroaktif untuk fitur yang sudah rilis —
   cukup tercatat di DOMAIN.MD
 - DILARANG refactor kode lama "sekalian" di luar cakupan sprint
   (aturan AGENTS.MD 27.7.3; perubahan lewat 27.5b/27.6)
 - DILARANG menunda adopsi sampai "sempurna" — adopsi 80% hari
   ini lebih baik daripada 100% tidak pernah
 - DILARANG melewati baseline keamanan dengan alasan
   "proyek lama sudah aman"
```

### 27.8.6 Setelah Adopsi: Semua Kembali ke Ritel Normal

| Situasi | Rujukan |
|---|---|
| Sprint fitur baru | 27.3 Tahap 2–6 ♻️ |
| Fitur baru / revisi / ganti fitur di tengah jalan | 27.5b + 27.6 |
| Bug / error | Routing 27.4b |
| Pindah AI agent (zcode ↔ opencode) | Checklist 27.7 |
| Ragu kategori kerja | Matriks 27.6.4 + aturan "lebih formal" |

---

### 27.9 Mode Belajar — Saat Yang Membaca Masih Belajar Arsitektur

Bab 27 ditulis untuk pemilik proyek. Jika Anda sedang **belajar** arsitektur
desain sistem (bukan sedang menjalankan proyek nyata), JANGAN menjalankan
pipeline penuh ini sebagai latihan — gunakan **Mode Belajar** (Bab 28):

```
PEMBELAJAR ARSITEKTUR:
  /teach-system-design → asesmen posisi + roadmap 12 fase (12–18 bulan)
  → /teach-clarifier   (interview interaktif 4 blok — "belum tahu" sah)
  → /teach-build-coach (LEARN: 1 konsep/sesi; BUILD-SIM: simulasi Tahap 2–6
                        Bab 27 di proyek latihan, SIM-1..SIM-7)
  → /teach-case-study  (bedah arsitektur nyata + latihan interview)
  → /teach-test-ladder (tangga tes k6: smoke→load→stress→spike→
                        breakpoint→soak — menambal gap performance
                        testing di pipeline produksi ini)
  → /teach-dsa         (fondasi DSA untuk arsitektur: struktur data &
                        algoritma yang tepat + protokol pemecahan masalah
                        7 langkah + disiplin Big-O; jalur 10 minggu
                        paralel dengan roadmap 12 fase)
  → /dsa-review        (review bersama kode latihan dengan lensa DSA —
                        khusus BEGINNER: pertanyaan interaktif terpandu,
                        maks 3 temuan/sesi, pembelajar yang menemukan;
                        detail di 27.9b)

ATURAN KERAS: workspace belajar TERPISAH dari repo produksi mana pun
(kontaminasi dilarang — Bab 28.6). Skill produksi di bab ini hanya untuk
proyek nyata; simulasi versi ringannya disediakan di teach-build-coach.
Keluarga skill belajar kini 7 skill: router 1 + pekerja 6.
```

#### 27.9b — Fase DSA-Review (Beginner): /dsa-review

Posisi fase ini di alur belajar: setelah task inti proyek latihan hijau
(SIM-5) dan SEBELUM acceptance ringan (SIM-6) — jembatan antara "kode jalan"
dan "kode jalan dengan alasan yang bisa dihitung".

```
KAPAN   : 1x per proyek latihan (SIM-5b), atau saat pembelajar bertanya
          "kenapa ini lambat?" di kode latihannya
SIAPA   : developer yang MASIH belajar — bukan reviewer senior;
          review berjalan BERSAMA, bukan verdict satu arah
FORMAT  : tiap temuan = protokol 4 blok (temuan + kenapa penting dengan
          2 angka + analogi + SATU pertanyaan terpandu) → pembelajar
          menemukan perbaikannya sendiri; petunjuk bertingkat L1–L4
          kalau meleset; pujian ⭐ untuk keputusan DSA yang tepat
BATAS   : maks 3 temuan per sesi (beban kognitif pemula); hanya lensa
          DSA — gaya penulisan, keamanan, dan logika bisnis bukan
          ranahnya (skill lain masing-masing)
ARTEFAK : REVIEW-NOTES.md di proyek latihan — pola berulang ≥2 sesi
          = input lesson /teach-dsa + bahan retrospektif SIM-7
GRADUASI: konsisten 🟢 3 sesi → review mandiri dengan checklist,
          lalu menuju review produksi (code-review-and-quality)

DILARANG: memakai skill ini untuk kode PROYEK PRODUKSI nyata —
          itu ranah /acceptance-runner + code-review-and-quality (Bab 12).
```

Detail lengkap: **Bab 28 — Panduan Mode Belajar**
(`28-Panduan-Mode-Belajar-Workflow.md`).

---

**📅 Ditambahkan:** September 2026 (27.4b + routing bug fix + 27.7 handoff antar AI agent + 27.8 jalur adopsi proyek existing; 13 Sep 2026: Tahap 3.4b `constraint-driven-development` + Lapis 3 jadi 4 skill vendor; 18 Sep 2026: 27.4c Task Gate & Bootstrap — DoD mesin per task di BLUEPRINT/ACCEPTANCE + blok bootstrap di HANDOFF-PROMPT + formalisasi MODE DRY RUN/BUILD & DRYRUN-REPORT.MD di ai-coding-coach + caveman di adversarial-verifier & google-apps-script, hasil riset harness engineering OpenAI/Anthropic/Fowler/spec-kit/Cline/superpowers; 23 Sep 2026: 27.9 Mode Belajar — skill `teach-*` + Bab 28 untuk pembelajar arsitektur, termasuk Tangga Tes k6 yang menambal gap performance testing + jalur DSA (teach-dsa) + fase DSA-Review beginner (dsa-review, 27.9b); 23 Sep 2026 (lanjutan): 27.4c ATURAN 3 DSA Gate — task hot path wajib baris struktur data + Big-O operasi terpanas di BLUEPRINT/ACCEPTANCE + jalur Learn-As-You-Build (maks 2 pertanyaan terpandu per task, belajar mendalam di workspace belajar setelah sprint); 25 Sep 2026: Lapis 2 jadi 5 skill pendukung — /birdview (Qiuner/birdview) masuk: Tahap 3.5 langkah 12b architect pack visual (architecture.json + constraints.reviewed.json), Tahap 4 langkah 15b konfirmasi scope visual via activity.jsonl/activity.html, Tahap 6a langkah 20b tab Verification, 27.6.2 d comparison view, 27.8 peta as-adopted, aturan batin 27.4); 7 Okt 2026: **`/stitch-design` (Google Stitch) masuk sebagai
ALTERNATIF `/pen-design`** di slot Tahap 2 yang sama — agent WAJIB bertanya mana yang
dipakai, tidak boleh memilih sendiri. Aturan batin baru di 27.4: HTML Stitch = lampiran
BLUEPRINT, bukan implementasi; dilarang di Tahap 3.5 (`/birdview`) dan Tahap 5
(`/impeccable`); dilarang memilih `modelId` (`MODEL-POLICY.md`). Riset:
`riset-stitch-cli-mcp-sdk.md`); 9 Okt 2026: **`/sentry` masuk sebagai ALAT PRODUKSI**
(lapis baru: bukan skill, tapi layanan yang dipasang). Sentry sudah disebut di Tahap 6
langkah 22 & 25 sejak awal, tapi **tidak pernah diajarkan cara memasangnya** — celah itu
ditutup oleh **Bab 29**. Perubahan: 27.1 (lapis alat produksi) · 27.2 (baris routing 🛠️) ·
27.3 Tahap 5 langkah **19b** (instrumentasi + Sentry DIBERSAMA build) · 27.3 Tahap 6
langkah 21 (secret scan termasuk DSN/token) · langkah 22 (checklist P1 bagian Sentry
eksplisit) · langkah 25 (loop insiden pasca-production) · 27.4 (aturan batin `/sentry`) ·
27.4b (bug fix routing langkah 1: baca error via MCP Sentry) · 27.5 cheat sheet.
Fakta kunci: paket Developer **gratis selamanya** (5k error/bln) · kuota lewat = **data
dibuang, bukan ditagih** · MCP `https://mcp.sentry.dev/mcp` · self-hosted butuh 16 GB RAM
→ tidak disarankan. Riset: `riset-sentry.md`))
**📅 13 Nov 2026 — `/superdesign` menggantikan dua skill desain.** Keputusan xcode:
`/superdesign` (`superdesigndev/superdesign-skill`, MIT) jadi **satu-satunya skill desain aktif**
di alur; `/pen-design` + `/stitch-design` **NONAKTIF** (folder tetap ada, dikeluarkan dari
`SKILLS` di `tools/sync-skill-workflow.py` → daftar workflow **24 → 23 skill**). Perubahan:
27.1 (Lapis 2) · 27.2 (baris routing + legenda ⛔) · 27.3 Tahap 2 langkah 5–6, Tahap 3.5
catatan paralel, Tahap 5 langkah 18 · 27.4 (aturan batin `/superdesign` + blok NONAKTIF) ·
27.5 cheat sheet & tiga kesalahan · 27.6.1 perencanaan mini · referensi. **Override
`MODEL-POLICY.md` yang mengikat:** agent DILARANG `list-models`/`--model`; pakai model yang
sedang dipakai, xcode mengganti manual kalau perlu (draf canvas di-generate server dengan
default backend). **Sebaran:** hanya 4 agent — freebuff (`.agents`), agy (`.gemini/config`,
junction), opencode (`.config/opencode`), WorkBuddy (`.workbuddy-ai`) — lewat `SKILL_LOCS`
di skrip sync; 22 skill lain tetap 11 lokasi. **Live preview = canvas cloud** `?live=1`,
bukan localhost. ⚠️ Kredit generasi + kuota/harga belum terverifikasi (butuh login);
is #51 WAF 403 masih terbuka. Riset: `riset-superdesign-skill.md`.

**📅 29 Nov 2026 — P1–P3 dari perbandingan dotMD.id (xcode menyetujui implementasi).**
Riset: `riset-dotmd-id.md`. Lima poin masuk ke **SKILL.md pemiliknya DAN Bab 27**
(bukan cuma dokumen — preseden kegagalan mode DRY RUN):

- **P1.1 / P3.5 → `/prd-generator`:** `docs/FEATURE-MAP.MD` (node `module`/`entity`/
  `integration` + edge berlabel) jadi **sumber tunggal**. PRD, Rencana Tugas Awal,
  dan blok Mermaid **diturunkan dari graf yang sama**. Mind map = render graf itu,
  **tanpa skill baru** (27.3 langkah 7b).
- **P1.2 → `/scaffolder`:** `SKILLS.MD` (manifest **proyek ini**, bukan 23 skill global)
  + `FIRST-PROMPT.MD` + pemetaan tetap `.agents/skills` · `.claude/skills` (`@AGENTS.md`)
  · `.opencode/skills`. Kata "mis." di 27.7.4 diganti aturan.
- **P2.3 → `/idea-clarifier`:** mode cepat 4 opsi; jawaban `Generate` ditulis sebagai
  **ASUMSI**, bukan keputusan. Interview penuh tetap wajib untuk uang nyata/multi-user/
  data sensitif (27.3 langkah 4b).
- **P2.4 → `/prd-generator` + 27.5c:** revisi PRD pra-build = diff → persetujuan
  eksplisit → `DECISIONS.MD`. Beda dengan 27.6 (revisi fitur saat development).

🔴 Tidak ada perubahan pada daftar 23 skill, `MODEL-POLICY.md`, atau sebaran
`superdesign` (tetap 4 agent). Skill yang berubah disinkronkan ke **11 lokasi termasuk
`~/skills` global**; verifikasi wajib
`OK: 23 skill workflow, 246 pasangan skill×lokasi identik.`

**📅 11 Des 2026 — `/proses-desain` = skill ke-24 (Lapis 2): prosedur desain 2 gerbang.**
Keputusan xcode. Diadaptasi dari `design-process` (`julianromli/ai-skills`; repo **tanpa
berkas LICENSE** → ditulis ulang dalam Bahasa Indonesia, **bukan salinan**). Daftar
workflow **23 → 24 skill**; verifikasi **246 → 257 pasangan** = (23 × 11) + (1 × 4).
Perubahan: 27.1 (Lapis 2 jadi 6 skill) · 27.2 (baris routing + catatan kanvas) ·
27.3 Tahap 2 langkah **4c** (sebelum mockup) & Tahap 5 langkah 18 · 27.4 (aturan batin
`/proses-desain`) · 27.5 cheat sheet + kesalahan ke-4.

Empat penyesuaian wajib (bentrok dengan aturan repo yang sudah ada):

1. **Deteksi kanvas dibuang.** design-process menyuruh mendeteksi Paper/Wonder/pen.dev/
   Figma MCP — bertabrakan dengan keputusan 13 Nov 2026. Kanvas = `/superdesign`; tool
   lain hanya kalau xcode menyebutnya eksplisit.
2. **Tidak mewawancarai ulang.** Langkah 1 hanya melengkapi 5 hal khas desain dari
   problem brief `/idea-clarifier` (pengguna, masalah, JTBD, tanda berhasil, non-goal).
3. **GERBANG 1 menang atas mode cepat (4b).** ASUMSI ≠ persetujuan. Tanpa konfirmasi
   eksplisit → tulis `GERBANG 1: TIDAK DIKONFIRMASI` lalu berhenti.
4. **Jumlah arah = keputusan xcode**, bukan 3 tetap — tiap variasi `/superdesign`
   memakai kredit (27.4).

Eksekusi kode tetap milik `/ai-coding-coach`; draf kanvas = **spesifikasi**. Nilai yang
ditambal: audit layar nyata + benchmark konvensi + tabel trade-off — tiga hal yang
sebelumnya tidak ada di Tahap 2.

**📅 15 Des 2026 — 10 skill verbatim pihak ketiga (Lapis 3): review UI + motion.**
Keputusan xcode. Dua sumber: `jakubkrehel/skills` (**MIT**, 14k★) → `better-interface` + 7 domain `better-*`; `Jakubantalik/transitions.dev` (lisensi custom, 6.9k★) → `transitions-dev` + `transitions-polish`. Daftar workflow **24 → 34 skill**; verifikasi **257 → 367 pasangan** = (33 × 11) + (1 × 4). Sumber verbatim: `skills-vendor/<nama>/` → `~/.agents/skills/` → 11 lokasi; terdaftar di `skills-lock.json`. Perubahan: 27.1 (Lapis 3 jadi 14) · 27.2 (3 baris routing + legenda) · 27.3 Tahap 5 langkah **19c** (transitions) + **19d** (better-interface sebelum acceptance) · 27.4b (tabel + aturan pakai) · 27.5 cheat sheet. **Tidak** masuk: `interface-review` (dirujuk better-interface langkah 2 — user-invoked, tidak diinstal). ⚠️ `transitions-dev` description 1797 char > batas spec 1024 — validator HARD; keputusan xcode: **biarkan verbatim**.

**📚 Referensi utama:** Bab 8, 10, 12, 13, 14, 22, 25, 26 + **Bab 29 (Sentry)** + SKILL.md asli dari **superdesign** (MIT), taste-skill, impeccable, browser-skill + skill NONAKTIF pen-design, stitch (Google Stitch) + `design-process` (julianromli/ai-skills, tanpa LICENSE — ditulis ulang) + skill otentik dari addyosmani/agent-skills dan obra/superpowers (27.4b) + jakubkrehel/skills (MIT) dan Jakubantalik/transitions.dev (lisensi custom) (27.4b) + `riset-superdesign-skill.md` + `riset-dotmd-id.md`
**🎯 Tujuan:** Panduan operasional harian: ritel semua skill — utama, pendukung, skill otentik pihak ketiga, dan router — dari ide sampai aplikasi dipantau di production, termasuk alur bug fix, handoff antar AI agent, jalur adopsi untuk proyek existing (27.8), dan Mode Belajar untuk pembelajar arsitektur (27.9 → Bab 28)
