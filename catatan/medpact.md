---
layout: note
title: "MedPACT"
permalink: /catatan/medpact/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> MedPACT adalah kerangka [Agentic Reinforcement Learning](/catatan/agentic-reinforcement-learning/) untuk [Medical Visual Question Answering](/catatan/medical-visual-question-answering/) yang mempelajari observasi selektif.

---

## Poin Utama {#poin-utama}

- **Masalah:** Reward jawaban akhir tidak menunjukkan observasi mana yang mendukung jawaban atau memandu pemeriksaan berikutnya.
- **Metode:** Kredit langsung (dukungan jawaban) dan prospektif (panduan langkah berikutnya) digabung dalam [GRPO](/catatan/grpo/) dan diberikan pada token [tool-call](/catatan/tool-calling/).
- **Estimator:** Tindakan berikutnya dari observasi asli dan alternatif padanan dibandingkan dalam riwayat yang sama; estimasi kredit hanya dilakukan saat pelatihan.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Evaluasi:** Pada backbone 4B dan 8B di enam [benchmark](/catatan/benchmark/), akurasi membaik, generalisasi [Out-Of-Distribution](/catatan/out-of-distribution/) kuat, dan biaya inferensi jauh lebih rendah (angka tidak disebut di abstrak).
- **Fondasi Algoritma:** Memanfaatkan pembaruan kebijakan [GRPO](/catatan/grpo/) dalam paradigma [Agentic Reinforcement Learning](/catatan/agentic-reinforcement-learning/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reinforcement Learning](/catatan/reinforcement-learning/)
- **Terkait:** [Credit Assignment](/catatan/credit-assignment/), [Vision-Language Model](/catatan/vision-language-model/), [AI Agent](/catatan/ai-agent/)

---

## Sumber {#sumber}

- **Makalah:** [Agentic Reinforcement Learning with Immediate and Prospective Credit Assignment for Medical Visual Reasoning](https://arxiv.org/abs/2611.33777) — MedPACT melatih kebijakan observasi selektif untuk VQA medis dengan kredit langsung dan prospektif.
- **Konteks:** [Medical Visual Question Answering: A Survey](https://arxiv.org/abs/2111.10056v3) — Survei VQA medis: dataset, metode, dan tantangan menjawab pertanyaan klinis atas citra medis.
- **Algoritma:** [DeepSeekMath (GRPO)](https://arxiv.org/abs/2402.03300) — DeepSeekMath memperkenalkan GRPO dan pretraining lanjutan dengan 120 miliar token matematika.
- **Survei:** [The Landscape of Agentic Reinforcement Learning for LLMs: A Survey](https://arxiv.org/abs/2509.02547v5) — Survei yang membedakan RL agentik dari RL LLM satu langkah dengan merumuskan LLM sebagai agen pengambil keputusan dalam MDP.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
