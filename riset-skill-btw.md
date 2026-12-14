# Riset: skill `/btw` (btw-quick-context-assistant)

**Tanggal:** 22 Okt 2026 · **Sumber utama:** repo `mkurman/zorai` (bukan situs marketplacenya)

---

## 1. Asal & bentuk

| Item | Nilai |
|---|---|
| Listing | `mcpmarket.com/tools/skills/btw-quick-context-assistant` |
| Repo asal | `github.com/mkurman/zorai` — MIT, 324★, 24 fork, dibuat 10 Mar 2026, push 20 Okt 2026 |
| Path skill | `skills/gsd-2/skills/btw/SKILL.md` (commit `d1f7b3a`) |
| Ukuran | **44 baris · 2.284 byte · 1 file** (tanpa `references/`, tanpa script, tanpa MCP) |
| Pack induk | `skills/gsd-2/` berisi **20 skill** (btw, review, test, lint, agent-browser, frontend-design, debug-like-expert, best-practices, …) |
| Klaim "312 GitHub stars" | **stars repo `zorai`**, bukan stars skill — tidak ada metrik pemakaian per skill |

Frontmatter: `name`, `description`, `tags: [gsd-2, skills, btw]`.
⚠️ `tags` bukan field standar SKILL.md → diabaikan agent; hanya `name` + `description` yang berpengaruh.

## 2. Isi (ringkas verbatim)

Empat larangan + satu fallback:

- Jawab **hanya** dari konteks percakapan (file yang sudah dibaca, keputusan, kode yang sudah dilihat).
- **DILARANG memakai tool apa pun** — no Read, no Bash, no Grep, no Search.
- Kalau jawaban butuh membaca sesuatu yang baru → katakan butuh, sarankan tanya sebagai prompt biasa:
  *"I'd need to [read X / run Y / look up Z] to answer that — ask it as a normal prompt when you're ready."*
- Jawab 1–3 kalimat, jangan menyimpulkan pekerjaan utama, jangan menawarkan langkah lanjut, lalu **stop**.

Contoh yang dianjurkan: `/btw nama file config tadi apa?` · `/btw kita di branch mana?` ·
`/btw tadi kasus null-nya sudah ditangani?`

## 3. Kategori skill

Bukan skill kapabilitas (tidak menambah kemampuan), tapi **skill batasan perilaku** —
nilainya dari apa yang *dilarang*. Setara "mode percakapan", bukan alat.

## 4. Posisi di pipeline Bab 27

| Lapis | Cocok? | Alasan |
|---|---|---|
| Lapis 0 router (`materi-reference`) | ❌ | router mengarahkan ke bab; btw tidak mengarahkan ke mana pun |
| Lapis 1 pipeline (13) | ❌ | setiap skill Lapis 1 memiliki tahap + artefak; btw tidak menghasilkan file |
| Lapis 2 pendukung (6) | ❌ | Lapis 2 dipanggil di dalam tahap dan menghasilkan artefak (mockup, HTML, peta, screenshot) |
| Lapis 3 pihak ketiga (4) | ⚠️ | bentuknya verbatim pihak ketiga, tapi 4 skill Lapis 3 mengubah cara kerja saat build; btw hanya membatasi jawaban |
| Alat ad-hoc (gaya `/sentry`) | ✅ | paling tepat: dipakai sesekali, bukan tahap |

**Kesimpulan: tidak masuk 24 skill.**

## 5. Empat alasan penolakan

1. **Tidak menghasilkan artefak.** Pipeline 27.3 dinilai dari file yang lahir per tahap; btw tidak
   menambah satu pun.
2. **Bertabrakan dengan aturan repo.** `AGENTS.MD` §4 "bukti, bukan klaim" + 27.4c gate mesin.
   btw secara eksplisit melarang verifikasi — kebalikan dari sensor yang dibangun repo ini.
3. **Premisnya rapuh di sesi panjang.** "Konteks sesi" setelah context compaction = **ringkasan**,
   bukan transkrip. Ringkasan lossy; btw akan menjawab yakin dari ringkasan yang keliru.
   (Bukti langsung: sesi repo ini sendiri sudah dipadatkan.)
4. **Biaya drift.** 1 skill × 11 lokasi = 11 titik baru; riwayat repo sudah 8 versi `WORKFLOW.md`.

## 6. Kapan ia tetap berguna

- Sesi panjang **satu agent** tanpa compaction, saat pertanyaan sekunder (nama file, branch,
  keputusan tadi) mengganggu alur.
- Menghemat tool call: tanpa btw, agent cenderung membaca ulang file untuk pertanyaan sepele.

Yang sudah menutup kebutuhan ini di repo: **`state-keeper`** (STATE.MD / DECISIONS.MD /
QUESTIONS.MD = konteks tahan lama) + prinsip 27.7 "folder = source of truth, chat bukan".

## 7. Kalau tetap dipakai — syarat minimum

1. **Satu agent saja** (workbuddy), jangan disebar ke 11 lokasi, jangan masuk `SKILLS` di
   `tools/sync-skill-workflow.py`.
2. Ubah satu aturan: **boleh membaca `STATE.MD` + `DECISIONS.MD` sekali** sebelum menjawab
   (versi 22 Okt: `btw-state`). Tanpa itu, ia menjawab dari ingatan sesi.
3. Jangan andalkan larangan tool — tidak ada `allowed-tools` di frontmatter, jadi larangan hanya
   tekstual dan tidak ditegakkan mesin.

## 8. Catatan risiko

- `description` memuat *"Use when you need a fast answer…"* → bisa **auto-trigger** untuk
  pertanyaan biasa, membuat agent menjawab tanpa membaca file. Di repo ini itu pelanggaran §4.
- Pack induk `gsd-2` menduplikasi ~6 skill yang sudah dimiliki repo (review, test, lint,
  agent-browser, frontend-design, debug-like-expert) → jangan adopsi pack-nya, hanya irisannya.
- MIT mengatur kode skill, bukan jaminan kualitas isinya.
