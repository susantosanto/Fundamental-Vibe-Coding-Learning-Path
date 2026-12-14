# Scaffold Structure (Bab 6.1)

Create exactly this structure. No additions, no removals.

```
<NAMA_PROYEK>/
│
├── AGENTS.MD                    # Router utama — baca PERTAMA
├── SKILLS.MD                    # Skill aktif PROYEK INI (bukan daftar global 23)
├── FIRST-PROMPT.MD              # Prompt pembuka untuk chat builder
├── CLAUDE.MD                    # Config untuk Claude Code
├── CODEX.MD                     # Config untuk OpenAI Codex
├── README.MD                    # Overview untuk manusia
│
├── docs/
│   ├── ARCHITECTURE.MD
│   ├── DATA-MODEL.MD
│   ├── API.MD
│   ├── PERMISSIONS.MD
│   └── VALIDATION.MD
│
├── planning/
│   ├── meetings/
│   └── sprints/
│       └── sprint-001/          # directory only — diisi /sprint-planner
│
├── STATE.MD
├── DECISIONS.MD
├── DOMAIN.MD
├── RISKS.MD
├── QUESTIONS.MD
├── FILE-INVENTORY.MD
│
├── references/
├── src/
├── architect-packs/
│
├── .agents/
│   └── skills/                  # Format lintas agent (freebuff, agy, dll.)
├── .opencode/
│   └── skills/                  # Format bawaan OpenCode
└── .claude/
    ├── settings.json
    ├── skills/
    ├── agents/
    └── hooks/
```

## Pemetaan folder skill per agent (P1.2 / Bab 27.7.4)

| Target | Folder skill di proyek | Aturan tambahan |
|---|---|---|
| Semua agent (default) | `.agents/skills/` | Format Markdown standar; dipakai freebuff, agy, dan agen `.agents` lain |
| Claude Code | `.claude/skills/` | `CLAUDE.md` tipis berisi `@AGENTS.md` — jangan duplikasi isi router |
| OpenCode | `.opencode/skills/` | Struktur folder bawaan OpenCode |

Aturan: **satu skill = satu folder**. Jangan menyalin 34 skill global ke dalam proyek;
`SKILLS.MD` hanya berisi skill yang benar-benar dipakai proyek ini.

## File templates (minimum content)

### AGENTS.MD

```markdown
# AGENTS.MD — Router Utama

## Model Operasi
- Metode Architect-Builder (folder = source of truth, bukan chat history)
- Architect: ChatGPT/Claude — Builder: <tool yang dipakai user>

## File yang Harus Dibaca (urutan wajib)
1. AGENTS.MD (file ini)
2. STATE.MD (status terkini)
3. DECISIONS.MD (keputusan yang sudah dibuat)
4. DOMAIN.MD (konteks bisnis)
5. Pack sprint aktif (planning/sprints/sprint-XXX/)

## Aturan Builder
- JANGAN mulai coding tanpa architect pack
- SELALU dry run dulu → laporkan rencana → TUNGGU persetujuan
- SELALU berikan bukti (test output asli, screenshot)
- JANGAN mengubah requirements tanpa persetujuan
- JANGAN pakai library yang tidak ada di BLUEPRINT.MD

## Workflow
1. Baca architect pack sprint aktif
2. Dry run → lapor hasil
3. Disetujui → coding + test
4. Selesai → lapor hasil dengan bukti
```

### STATE.MD

```markdown
# STATE.MD — Status Proyek

## Informasi Proyek
- Nama: <nama>
- Mulai: <tanggal>

## Status Saat Ini
- Sprint Aktif: (belum ada)
- Status: Perencanaan awal
- Terakhir Diperbarui: <tanggal>

## Riwayat Sprint
| Sprint | Nama | Status | Tanggal |
|--------|------|--------|---------|

## Langkah Selanjutnya
- Jalankan /idea-clarifier

## Blockers
- (tidak ada)
```

### DECISIONS.MD

```markdown
# DECISIONS.MD — Log Keputusan

## Format
[YYYY-MM-DD] Keputusan: <apa>
  Status: proposed | accepted | superseded
  Alasan: <mengapa>
  Dibuat oleh: <siapa>
  Dampak: <apa yang berubah>
```

### DOMAIN.MD

```markdown
# DOMAIN.MD — Domain Bisnis

## Tentang <perusahaan/user>
## Terminologi Penting
## Pengguna Sistem
## Aturan Bisnis
## Pain Points
```

### RISKS.MD

```markdown
# RISKS.MD — Daftar Risiko

## Format
⚠️ [Kemungkinan: Tinggi/Sedang/Rendah] RISIKO: <deskripsi>
  Dampak: <Tinggi/Sedang/Rendah>
  Mitigasi: <solusi>
```

### QUESTIONS.MD

```markdown
# QUESTIONS.MD — Pertanyaan Terbuka

## Format
❓ [OPEN] Pertanyaan: <isi>
  Ditanya: <tanggal> | Dari: <siapa> | Status: Menunggu jawaban
✅ [CLOSED] Pertanyaan: <isi> — Jawaban: <isi> — Ditutup: <tanggal>
```

### FILE-INVENTORY.MD

```markdown
# FILE-INVENTORY.MD

| File | Sumber | Format | Catatan |
|------|--------|--------|---------|
```

### docs/* (each of the five)

```markdown
# <JUDUL>
(Masih kosong — diisi oleh skill perencanaan yang relevan.)
```

### SKILLS.MD

```markdown
# SKILLS.MD — Skill aktif proyek ini

> Bukan daftar 34 skill global. Hanya skill yang dipakai proyek ini.
> Mengubah daftar = keputusan baru → catat di DECISIONS.MD.

| Skill | Tahap | Sumber | Catatan |
|-------|-------|--------|---------|
| (belum ada) | — | — | Diisi setelah /idea-clarifier dan /sprint-planner |

## Aturan
- Satu skill = satu folder. Jangan duplikasi skill dengan `name:` sama.
- Folder skill proyek: `.agents/skills/` (default), `.claude/skills/`, `.opencode/skills/`.
- Skill global tetap diurus oleh `SINKRONISASI-SKILL.md` — jangan disalin semua ke sini.
```

### FIRST-PROMPT.MD

```markdown
# FIRST-PROMPT.MD — Prompt pembuka proyek

Salin seluruh blok di bawah ke chat builder SEBELUM ada sprint aktif.

## Prompt
Baca AGENTS.MD, STATE.MD, DECISIONS.MD, dan SKILLS.MD.
Kamu adalah BUILDER. Jangan menulis kode sebelum ada architect pack
dan dry run yang disetujui. Laporkan pemahamanmu dalam 3 kalimat,
lalu tunggu instruksi sprint berikutnya.

## Kalau sprint sudah ada
Tambahkan: lalu baca planning/sprints/sprint-001/HANDOFF-PROMPT.MD
dan jalankan blok bootstrap di dalamnya sebelum merencanakan.
```
