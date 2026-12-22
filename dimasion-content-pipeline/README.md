# End-to-End Content Distribution & Metadata Pipeline (n8n)

> **Agency Automation Portfolio Case Study** — Production-grade multi-platform content metadata pipeline built with **n8n**, **Google Drive**, **Google Gemini API**, **Google Sheets**, and **Telegram Human-in-the-Loop Approval**.

---

## Problem Statement

Tim produksi konten dan agensi media sosial sering terjebak pada *bottleneck* repetitif setelah video selesai diedit:

1. **Copywriting multi-platform memakan waktu**: Satu video pendek harus dibuatkan judul SEO YouTube Shorts (`<= 70` karakter), deskripsi + tag, caption + hashtag TikTok, serta caption Facebook Pro (`<= 700` karakter) yang memicu interaksi komentar.
2. **Rawan human error & ketidakkonsistenan**: Batas karakter sering terlewat, format tag tidak seragam, dan tidak ada catatan status terpusat untuk membedakan konten yang masih *draft*, sudah disetujui, atau perlu revisi.
3. **Proses review lambat dan tersebar**: File di Google Drive, draft teks di dokumen terpisah, dan persetujuan lewat chat tanpa audit trail yang jelas.
4. **Automasi naif mudah gagal di produksi**: Workflow sederhana tanpa deduplikasi, validasi skema JSON, dan error alerting sering menghasilkan baris duplikat, boros token AI, atau gagal diam-diam (*silent failure*).

---

## Solution & Architecture

Proyek ini mengotomasi seluruh proses dari **upload file di Google Drive hingga persetujuan editor di Telegram** melalui 3 workflow n8n modular yang siap produksi:

- [`workflows/01-content-distribution-main.json`](workflows/01-content-distribution-main.json) — Pipeline utama (Trigger → Filter → Deduplication → AI Generation → Validation → Sheets Logging → Telegram Preview).
- [`workflows/02-error-handler-telegram.json`](workflows/02-error-handler-telegram.json) — Centralized incident alerting ke Telegram setiap kali terjadi kegagalan node.
- [`workflows/03-telegram-approval-callback.json`](workflows/03-telegram-approval-callback.json) — Listener tombol *Inline Keyboard* Telegram untuk memperbarui status Google Sheets secara real-time.

```mermaid
flowchart TD
    A["Google Drive Folder<br/>Ready-to-Publish (.mp4 / .txt)"] --> B["Filter Ekstensi<br/>.mp4 / .txt"]
    B -- "Lainnya" --> X1["No-Op (Abaikan)"]
    B -- "Valid" --> C["Google Sheets Lookup<br/>Cek file_id / file_name"]
    C -- "Sudah Diproses" --> X2["No-Op (Idempotent Exit)"]
    C -- "File Baru" --> D["Ekstrak Transkrip .txt<br/>atau Context Fallback .mp4"]
    D --> E["Gemini API<br/>Strict JSON Schema Output"]
    E --> F["JS Code Validation<br/>YT <= 70 | FB <= 700 | Required Fields"]
    F --> G["Google Sheets Append<br/>Status: PENDING_REVIEW"]
    G --> H["Telegram Preview Card<br/>Approve / Reject Inline Keyboard"]

    H -- "Klik Tombol (callback_query)" --> I["Workflow 03: Approval Callback"]
    I --> J["Update Google Sheets<br/>APPROVED / NEEDS_REVISION"]
    J --> K["Konfirmasi Balasan ke Telegram"]

    E -. "Jika Gagal" .-> ERR["Workflow 02: Error Handler"]
    F -. "Jika Schema Invalid" .-> ERR
    ERR --> ALERT["Alert Incident ke Telegram Ops"]
```

> Untuk detail teknis lanjutan (sequence diagram, spesifikasi 17 kolom `Content_Log`, dan keputusan engineering), baca [`docs/architecture.md`](docs/architecture.md).

---

## Production Safeguards

| Safeguard | Implementasi di Workflow | Dampak Operasional |
| :--- | :--- | :--- |
| **Idempotency & Deduplication** | Lookup `file_id` & `file_name` di Google Sheets dengan `alwaysOutputData: true` sebelum memanggil LLM. Duplikat dihentikan via node `No-Op`. | Mencegah pemrosesan ganda saat polling ulang atau re-trigger, sekaligus menghemat biaya token API. |
| **Strict Schema & Character Limit Validation** | Gemini dipaksa memakai `responseMimeType: application/json` + `responseSchema`, lalu diverifikasi ulang oleh JS Code node (`youtube_shorts.title <= 70`, `fb_pro.caption <= 700` dengan *word-boundary safe trim*, pengecekan field wajib, dan deteksi CTA komentar). | Menjamin metadata tidak pernah terpotong paksa oleh platform atau gagal ter-publish karena field kosong. |
| **Human-in-the-Loop Approval** | Preview terformat HTML (dengan entity escaping) dikirim ke Telegram bersama Inline Keyboard (`Approve` / `Reject / Revisi`) berbasis `file_id`, dan diproses oleh Workflow 03 + `answerCallbackQuery`. | Editor tetap memegang kendali kualitas brand dengan pengalaman review 1-klik langsung dari ponsel, lengkap dengan audit trail `reviewed_by` & `reviewed_at`. |
| **Centralized Error Handling & Retries** | Workflow terpisah (`Error Trigger`) menangkap nama workflow, node yang gagal, execution ID/link, timestamp WIB & UTC, serta pesan error; dilengkapi `retryOnFail` (3x) pada API eksternal. | Menghilangkan *silent failure* dan mempercepat *Mean Time to Resolution (MTTR)* tim operasional. |

