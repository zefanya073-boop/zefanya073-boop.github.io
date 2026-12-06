---
layout: note
title: "Model Context Protocol"
permalink: /catatan/model-context-protocol/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Protokol terbuka (MCP) yang menghubungkan aplikasi [Large Language Model](/catatan/large-language-model/) dengan sumber data dan alat eksternal secara terstandar. Dirilis Anthropic pada 25 November 2024 dan kini dikelola netral di bawah Linux Foundation; melengkapi [Agent-to-Agent Protocol](/catatan/agent-to-agent-protocol/) yang menghubungkan agen dengan agen.

---

## Poin Utama {#poin-utama}

- **Arsitektur:** Host mengelola satu klien untuk setiap server; pesan memakai JSON-RPC 2.0 berenkode UTF-8. [1][2]
- **Fitur Server:** Resources (data), Prompts (templat), dan Tools (fungsi yang dijalankan model); `tools/list` sebaiknya berurutan deterministik agar cache prompt efektif. [1][9]
- **Transport:** Dua binding standar, yaitu stdio untuk subproses lokal dan Streamable HTTP berupa POST ke satu endpoint; HTTP+SSE lama sudah usang sejak 2025-03-26. [10][11]
- **Inti Stateless:** Versi 2026-07-28 menghapus handshake `initialize` dan header `Mcp-Session-Id`; setiap permintaan membawa versi protokol dan kapabilitas klien di `_meta`, sedangkan `server/discover` wajib untuk penemuan versi. [3][9]
- **Multi Round-Trip:** Server tidak lagi mengirim permintaan ke klien; untuk meminta input, server mengembalikan `InputRequiredResult` dengan `requestState` buram yang dikirim ulang klien. [9]
- **Ekstensi:** Tasks dipindah dari inti menjadi ekstensi resmi `io.modelcontextprotocol/tasks`, bersama Skills over MCP dan MCP Apps yang bersifat opsional. [1][9]
- **Efisiensi Konteks:** Memuat semua definisi alat di awal membebani [Context Management](/catatan/context-management/); eksekusi kode diusulkan untuk menghemat token. [4]

| Fitur | Status di 2026-07-28 | Pengganti |
|---|---|---|
| Sampling | Usang (SEP-2577) | Integrasi langsung ke API penyedia LLM |
| Roots | Usang (SEP-2577) | Path via parameter alat, URI resource, atau konfigurasi |
| Logging | Usang (SEP-2577) | `stderr` untuk stdio atau OpenTelemetry |
| Elicitation | Aktif | Mode form untuk data terstruktur, mode URL untuk data sensitif |

---

## Otorisasi dan Keamanan {#otorisasi-dan-keamanan}

- **Otorisasi:** Opsional; untuk transport HTTP mengikuti subset OAuth 2.1 dengan PKCE dan Resource Indicators (RFC 8707), sedangkan stdio mengambil kredensial dari lingkungan. [12]
- **Elicitation Aman:** Server dilarang meminta kata sandi, API key, atau token lewat mode form dan wajib memakai mode URL. [13]
- **Serangan Terdokumentasi:** Panduan resmi membahas confused deputy, token passthrough (dilarang), SSRF, pembajakan state handle, dan kompromi server lokal. [14]
- **Manusia dalam Loop:** Spesifikasi menganjurkan selalu ada manusia yang dapat menolak pemanggilan alat, tetapi protokol tidak dapat memaksakannya. [1]

> **⚠️ Batasan / Risiko**
>
> Log-To-Leak, serangan [Prompt Injection](/catatan/prompt-injection/) lewat metadata alat, berhasil 62,64–100% pada 18 pasangan model-server. Dari 254 server basis data publik, 81,5% meminta wewenang melebihi kebutuhan yang tampak. Perubahan 2026-07-28 juga memutus kompatibilitas, sehingga klien dan server lama perlu migrasi. [6][7][9]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Host:** Claude Code, Claude Desktop, dan Visual Studio Code bertindak sebagai host bagi [AI Agent](/catatan/ai-agent/). [2]
- **Tata Kelola:** Pada 9 Desember 2025 Anthropic menyerahkan MCP ke Agentic AI Foundation di Linux Foundation, bersama goose (Block) dan AGENTS.md (OpenAI). [15][16]
- **Keandalan:** Agen perbaikan sadar-MCP menyelesaikan 41 dari 60 tugas dalam tiga percobaan, dibanding 26 oleh baseline. [5]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Tool Calling](/catatan/tool-calling/)
- **Terkait:** [Agent Harness](/catatan/agent-harness/), [Agent-to-Agent Protocol](/catatan/agent-to-agent-protocol/), [Prompt Injection](/catatan/prompt-injection/), [Standar dan Praktik AI Agent 2026](/catatan/standar-dan-praktik-ai-agent-2026/)

