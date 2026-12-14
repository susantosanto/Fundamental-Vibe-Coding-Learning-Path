# Riset: MapleTechLabs/maple + gx.govvi.fun

**Tanggal:** 2026-11-29 · **Sumber:** repo GitHub resmi, situs resmi, dokumentasi resmi, npm/Agent Client Protocol.
**MULAI:** xcode minta riset mendalam dua URL + penjelasan bahasa sangat mudah.
**SELESAI:** berkas ini berisi bukti, analogi dari nol, batasan, dan status pemasangan. **Tidak ada skill / Bab 27 / aturan model yang diubah.**

---

## 1. Ringkasan 30 detik

| | **Maple** | **gx** |
|---|---|---|
| Kategori | Alat **mengamati aplikasi** (observability) | Aplikasi **tempat membangun** perangkat lunak |
| Fungsi inti | Melihat *trace*, log, metrik, error, alert | Menyatukan editor, terminal, git, browser, simulator, agent |
| Bentuk | Server + dashboard web + CLI + MCP server | Aplikasi desktop (Rust, GPUI, tanpa Electron) |
| Bisa jalan di mana | maple.dev / self-host / satu binary lokal | Laptop macOS, Linux, Windows; SSH ke mesin lain |
| Perlu akun? | Hosted: ya. Lokal: tidak | Akun gx: tidak. Agent pilihan: bisa perlu login/API key |
| Lisensi | `FSL-1.1-ALv2` → otomatis Apache-2.0 setelah 2 tahun per rilis | **Tidak ada file LICENSE** di repo |
| Status | Rilis `v0.6.1` (29 Nov 2026), 2.028 star, 136 fork | `v0.1.0` **pratinjau** (28 Nov 2026), situs masih **waitlist** |
| Khusus Windows xcode | Binary lokal **belum ada** (baru macOS + Linux) | Ada installer `.exe` Windows x64 |

**Hubungan resmi: tidak ada.** Keduanya hanya sama-sama menyebut "agent AI". Maple memakai agent untuk **membaca data aplikasi**; gx memakai agent untuk **mengerjakan kode di jendela kerja**.

---

## 2. Maple — dijelaskan dari nol

### 2.1 Analogi paling sederhana

Bayangkan aplikasi xcode adalah sebuah rumah sakit:

- **Trace** = perjalanan satu pasien dari pintu sampai pulang. Tiap langkah punya waktu.
- **Log** = catatan kejadian: "obat X diberikan", "pasien jatuh".
- **Metric** = angka: suhu, denyut, jumlah pasien per jam.
- **Error** = kumpulan kejadian yang sama, dikelompokkan jadi satu masalah.
- **Session replay** = rekaman layar browser si pengguna.

Maple mengumpulkan semuanya di **satu dashboard**, lalu bisa ditanya oleh agent AI.

### 2.2 Apa kata sumber resminya

README repo:

> "Open-source observability for traces, logs & metrics, built on OpenTelemetry and ClickHouse."

> "OpenTelemetry native. Point any OTLP exporter at Maple. No proprietary agent, no vendor SDK lock-in."

> "Built for agents. A hosted MCP server lets Claude Code, Cursor and other clients query your telemetry, and investigations run an agent over it for you."

**OpenTelemetry / OTLP** = bahasa bersama untuk mengirim data telemetry. Artinya: xcode tidak perlu memakai "agen Maple" khusus. SDK resmi bahasa apa pun yang bisa kirim OTLP bisa masuk.

### 2.3 Alur kerja satu kalimat

`aplikasi xcode → kirim OTLP → Maple simpan → dashboard graphical → agent bertanya lewat MCP → jawaban + bukti trace`

Contoh pertanyaan ke agent: *"Kenapa `/checkout` lambat setelah deploy tadi?"* Agent memanggil `compare_periods`, `find_slow_traces`, `inspect_trace`, lalu menjawab dengan data.

### 2.4 Tiga cara menjalankan

