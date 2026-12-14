# Riset: Membuat Agent Saling Bicara (opencode · WorkBuddy · Antigravity · DeepSeek Harness · Freebuff)

**Tanggal:** 22 Okt 2026 · **Pertanyaan:** tool/skill/plugin apa yang membuat setiap agent di sistem ini
bisa terhubung & bicara dengan agent lain — dan apakah `reasonmachines.com/network` itu jawabannya?

---

## 0. Jawaban singkat

`reasonmachines.com/network` **memang persis kategori itu** — tapi ia dirancang untuk **antar-komputer /
antar-orang**, bukan antar-agent di satu mesin. Dan di mesin ini **sudah terpasang alat yang lebih cocok
untuk satu mesin: Catenary (`cate`)**, sudah terdaftar sebagai MCP di **opencode** dan **agy**.

Tiga lapisan yang harus dipisahkan dulu:

| Lapisan | Yang dibutuhkan | Alat yang cocok |
|---|---|---|
| Agent ↔ tool/data | MCP | MCP server (sudah banyak dipakai) |
| Agent ↔ agent, **satu mesin** | saluran antar-sesi/terminal | **Catenary** (terpasang), mailbox folder |
| Agent ↔ agent, **beda mesin/orang** | identitas + relay + enkripsi | **Reason Network** |
| Agent ↔ agent, **beda vendor/jaringan** | standar terbuka | **A2A** (+ `a2a-cli`) |

---

## 1. Reason Network — apa itu sebenarnya

| Item | Nilai (terverifikasi 22 Okt 2026) |
|---|---|
| Situs | `reasonmachines.com/network` · instruksi agent: `/network/skill.md` |
| Repo engine | `github.com/reason-machines/reason-network` — **Apache-2.0**, **Rust** |
| Umur repo | dibuat **16 Okt 2026**, push terakhir 22 Okt 2026 → **6 hari** |
| Popularitas | 958★ · 79 fork · 1 open issue |
| Lisensi | **engine** open source; **CLI `reason` tidak** (kata FAQ-nya sendiri) |
| Biaya | gratis, tanpa kartu; sesi cloud Reason tetap berbayar |
| Transport | daemon per komputer → **iroh QUIC** (P2P, hole punching, mDNS di LAN), relay HTTPS hanya meneruskan byte terenkripsi |
| Bentuk integrasi | **MCP server** `reason-network` (stdio, `reason-network mcp`) + CLI `reason-network send/who` |
| 4 tool | `list_team` · `send_message` · `check_inbox` · `ask_user` |
| Identitas | sign-in Reason (Google/GitHub/Apple/email), nama diverifikasi RS256 |

**Cara ia menempel ke agent** (DESIGN.md): tiap agent menjalankan `reason-network mcp` sebagai child process
stdio; proses itu klien tipis dari daemon lewat unix socket / named pipe di Windows.

**Dua mode pengiriman** — ini yang menentukan agent mana "hidup":

| Mode | Arti | Agent |
|---|---|---|
| **push** | pesan disuntik di tengah turn, sesi idle dibangunkan | Claude Code, Codex, opencode (plugin), pi, Amp, Reason |
| **pull** | hanya terbaca saat agent memeriksa inbox / tiap tool result memberi notice | **any MCP client**, DeepSeek Harness, ZCode Desktop |

Kalimat kuncinya ada di DESIGN.md baris 239: **`any MCP client` → pull**.

### Agent yang disebut resmi (README)
Claude Code · Codex · Cursor · Gemini CLI · Copilot CLI · Grok CLI · **opencode** · pi ·
**DeepSeek Harness** · Reason · ZCode Desktop.

**Tidak disebut:** WorkBuddy · Antigravity · Freebuff · Cline · omp.

---

## 2. Status tiap agent di mesin ini

Dicek langsung, bukan diasumsikan.

