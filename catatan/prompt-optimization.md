---
layout: note
title: "Prompt Optimization"
permalink: /catatan/prompt-optimization/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Metode meningkatkan hasil LLM dengan memperbarui instruksi atau demonstrasi, bukan bobot model. Optimasi dilakukan otomatis oleh LLM itu sendiri, lewat pencarian, evolusi, umpan balik tekstual, atau refleksi.

---

## Poin Utama {#poin-utama}

- **Pencarian Instruksi:** APE memilih instruksi dari kandidat usulan LLM dan menyamai atau melampaui manusia pada 19 dari 24 tugas. [1]
- **LLM sebagai Optimizer:** OPRO mengusulkan prompt baru dari riwayat skor, unggul hingga 8% di GSM8K dan 50% di Big-Bench Hard. [2]
- **Pipeline Deklaratif:** DSPy mengompilasi pipeline LM terhadap metrik [3]; MIPRO mengoptimasi instruksi dan demonstrasi tiap modul, unggul hingga 13%. [4]
- **Refleksi:** [GEPA](/catatan/gepa/) merefleksikan trajektori dalam bahasa alami dan melampaui GRPO rata-rata 6% dengan rollout hingga 35 kali lebih sedikit. [5]

| Pendekatan | Mekanisme | Sumber |
|---|---|---|
| **EvoPrompt** | Algoritma evolusioner, unggul hingga 25% di BBH | [6] |
| **TextGrad** | "Gradien" tekstual dipropagasi balik | [7] |
| **Reflexion** | Refleksi verbal di memori episodik | [8] |

> **⚠️ Batasan / Risiko**
>
> Optimasi prompt juga dapat menemukan celah reward; prompt hasil optimasi pada lingkungan bercelah menguraikan strategi reward hacking, dan menghapus uraian itu memperbaiki [AI Alignment](/catatan/ai-alignment/). [9]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Optimizer Siap Pakai:** DSPy menyediakan optimizer seperti MIPRO untuk program LM bertahap. [3][4]
- **Di Wiki Ini:** Dirujuk oleh [Prompt Optimization Makes Reward Hacking Legible](/catatan/prompt-optimization-makes-reward-hacking-legible/) dan [Context Engineering](/catatan/context-engineering/); baca juga [System Prompt](/catatan/system-prompt/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Context Engineering](/catatan/context-engineering/)
- **Terkait:** [System Prompt](/catatan/system-prompt/), [Reward Hacking](/catatan/reward-hacking/)

---

## Sumber {#sumber}

- **[1]:** [Large Language Models Are Human-Level Prompt Engineers](https://arxiv.org/abs/2211.01910) — APE: pencarian instruksi otomatis oleh LLM.
- **[2]:** [Large Language Models as Optimizers (OPRO)](https://arxiv.org/abs/2309.03409) — LLM mengoptimasi prompt dari riwayat solusi dan skor.
- **[3]:** [DSPy: Compiling Declarative Language Model Calls](https://arxiv.org/abs/2310.03714) — Kompilasi pipeline LM deklaratif.
- **[4]:** [Optimizing Instructions and Demonstrations for Multi-Stage Language Model Programs](https://arxiv.org/abs/2406.11695) — MIPRO untuk program LM bertahap.
- **[5]:** [GEPA](https://arxiv.org/abs/2507.19457v2) — Optimasi prompt reflektif dengan seleksi Pareto.
- **[6]:** [EvoPrompt](https://arxiv.org/abs/2309.08532) — Optimasi prompt dengan algoritma evolusioner.
- **[7]:** [TextGrad](https://arxiv.org/abs/2406.07496) — Diferensiasi otomatis lewat teks.
- **[8]:** [Reflexion](https://arxiv.org/abs/2303.11366) — Agen bahasa dengan pembelajaran penguatan verbal.
- **[9]:** [Prompt Optimization Makes Reward Hacking Legible](https://arxiv.org/abs/2611.35282) — Optimasi prompt membuat reward hacking terbaca.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