| Mode | Cara | Akun | Cocok untuk |
|---|---|---|---|
| **maple.dev** | Buat ingest key, arahkan OTLP ke `https://ingest.maple.dev` | Ya | Mau cepat, tidak urus server |
| **Self-host** | Docker Compose + Postgres + Bun, 2 mode auth: `clerk` atau `self_hosted` | Tidak wajib | Data harus tetap di server sendiri |
| **Local mode** | Satu binary: OTLP `:4318` + ClickHouse tertanam (chDB) + UI | Tidak | Coba-coba di laptop, tanpa cloud |

Perintah lokal (dari `docs/local-mode.md`):

```bash
brew install Makisuo/tap/maple
maple start
# alternatif tanpa Homebrew:
curl -fsSL https://maple.dev/cli/install | sh
maple start --offline   # UI ikut terbundling, tetap di 127.0.0.1
```

⚠️ **Target binary resmi: macOS (Apple Silicon + Intel) dan Linux (x86_64 + arm64).** Tidak ada binary Windows di daftar rilis. Di Windows xcode perlu self-host (Docker/Bun) atau WSL — itu belum saya uji.

### 2.5 MCP Maple = "colokan agent"

Dokumentasi resmi:

> "Maple runs a Model Context Protocol (MCP) server. Each connection works inside one organization."

Endpoint AS: `https://api.maple.dev/mcp` · EU: `https://api.eu.maple.dev/mcp`
Auth: API key (Bearer) **atau** OAuth 2.1 · Batas: `120 requests / 10 detik` per key/user.

Contoh pemasangan dari README:

```bash
claude mcp add --transport http maple https://api.maple.dev/mcp
```

Contoh tool yang tersedia: `search_traces`, `inspect_trace`, `query_data`, `find_errors`, `propose_fix`, `create_alert_rule`, `run_sql` (SELECT saja). Ada tool **baca** dan **tulis** — tool tulis butuh peran admin/engineer.

Artinya agent bisa **mengubah** data Maple, bukan cuma melihat. Perlu dibatasi kalau dipasang.

### 2.6 Biaya dan lisensi — bagian paling mudah salah

Halaman pricing resmi (29 Nov 2026):

- **$39/bulan**, termasuk 100 GB logs + 100 GB traces + 100 GB metrics.
- Lewat itu: **$0,15/GB** per sinyal.
- Browser session: **$0,002/sesi**, 5.000 termasuk.
- Product events: **$5/1 juta**, 1 juta termasuk.
- AI: **$1 termasuk/bulan**, lalu per token.
- Retensi: 30 hari trace/log/replay · 90 hari metrik · 12 bulan grafik layanan.

Lisensi di file `LICENSE`:

> "Functional Source License, Version 1.1, ALv2 Future License" (FSL-1.1-ALv2)

> "We hereby irrevocably grant you an additional license to use the Software under the Apache License, Version 2.0 that is effective on the second anniversary of the date we make the Software available."

Jadi: **hari ini bukan Apache-2.0**. Apache-2.0 baru berlaku 2 tahun setelah tiap rilis. Untuk `v0.6.1` (29 Nov 2026) → sekitar **29 Nov 2028**.

⚠️ Inkonsistensi dokumen: README menyebut "open-source", `PRODUCT.md` menyebut "self-hosting Maple under Apache 2.0", tapi file `LICENSE` masih FSL. FSL bukan lisensi OSI-approved. **Jangan mengklaim Maple Apache-2.0 hari ini.**

### 2.7 Pendekatan yang tepat

- Cocok kalau aplikasi sudah jalan dan xcode butuh menjawab "kenapa lambat/error?" dengan bukti.
- Berat untuk belajar dasar: butuh instrumentasi, OTLP, dan server.
- Mode lokal aman untuk latihan: tidak ada data yang keluar dari laptop.

---

## 3. gx — dijelaskan dari nol

### 3.1 Situs dan repo

Situs `https://gx.govvi.fun/` menampilkan:

> "One tiny, fast, cross-platform app for everything you build."

> "gx puts them in one quiet window. Write code, run it, review the changes and try it in a browser or on a phone, on your laptop or a server over SSH, with your agent working right alongside you."

