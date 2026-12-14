# SINKRONISASI SKILL WORKFLOW — 11 LOKASI + LOKASI PER SKILL

> **Aturan:** ubah skill di **satu tempat**, jalankan **satu perintah**, lokasi tujuan ikut.
> Ruang lingkup: **34 skill alur pengembangan aplikasi** (Bab 27). `teach-*`, `dsa-review`,
> `latihan-*`, `architecture-diagram` **tidak** termasuk.
> ⚠️ **Sejak 13 Nov 2026:** 22 skill → 11 lokasi, **`superdesign` → hanya 4 lokasi**
> (lihat §3b). `/pen-design` + `/stitch-design` **NONAKTIF** (§4).
> ➕ **11 Des 2026:** `proses-desain` = skill ke-24 → **23 skill × 11 lokasi**.
> ➕ **15 Des 2026:** 10 skill verbatim (`better-*` ×8 + `transitions-*` ×2) → **33 skill × 11 lokasi**.

---

## 1. Aturan yang mengikat

1. **Sumber kebenaran:** `skills/<nama>/` di repo ini. Kalau skill belum ada di repo,
   `~/.agents/skills/<nama>/` jadi sumber sementara — dan itu **utang** yang harus
   dipindahkan ke repo, bukan kebiasaan.
2. **Jangan salin manual** ke lokasi mana pun. Satu perintah, satu hasil; skrip yang
   memutuskan ke mana (lihat aturan 9).
3. **Setelah setiap perubahan** skill (SKILL.md, `references/`, `scripts/`, frontmatter)
   → jalankan sync → jalankan verifikasi. Tanpa verifikasi, perubahan dianggap belum ada.
4. **Jangan percaya exit-code saja.** Baca output: `HILANG` dan `BEDA` harus nol.
5. **Gemini memakai junction**, bukan salinan. `cp -R` ke `.gemini/config/skills` akan
   membuat salinan kedua yang membeku — persis kegagalan yang ingin dihindari.
6. **CRLF bukan drift.** Verifikasi memakai md5 setelah normalisasi `\r`. File yang
   "berbeda 1.200 byte" tapi identik setelah normalisasi = tidak perlu disentuh.
7. **Satu skill, satu nama folder.** `design-taste-frontend` disimpan sebagai
   `taste-skill` di lokasi yang sudah memakai nama itu. Jangan membuat dua folder dengan
   `name:` yang sama — agent bisa memuat keduanya.
8. **Mengubah = sengaja.** Kalau hanya ingin melihat keadaan, pakai `--check` (read-only).
9. **Lokasi per skill dihormati.** `SKILL_LOCS` di skrip menentukan ke mana satu skill
   disebar. Jangan menambah lokasi `superdesign` tanpa keputusan xcode.
10. **NONAKTIF ≠ hapus.** Skill yang dikeluarkan dari `SKILLS` tetap ada di disk. Skrip
    tidak menyentuhnya lagi — itu disengaja, bukan folder yang hilang.

## 2. Perintah

```bash
python tools/sync-skill-workflow.py            # backup → salin → verifikasi
python tools/sync-skill-workflow.py --check    # verifikasi saja, tidak menulis
python tools/sync-skill-workflow.py --prune    # + hapus file sisa versi lama
```

Skrip membuat backup dulu di `_backup/sync-skills-<stamp>/` (satu folder per lokasi),
lalu **menimpa** file. Tanpa `--prune`, ia **tidak menghapus** apa pun; file sisa versi
lama hanya dilaporkan sebagai `SISA VERSI LAMA`. Dengan `--prune`, file yang tidak ada di
sumber dihapus, lalu folder yang jadi kosong ikut dibuang — hanya di dalam 34 skill aktif
itu, tidak menyentuh skill lain **maupun** dua skill NONAKTIF.
Verifikasi sukses (15 Des 2026): `OK: 34 skill workflow, 367 pasangan skill×lokasi identik.`
= (33 × 11) + (1 × 4). Angka sebelumnya (11 Des 2026) = `OK: 24 skill workflow, 257 pasangan`.

## 3. Sebelas lokasi

| # | Lokasi | Cara | Dibaca oleh |
|---|---|---|---|
| 1 | `~/.agents/skills/` | salinan (sumber cadangan) | freebuff + agen berbasis `.agents` |
| 2 | `~/.claude/skills/` | salinan | Claude Code |
| 3 | `~/.codex/skills/` | salinan | Codex |
| 4 | `~/.config/opencode/skills/` | salinan | opencode (`skills.paths` di `opencode.json`) |
| 5 | `~/.omp/agent/skills/` | salinan | omp |
| 6 | `~/.pi/agent/skills/` | salinan | pi |
| 7 | `~/.workbuddy-ai/skills/` | salinan | WorkBuddy |
| 8 | `~/.zcode/skills/` | salinan | ZCode |
| 9 | `~/.cline/skills/` | salinan | Cline CLI |
| 10 | `~/skills/` | salinan | "global kedua" |
| 11 | `~/.gemini/config/skills/` | **junction** per skill → `.agents/skills/<nama>` | agy / Gemini |

