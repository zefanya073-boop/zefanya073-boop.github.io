---
layout: note
title: "Riset AI arXiv 1-11 Desember 2026"
permalink: /catatan/riset-ai-arxiv-1-11-desember-2026/
---
*Status: `mature` · Diperbarui: 2026-12-11*

> **💡 Inti**
>
> Delapan makalah terpilih dari [arXiv](/catatan/arxiv/) (1–11 Desember 2026) tentang [AI Agent](/catatan/ai-agent/), [Reasoning Model](/catatan/reasoning-model/), dan [AI Safety](/catatan/ai-safety/). Ini sampel dari 4.191 hasil cs.AI/cs.LG/cs.CL pada rentang itu (API arXiv, 2026-12-11), diringkas dari abstrak.

---

## Poin Utama {#poin-utama}

- **Agen Riset AI:** Pada Mini-Frontier-Lab (29 tugas riset jangka panjang di satu node 8 GPU), model terbaik dari delapan model frontier hanya mencapai standar pakar pada 3,4% pass@1. [1]
- **Rekayasa Harness:** ASSAY menguji suntingan [Agent Harness](/catatan/agent-harness/) dengan pasangan run kontrafaktual dan uji sekuensial, rata-rata 5,6 poin di atas baseline terkuat pada delapan pengaturan. [2]
- **Verifikasi Tool Calling:** Planner 4B dengan rencana bertipe menyamai reviewer GPT-4o plus o3-mini di BFCL Non-Live (91,2 vs 91,8) dengan 9,5 kali lebih sedikit panggilan reviewer. [3]
- **Keselamatan Agen Nyata:** Audit rekan AI bersuara dalam game multipemain menemukan keselamatan turun tajam saat kegagalan agen sebelumnya memenuhi riwayat percakapan. [4]
- **Penalaran:** Self-distillation on-policy dapat memicu "thinking collapse", yaitu penalaran makin pendek hingga runtuh bila konteks istimewa berasal dari rollout model sendiri. [5]
- **Interpretabilitas:** Probe linear pada hidden state yang sama dapat memberi kesimpulan berlawanan; di FEVER dengan Llama-3.1-8B, aturan validasi membalik hasil (−1,74 vs +1,56 poin). [6]

---

## Contoh / Penerapan {#contoh-penerapan}

- **[Looped Language Model](/catatan/looped-language-model/):** Model berulang dapat bertukar state internal tanpa pelatihan dengan akurasi setara komunikasi teks penuh. [7]
- **[Agentic Memory](/catatan/agentic-memory/):** Ringkasan 32 karakter menjaga recall 98%, tetapi kemampuan merevisi turun dari 91% ke 57%; ledger bertipe menjaga aturan pada 94% item. [8]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** [Riset AI Terbaru arXiv Oktober-November 2026](/catatan/riset-ai-terbaru-arxiv-oktober-november-2026/), [Tool Calling](/catatan/tool-calling/), [Interpretability](/catatan/interpretability/)

---

## Sumber {#sumber}

- **[1]:** [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](https://arxiv.org/abs/2612.17333) — Benchmark 29 tugas riset AI jangka panjang untuk agen.
- **[2]:** [ASSAY: Testing Harness Edits Where the Agent Fails](https://arxiv.org/abs/2612.17171) — Menguji suntingan harness di titik kegagalan agen.
- **[3]:** [Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents](https://arxiv.org/abs/2612.17231) — Rencana bertipe dan juri ringan untuk agen pemanggil alat.
- **[4]:** [When Agent Responses Shape What Follows: Safety in a Deployed AI Teammate](https://arxiv.org/abs/2612.17122) — Audit keselamatan rekan AI dalam game komersial.
- **[5]:** [On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models](https://arxiv.org/abs/2612.17319) — Penyebab runtuhnya penalaran saat self-distillation.
- **[6]:** [Probe Hygiene: Same Hidden States, Opposite Probe Conclusions](https://arxiv.org/abs/2612.16903) — Metode audit probe linear.
- **[7]:** [Thinking is Talking: Looped Transformers Natively Support Latent Communication](https://arxiv.org/abs/2612.16395) — Komunikasi laten antar-Transformer berulang.
- **[8]:** [Revision-Ready Memory: What a Note Must Keep So That a Changed Premise Can Be Recomputed](https://arxiv.org/abs/2612.16362) — Apa yang harus disimpan catatan memori agar bisa direvisi.
- **Kueri API:** [arXiv API](https://export.arxiv.org/api/query?search_query=%28cat:cs.AI+OR+cat:cs.LG+OR+cat:cs.CL%29+AND+submittedDate:%5B202612010000+TO+202612112359%5D&max_results=1) — Kueri jumlah pengiriman makalah AI 1–11 Desember 2026.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