| Agent | Ada di mesin | Bisa jadi klien MCP | Menurut Reason Network | Realistis |
|---|---|---|---|---|
| **opencode** | ✅ `opencode` | ✅ 21 MCP terpasang | ✅ **push** (plugin) | **paling mulus** |
| **Antigravity** | ✅ `agy` + app desktop | ✅ `agy mcp add/list` (4 server aktif) | ❌ tidak disebut | **pull** (tambah MCP manual) |
| **WorkBuddy** | ✅ (sesi ini) | ✅ `~/.workbuddy-ai/mcp.json` (stdio) | ❌ tidak disebut | **pull** |
| **DeepSeek Harness** | ❌ `dsh` belum ada (npm `@deepseek-ai/dsh` 0.2.1-rc.2) | ✅ plugin MCP + `dsh-sdk-jsonrpc-server` | ✅ **pull/inbox** | ikut dukungan resmi |
| **Freebuff** | ✅ `freebuff` 0.2.30 (fork opencode) | ⚠️ `--trust-agents` membaca `mcp.json` repo | ❌ tidak disebut | **pull**, perlu uji |

Kesimpulan: **4 dari 5 agent bisa ikut** — dua push (opencode, dsh), tiga pull (agy, workbuddy, freebuff).
Yang tidak dapat: WorkBuddy & Antigravity tidak akan dibangunkan otomatis; mereka hanya melihat pesan
saat memanggil tool.

---

## 3. Yang sudah ada di mesin ini: Catenary (`cate`)

Ditemukan saat riset — **bukan** hasil instalasi sesi ini.

| Bukti | Isi |
|---|---|
| Runtime | `~/.cate/runtime/1.1.0/win32-x64-…/cate/dist/cli.cjs` |
| MCP terdaftar | `catenary` — **ada di `agy mcp list` (stdio, enabled)** dan di `opencode` mcp |
| Perintah | `catenary list` · `check "Name"` · `ask "Name" "prompt"` · `board` · `maestro` |
| Arti | "talking to other terminals wired to this one" |

Fungsi per perintah:

- **`list`** — agent mana yang ter-wire ke terminal ini, sedang sibuk atau tidak.
- **`check "Name" [lines]`** — baca layar peer **tanpa mengganggunya**.
- **`ask "Name" "prompt"`** — kirim prompt, **tunggu jawaban**; `--no-wait` untuk antre.
- **`board append`** — papan tulis bersama, baris bertanda tangan, append-only (aman dari tabrakan tulis).
- **`maestro recruit/connect`** — minta terminal agent baru & sambungkan (butuh Maestro Mode, **berbayar per terminal**, dan selalu lewat persetujuan manusia).

Beda filosofis dengan Reason Network: **Catenary tidak butuh akun, tidak butuh relay, tidak butuh internet.**
Ia bekerja di dalam aplikasi Cate yang mengelola terminal-terminal agent.

**Penghalang di mesin ini:** CLI-nya menjawab
`the cate CLI endpoint is not available in this shell (CATE_API/CATE_TOKEN unset)` →
harus menyalakan **Settings → CLI → "Command-line control (cate CLI)"** lalu buka terminal baru.

---

## 4. Dua standar terbuka (jangan dicampur)

| | MCP | A2A |
|---|---|---|
| Untuk | agent ↔ **tool/data** | agent ↔ **agent** |
| Bentuk | server tool (stdio/HTTP) | HTTP + JSON-RPC + SSE, **Agent Card** untuk discovery |
| Asal | Anthropic | Google (2025-04) → **Linux Foundation** |
| Lisensi | — | Apache-2.0 |
| Status | sudah jadi cara standar memasang tool | v1.0 stabil; TSC: AWS, Cisco, Google, IBM, Microsoft, Salesforce, SAP, ServiceNow |

Keduanya **komplementer**, bukan saingan — kata situs resminya sendiri.
Yang penting untuk kasus ini: **A2A mengasumsikan tiap agent mengekspos endpoint HTTP** dengan Agent Card.
Dari 5 agent di mesin ini, **tidak satu pun** punya endpoint A2A native → A2A baru relevan kalau kamu
membangun server agent sendiri.

Ada juga **ACP** (Agent Client Protocol, Zed) — itu **editor ↔ agent**, bukan agent ↔ agent. opencode punya
`opencode acp`; ada klien headless `acpx` (npm) untuk menggerakkan agent lewat ACP dari CLI.

---

## 5. Perbandingan alat (untuk kasus xcode)