⚠️ Lokasi hantu yang **tidak** dipakai skrip: `~/.gemini/skills/`, `~/.pi/skills/`,
`~/.opencode/skills/`. Ketiganya salinan lama; mengubahnya tidak berpengaruh ke agent.
Kalau mau dipakai, itu keputusan terpisah — jangan disinkronkan diam-diam.

## 3b. Lokasi khusus `superdesign` (keputusan xcode 13 Nov 2026)

`SKILL_LOCS` di `tools/sync-skill-workflow.py` membatasi **hanya** skill ini ke 4 agent:

| Agent | Lokasi | Cara |
|---|---|---|
| freebuff | `~/.agents/skills/` | salinan |
| opencode | `~/.config/opencode/skills/` | salinan |
| WorkBuddy | `~/.workbuddy-ai/skills/` | salinan |
| agy | `~/.gemini/config/skills/` | **junction** → `.agents/skills/superdesign` |

Alasan: `vercel-labs/skills` tidak punya slug untuk freebuff/WorkBuddy, dan slug
`gemini-cli` menulis ke `~/.gemini/skills/` (**lokasi hantu**). Jadi salinan manual
lewat skrip lebih aman daripada `npx skills add`. 33 skill lain tetap ke 11 lokasi.

## 4. Tiga puluh empat skill aktif

**Lapis 1 — pipeline utama (13):**
`scaffolder` · `idea-clarifier` · `prd-generator` · `tech-stack-advisor` ·
`entity-modeler` · `module-planner` · `sprint-planner` · `ai-coding-coach` ·
`acceptance-runner` · `security-dependency-auditor` · `deploy-production-gate` ·
`state-keeper` · `constitution`

**Lapis 2 — pendukung (6):**
`superdesign` · `proses-desain` · `design-taste-frontend` · `birdview` · `impeccable` ·
`browser-skill`

➕ `proses-desain` (11 Des 2026) = **prosedur** desain 5 langkah + 2 gerbang, bukan skill
desain baru yang berdiri sendiri: kanvasnya tetap `superdesign`, eksekusi kodenya tetap
`ai-coding-coach`. Disebar ke **11 lokasi** (bukan lewat `SKILL_LOCS`) karena aturannya
dipakai di semua tahap, termasuk saat `superdesign` tidak dipanggil.

**Lapis 3 — produksi + review UI/motion (14):**
`observability-and-instrumentation` · `debugging-and-error-recovery` ·
`systematic-debugging` · `constraint-driven-development` ·
`better-interface` · `better-accessibility` · `better-layout` · `better-writing` ·
`better-typography` · `better-colors` · `better-ui` · `better-motion` ·
`transitions-dev` · `transitions-polish`

➕ 15 Des 2026 = 10 skill **verbatim** dari upstream (sumber: `skills-vendor/<nama>/`):
8 `better-*` (jakubkrehel/skills, **MIT**) — `better-interface` = orkestrator review UI
yang merutekan ke 7 domain `better-*`; 2 `transitions-*` (Jakubantalik/transitions.dev,
lisensi custom: gratis personal/komersial, **dilarang redistribusi sebagai library pesaing**).
⚠️ `transitions-dev` description 1797 char > batas spec 1024 — keputusan xcode: **biarkan
verbatim** (validator repo melaporkan HARD; lihat Bab 27 §27.4b).

**Router (1):** `materi-reference`

**⛔ NONAKTIF (bukan bagian dari 34):** `pen-design` · `stitch`.
Keduanya dikeluarkan dari `SKILLS` pada 13 Nov 2026 karena xcode hanya ingin memakai
`superdesign`. **Foldernya tidak dihapus dan tidak diubah** — skrip cuma berhenti
menyinkronkan serta memverifikasinya. Mengaktifkan lagi butuh keputusan xcode.

## 5. Kalau verifikasi gagal

- **`HILANG`** — sumber tidak ada, atau lokasi tidak bisa ditulis. Cek `src_of()` di skrip.
- **`BEDA`** — ada dua versi berbeda. Jangan "pilih yang lebih baru" dari tanggal file;
  cari dulu mana yang memuat aturan terbaru (mis. `sprint-planner` wajib memuat
  `DSA line (27.4c ATURAN 3)`).
- **`SISA VERSI LAMA`** — file lama yang tidak ada di sumber. Jalankan
  `python tools/sync-skill-workflow.py --prune` (backup sudah dibuat lebih dulu).
- Pulihkan dari `_backup/sync-skills-<stamp>/<lokasi>/<skill>/`.

---

**📅 Dibuat:** 17 Oktober 2026 · **Diperbarui:** 15 Desember 2026 (34 skill: + 10 skill verbatim `better-*` + `transitions-*`)
**📚 Terkait:** `tools/sync-skill-workflow.py` · `AGENTS.MD` §5 ·
`architecture-planner/MATERI-PECAHAN/27-Panduan-EndToEnd-Semua-Skill.md` ·
`riset-superdesign-skill.md`
