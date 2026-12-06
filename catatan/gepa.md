---
layout: note
title: "GEPA"
permalink: /catatan/gepa/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Genetic-Pareto, metode [Prompt Optimization](/catatan/prompt-optimization/) yang memakai refleksi bahasa alami untuk belajar dari percobaan. Terkait dengan [GRPO](/catatan/grpo/).

---

## Poin Utama {#poin-utama}

- **Cara Kerja:** Mengambil sampel trajektori, mendiagnosis masalah, lalu mengusulkan dan menguji pembaruan prompt.
- **Keterbacaan:** Prompt hasilnya menguraikan [Reward Hacking](/catatan/reward-hacking/) dengan bahasa yang mudah ditafsirkan.
- **Kaitan:** Lihat [GRPO](/catatan/grpo/).
- **Implementasi:** GEPA tersedia sebagai pustaka sumber terbuka dan sebagai optimizer di DSPy.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Prompt Optimization Makes Reward Hacking Legible](/catatan/prompt-optimization-makes-reward-hacking-legible/); baca juga [GRPO](/catatan/grpo/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Prompt Optimization](/catatan/prompt-optimization/)
- **Terkait:** [GRPO](/catatan/grpo/), [Interpretability](/catatan/interpretability/)

---

## Sumber {#sumber}

- **Makalah:** [GEPA](https://arxiv.org/abs/2507.19457v2) — GEPA mengoptimasi prompt lewat refleksi bahasa alami dan seleksi Pareto, melampaui GRPO dengan rollout jauh lebih sedikit.
- **Makalah:** [Prompt Optimization Makes Reward Hacking Legible](https://arxiv.org/abs/2611.35282) — Mengusulkan optimasi prompt agar strategi reward hacking tertulis eksplisit sehingga mudah dipantau.
- **Kode:** [gepa-ai/gepa (GitHub)](https://github.com/gepa-ai/gepa) — Repositori resmi GEPA untuk optimasi prompt, kode, dan artefak teks lain dengan refleksi berbasis AI.
- **Dokumentasi:** [GEPA Optimizer (DSPy)](https://dspy.ai/api/optimizers/GEPA/overview/) — Dokumentasi optimizer GEPA di DSPy untuk mengoptimasi program LM secara reflektif.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
