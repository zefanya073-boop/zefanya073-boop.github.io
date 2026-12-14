---
layout: note
title: "Latent Memory"
permalink: /catatan/latent-memory/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Representasi memori pengalaman [AI Agent](/catatan/ai-agent/) atau konteks panjang dalam ruang laten (vektor, token ringkas, atau bobot saraf), bukan sebagai teks mentah di jendela konteks. Pendekatan ini melengkapi [Agentic Memory](/catatan/agentic-memory/) berbasis teks.

---

## Poin Utama {#poin-utama}

- **TIMA:** Agen memperbarui memori laten saat interaksi lewat Internalizer Bank; di delapan benchmark ia unggul hingga 50,8% atas A-Mem dan 4,47–15,96% atas MemGen dan Titans. [1]
- **Titans:** Modul memori saraf jangka panjang yang belajar menghafal saat uji dan berskala melampaui 2 juta token konteks. [2]
- **Kolam Memori:** MemoryLLM menambahkan kolam memori laten berukuran tetap yang memperbarui diri tanpa penurunan kinerja setelah hampir sejuta pembaruan. [3]
- **Memori Kompresif:** Infini-attention memadukan memori kompresif ke atensi dan diuji pada pengambilan passkey sepanjang 1 juta token. [4]

| Pendekatan | Bentuk Memori | Sumber |
|---|---|---|
| **MemGPT** | Manajemen konteks virtual antar-tingkat memori | [5] |
| **Memorizing Transformers** | Memori kNN pasangan key-value hingga 262 ribu token | [6] |
| **Recurrent Memory Transformer** | Token memori yang diteruskan antarsegmen | [7] |
| **Gist Tokens** | Kompresi prompt hingga 26 kali | [8] |
| **AutoCompressors** | Vektor ringkasan sebagai soft prompt | [9] |

> **⚠️ Batasan / Risiko**
>
> Memori laten tidak dapat dibaca langsung seperti teks, sehingga lebih sulit diaudit dan disunting dibanding memori teks seperti MemGPT [5]; lihat [Interpretability](/catatan/interpretability/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Agen Jangka Panjang:** Pengalaman lintas tugas diinternalisasi tanpa terus-menerus menjalankan [Context Compaction](/catatan/context-compaction/). [1]
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/); bandingkan dengan [Self-Evolving Memory](/catatan/self-evolving-memory/) dan [GraphRAG](/catatan/graphrag/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Agentic Memory](/catatan/agentic-memory/)
- **Terkait:** [Context Management](/catatan/context-management/), [Self-Evolving Memory](/catatan/self-evolving-memory/), [Context Compaction](/catatan/context-compaction/)

---

## Sumber {#sumber}

- **[1]:** [TIMA: Test-Time Internalization for Agentic Memory](https://arxiv.org/abs/2611.35707v1) — Agen memperbarui memori laten saat uji, unggul hingga 50,8% atas A-Mem di delapan benchmark.
- **[2]:** [Titans: Learning to Memorize at Test Time](https://arxiv.org/abs/2501.00663v1) — Modul memori saraf jangka panjang yang berskala melampaui 2 juta token konteks.
- **[3]:** [MemoryLLM: Towards Self-Updatable Large Language Models](https://arxiv.org/abs/2402.04624) — Kolam memori laten berukuran tetap yang tetap stabil setelah hampir sejuta pembaruan.
- **[4]:** [Leave No Context Behind](https://arxiv.org/abs/2404.07143) — Infini-attention dengan memori kompresif, diuji pada passkey 1 juta token dan ringkasan buku 500 ribu token.
- **[5]:** [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) — Manajemen konteks virtual yang memindahkan data antar-tingkat memori.
- **[6]:** [Memorizing Transformers](https://arxiv.org/abs/2203.08913) — Pencarian kNN ke memori pasangan key-value, kinerja naik hingga 262 ribu token.
- **[7]:** [Recurrent Memory Transformer](https://arxiv.org/abs/2207.06881) — Transformer rekuren tingkat segmen dengan token memori.
- **[8]:** [Learning to Compress Prompts with Gist Tokens](https://arxiv.org/abs/2304.08467) — Kompresi prompt hingga 26 kali dengan pengurangan FLOPs hingga 40%.
- **[9]:** [Adapting Language Models to Compress Contexts](https://arxiv.org/abs/2305.14788) — AutoCompressors memampatkan konteks panjang menjadi vektor ringkasan.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
