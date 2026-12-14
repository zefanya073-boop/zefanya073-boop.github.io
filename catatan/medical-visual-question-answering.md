---
layout: note
title: "Medical Visual Question Answering"
permalink: /catatan/medical-visual-question-answering/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Tugas menjawab pertanyaan klinis berbahasa alami berdasarkan gambar medis, menggabungkan AI medis dengan visual question answering. Bidang ini bergerak dari klasifikasi pada dataset kecil menuju [Vision-Language Model](/catatan/vision-language-model/) generatif dan agen yang mengamati gambar secara selektif.

---

## Poin Utama {#poin-utama}

- **Lanskap:** Survei VQA medis memetakan dataset publik, pendekatan, dan tantangan terbuka bidang ini. [1]
- **Dataset:** SLAKE menyediakan VQA medis dwibahasa dengan label semantik dari dokter [2], PathVQA memuat 32.799 pertanyaan atas 4.998 gambar patologi [3], dan PMC-VQA berisi 227 ribu pasangan tanya-jawab atas 149 ribu gambar. [4]
- **Model Generatif:** LLaVA-Med dilatih kurang dari 15 jam di delapan A100 dari data figur-keterangan PubMed Central [5]; Med-PaLM M menangani 14 tugas MultiMedBench. [6]
- **Agen:** [MedPACT](/catatan/medpact/) melatih observasi selektif dengan [Agentic Reinforcement Learning](/catatan/agentic-reinforcement-learning/) pada backbone 4B dan 8B di enam benchmark. [7]

| Evaluasi | Temuan | Sumber |
|---|---|---|
| **Laporan Rontgen** | Klinisi lebih memilih laporan Med-PaLM M pada hingga 40,50% kasus | [6] |
| **Konsistensi Kasus** | Diagnosis GPT-6.1 Sol 89,6% tetapi kasus lengkap hanya 56,4% | [8] |

> **⚠️ Batasan / Risiko**
>
> Jawaban diagnosis yang benar belum tentu didukung detail citra yang benar: RadTrace menemukan selisih besar antara akurasi diagnosis dan akurasi kasus lengkap. [8]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Instruction Tuning Klinis:** PMC-VQA dipakai melatih MedVInT yang kemudian di-fine-tune pada VQA-RAD, SLAKE, dan ImageCLEF-2019. [4]
- **Di Wiki Ini:** Dirujuk oleh [MedPACT](/catatan/medpact/); baca juga [Artificial Intelligence](/catatan/artificial-intelligence/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Vision-Language Model](/catatan/vision-language-model/)
- **Terkait:** [MedPACT](/catatan/medpact/), [Artificial Intelligence](/catatan/artificial-intelligence/)

---

## Sumber {#sumber}

- **[1]:** [Medical Visual Question Answering: A Survey](https://arxiv.org/abs/2111.10056v3) — Survei dataset, pendekatan, dan tantangan VQA medis.
- **[2]:** [SLAKE](https://arxiv.org/abs/2102.09542) — Dataset VQA medis dwibahasa dengan label semantik dari dokter dan basis pengetahuan medis.
- **[3]:** [PathVQA: 30000+ Questions for Medical Visual Question Answering](https://arxiv.org/abs/2003.10286) — 32.799 pertanyaan terbuka atas 4.998 gambar patologi.
- **[4]:** [PMC-VQA: Visual Instruction Tuning for Medical Visual Question Answering](https://arxiv.org/abs/2305.10415) — Dataset 227 ribu pasangan tanya-jawab dan model MedVInT.
- **[5]:** [LLaVA-Med](https://arxiv.org/abs/2306.00890) — Asisten bahasa-visual biomedis yang dilatih dalam kurang dari 15 jam.
- **[6]:** [Towards Generalist Biomedical AI](https://arxiv.org/abs/2307.14334) — MultiMedBench 14 tugas dan model Med-PaLM M.
- **[7]:** [MedPACT](https://arxiv.org/abs/2611.33777) — RL agentik dengan kredit langsung dan prospektif untuk penalaran visual medis.
- **[8]:** [RadTrace: Probing Medical Visual Reasoning Across Space and Time](https://arxiv.org/abs/2612.14094) — Benchmark 1.000 kasus radiologi longitudinal yang menguji konsistensi diagnosis dan detail citra.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
