---
layout: note
title: "Agent-to-Agent Protocol"
permalink: /catatan/agent-to-agent-protocol/
---
*Status: `mature` · Diperbarui: 2026-12-03*

> **💡 Inti**
>
> Protokol terbuka (A2A) agar agen AI lintas vendor yang saling buram (opaque) dapat saling menemukan, bernegosiasi, dan berkolaborasi pada tugas jangka panjang. Melengkapi [Model Context Protocol](/catatan/model-context-protocol/) yang menghubungkan agen dengan alat.

---

## Poin Utama {#poin-utama}

- **Asal:** Diperkenalkan Google, lalu diserahkan ke Linux Foundation pada Juni 2025 sebagai proyek netral vendor berlisensi Apache 2.0. [3][4]
- **Versi Stabil:** Spesifikasi v1.0.0 adalah versi stabil pertama yang siap produksi, setelah v0.1.0, v0.2.6, dan v0.3.0. [1][6]
- **Adopsi:** Dalam tahun pertamanya, lebih dari 150 organisasi mendukung A2A dan protokol ini masuk platform cloud besar. [7]
- **Agent Card:** Agen mengiklankan identitas, skill, kapabilitas, antarmuka, dan skema keamanan lewat `/.well-known/agent-card.json`. [1]
- **Transport:** Satu model data dipetakan ke tiga binding: JSON-RPC 2.0, gRPC, dan HTTP+JSON/REST. [1]

| Aspek | A2A | [Model Context Protocol](/catatan/model-context-protocol/) |
|---|---|---|
| Relasi | Agen ↔ agen (buram) | Agen ↔ alat/data |
| Penemuan | Agent Card | Daftar tool server |
| Unit kerja | Task berstatus dan artifact | Pemanggilan tool |
| Interaksi | Multi-giliran, asinkron | Umumnya permintaan-respons |

---

## Model Data dan Operasi {#model-data-dan-operasi}

- **Objek Inti:** Task, Message (peran user/agent), Part (satu struktur terpadu untuk teks, file, atau data, menggantikan TextPart/FilePart/DataPart terpisah), dan Artifact sebagai keluaran task. [1]
- **Status Task:** `TASK_STATE_*` mencakup `WORKING`, status akhir `COMPLETED`, `FAILED`, `CANCELED`, `REJECTED`, serta status jeda `INPUT_REQUIRED` dan `AUTH_REQUIRED`. [1]
- **Operasi v1.0:** `SendMessage`, `SendStreamingMessage`, `GetTask`, `ListTasks`, `CancelTask`, `SubscribeToTask`, konfigurasi push notification, dan `GetExtendedAgentCard`. [1][6]
- **Pengiriman Update:** Selain mengambil task, klien dapat memakai streaming atau push notification ke webhook; operasi bersifat blocking kecuali `return_immediately` diaktifkan. [1]
- **Konteks:** `contextId` mengelompokkan beberapa task dan pesan dalam satu percakapan multi-giliran. [1]

---

## Perubahan v1.0 {#perubahan-v1-0}

- **Penamaan:** Metode seperti `message/send` dan `tasks/get` diganti `SendMessage` dan `GetTask`; enum memakai `SCREAMING_SNAKE_CASE`. [6]
- **Antarmuka:** `protocolVersion` pindah ke tiap AgentInterface dan digabung dalam `supportedInterfaces[]`, sehingga satu agen dapat melayani v0.3 dan v1.0 sekaligus. [6]
- **Enterprise:** Menambah multi-tenancy, OAuth 2.0 Device Code (RFC 8628), PKCE, serta menghapus flow implicit/password. [6]
- **Tanda Tangan Kartu:** Agent Card dapat ditandatangani dengan kanonikalisasi JSON RFC 8785. [6]

---

## Keamanan {#keamanan}

- **Skema Autentikasi:** API key, HTTP auth, OAuth 2.0, OpenID Connect, dan mutual TLS; server hanya boleh menampilkan task yang terlihat bagi pemanggil. [1][6]
- **Spoofing Kartu:** Pemodelan ancaman MAESTRO menyorot Agent Card palsu di domain jahat yang dapat membajak task dan mencuri data. [8]
- **Manipulasi Penemuan:** Studi 2026 memetakan 10 serangan manipulasi Agent Card, memindai 36,1 juta domain (310 kartu publik), dan mengusulkan validator SECCARD. [9]
- **Celah Protokol:** A2ABreak memodelkan spesifikasi sebagai mesin status (37 status, 76 transisi) dan menemukan 11 kerentanan yang dapat dieksploitasi penyerang yang tetap patuh spesifikasi. [10]