> "It doesn't ship a model: bring the agent you already use. No account, and nothing passes through our servers."

Tautan di situs mengarah ke `github.com/govijr/gx`, yang sekarang **redirect** ke `govijr/agent-phone-v2` (nama repo baru). Repo dibuat 26 Nov 2026, belum punya README, **tanpa file LICENSE**, 0 star, 1 issue.

Rilis `v0.1.0` bertanda **pratinjau** (28 Nov 2026). Aset: macOS (arm64/x64), Linux x64 (`.deb`/`.tar.gz`), Windows x64 (`.exe`/`.zip`). Tautan installer Windows saya cek: **HTTP 200**, ukuran file 7,1 MB (terkompresi). Situs tetap memakai tombol **waitlist** dengan status "public beta".

### 3.2 Analogi paling sederhana

Bayangkan xcode biasanya membuka 6 jendela: editor, terminal, git client, browser, simulator HP, dan chat agent.

**gx menggabungkan semuanya jadi satu jendela.** Saat agent mengedit file, file tree ikut berubah. Saat agent menjalankan aplikasi, terminal tab muncul. Kalau aplikasi crash, tombol satu klik mengirim error itu ke agent.

### 3.3 Isi gx, dikelompokkan

**A. Menulis dan menjalankan**
- Editor dengan syntax highlighting + pencarian cepat.
- Terminal sungguhan memakai mesin `alacritty`. Tombol `Run` membuat tab sendiri.

**B. Memeriksa hasil**
- Panel git: lihat perubahan, *stage*, *commit*, *push*.
- Tiap tugas dapat **worktree sendiri** di branch `gx/…` → dua agent bisa kerja bareng tanpa tabrakan.
- Browser sungguhan yang bisa dikendalikan agent: buka halaman, baca, klik.
- Simulator iOS + Android; agent bisa cek hasil lewat screenshot.

**C. Agent**
- Built-in: `fx`, `OpenCode`, `Claude Code`, `Gemini CLI`, `Codex`.
- Bisa pasang agent lain dari registry ACP: Cursor, Antigravity, Copilot, Qwen Code, Kimi, Cline, dll.
- **ACP** = Agent Client Protocol. Dokumentasi resminya:

  > "ACP standardizes communication between code editors/IDEs and coding agents ... similar to how the Language Server Protocol (LSP) standardized language server integration."

  Analogi: **colokan universal**. Editor tidak perlu bikin colokan khusus untuk tiap agent; agent tidak perlu bikin colokan khusus untuk tiap editor.

**D. Akses dan perluasan**
- SSH: kerja di komputer lain seolah lokal; perangkat Tailscale muncul otomatis.
- Ekstensi via MCP server. Satu ekstensi dipakai semua agent.
- Keyboard first: `⌘K` cari apa saja, `⌘N` obrolan baru, `@` lampirkan file, `/` jalankan perintah.
- ~20 MB, Rust + GPU, **bukan Electron** (klaim situs; unduhan terkompresi 7–13 MB).

### 3.4 Batasan yang jujur

- Situs bilang **"nothing passes through our servers"**. Itu soal server **gx**. Agent yang xcode pilih tetap bisa mengirim kode ke penyedia agent (login/API key tetap perlu).
- Ekstensi diunduh dari repo GitHub `govijr/gx-extensions`; katalog punya salinan lokal kalau GitHub tidak terjangkau.
- Status resminya: *"It's early: things will change, and some will break."* + undangan waitlist bertahap.
- Tanpa `LICENSE`: kode bisa dibaca, tapi **tidak ada izin tertulis untuk pakai ulang/ubah/sebar**.
- Windows: butuh Windows 10 versi 1809+, GPU DirectX; PowerShell 7 dipakai kalau ada.

### 3.5 Pendekatan yang tepat

- Cocok untuk xcode yang mau satu jendela kerja + beberapa agent, tanpa memasang model sendiri.
- Belum cocok untuk produksi: versi `0.1.0` pratinjau, repo sangat baru.
- Tidak menggantikan agent; gx hanya **tempat duduk** agent.

