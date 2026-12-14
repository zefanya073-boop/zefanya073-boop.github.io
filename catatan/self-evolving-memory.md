---
layout: note
title: "Self-Evolving Memory"
permalink: /catatan/self-evolving-memory/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Sistem [Agentic Memory](/catatan/agentic-memory/) yang memakai agen [Large Language Model](/catatan/large-language-model/) untuk menilai kinerja, mendiagnosis kegagalan, dan merevisi isi memorinya sendiri. Kajian 2026 menunjukkan banyak peningkatan yang tampak ternyata masih dalam derau evaluasi.

---

## Poin Utama {#poin-utama}

- **Derau Evaluasi:** Sedikitnya separuh peningkatan satu langkah yang diterima masih berada dalam derau evaluasi. [1]
- **Organisasi Dinamis:** A-MEM membangun catatan terhubung bergaya Zettelkasten dan memperbarui memori lama. [2]
- **Ekstraksi & Konsolidasi:** Mem0 unggul 26% relatif atas OpenAI di LOCOMO dengan latensi p95 91% lebih rendah. [3]
- **Refleksi:** Generative Agents menyimpan observasi lalu merefleksikannya menjadi rencana [4]; Reflexion menyimpan refleksi verbal di memori episodik. [5]

| Arsitektur Memori | Ide | Sumber |
|---|---|---|
| **MemGPT** | Manajemen konteks virtual bertingkat seperti sistem operasi | [6] |
| **Voyager** | Pustaka skill yang terus tumbuh di Minecraft | [7] |
| **Survei** | Desain dan evaluasi memori agen | [8] |
| **BRIDGE** | Memori RAG minimal setara state of the art | [9] |

> **⚠️ Batasan / Risiko**
>
> Revisi memori otonom tanpa evaluasi ketat rentan menerima peningkatan semu [1] dan memperbesar [Memory Poisoning](/catatan/memory-poisoning/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Asisten Jangka Panjang:** Agen mengingat preferensi pengguna dan pelajaran kegagalan antarsesi. [3][5]
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/) dan [Riset AI Terbaru arXiv Oktober-November 2026](/catatan/riset-ai-terbaru-arxiv-oktober-november-2026/); bandingkan dengan [Latent Memory](/catatan/latent-memory/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Agentic Memory](/catatan/agentic-memory/)
- **Terkait:** [Self-Correction](/catatan/self-correction/), [Context Engineering](/catatan/context-engineering/), [Memory Poisoning](/catatan/memory-poisoning/)

---

## Sumber {#sumber}

- **[1]:** [Where Self-Evolving Memory Systems Lose Their Gains](https://arxiv.org/abs/2611.39847) — Mode kegagalan loop evolusi memori.
- **[2]:** [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110v11) — Memori agen bergaya Zettelkasten.
- **[3]:** [Mem0](https://arxiv.org/abs/2504.19413) — Memori jangka panjang skala produksi.
- **[4]:** [Generative Agents](https://arxiv.org/abs/2304.03442) — Simulasi perilaku dengan observasi, rencana, dan refleksi.
- **[5]:** [Reflexion](https://arxiv.org/abs/2303.11366) — Refleksi verbal di memori episodik.
- **[6]:** [MemGPT](https://arxiv.org/abs/2310.08560) — LLM sebagai sistem operasi.
- **[7]:** [Voyager](https://arxiv.org/abs/2305.16291) — Agen embodied terbuka dengan pustaka skill.
- **[8]:** [A Survey on the Memory Mechanism of Large Language Model based Agents](https://arxiv.org/abs/2404.13501) — Survei mekanisme memori agen.
- **[9]:** [RAG in a Trenchcoat](https://arxiv.org/abs/2611.22179v1) — Memori minimal untuk sistem agen.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
