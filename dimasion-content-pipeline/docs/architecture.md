# Technical Architecture — End-to-End Content Distribution & Metadata Pipeline

Dokumen ini menjelaskan desain arsitektur teknis, kontrak data, skema Google Sheets, serta keputusan engineering di balik **Dimasion Content Distribution & Metadata Pipeline**.

---

## 1. System Topology (3-Workflow Modular Architecture)

Pipeline dipisahkan menjadi **tiga workflow n8n independen** agar setiap tanggung jawab (*content processing*, *approval state transition*, dan *incident monitoring*) terisolasi, mudah di-debug, dan aman saat di-scale.

```mermaid
flowchart LR
    subgraph W1["Workflow 01: Main Metadata Pipeline"]
        A["Google Drive Trigger<br/>(Ready-to-Publish)"] --> B{"Filter .mp4 / .txt"}
        B -- "Unsupported" --> B1["No-Op Exit"]
        B -- "Valid File" --> C["Google Sheets Lookup<br/>(by file_id)"]
        C --> D{"Already Processed?"}
        D -- "Yes (Duplicate)" --> D1["No-Op Exit"]
        D -- "No (New Asset)" --> E{"Is .txt?"}
        E -- "Yes" --> F1["Download & Extract Text"]
        E -- "No (.mp4)" --> F2["MP4 Context Fallback"]
        F1 --> G["Normalize Input Payload"]
        F2 --> G
        G --> H["Gemini API<br/>(Strict JSON Schema)"]
        H --> I["JS Code Node<br/>Validation & Guardrails"]
        I --> J["Google Sheets Append<br/>(PENDING_REVIEW)"]
        J --> K["Telegram Preview Card<br/>(Inline Keyboard)"]
    end

    subgraph W3["Workflow 03: Approval Callback Handler"]
        L["Telegram Callback Trigger<br/>(callback_query)"] --> M["Parse approve/reject + file_id"]
        M --> N{"Valid Action?"}
        N -- "No" --> N1["No-Op Exit"]
        N -- "Yes" --> O["Google Sheets Update<br/>(APPROVED / NEEDS_REVISION)"]
        O --> P["Answer Callback Query<br/>& Reply Confirmation"]
    end

    subgraph W2["Workflow 02: Centralized Error Handler"]
        Q["Error Trigger"] --> R["Format Alert<br/>(UTC + WIB + HTML Safe)"]
        R --> S["Telegram Ops Alert"]
    end

    K -. "Reviewer clicks Approve / Reject" .-> L
    W1 -. "On unhandled failure" .-> Q
    W3 -. "On unhandled failure" .-> Q
```

---

## 2. Human-in-the-Loop Approval Sequence

```mermaid
sequenceDiagram
    autonumber
    participant GD as Google Drive (Ready-to-Publish)
    participant N1 as n8n Workflow 01 (Main)
    participant GS as Google Sheets (Content_Log)
    participant AI as Google Gemini API
    participant TG as Telegram Reviewer
    participant N3 as n8n Workflow 03 (Callback)

    GD->>N1: File uploaded (.txt / .mp4)
    N1->>GS: Lookup file_id (alwaysOutputData=true)
    alt Already exists
        GS-->>N1: Matching row found
        N1-->>N1: Terminate via No-Op (Idempotent)
    else New file
        GS-->>N1: Empty result {}
        N1->>AI: POST generateContent (responseSchema JSON)
        AI-->>N1: Structured metadata JSON
        N1->>N1: Validate fields, trim YT<=70 & FB<=700, escape HTML
        N1->>GS: Append row (status = PENDING_REVIEW)
        N1->>TG: Send HTML preview + Inline Keyboard (file_id)
        TG->>N3: Click "Approve" or "Reject / Revisi"
        N3->>GS: Update status -> APPROVED / NEEDS_REVISION
        N3->>TG: Answer callback_query + reply audit confirmation
    end
```

---

## 3. Google Sheets Data Contract (`Content_Log`)

Buat tab bernama `Content_Log` (atau sesuaikan melalui `GOOGLE_SHEETS_SHEET_NAME`) dengan header baris pertama (`Row 1`) berikut secara berurutan:

