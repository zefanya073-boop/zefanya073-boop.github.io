---
layout: note
title: "Out-Of-Distribution"
permalink: /catatan/out-of-distribution/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Data yang tidak mengikuti asumsi bahwa data latih dan uji berasal dari distribusi statistik yang sama. Terkait dengan [Distributional Shift](/catatan/distributional-shift/) dan [Machine Learning](/catatan/machine-learning/).

---

## Poin Utama {#poin-utama}

- **Asumsi:** Teknik ML umumnya menganggap data latih dan uji berdistribusi sama, tetapi asumsi ini sering dilanggar.
- **Evaluasi:** [BELT](/catatan/belt/) dan [MedPACT](/catatan/medpact/) dilaporkan mengevaluasi generalisasi OOD.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [MedPACT](/catatan/medpact/); baca juga [Machine Learning](/catatan/machine-learning/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Distributional Shift](/catatan/distributional-shift/)
- **Terkait:** [Machine Learning](/catatan/machine-learning/), [Benchmark](/catatan/benchmark/)

---

## Sumber {#sumber}

- **Ensiklopedia:** [Adversarial machine learning (Wikipedia)](https://en.wikipedia.org/wiki/Adversarial_machine_learning) — Ensiklopedia tentang serangan terhadap algoritma machine learning dan pertahanannya.
- **Makalah:** [Same Beliefs, Different Policies](https://arxiv.org/abs/2610.30450v2) — Memperlakukan kapan berhenti bernalar sebagai masalah metareasoning dan memisahkan prediksi hasil dari kebijakan berhenti.
- **Makalah:** [Agentic Reinforcement Learning with Immediate and Prospective Credit Assignment](https://arxiv.org/abs/2611.33777) — MedPACT melatih kebijakan observasi selektif untuk VQA medis dengan kredit langsung dan prospektif.
- **Makalah:** [Generalized Out-of-Distribution Detection: A Survey](https://arxiv.org/abs/2110.11334) — Survei kerangka umum deteksi OOD yang menyatukan deteksi anomali, kebaruan, open-set, dan outlier.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
