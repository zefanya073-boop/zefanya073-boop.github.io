---
layout: note
title: "Tool Calling"
permalink: /catatan/tool-calling/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kemampuan [Large Language Model](/catatan/large-language-model/) memilih dan memanggil fungsi, modul, atau API eksternal dengan argumen terstruktur untuk memperluas kemampuannya melampaui teks. Mekanisme ini menjadi tulang punggung eksekusi [AI Agent](/catatan/ai-agent/) dan [Agent Harness](/catatan/agent-harness/).

---

## Poin Utama {#poin-utama}

- **Alur Dasar:** Aplikasi mengirim definisi alat (nama, deskripsi, skema JSON argumen); model membalas dengan permintaan pemanggilan, aplikasi menjalankannya, lalu mengirim hasilnya kembali agar model menyusun jawaban, seperti blok `tool_use` dan `tool_result` pada API Claude.
- **Belajar Memakai Alat:** Toolformer menunjukkan LM dapat belajar sendiri secara *self-supervised* API mana yang dipanggil, kapan, dengan argumen apa, dan bagaimana memakai hasilnya.
- **Akurasi Argumen:** LLM cenderung menghasilkan argumen keliru dan berhalusinasi tentang pemakaian API; Gorilla yang di-fine-tune melampaui GPT-4 dalam menulis panggilan API, sementara ToolLLM melatih pada 16.464 API REST nyata.
- **Standardisasi Protokol:** [Model Context Protocol](/catatan/model-context-protocol/) memungkinkan server mengekspos alat lewat `tools/list` dan `tools/call` berbasis JSON-RPC, dengan anjuran manusia dapat menolak pemanggilan alat.

| Sistem / Tolok Ukur | Fokus | Temuan Kunci |
|---|---|---|
| Toolformer | Belajar memakai alat sendiri | Zero-shot membaik, sering setara model jauh lebih besar |
| Gorilla / APIBench | Panggilan API akurat | Melampaui GPT-4 dan menekan halusinasi API |
| ToolLLM / ToolBench | Ribuan API nyata | 16.464 API REST dari 49 kategori |
| τ-bench | Interaksi alat-agen-pengguna | gpt-4o berhasil pada kurang dari 50% tugas |
| BFCL | Ketepatan function calling | Papan peringkat standar kemampuan function calling dan agentik |

> **⚠️ Batasan / Risiko**
>
> Agen pemanggil alat masih tidak konsisten (pass^8 di bawah 25% pada domain ritel τ-bench); definisi alat yang terlalu banyak membebani [Context Management](/catatan/context-management/), dan pemanggilan tanpa pembatasan membuka risiko [Prompt Injection](/catatan/prompt-injection/) serta eksekusi berbahaya tanpa [Agent Sandboxing](/catatan/agent-sandboxing/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Loop Agen:** [ReAct](/catatan/react/) menyelingi jejak penalaran dengan aksi sehingga model dapat berinteraksi dengan sumber eksternal seperti basis pengetahuan atau lingkungan, pola yang dipakai [Coding Agent](/catatan/coding-agent/) untuk pencarian, kueri, dan eksekusi kode.
- **API Penyedia Model:** OpenAI, Anthropic, dan Gemini menyediakan *function calling*/*tool use* untuk menghubungkan model ke alat dan API eksternal; Anthropic membedakan alat klien yang dijalankan aplikasi dan alat server yang dijalankan Anthropic.
- **Di Wiki Ini:** Dirujuk oleh [MedPACT](/catatan/medpact/), [Model Context Protocol](/catatan/model-context-protocol/), dan [Perkembangan AI Agent November 2026](/catatan/perkembangan-ai-agent-november-2026/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [ReAct](/catatan/react/), [Agent Harness](/catatan/agent-harness/), [Model Context Protocol](/catatan/model-context-protocol/), [Prompt Injection](/catatan/prompt-injection/)

---

## Sumber {#sumber}

- **[1]:** [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761v1) — Toolformer: model bahasa belajar sendiri kapan dan bagaimana memanggil API eksternal secara self-supervised.
- **[2]:** [Augmented Language Models: a Survey](https://arxiv.org/abs/2302.07842v1) — Survei model bahasa yang diperkuat kemampuan penalaran dan penggunaan alat eksternal.
- **[3]:** [Gorilla: Large Language Model Connected with Massive APIs](https://arxiv.org/abs/2305.15334) — Gorilla: LLM yang di-fine-tune untuk menulis panggilan API secara akurat dari dokumentasi besar.
- **[4]:** [Berkeley Function Calling Leaderboard (BFCL)](https://gorilla.cs.berkeley.edu/leaderboard.html) — Papan peringkat BFCL V4 yang mengevaluasi kemampuan function calling dan agentik LLM.
- **[5]:** [MCP Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) — Spesifikasi resmi MCP versi 2026-07-28 yang mendefinisikan pesan, kapabilitas, dan alur protokol.
- **[6]:** [ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs](https://arxiv.org/abs/2307.16789) — Kerangka penggunaan alat dengan dataset ToolBench dari 16.464 API REST nyata lintas 49 kategori.
- **[7]:** [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045) — Benchmark percakapan agen dengan alat dan aturan domain; agen function calling terbaik berhasil kurang dari 50% dan tidak konsisten.
- **[8]:** [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) — Menyelingi jejak penalaran dan aksi spesifik tugas sehingga LLM dapat berinteraksi dengan sumber eksternal.
- **[9]:** [Tool use with Claude (Anthropic Docs)](https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview) — Dokumentasi alur tool use Claude dengan blok tool_use dan tool_result serta pembedaan alat klien dan alat server.
- **[10]:** [Function calling (Gemini API)](https://ai.google.dev/gemini-api/docs/function-calling) — Dokumentasi Gemini tentang menghubungkan model ke alat dan API eksternal lewat deklarasi fungsi berskema.
- **[11]:** [Tools (MCP Specification 2025-06-18)](https://modelcontextprotocol.io/specification/2025-06-18/server/tools) — Bagian spesifikasi MCP tentang server yang mengekspos alat, permintaan tools/list, dan anjuran manusia dapat menolak pemanggilan.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