---

## 4. Perbedaan inti (jangan tertukar)

| Pertanyaan | Maple | gx |
|---|---|---|
| "Aplikasi saya error, kenapa?" | ✅ ini alatnya | ❌ bukan fungsinya |
| "Agent saya edit file dan jalankan test di satu jendela" | ❌ bukan fungsinya | ✅ ini alatnya |
| "Bisa tanpa akun?" | Lokal: ya · hosted: tidak | Ya (tapi agent bisa minta login) |
| "Ada MCP?" | Ya — **menyajikan data telemetry** ke agent | Ya — **memberi tool ke agent** lewat ekstensi |
| "Bisa dipakai Windows sekarang?" | Binary lokal: tidak | Ada installer `.exe` |

Urutan yang masuk akal (skenario, bukan klaim resmi): **bangun di gx → pasang OTLP → pantau di Maple.**

---

## 5. Lima jebakan riset

1. **"Maple open-source = Apache 2.0"** → salah. Lisensinya FSL-1.1-ALv2; Apache baru setelah 2 tahun per rilis.
2. **"Maple gratis"** → hosted $39/bulan; yang gratis adalah mode lokal/self-host (biaya server sendiri).
3. **"gx open-source karena repo-nya publik"** → salah. Publik ≠ berlisensi. Tidak ada file LICENSE.
4. **"gx tanpa akun = tanpa kirim data ke mana-mana"** → berlebihan. Server gx tidak menerima kode; agent pilihan tetap bisa.
5. **"gx = agent"** → salah. gx menjalankan agent; ia tidak membawa model sendiri.

---

## 6. Status di sistem xcode

- ❌ Maple **belum dipasang**, belum diuji.
- ❌ gx **belum dipasang**, belum diuji.
- ❌ Tidak ada perubahan pada Bab 27, daftar 23 skill, `MODEL-POLICY.md`, atau konfigurasi MCP.
- ✅ Riset ini hanya menambah satu berkas: `riset-maple-dan-gx.md`.

---

## 7. Sumber (semua resmi)

| Klaim | Sumber |
|---|---|
| Metadata Maple, 2.028 star, rilis v0.6.1, FSL | `https://api.github.com/repos/MapleTechLabs/maple` · `/releases/latest` · `/contents/LICENSE` |
| Fitur, quickstart, MCP one-liner | `https://github.com/MapleTechLabs/maple/blob/main/README.md` |
| Local mode, target macOS/Linux, chDB | `https://github.com/MapleTechLabs/maple/blob/main/docs/local-mode.md` |
| Daftar tool MCP, auth, rate limit | `https://maple.dev/docs/reference/mcp/` |
| Harga & retensi | `https://maple.dev/pricing` |
| Tagline gx, 11 fitur, waitlist, privasi | `https://gx.govvi.fun/` |
| Repo `gx` → `agent-phone-v2`, rilis pratinjau, aset Windows | `https://api.github.com/repos/govijr/agent-phone-v2` · `/releases` |
| ACP, built-in agent, MCP ekstensi | `https://github.com/govijr/agent-phone-v2/blob/master/docs/agents.md` · `docs/extensions.md` · `docs/platforms.md` |
| Definisi ACP | `https://agentclientprotocol.com/get-started/introduction` |

---

## 8. Tambahan 29 Nov 2026 — Maple vs Sentry, dan skenario 200 sekolah

### 8.1 Maple **bukan** Sentry

| | Sentry | Maple |
|---|---|---|
| Fokus | **Error** + APM + replay, berbasis SDK | **Trace + log + metrik** OTLP, plus error/alert |
| Cara masuk | SDK ±3 baris + DSN | OTel SDK/Collector + variabel `OTEL_*` |
| Mulai gratis | Developer $0 · 5.000 error/bln · retensi 30 hari | Local/self-host gratis · hosted $39/bln |
| Agent | MCP termasuk di paket gratis | MCP server hosted (US/EU) |
| Analytics lintas layanan | Ada, tapi berpusat pada event | Service map + SQL/PromQL lintas sinyal |
| Tingkat kesulitan pemula | Lebih rendah | Lebih tinggi (butuh instrumentasi) |