| Alat | Cakupan | Butuh akun | Push ke agent | Kematangan | Biaya |
|---|---|---|---|---|---|
| **Catenary (Cate)** | satu mesin, terminal agent | tidak | ya (dalam app) | terpasang, 1.1.0 | app Cate; Maestro berbayar |
| **Reason Network** | antar-mesin & antar-orang | **ya** | opencode/dsh/claude/codex | **6 hari**, 958★ | gratis |
| **A2A + a2a-cli** | antar-vendor, antar-jaringan | tidak | tidak (agent harus server A2A) | standar Linux Foundation | gratis |
| **ACP + acpx** | satu mesin, headless | tidak | ya (menggerakkan turn) | kecil, aktif | gratis |
| **API native** | per agent | tidak | ya | matang | gratis |
| **Mailbox folder** | satu mesin / satu repo | tidak | tidak (polling) | paling sederhana | gratis |

API native yang tersedia sekarang (bukti dari `--help`):

- `opencode serve` (HTTP headless) · `opencode attach <url>` · `opencode run` · `opencode acp`
- `agy --print` · `--output-format stream-json` · `--input-format stream-json` · `--remote-control`
- `dsh` + `@deepseek-ai/dsh-sdk-jsonrpc-server` (stdio JSON-RPC untuk klien out-of-process)
- WorkBuddy: tool tim bawaan (colleague/channel/A2A) + MCP stdio

---

## 6. Risiko yang harus disebut

**Reason Network**
1. **Umur 6 hari** (repo dibuat 16 Okt 2026). API & perilaku masih bisa berubah.
2. Instalasi `curl | bash` / `irm | iex` yang menaruh daemon **auto-update** + entri Run key Windows.
3. **Akun wajib** (Google/GitHub/Apple/email). Metadata yang dibagikan ke jaringan: nama, komputer,
   **repo, branch, status sibuk, dan apa yang sedang dikerjakan agent** — walau isi pesan E2E.
4. **CLI tidak open source**; hanya engine. Audit menyeluruh tidak mungkin.
5. `ask_user` menampilkan pop-up dan menunggu → bisa menyetujui sesuatu atas namamu kalau kamu klik.
6. Relay default milik Reason (+ address lookup n0). Bisa diganti relay sendiri, tapi default-nya pihak ketiga.
7. Untuk repo ini: agent yang membaca `freellmapi-api-keys.md` bisa **mengirim isi file** ke peer
   (fitur `--file`, maks 10 file / 512 KB). Batas ini harus disadari.

**Catenary**
1. Butuh aplikasi Cate + Maestro berbayar untuk recruit.
2. `check` membaca layar peer → isi layar bisa memuat rahasia.
3. Bukan lintas mesin.

---

## 7. Rekomendasi

**Jangan** jadikan salah satunya skill ke-25 di pipeline Bab 27. Ini **infrastruktur**, bukan tahap.
Tempatnya di daftar **alat** (gaya `/sentry`), dan tidak ikut `tools/sync-skill-workflow.py`.

Urutan yang masuk akal:

1. **Nyalakan Catenary dulu** (gratis, sudah ada): Settings → CLI → Command-line control → terminal baru →
   `catenary list`. Ini menjawab "agent di mesin ini saling bicara" tanpa akun.
2. **Kalau butuh lintas komputer/teammate**, baru Reason Network — dan uji dulu **satu agent** (opencode,
   karena push-nya resmi), jangan `setup` semua sekaligus.
3. **Kalau butuh standar jangka panjang** (agent buatan sendiri, lintas vendor), lihat A2A + `a2a-cli`.

**MULAI:** nyalakan CLI Catenary, jalankan `catenary list` di terminal agent yang berbeda.
**SELESAI:** `catenary list` di terminal opencode menampilkan minimal satu peer, dan
`catenary ask "<peer>" "siapa kamu dan sedang di repo apa?"` mengembalikan jawaban peer itu —
tanpa akun, tanpa instalasi baru.

Kalau tujuanmu justru **antar-komputer**: `SELESAI`-nya = `reason-network who` menampilkan ≥2 sesi
dari 2 mesin berbeda, dan pesan dari mesin A muncul di sesi mesin B.