| Column | Type | Filled By | Description |
| :--- | :--- | :--- | :--- |
| `file_id` | `string` | Workflow 01 | Primary key unik dari Google Drive (`id`). Digunakan untuk deduplikasi & update status. |
| `file_name` | `string` | Workflow 01 | Nama file asli di Google Drive (mis. `sample-transcript.txt`). |
| `drive_url` | `string` | Workflow 01 | Direct link (`webViewLink`) ke aset sumber di Google Drive. |
| `status` | `enum` | WF 01 → WF 03 | Siklus status: `PENDING_REVIEW` → `APPROVED` atau `NEEDS_REVISION`. |
| `validation_status` | `enum` | Workflow 01 | `PASSED` atau `WARNING` jika ada batas karakter yang dipotong otomatis atau CTA lemah. |
| `validation_warnings` | `string` | Workflow 01 | Daftar kode peringatan dipisahkan `\|` (atau `None`). |
| `yt_title` | `string` | Workflow 01 | Judul YouTube Shorts (terjamin `<= 70` karakter). |
| `yt_description` | `string` | Workflow 01 | Deskripsi YouTube Shorts. |
| `yt_tags` | `string` | Workflow 01 | Daftar tag dipisahkan koma. |
| `tiktok_caption` | `string` | Workflow 01 | Caption singkat untuk TikTok. |
| `tiktok_hashtags` | `string` | Workflow 01 | Hashtag TikTok terformat `#tag`. |
| `fb_title` | `string` | Workflow 01 | Judul konten Facebook Pro / Reels. |
| `fb_caption` | `string` | Workflow 01 | Caption Facebook Pro (terjamin `<= 700` karakter + pemicu komentar). |
| `fb_caption_length` | `number` | Workflow 01 | Panjang karakter final `fb_caption` untuk audit cepat. |
| `created_at` | `ISO-8601` | Workflow 01 | Timestamp UTC saat metadata dibuat. |
| `reviewed_at` | `ISO-8601` | Workflow 03 | Timestamp UTC saat reviewer menekan tombol Telegram. |
| `reviewed_by` | `string` | Workflow 03 | Username (`@handle`) atau nama reviewer Telegram. |

---

## 4. Strict LLM Output Schema & Validation Rules

Node `Generate Metadata (Gemini API)` menggunakan fitur native Gemini `generationConfig.responseMimeType = "application/json"` bersama `responseSchema` agar model dipaksa mengembalikan JSON valid tanpa teks pembuka/penutup:

```json
{
  "youtube_shorts": {
    "title": "string (max 70 chars)",
    "description": "string",
    "tags": ["string"]
  },
  "tiktok": {
    "caption": "string",
    "hashtags": ["#string"]
  },
  "fb_pro": {
    "title": "string",
    "caption": "string (strict max 700 chars + comment trigger)"
  }
}
```

### Guardrails di Code Node (`Validate & Sanitize Metadata`)

1. **JSON Parsing Safety**: Membersihkan accidental markdown fences lalu `JSON.parse()`. Kegagalan parse langsung melempar `Error` agar ditangkap oleh **Workflow 02 (Error Handler)**.
2. **Required Field Enforcement**: Memastikan seluruh 7 field inti ada dan tidak kosong (`title`, `description`, `tags`, `caption`, `hashtags`, `fb_pro.title`, `fb_pro.caption`).
3. **Word-Boundary Safe Truncation**:
   - `youtube_shorts.title > 70` → dipotong aman pada batas kata menjadi `<= 70` karakter dengan flag `YT_TITLE_TRUNCATED_TO_70`.
   - `fb_pro.caption > 700` → dipotong aman pada batas kata menjadi `<= 700` karakter dengan flag `FB_CAPTION_TRUNCATED`.
4. **Engagement Trigger Check**: Mengecek kehadiran tanda tanya atau frasa pemicu diskusi pada `fb_pro.caption`; jika tidak terdeteksi, menandai `FB_COMMENT_CTA_WEAK_OR_MISSING` agar reviewer langsung memperhatikannya.
5. **Telegram HTML Entity Escaping**: Semua teks dinamis di-escape (`&`, `<`, `>`) di JavaScript sebelum dikirim ke Telegram dengan `parse_mode: "HTML"` guna mencegah error `400 Bad Request: can't parse entities`.

---

## 5. Key Engineering Decisions & Safeguards

| Concern | Implementation Detail | Why It Matters |
| :--- | :--- | :--- |
| **Empty Lookup Handling** | `alwaysOutputData: true` pada `Lookup Existing File in Sheets` | Tanpa opsi ini, n8n menghentikan eksekusi ketika baris belum ditemukan di Sheets, sehingga file baru tidak pernah diproses. |
| **Telegram 64-Byte `callback_data` Limit** | Format ringkas `approve:<file_id>` & `reject:<file_id>` (~41 bytes untuk Drive ID 33 char) | Menghindari penolakan Telegram API (`BUTTON_DATA_INVALID`) akibat payload tombol melebihi batas 64 byte. |
| **JSON Body Injection Safety** | Payload Gemini dirakit memakai `JSON.stringify({...})` | Karakter kutip ganda, newline, atau emoji di transkrip tidak akan merusak body JSON request HTTP. |
| **Transient Failure Resilience** | `retryOnFail: true` (`maxTries: 3`) pada Gemini API, Sheets Update, dan Telegram | Menyerap timeout sementara atau rate-limit sesaat sebelum memicu alert incident. |
| **`.mp4` vs `.txt` Extensibility** | Cabang `.txt` membaca isi teks langsung; cabang `.mp4` memakai Drive description/judul sebagai fallback | Pipeline siap dipakai untuk naskah hari ini dan dapat langsung disambungkan ke node Whisper / Speech-to-Text pada cabang `.mp4` tanpa merombak downstream nodes. |