Analoginya: **Sentry = alarm error**, **Maple = CCTV + alarm + buku catatan**.
Keduanya bukan barang yang sama, dan bisa dipakai berduaan. Untuk pemula, Sentry lebih dulu.

### 8.2 Web hosting 200 sekolah — Maple **bisa**

Satu backend (Node/Next.js/Python) cukup. Jangan buat 200 service terpisah. Pakai satu
service + atribut `school.id` supaya bisa difilter per sekolah.

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT="https://ingest.maple.dev"
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer%20YOUR_INGEST_KEY"
export OTEL_SERVICE_NAME="laporan-sekolah"
```

Node.js, tanpa ubah kode:

```bash
npm install @opentelemetry/api @opentelemetry/auto-instrumentations-node
node --require @opentelemetry/auto-instrumentations-node/register app.js
```

Lalu: kirim request → buka **Explore → Traces** → filter `school.id` → klik span →
lihat log dan query database yang berkaitan. Alert dibuat untuk error rate / latency.

⚠️ Pakai key **private** (`maple_sk_…`) di server. Jangan pakai di browser.
⚠️ Jangan kirim nama siswa/NIS. Cukup `school.id` + user key anonim.
⚠️ 200 sekolah × trafik guru bisa besar: hosted mulai $39/bln + $0,15/GB setelah 100 GB.
Sampling atau ingest rule perlu diputuskan sebelum produksi.

### 8.3 Google Apps Script — Maple **tidak langsung**

Fakta resmi Google (developer.google.com/apps-script/guides/logging):

- Apps Script punya **execution log** (singkat, untuk debugging), **Cloud Logging**, dan
  **Error Reporting**.
- Cloud Logging + Error Reporting optimal kalau script memakai **standard Google Cloud project**.
- Tidak ada dukungan SDK OpenTelemetry bawaan yang terdokumentasi untuk Apps Script.

Tiga pilihan, urut dari termudah:

1. **Rekomendasi pemula:** biarkan Apps Script log ke Cloud Logging + Error Reporting.
   Tidak perlu Maple untuk Apps Script.
2. **Satu dashboard:** `UrlFetchApp` bisa POST JSON + header kustom ke
   `https://ingest.maple.dev/v1/logs` dengan `Authorization: Bearer …`.
   Payload harus benar-benar format OTLP/JSON — ini tidak otomatis dan belum saya uji.
   Scope yang dibutuhkan: `script.external_request`.
3. **Lanjutan:** Cloud Logging → Pub/Sub export → OTel Collector
   (`googlecloudpubsubpushreceiver`) → Maple. Rumit; tidak untuk pemula.

Kalau dipaksa, **jangan simpan ingest key di script yang diedit banyak guru**. Taruh di
satu backend pusat. Untuk privasi, Google menyediakan
`Session.getTemporaryActiveUserKey()` — pakai itu, bukan email siswa/guru.

**Kesimpulan:** web hosting 200 sekolah → Maple cocok. Apps Script → pakai alat Google
dulu; baru integrasikan ke Maple kalau memang butuh satu dashboard.

### 8.4 Sumber tambahan

- `https://sentry.io/pricing/` · `riset-sentry.md` §2 (kuota gratis, retensi 30 hari)
- `https://maple.dev/docs/getting-started/quickstart/` (endpoint, `/v1/traces|logs|metrics`, env vars)
- `https://developers.google.com/apps-script/guides/logging` (tiga mekanisme log, standard GCP project)
- `https://developers.google.com/apps-script/reference/url-fetch/url-fetch-app.md.txt`
  (`fetch(url, params)`: `method`, `contentType`, `headers`, `payload`, scope `script.external_request`)
- `https://api.github.com/repos/open-telemetry/opentelemetry-collector-contrib/contents/receiver`
  (ada `googlecloudpubsubpushreceiver`; **tidak ada** receiver Cloud Logging langsung)
