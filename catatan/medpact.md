---
layout: note
title: "MedPACT"
permalink: /catatan/medpact/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> MedPACT adalah kerangka [Agentic Reinforcement Learning](/catatan/agentic-reinforcement-learning/) untuk [Medical Visual Question Answering](/catatan/medical-visual-question-answering/) yang mempelajari observasi selektif. Ia memberi kredit langsung dan prospektif pada tiap pemanggilan alat, dibangun di atas [GRPO](/catatan/grpo/).

---

## Poin Utama {#poin-utama}

- **Masalah:** Reward jawaban akhir tidak menunjukkan observasi mana yang mendukung jawaban atau memandu pemeriksaan berikutnya. [1]
- **Metode:** Kredit langsung (dukungan jawaban) dan prospektif (panduan langkah berikutnya) digabung dalam GRPO dan diberikan pada token [tool-call](/catatan/tool-calling/). [1]
- **Evaluasi:** Pada backbone 4B dan 8B di enam benchmark VQA medis, akurasi membaik dan biaya inferensi turun; abstrak tidak menyebut angka. [1]
- **Fondasi:** GRPO diperkenalkan bersama DeepSeekMath [2]; RL agentik berbeda dari RL LLM satu langkah karena berbentuk POMDP. [3]

| Konteks | Temuan | Sumber |
|---|---|---|
| **Kredit Agen** | GiGPO unggul lebih dari 12% di ALFWorld dan 9% di WebShop atas GRPO | [4] |
| **Survei VQA Medis** | Dataset, pendekatan, dan tantangan VQA medis | [5] |
| **Dataset Klinis** | PMC-VQA 227 ribu pasangan; PathVQA 32.799 pertanyaan; SLAKE dwibahasa | [6][7][8] |
| **Asisten Biomedis** | LLaVA-Med dilatih kurang dari 15 jam | [9] |

> **⚠️ Batasan / Risiko**
>
> Abstrak MedPACT tidak melaporkan angka akurasi atau penghematan biaya, sehingga besar perbaikannya perlu dicek di isi makalah. [1]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Pemeriksaan Citra Bertahap:** Agen memilih bagian gambar yang perlu diamati sebelum menjawab. [1]
- **Di Wiki Ini:** Baca juga [Medical Visual Question Answering](/catatan/medical-visual-question-answering/) dan [Credit Assignment](/catatan/credit-assignment/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reinforcement Learning](/catatan/reinforcement-learning/)
- **Terkait:** [Credit Assignment](/catatan/credit-assignment/), [Vision-Language Model](/catatan/vision-language-model/), [AI Agent](/catatan/ai-agent/)

---

## Sumber {#sumber}

- **[1]:** [Agentic Reinforcement Learning with Immediate and Prospective Credit Assignment for Medical Visual Reasoning](https://arxiv.org/abs/2611.33777) — MedPACT melatih observasi selektif dengan kredit langsung dan prospektif di atas GRPO.
- **[2]:** [DeepSeekMath (GRPO)](https://arxiv.org/abs/2402.03300) — Memperkenalkan GRPO dan pretraining lanjutan dengan 120 miliar token matematika.
- **[3]:** [The Landscape of Agentic Reinforcement Learning for LLMs: A Survey](https://arxiv.org/abs/2509.02547v5) — Survei lebih dari 500 karya yang membedakan RL agentik (POMDP) dari RL LLM satu langkah.
- **[4]:** [Group-in-Group Policy Optimization for LLM Agent Training](https://arxiv.org/abs/2505.10978) — GiGPO memberi kredit tingkat langkah, unggul lebih dari 12% di ALFWorld atas GRPO.
- **[5]:** [Medical Visual Question Answering: A Survey](https://arxiv.org/abs/2111.10056v3) — Survei dataset, metode, dan tantangan VQA medis.
- **[6]:** [PMC-VQA](https://arxiv.org/abs/2305.10415) — Dataset 227 ribu pasangan tanya-jawab atas 149 ribu gambar medis.
- **[7]:** [PathVQA](https://arxiv.org/abs/2003.10286) — 32.799 pertanyaan atas 4.998 gambar patologi.
- **[8]:** [SLAKE](https://arxiv.org/abs/2102.09542) — Dataset VQA medis dwibahasa berlabel semantik.
- **[9]:** [LLaVA-Med](https://arxiv.org/abs/2306.00890) — Asisten bahasa-visual biomedis yang dilatih dalam sehari.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