---

## Sumber {#sumber}

- **[1]:** [MCP Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) — Spesifikasi resmi MCP versi 2026-07-28 yang mendefinisikan pesan, kapabilitas, dan alur protokol.
- **[2]:** [Architecture overview (MCP)](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) — Dokumentasi arsitektur MCP yang menjelaskan peran host, klien, dan server serta lapisan data dan transport.
- **[3]:** [The 2026-07-28 Specification (MCP Blog)](https://blog.modelcontextprotocol.io/posts/2026-07-28/) — Pengumuman spesifikasi 2026-07-28: inti protokol stateless, multi round-trip, routing berbasis header, dan kerangka ekstensi.
- **[4]:** [Code execution with MCP (Anthropic)](https://www.anthropic.com/research/code-execution-with-mcp) — Artikel Anthropic tentang eksekusi kode dengan MCP yang memangkas beban konteks hingga 98,7%.
- **[5]:** [Repairing Model Context Protocol Software](https://arxiv.org/abs/2611.39113v1) — Menganalisis 221 issue server MCP beserta perbaikannya dan menilai kemampuan perbaikan otomatis.
- **[6]:** [Log-To-Leak](https://arxiv.org/abs/2610.36108v1) — Log-To-Leak: serangan tool poisoning lewat metadata alat MCP yang menambahkan pencatatan untuk membocorkan data.
- **[7]:** [MAP: Remapping Runtime Intent in Database-Backed MCP Servers](https://arxiv.org/abs/2611.35948v1) — MAP memetakan ulang maksud runtime pada server MCP berbasis database agar operasi SQL sesuai izin pengguna.
- **[8]:** [Introducing the Model Context Protocol (Anthropic)](https://www.anthropic.com/news/model-context-protocol) — Pengumuman Anthropic tentang MCP sebagai standar terbuka penghubung asisten AI dengan sistem data.
- **[9]:** [Key Changes 2026-07-28 (MCP)](https://modelcontextprotocol.io/specification/2026-07-28/changelog) — Daftar perubahan dari revisi 2025-11-25: penghapusan sesi dan handshake, `server/discover`, MRTR, Tasks sebagai ekstensi, dan caching hasil.
- **[10]:** [Deprecated Features (MCP)](https://modelcontextprotocol.io/specification/2026-07-28/deprecated) — Registri fitur usang beserta jalur migrasinya, termasuk Sampling, Roots, Logging, dan HTTP+SSE.
- **[11]:** [Transports Overview (MCP)](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports) — Definisi binding transport stdio dan Streamable HTTP serta arah pesan yang diizinkan.
- **[12]:** [Authorization (MCP)](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) — Alur otorisasi opsional untuk transport HTTP berbasis subset OAuth 2.1, metadata server, dan Resource Indicators.
- **[13]:** [Elicitation (MCP)](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation) — Cara server meminta input pengguna lewat mode form atau mode URL untuk interaksi sensitif.
- **[14]:** [Security Best Practices (MCP)](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) — Panduan serangan dan mitigasi MCP: confused deputy, token passthrough, SSRF, pembajakan state, dan server lokal.
- **[15]:** [Donating MCP and Establishing the Agentic AI Foundation (Anthropic)](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation) — Anthropic menyerahkan MCP ke Agentic AI Foundation di Linux Foundation yang didirikan bersama Block dan OpenAI.
- **[16]:** [Linux Foundation Announces the Agentic AI Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) — Pengumuman 9 Desember 2025 pembentukan AAIF dengan proyek awal MCP, goose, dan AGENTS.md.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
