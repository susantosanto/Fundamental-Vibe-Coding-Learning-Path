# Riset — Template Skill untuk 4 Kategori

> **Alur bisnis · Pecah problem · Review code · Cari bug**
> Tanggal: 11 Des 2026 · Metode: buka dokumen resmi/standar/paper primer, bukan blog.
> Legenda bukti: ✅ halaman resmi dibuka & dikutip langsung · 🟡 sitasi bibliografis
> terverifikasi, isi belum dibaca penuh · ⚠️ belum terverifikasi.

---

## 0. Ringkasan

| Kategori | Sumber resmi terkuat | Status di repo xcode | Celah utama |
|---|---|---|---|
| Alur bisnis | **BPMN 2.0** (OMG, formal/11-01-03) · Event Storming (Brandolini) · C4 (Brown) · Service Blueprint (Shostack 1984) | ada `service-blueprint`, `user-flow-diagram`, `journey-map`, `state-machine` | **tidak ada** skill yang memodelkan **proses bisnis** (aktor → aktivitas → keputusan → pengecualian → aturan). Semua yang ada berorientasi UX/UI, bukan operasi bisnis |
| Pecah problem | **Polya 1945** (4 langkah) · **Cynefin** (Snowden & Boone, HBR 2007) · **WBS 100% rule** (PMI) · **spec-kit assessment** (GitHub) | ada `brainstorming`, `idea-clarifier`, `writing-plans`, `task-delegator`, `planning-with-files` | **tidak ada** prosedur dekomposisi eksplisit (pohon isu, uji MECE, gerbang "layak dikerjakan atau tidak") |
| Review code | **Google eng-practices** (Standard + Looking For + Small CLs) · **Conventional Comments** | ada `caveman-review`, `crit`, `implement-review-loop`, `requesting/receiving-code-review`, `adversarial-verifier` | **tidak ada standar**: taksonomi severity, checklist 12 poin, format label. Review sekarang = "komentar ringkas", bukan "standar" |
| Cari bug | **The Debugging Book** (Zeller) · **Delta Debugging** (Zeller & Hildebrandt, IEEE TSE 2002) · **spec-kit bug extension** | ada `systematic-debugging`, `debugging-and-error-recovery` | **tidak ada** reproduksi minimal, reduksi input (ddmin), rantai sebab-akibat, verdict terukur |

**Kesimpulan:** 4 kategori ini **tidak punya contoh resmi** dari Anthropic. Dari 19 skill di
`github.com/anthropics/skills`, tidak satu pun menyentuh review code, debugging, proses
bisnis, atau dekomposisi masalah ✅. Jadi template harus dibangun dari **standar domain**,
bukan dari meniru contoh resmi.

---

## 1. Format skill — fakta terverifikasi

Sumber: `agentskills.io/specification` ✅ dan `github.com/anthropics/skills` ✅.

Aturan yang mengikat (dikutip):

- `name` — maks 64 karakter, hanya `a-z 0-9 -`, tidak boleh mulai/berakhir `-`,
  **tidak boleh `--`**, dan **harus sama dengan nama folder induk**.
- `description` — maks **1024** karakter; "Should describe both what the skill does and
  when to use it" + "Should include specific keywords".
- `SKILL.md` — "Keep your main SKILL.md under **500 lines**."
- Progressive disclosure 3 lapis: metadata (~100 token) → isi `SKILL.md`
  (**< 5000 token** disarankan) → `references/`/`scripts/`/`assets/` saat dibutuhkan.
- Referensi file: "Keep file references **one level deep** from SKILL.md."
- Validasi: `skills-ref validate ./my-skill`.

Template resmi `template/SKILL.md` ✅ isinya **4 baris**:

```yaml
---
name: template-skill
description: Replace with description of the skill and when Claude should use it.
---
# Insert instructions below
```

Artinya: tidak ada "template bisnis/review/bug" resmi. Yang ada hanya kerangka kosong.

Panduan penulisan dari Anthropic ✅ (`equipping-agents-for-the-real-world-with-agent-skills`):

- "**Start with evaluation**: Identify specific gaps in your agents' capabilities by running
  them on representative tasks and observing where they struggle."
- "Pay special attention to the `name` and `description`... Claude will use these when
  deciding whether to trigger the skill."
- Skill = "onboarding guide for a new hire", bukan ensiklopedia.

Konsekuensi praktis untuk 4 template di bawah: **isi harus berupa prosedur + gerbang**,
bukan kumpulan teori. Teori masuk `references/`.

