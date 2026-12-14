---
layout: note
title: "Riset AI arXiv 1-28 Oktober 2026"
permalink: /catatan/riset-ai-arxiv-1-28-oktober-2026/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Delapan makalah [arXiv](/catatan/arxiv/) tentang [AI Agent](/catatan/ai-agent/), [Reasoning Model](/catatan/reasoning-model/), dan [AI Safety](/catatan/ai-safety/), dua dari tiap pekan. Ini sampel dari 11.910 hasil cs.AI/cs.LG/cs.CL (API arXiv, 2026-12-01), diambil dari hari terakhir tiap pekan (7, 14, 21, 28 Oktober) dan diringkas dari abstrak.

---

## Poin Utama {#poin-utama}

- **Favoritisme Agen:** [In-Group Favoritism](/catatan/in-group-favoritism/) pada agen LLM terutama mengikuti perilaku kelompok yang diamati, bukan label kelompok; rekam jejak individu dapat mengalahkannya. [1]
- **Keamanan LoopLM:** Pada [Looped Language Model](/catatan/looped-language-model/), keberhasilan [Jailbreak](/catatan/jailbreak/) dapat naik di kedalaman inferensi lebih besar; [SafeBridge](/catatan/safebridge/) menguranginya secara substansial. [2]
- **Context Engineering:** Semantic Layer, Multi-Agent Orchestration, dan Memory Compaction hanya menaikkan akurasi bila cocok dengan perilaku agen; pada agen tipe investigator justru dapat merugikan. [3]
- **Skill Agen Kesehatan:** CausalEvo mencapai 60,00%, dibanding 55,83% (SkillOpt) dan 51,67% (tanpa skill) pada 120 kasus uji. [4]
- **Penghentian Dini:** BELT memangkas token 41% (Qwen3-1.7B) dan 51% (OLMo-3-7B-Think) tanpa kehilangan akurasi, rata-rata lima benchmark matematika OOD. [5]
- **Probing dan Steering:** Pada Llama-3.1-8B-Instruct, logistic regression unggul untuk mendeteksi dan difference-of-means unggul untuk mengarahkan perilaku deception dan high-stakes, tetapi pola ini berbalik pada sycophancy. [6]
- **Generalisasi Komposisional:** Mengubah distribusi data latih menutup Compositionality Gap pada Transformer mirip GPT-2 dalam penalaran dua langkah terkontrol. [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **[Audio-Visual Question Answering](/catatan/audio-visual-question-answering/):** Agen dua alat setara atau lebih akurat daripada agen beralat khusus, dengan biaya [inferensi](/catatan/inference/) turun sekitar 70%. [8]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** [Riset AI Terbaru arXiv Oktober-November 2026](/catatan/riset-ai-terbaru-arxiv-oktober-november-2026/), [Large Language Model](/catatan/large-language-model/), [AI Safety](/catatan/ai-safety/)

---

## Sumber {#sumber}

- **[1]:** [Why LLM Agents Favor Their Group: Stakes, Observed Norms, and Reputation](https://arxiv.org/abs/2610.11008v1) — Eksperimen sosial pada agen LLM yang menunjukkan favoritisme kelompok dipicu oleh perilaku teramati rekan kelompok, bukan label semata.
- **[2]:** [Safe at One Loop, Risky at Another: Aligning Safety Across Recurrent Depths in Looped Language Models](https://arxiv.org/abs/2610.10625v2) — Pengujian konsistensi keamanan di berbagai kedalaman komputasi berulang pada Looped Language Models.
- **[3]:** [Same Context, Different Agents: A Behavioral Study of Semantic Layers, Multi-Agent Orchestration and Memory Compaction in Data Agents](https://arxiv.org/abs/2610.20959v2) — Studi perilaku teknik rekayasa konteks (lapisan semantik, orkestrasi multi-agen, pemadatan memori) pada agen data lintas sumber heterogen.
- **[4]:** [CausalEvo: Causal Skill Self-Evolution for Health LLM Agents](https://arxiv.org/abs/2610.21016v1) — Metode evolusi keterampilan kausal bagi agen LLM kesehatan untuk memilih aturan teks yang layak dipertahankan dari umpan balik.
- **[5]:** [Same Beliefs, Different Policies: Learning Reusable Representations for Early Stopping in LLM Reasoning](https://arxiv.org/abs/2610.30450v2) — Metode BELT yang mempelajari representasi terpakai ulang untuk menghentikan penalaran LLM lebih dini sesuai anggaran token.
- **[6]:** [Probing and Steering for Safety-Relevant Behaviours in Large Language Models](https://arxiv.org/abs/2610.30363v1) — Eksplorasi desain probe aktivasi untuk mendeteksi sekaligus mengarahkan perilaku terkait keamanan pada LLM.
- **[7]:** [Implicit Reasoning in Transformers: Bridging the Compositionality Gap in GPT-2-like Models](https://arxiv.org/abs/2610.39016v1) — Investigasi kesenjangan generalisasi komposisional dua-hop pada model Transformer kecil yang dilatih dari awal.
- **[8]:** [Efficient Agentic Audio-Visual Question Answering through Toolset Pruning and Modality Consolidation](https://arxiv.org/abs/2610.38960v2) — Pemangkasan perangkat alat agen AVQA yang menyamai akurasi agen beralat khusus dengan biaya inferensi jauh lebih rendah.
- **Kueri API:** [arXiv API](https://export.arxiv.org/api/query?search_query=%28cat:cs.AI+OR+cat:cs.LG+OR+cat:cs.CL%29+AND+submittedDate:%5B202610010000+TO+202610282359%5D&max_results=1) — Kueri API arXiv untuk mengambil jumlah pengiriman makalah AI periode 1–28 Oktober 2026.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