> **⚠️ Batasan / Risiko**
>
> Field bahasa alami di Agent Card dapat memengaruhi pemilihan agen sebelum agen dipanggil; tanpa validasi kartu dan [Agent Sandboxing](/catatan/agent-sandboxing/), A2A memperluas permukaan [Prompt Injection](/catatan/prompt-injection/) antaragen.

---

## Contoh / Penerapan {#contoh-penerapan}

- **SDK:** Tersedia SDK resmi untuk Python, Go, JavaScript, Java, .NET, dan Rust. [2]
- **Microsoft:** Agent Framework untuk .NET mendukung A2A v1 untuk komunikasi agen lintas platform. [5]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/), [Multi-Agent System](/catatan/multi-agent-system/)
- **Terkait:** [Model Context Protocol](/catatan/model-context-protocol/), [Tool Calling](/catatan/tool-calling/), [Agent Sandboxing](/catatan/agent-sandboxing/), [Prompt Injection](/catatan/prompt-injection/)

---

## Sumber {#sumber}

- **[1]:** [A2A Protocol Specification](https://a2a-protocol.org/latest/specification/) — Spesifikasi resmi v1.0.0: model data, operasi, binding JSON-RPC/gRPC/HTTP, keamanan, dan Agent Card.
- **[2]:** [a2aproject/A2A](https://github.com/a2aproject/A2A) — Repositori resmi berisi spesifikasi, dokumentasi, dan tautan SDK multi-bahasa di bawah lisensi Apache 2.0.
- **[3]:** [Linux Foundation Launches the Agent2Agent Protocol Project](https://linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents) — Pengumuman Linux Foundation (Juni 2025) tentang peluncuran proyek A2A yang netral vendor bersama anggota pendiri.
- **[4]:** [Google Cloud Donates A2A to Linux Foundation](https://developers.googleblog.com/en/google-cloud-donates-a2a-to-linux-foundation/) — Blog Google tentang penyerahan spesifikasi, SDK, dan tooling A2A ke Linux Foundation.
- **[5]:** [A2A v1 Is Here (Microsoft Agent Framework)](https://devblogs.microsoft.com/agent-framework/a2a-v1-is-here-cross-platform-agent-communication-in-microsoft-agent-framework-for-net/) — Microsoft Agent Framework untuk .NET mendukung A2A v1 bagi komunikasi agen lintas platform.
- **[6]:** [What's New in A2A Protocol v1.0](https://raw.githubusercontent.com/a2aproject/A2A/main/docs/whats-new-v1.md) — Catatan perubahan v1.0: penamaan operasi baru, Part terpadu, multi-tenancy, OAuth modern, dan tanda tangan Agent Card.
- **[7]:** [A2A Protocol Surpasses 150 Organizations (Linux Foundation)](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year) — Linux Foundation melaporkan lebih dari 150 organisasi pendukung dan adopsi di platform cloud besar pada tahun pertama.
- **[8]:** [Building A Secure Agentic AI Application Leveraging A2A Protocol](https://arxiv.org/abs/2504.16902) — Pemodelan ancaman MAESTRO untuk A2A, termasuk spoofing Agent Card, pembajakan task, dan kebocoran data.
- **[9]:** [We Have All the Cards: Securing Agent Cards](https://arxiv.org/abs/2611.18887) — Taksonomi 10 serangan manipulasi Agent Card, pengukuran 310 kartu publik, dan validator SECCARD.
- **[10]:** [A2ABreak: Systematic Security Analysis of the A2A Protocol](https://arxiv.org/abs/2609.10871) — Analisis formal mesin status spesifikasi (37 status, 76 transisi) yang menemukan 11 kerentanan tingkat protokol.
- **[11]:** [InfoQ: Agent2Agent Protocol Linux Foundation](https://www.infoq.com/news/2025/07/agent2agent-linux-foundation) — Liputan InfoQ tentang A2A di Linux Foundation: JSON-RPC 2.0 di atas HTTP, SSE, dan tumpang tindih dengan MCP.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