---

## 2. Kategori A — Alur bisnis

### 2.1 Sumber resmi

**BPMN 2.0 — OMG** ✅ (`omg.org/spec/BPMN/2.0`, dokumen `formal/11-01-03`, Des 2010;
disuperseded oleh 2.0.1). Kutipan:

> "Business Process Model and Notation has become the **de-facto standard** for business
> processes diagrams. It is intended to be used directly by the stakeholders who design,
> manage and realize business processes, but at the same time be **precise enough to allow
> BPMN diagrams to be translated into software process components**."

Yang penting diambil: BPMN memisahkan **alur (flow)** dari **aturan (rule)** dan punya
konsep eksplisit untuk **gateway** (percabangan) dan **event** (pemicu). Ini yang bikin ia
bisa diterjemahkan jadi kode.

**Event Storming — Alberto Brandolini** ✅ (`eventstorming.com`). Empat gaya:

| Gaya | Untuk apa (kutipan) |
|---|---|
| Improve | "Dig into the business flow of an entire line of business" |
| Envision | "Explore the landscape of an entire new business ecosystem" |
| Explore | "Design services collaboratively, involving key stakeholders" |
| Design | "Design key software behaviour for your most critical processes" |

⚠️ Tingkat Big Picture / Process / Design **tidak** ada di halaman resmi — itu dari buku
Brandolini (`Introducing EventStorming`, Leanpub). Jangan dikutip sebagai "dari situs resmi".

**C4 model — Simon Brown** ✅ (`c4model.com`): 4 abstraksi (software system, container,
component, code) + 4 diagram + 3 diagram pendukung (landscape, dynamic, deployment);
"Notation independent" dan "Tooling independent".

**Service Blueprint — G. Lynn Shostack** 🟡 (HBR 62(1), 1984, hlm. 133–139). 5 lajur:
physical evidence · user actions · frontstage · backstage · support processes.

### 2.2 Kerangka isi skill "alur-bisnis"

Urutan yang harus dipaksa, bukan opsional:

1. **Aktor & tujuan** — siapa memulai, siapa menerima hasil.
2. **Pemicu & hasil akhir** — apa yang menyalakan alur, apa yang menandakan selesai.
3. **Jalur normal** — langkah berurutan, tiap langkah punya input → output.
4. **Gateway** — titik keputusan + **kondisi** tiap cabang (harus bisa dievaluasi, bukan "jika perlu").
5. **Jalur pengecualian** — minimal: data tidak lengkap, aktor tidak merespons, waktu habis,
   duplikat. **Wajib ada**, bukan lampiran.
6. **Aturan bisnis bernomor** (R1, R2, …) — terpisah dari diagram, supaya bisa diuji.
7. **Data yang berpindah** — tabel: langkah → field → siapa berhak mengubah.
8. **Ukuran** — berapa lama, siapa menyetujui, apa yang dihitung.

Output minimal: Mermaid `flowchart` + tabel aturan + daftar asumsi terbuka.

### 2.3 Anti-pola yang harus dilarang skill

- Menggambar diagram sebelum daftar aturan → diagram jadi dekorasi.
- Mencampur "cara bisnis bekerja" dengan "cara sistem bekerja" (satu diagram dua kebenaran).
- Jalur gagal tidak digambar → bug produksi lahir di sini.
- Istilah karangan tanpa definisi (aturan repo: jangan pakai istilah sendiri tanpa menjelaskan).

---

## 3. Kategori B — Pecah problem

### 3.1 Sumber resmi

**Polya, *How to Solve It* (Princeton, 1945)** ✅ (dikonfirmasi lintas sumber akademik):
4 langkah — understand the problem · devise a plan · carry out the plan · **look back**.

Nilai untuk skill: langkah 1 dan 4 yang paling sering dilewati. "Look back" = periksa ulang
apakah hasilnya benar-benar menjawab pertanyaan awal.

**Cynefin — Snowden & Boone, HBR 2007** 🟡 (teks penuh berbayar; nama domain adalah istilah
baku). Lima domain + respons:

| Domain | Ciri | Respons |
|---|---|---|
| Clear/obvious | sebab-akibat jelas | sense → categorise → respond |
| Complicated | butuh keahlian | sense → analyse → respond |
| Complex | sebab-akibat baru terlihat setelah terjadi | **probe** → sense → respond |
| Chaotic | tidak ada pola | **act** → sense → respond |
| Confusion/disorder | belum tahu domain mana | pecah dulu sampai domain jelas |

