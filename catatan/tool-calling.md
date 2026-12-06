---
layout: note
title: "Tool Calling"
permalink: /catatan/tool-calling/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kemampuan [Large Language Model](/catatan/large-language-model/) memilih dan memanggil fungsi, modul, atau API eksternal dengan argumen terstruktur untuk memperluas kemampuannya melampaui teks. Mekanisme ini menjadi tulang punggung eksekusi [AI Agent](/catatan/ai-agent/) dan [Agent Harness](/catatan/agent-harness/).

---

## Poin Utama {#poin-utama}

- **Toolformer:** Menunjukkan LLM dapat belajar mandiri memutuskan API mana yang dipanggil, kapan dipanggil, serta argumen apa yang diteruskan ke keluaran.
- **Model Teraugmentasi:** Survei *Augmented Language Models* memetakan pemanggilan alat (kalkulator, pencarian, penerjemah kode) sebagai cara mengatasi batas penalaran dan pengetahuan statis.
- **Akurasi API (Gorilla & BFCL):** Model terlatih khusus seperti Gorilla menekan halusinasi nama/argumen API, sedangkan *Berkeley Function Calling Leaderboard* mengevaluasi ketepatan pemanggilan fungsi secara standar.
- **Standardisasi Protokol:** [Model Context Protocol](/catatan/model-context-protocol/) menyatukan penemuan dan pemanggilan alat antaraplikasi lewat skema JSON-RPC 2.0 yang seragam.

> **⚠️ Batasan / Risiko**
>
> Definisi alat yang terlalu banyak membebani [Context Management](/catatan/context-management/), dan pemanggilan alat tanpa pembatasan membuka risiko [Prompt Injection](/catatan/prompt-injection/) serta eksekusi berbahaya tanpa [Agent Sandboxing](/catatan/agent-sandboxing/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Loop Agen:** Dipakai dalam pola [ReAct](/catatan/react/) untuk menjalankan pencarian web, kueri basis data, dan eksekusi kode pada [Coding Agent](/catatan/coding-agent/).
- **Di Wiki Ini:** Dirujuk oleh [MedPACT](/catatan/medpact/), [Model Context Protocol](/catatan/model-context-protocol/), dan [Perkembangan AI Agent November 2026](/catatan/perkembangan-ai-agent-november-2026/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [ReAct](/catatan/react/), [Agent Harness](/catatan/agent-harness/), [Model Context Protocol](/catatan/model-context-protocol/)

---

## Sumber {#sumber}

- **Makalah:** [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761v1) — Toolformer: model bahasa belajar sendiri kapan dan bagaimana memanggil API eksternal secara self-supervised.
- **Survei:** [Augmented Language Models: a Survey](https://arxiv.org/abs/2302.07842v1) — Survei model bahasa yang diperkuat kemampuan penalaran dan penggunaan alat eksternal.
- **Makalah:** [Gorilla: Large Language Model Connected with Massive APIs](https://arxiv.org/abs/2305.15334) — Gorilla: LLM yang di-fine-tune untuk menulis panggilan API secara akurat dari dokumentasi besar.
- **Benchmark:** [Berkeley Function Calling Leaderboard (BFCL)](https://gorilla.cs.berkeley.edu/leaderboard.html) — Papan peringkat BFCL V4 yang mengevaluasi kemampuan function calling dan agentik LLM.
- **Spesifikasi:** [MCP Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) — Spesifikasi resmi MCP versi 2026-07-28 yang mendefinisikan pesan, kapabilitas, dan alur protokol.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