---

## Before vs After Time Saved

Estimasi konservatif untuk agensi / tim kreator yang memproduksi **30 video pendek per bulan** (1 konten/hari di 3 platform: YouTube Shorts, TikTok, Facebook Pro):

| Aktivitas per 1 Konten | Before (Manual) | After (Automated Pipeline) | Penghematan |
| :--- | :---: | :---: | :---: |
| Membaca naskah & menulis metadata 3 platform | ~15 menit | 0 menit (otomatis < 10 detik) | -15 menit |
| Cek ulang batas karakter, hashtag & CTA komentar | ~4 menit | 0 menit (guardrail otomatis) | -4 menit |
| Input tracking sheet & kirim draft ke editor | ~4 menit | 0 menit (Sheets + Telegram otomatis) | -4 menit |
| Review & approval akhir oleh editor | ~3 menit | ~2 menit (1-klik via Telegram) | -1 menit |
| **Total per Konten** | **~26 menit** | **~2 menit** | **~24 menit (-92%)** |
| **Total per Bulan (30 Konten)** | **~13 jam / bulan** | **~1 jam / bulan** | **~12 jam dihemat / bulan** |
| **Total per Tahun (360 Konten)** | **~156 jam / tahun** | **~12 jam / tahun** | **~144 jam (~18 hari kerja) / tahun** |

*Catatan: Angka dihitung berdasarkan workflow standar tim social media manager (drafting manual, QC batas karakter, dan update tracker spreadsheet).*

---

## Project Structure

```text
dimasion-content-pipeline/
├── workflows/
│   ├── 01-content-distribution-main.json      # Main pipeline (Drive -> Gemini -> Validation -> Sheets -> Telegram)
│   ├── 02-error-handler-telegram.json         # Centralized Error Trigger -> Telegram Ops Alert
│   └── 03-telegram-approval-callback.json     # Telegram callback_query -> Sheets status update
├── samples/
│   └── sample-transcript.txt                  # Contoh transkrip edukasi Bahasa Indonesia (~40 detik)
├── docs/
│   └── architecture.md                        # Arsitektur detail, sequence diagram & skema Sheets
├── .env.example                               # Template seluruh environment variables
└── README.md
```

---

## Quick Setup Guide (5 Langkah)

1. **Siapkan Environment Variables & Spreadsheet**
   Salin `.env.example` menjadi `.env`, lalu isi `GEMINI_API_KEY`, `GOOGLE_DRIVE_READY_FOLDER_ID`, `GOOGLE_SHEETS_SPREADSHEET_ID`, `TELEGRAM_BOT_TOKEN`, dan `TELEGRAM_CHAT_ID`. Buat sheet tab `Content_Log` dengan 17 header kolom sesuai [`docs/architecture.md`](docs/architecture.md#3-google-sheets-data-contract-content_log).

2. **Import Ketiga Workflow ke n8n**
   Di dashboard n8n (`v1+`), pilih **Workflows → Import from File** dan import ketiga file di folder `workflows/` (`01`, `02`, dan `03`).

3. **Hubungkan Credentials di n8n**
   Buat dan pilih credential asli untuk **Google Drive OAuth2**, **Google Sheets OAuth2**, dan **Telegram Bot API** pada node yang masih menggunakan placeholder `REPLACE_WITH_*`. Pastikan `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` aktif di environment n8n Anda agar `$env.*` terbaca.

4. **Tautkan Error Handler & Aktifkan Workflow**
   Buka **Settings → Error Workflow** pada Workflow `01` dan `03`, pilih `02 - Error Handler & Telegram Alerting`, lalu aktifkan toggle **Active** pada Workflow `01` dan `03` (Workflow `02` berjalan otomatis saat dipicu error).

5. **Uji End-to-End dengan Sample Transcript**
   Upload [`samples/sample-transcript.txt`](samples/sample-transcript.txt) ke folder Google Drive `Ready-to-Publish`. Dalam ~1 menit, baris baru berstatus `PENDING_REVIEW` akan muncul di Google Sheets dan kartu preview akan masuk ke Telegram. Klik **✅ Approve** atau **✏️ Reject / Revisi** untuk memverifikasi pembaruan status otomatis di Google Sheets.