Nilai untuk skill: **cara memecah problem bergantung domain.** Problem complicated boleh
dipecah jadi paket kerja. Problem complex tidak boleh — harus dipecah jadi **percobaan
kecil yang aman gagal**, bukan rencana besar.

**WBS 100% rule — PMI, *Practice Standard for Work Breakdown Structures* (ed. 3, 2019)** 🟡
(tidak berhasil diverifikasi di pmi.org; rumusannya konsisten di banyak sumber):
WBS harus memuat **100%** lingkup — tidak kurang, tidak lebih; anak-anak node harus
**saling lepas** (mutually exclusive) dan totalnya = induknya.

**GitHub spec-kit** ✅ (`github/spec-kit`, MIT). Ini yang paling dekat dengan "skill template
pecah problem" yang resmi dan jalan:

- SDD: `/speckit-constitution` → `/speckit-specify` → `/speckit-plan` → `/speckit-tasks` →
  `/speckit-implement` → `/speckit-converge` (ulangi sampai laporan `Converged`).
- Extension **assess** (khusus menilai ide): `assess-intake` → `assess-research` →
  `assess-define` → `assess-shape` → `assess-decide`; keputusan akhir:
  **`go` / `needs-clarification` / `kill`**.
- Prinsipnya: "These are independent entry points, not mandatory phases."

Nilai untuk skill: **gerbang "kill" itu sah dan berguna.** Skill dekomposisi yang tidak
punya jalan keluar "jangan dikerjakan" akan selalu menghasilkan rencana, termasuk untuk ide
yang buruk.

### 3.2 Kerangka isi skill "pecah-problem"

1. **Pernyataan masalah 1 kalimat** + apa yang berubah kalau selesai.
2. **Kriteria selesai** yang bisa diperiksa (bukan tanggal).
3. **Domain Cynefin** → menentukan gaya pemecahan (paket kerja vs percobaan).
4. **Pohon isu maks 3 lapis** — tiap node: pertanyaan yang dijawab, bukan topik.
5. **Uji MECE** di setiap level: ada yang tumpang tindih? ada yang hilang?
6. **Daun = tugas** dengan kriteria selesai sendiri + perkiraan 1 sesi.
7. **Grafik ketergantungan** — mana yang memblokir mana.
8. **Di luar lingkup** — ditulis eksplisit.
9. **Gerbang berhenti** — `lanjut` / `perjelas` / `batalkan`.

### 3.3 Anti-pola

- Memecah berdasarkan **topik** ("bab 1, bab 2") bukan berdasarkan **hasil**.
- Daun yang tidak bisa diperiksa ("rapikan arsitektur").
- Tidak ada jalan "batalkan" → semua ide jadi proyek.
- Menambah struktur sebelum masalahnya jelas (kesalahan yang pernah terjadi di repo ini).

---

## 4. Kategori C — Review code

### 4.1 Standar (Google eng-practices) ✅

Prinsip tertinggi, dikutip verbatim:

> "In general, reviewers should favor approving a CL once it is in a state where it
> **definitely improves the overall code health** of the system being worked on, **even if
> the CL isn't perfect**."

> "There is no such thing as 'perfect' code—there is only *better* code."

> "Technical facts and data overrule opinions and personal preferences."

Checklist 12 poin ✅ (`looking-for.html`), urutan pentingnya:

1. **Design** — "The most important thing to cover in a review is the overall design."
2. **Functionality** — edge case, concurrency, "thinking like a user".
3. **Complexity** — "Too complex usually means **can't be understood quickly by code
   readers**"; waspada **over-engineering**: "solve the problem they know needs to be solved
   *now*, not the problem that the developer speculates *might* need to be solved".
4. **Tests** — "Will the tests actually fail when the code is broken?"
5. **Naming** · 6. **Comments** (jelaskan *why*, bukan *what*) · 7. **Style** (prefix `Nit:`)
8. **Consistency** · 9. **Documentation** · 10. **Every line**
11. **Context** (baca file penuh, bukan cuma diff) · 12. **Good things** (puji yang benar).

Aturan "setiap baris" ✅:

> "Look at *every* line of code that you have been assigned to review... don't scan over a
> human-written class, function, or block of code and assume that what's inside of it is okay."

Ukuran perubahan ✅ (`small-cls.html`):

> "**100 lines** is usually a reasonable size for a CL, and **1000 lines** is usually too
> large."
> "Reviewers have discretion to reject your change outright for the sole reason of it being
> too large."

### 4.2 Format komentar — Conventional Comments ✅

```
<label> [decorations]: <subject>

[discussion]
```

Label: `praise` · `nitpick` · `suggestion` · `issue` · `todo` · `question` · `thought` ·
`chore` · `note` (+ `typo`, `polish`, `quibble`).
Dekorasi: `(non-blocking)` · `(blocking)` · `(if-minor)`.

Alasan memakai ini: "parseable by machines" dan memaksa komentar **actionable**. Ini yang
membuat review bisa diukur, bukan dirasa-rasa.

### 4.3 Fakta yang harus mencegah skill ini berbohong

- **Czerwonka, Greiler, Tilford — "Code Reviews Do Not Find Bugs"** 🟡 (ICSE 2015, vol. 2,
  hlm. 27–28, DOI 10.1109/ICSE.2015.131). Judulnya sendiri adalah temuannya.
- **Bacchelli & Bird — "Expectations, Outcomes, and Challenges of Modern Code Review"** 🟡
  (ICSE 2013). ⚠️ PDF tidak berhasil diunduh; saya **tidak** mengutip angkanya.

Implikasi: **review code bukan alat cari bug.** Kalau skill review menjanjikan "menemukan
bug", ia akan memberi rasa aman palsu. Skill review harus menutup dengan: "bug fungsional
ditemukan lewat tes/reproduksi — lihat skill cari-bug."

### 4.4 Kerangka isi skill "review-code"

1. **Masukan wajib**: diff + spesifikasi/kriteria terima. Tanpa spec → review berhenti,
   minta spec (kalau tidak, review jadi selera).
2. **Klasifikasi ukuran**: > ~400 baris → minta dipecah (Google: 100 wajar, 1000 terlalu besar).
3. **Baca konteks** — file penuh, bukan hanya hunk.
4. **12 pemeriksaan berurutan** (design dulu, style terakhir).
5. **Setiap temuan ditulis** dengan format Conventional Comments + usulan patch.
6. **Severity**: `blocking` hanya untuk penurunan *code health* (desain, kebenaran,
   keamanan, tes yang tidak menguji); preferensi pribadi → `nitpick` **non-blocking**.
7. **Wajib 1 `praise`** yang jujur (bukan pujian palsu).
8. **Penutup**: daftar `blocking` + pernyataan eksplisit apa yang **tidak** diperiksa.

### 4.5 Anti-pola

- Menjadikan gaya penulisan sebagai penghalang.
- Review tanpa membaca seluruh baris.
- "LGTM" tanpa daftar apa yang diperiksa.
- Menjanjikan bebas bug.

---

## 5. Kategori D — Cari bug

### 5.1 Metode ilmiah (The Debugging Book, Zeller) ✅

Lima langkah, dikutip verbatim:

> 1. Formulate a *question*...
> 2. Invent a *hypothesis*... that may explain the observed behavior.
> 3. Determining the logical consequences of the hypothesis, formulate a *prediction* that
>    can *support* or *refute* the hypothesis.
> 4. *Test* the prediction (and thus the hypothesis) in an *experiment*.
> 5. Repeat Steps 2–4 until there are no discrepancies between hypothesis and predictions
>    and/or observations.

Rantai sebab-akibat ✅:

> Mistake (tindakan manusia) → **Defect** (error di kode) → **Fault** (error di state) →
> **Failure** (error yang terlihat).

Cara debug = berjalan **mundur**: "we *trace back* the faults along their *propagation*...
until we find a *transition* from a correct state to a faulty state."

Tiga hal yang harus dilakukan ✅: "1. Understand the code · 2. **Fix the problem, not the
symptom** · 3. Proceed systematically."

Tiga anti-pola ("The Devil's Guide to Debugging", adaptasi McConnell 1993) ✅:
printf debugging (boros & bocor rahasia — contoh nyata: Mac OS X 10.7–10.7.3 mencatat
password di log), *debugging into existence* (ubah-ubah sampai jalan), memakai perbaikan
paling jelas (memperbaiki gejala).

### 5.2 Delta debugging (Zeller & Hildebrandt, IEEE TSE 28(2), 2002) ✅

Definisi dari halaman proyek:

> "The Delta Debugging algorithm isolates failure causes automatically — by **systematically
> narrowing down failure-inducing circumstances until a minimal set remains**."

Hasil studi ✅: Mozilla crash setelah **95 aksi pengguna** → disederhanakan jadi **3 aksi**;
**896 baris HTML** → **1 baris**; butuh **139 kali jalan tes, 35 menit** di PC 500 MHz.
Juga dipakai untuk menyempitkan **perubahan kode** (178.000 baris GDB → 1 perubahan).

Ini yang **tidak ada** di skill debugging mana pun di repo: **reproduksi minimal otomatis**.
Tanpa langkah ini, hipotesis diuji pada input raksasa dan hasilnya ambigu.

Padanan yang sudah tersedia di git: **`git bisect`** (pencarian biner perubahan) — delta
debugging pada dimensi *perubahan*, bukan *input*.

### 5.3 spec-kit bug extension (GitHub) ✅

Alur resmi: `bug-assess` → `bug-fix` → `bug-test`, artefak di `.specify/bugs/<slug>/`.
Verdict akhir hanya tiga: **`verified` / `partial` / `failed`** — "only `verified` confirms a
successful fix."

Nilai untuk skill: **verdict terukur**, bukan "sudah saya perbaiki".

### 5.4 Kerangka isi skill "cari-bug"

Gerbang berurutan, tidak boleh melompat:

1. **Reproduksi** — perintah persis + hasil yang diharapkan vs yang terjadi. Gagal di sini =
   berhenti, jangan menebak.
2. **Minimalkan** — kurangi input/perubahan sampai tidak bisa dikurangi lagi (ddmin manual;
   `git bisect` untuk perubahan).
3. **Tabel observasi** — input · harapan · kenyataan · catatan.
4. **≥ 2 hipotesis** yang bisa dipatahkan, bukan satu.
5. **Eksperimen per hipotesis** — tulis prediksinya **sebelum** menjalankan.
6. **Rantai sebab-akibat** sampai ketemu **defect** (bukan fault).
7. **Perbaikan + tes regresi** yang **gagal sebelum**, lulus sesudah.
8. **Verdict**: `verified` / `partial` / `failed`.

### 5.5 Anti-pola

- Menambal sampai hijau tanpa tahu penyebab.
- Satu hipotesis, langsung patch.
- Menghapus/melunakkan tes supaya lulus.
- Menyebut "sudah diperbaiki" tanpa reproduksi ulang.

---

## 6. Perbandingan dengan isi repo (bukti, bukan kesan)

Diambil dari frontmatter `SKILL.md` yang benar-benar ada di `~/.workbuddy-ai/skills`:

| Skill | Deskripsi (kutipan) | Menutup celah? |
|---|---|---|
| `service-blueprint` | "Map the end-to-end service delivery system including frontstage actions, backstage processes..." | sebagian — lapis layanan, bukan proses bisnis + aturan |
| `user-flow-diagram` | "Create user flow diagrams showing paths, decisions, and branch logic." | sebagian — UI, bukan operasi bisnis |
| `business-design` | "reading financials, mapping competitive landscapes, defending design decisions" | tidak — literasi bisnis, bukan alur |
| `idea-clarifier` | "Transforms vague ideas into structured, actionable requirements through Socratic questioning" | ya, untuk tahap awal |
| `writing-plans` | "Use when you have a spec or requirements for a multi-step task" | ya, **setelah** spec ada |
| `task-delegator` | "Break complex tasks into subtasks and dispatch them to specialized agents" | sebagian — distribusi, bukan dekomposisi bermutu |
| `caveman-review` | "Ultra-compressed code review comments... location, problem, fix" | format, **bukan** standar |
| `implement-review-loop` | "Iterative implement → review → rework loop... until quality gate passes" | loop, gerbang tidak didefinisikan |
| `receiving-code-review` | "requires technical rigor and verification, not performative agreement" | ya, sisi penerima |
| `systematic-debugging` | "ALWAYS find root cause before attempting fixes. Symptom fixes are failure." | ya, prinsip — **tanpa** prosedur minimalisasi |
| `debugging-and-error-recovery` | "structured triage... Guessing wastes time." | ya, triage — **tanpa** verdict terukur |

**Bacaan:** prinsipnya sudah benar di beberapa skill, yang hilang adalah **prosedur yang
bisa diperiksa** (gerbang, format keluaran, verdict). Ini persis keluhan yang berulang di
repo: "rapi secara topik, tidak bisa dipakai untuk tujuan akhirnya".

---

## 7. Rekomendasi

Empat template, tapi **hanya 2 skill baru**. Dua lainnya sebaiknya jadi `references/` di
skill yang sudah ada — repo sudah punya 200+ skill; menambah 4 skill baru untuk hal yang
sudah 70% ada akan menciptakan tumpang tindih.

| # | Usulan | Bentuk | Alasan |
|---|---|---|---|
| 1 | **`alur-bisnis`** | skill baru | benar-benar kosong; tidak ada skill proses bisnis |
| 2 | **`pecah-problem`** | skill baru | kosong; `writing-plans` mulai dari spec, bukan dari masalah |
| 3 | **standar review** | `references/standar-review.md` di `caveman-review` + `crit` | sudah 5 skill review; kurangnya standar, bukan kurangnya skill |
| 4 | **prosedur cari-bug** | `references/prosedur-cari-bug.md` di `systematic-debugging` | prinsip sudah ada; kurang reproduksi minimal + verdict |

Isi wajib tiap template (ringkas):

- `alur-bisnis` — 8 bagian §2.2; keluaran: Mermaid + tabel aturan + asumsi; gerbang:
  "semua jalur gagal tergambar? belum → belum selesai".
- `pecah-problem` — 9 bagian §3.2; keluaran: pohon isu + daun bertugas + grafik
  ketergantungan; gerbang: uji MECE + keputusan `lanjut/perjelas/batalkan`.
- `standar-review` — 12 poin Google + format Conventional Comments + batas ukuran
  (100 wajar / 1000 terlalu besar) + larangan menjanjikan bebas bug.
- `prosedur-cari-bug` — 8 gerbang §5.4 + minimalisasi (ddmin/`git bisect`) + verdict
  `verified/partial/failed`.

Semua `description` ≤ 1024 karakter, `SKILL.md` < 500 baris, referensi satu lapis ✅.

---

## 8. Sumber & status verifikasi

| Sumber | URL | Status |
|---|---|---|
| Agent Skills Specification | `agentskills.io/specification` | ✅ dibuka, dikutip |
| anthropics/skills (README + 19 skill) | `github.com/anthropics/skills` | ✅ dibuka |
| Template resmi (4 baris) | `raw.githubusercontent.com/anthropics/skills/main/template/SKILL.md` | ✅ dibuka |
| Anthropic — Equipping agents with Agent Skills | `anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills` | ✅ dibuka |
| Google — The Standard of Code Review | `google.github.io/eng-practices/review/reviewer/standard.html` | ✅ dibuka |
| Google — What to look for | `.../reviewer/looking-for.html` | ✅ dibuka |
| Google — Small CLs | `.../developer/small-cls.html` | ✅ dibuka |
| Conventional Comments | `conventionalcomments.org` | ✅ dibuka |
| BPMN 2.0 (OMG) | `omg.org/spec/BPMN/2.0` | ✅ dibuka |
| Event Storming | `eventstorming.com` | ✅ dibuka |
| C4 model | `c4model.com` | ✅ dibuka |
| The Debugging Book — Intro | `debuggingbook.org/html/Intro_Debugging.html` | ✅ dibuka |
| Delta Debugging (Zeller) | `st.cs.uni-saarland.de/dd/` | ✅ dibuka |
| GitHub spec-kit | `github.com/github/spec-kit` (README) | ✅ dibuka |
| Polya, *How to Solve It*, Princeton 1945 | — | ✅ dikonfirmasi lintas sumber akademik |
| Shostack, HBR 62(1) 1984, 133–139 | `hbr.org/1984/01/designing-services-that-deliver` | 🟡 bibliografis |
| Snowden & Boone, HBR 2007 | `hbr.org/2007/11/a-leaders-framework-for-decision-making` | 🟡 paywall; domain baku |
| Czerwonka et al., ICSE 2015 | DOI 10.1109/ICSE.2015.131 | 🟡 bibliografis |
| Bacchelli & Bird, ICSE 2013 | — | 🟡 bibliografis, isi tidak dibaca |
| PMI WBS Practice Standard ed. 3 | — | ⚠️ tidak terverifikasi di pmi.org |

## 9. Yang tidak saya klaim

- Angka "berapa persen bug ditemukan review" — tidak saya kutip karena papernya tidak terbaca penuh.
- Tingkat Big Picture/Process/Design Event Storming — dari buku, bukan situs.
- Rumusan resmi 100% rule PMI — hanya versi yang beredar luas.
- Harga/lisensi tool apa pun — tidak relevan dan tidak diperiksa.
