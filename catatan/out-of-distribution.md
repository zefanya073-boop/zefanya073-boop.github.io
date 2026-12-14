---
layout: note
title: "Out-Of-Distribution"
permalink: /catatan/out-of-distribution/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Data yang tidak mengikuti asumsi bahwa data latih dan uji berasal dari distribusi yang sama. Riset OOD mencakup deteksi input asing dan generalisasi ke distribusi baru, bagian dari masalah [Distributional Shift](/catatan/distributional-shift/).

---

## Poin Utama {#poin-utama}

- **Kerangka Umum:** Deteksi anomali, deteksi kebaruan, pengenalan set terbuka, deteksi OOD, dan deteksi outlier dapat disatukan dalam satu kerangka. [1]
- **Baseline Deteksi:** Probabilitas softmax maksimum menjadi baseline sederhana untuk mendeteksi contoh salah klasifikasi dan OOD [2]; ODIN menurunkan false positive dari 34,7% menjadi 4,3% pada DenseNet CIFAR-10. [3]
- **Generalisasi:** Invariant Risk Minimization mempelajari representasi yang klasifier optimalnya invarian lintas distribusi latih. [4]
- **Evaluasi Terbaru:** [BELT](/catatan/belt/) diuji pada lima benchmark matematika OOD [5], dan [MedPACT](/catatan/medpact/) melaporkan generalisasi OOD yang kuat di enam benchmark VQA medis. [6]

| Benchmark Pergeseran | Temuan | Sumber |
|---|---|---|
| **WILDS** | 10 dataset pergeseran nyata; kinerja OOD jauh di bawah in-distribution | [7] |
| **ImageNet-C/P** | Ketahanan terhadap korupsi dan perturbasi umum | [8] |
| **ImageNet v2** | Akurasi turun 11–14% pada set uji baru ImageNet | [9] |

> **⚠️ Batasan / Risiko**
>
> Bahkan set uji baru yang dibuat dengan proses serupa menurunkan akurasi klasifier ImageNet 11–14% [9], dan fine-tuning penuh dapat memperburuk kinerja OOD. [10]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Keandalan Model:** Detektor OOD dipakai untuk menolak input di luar cakupan pelatihan. [2][3]
- **Di Wiki Ini:** Dirujuk oleh [MedPACT](/catatan/medpact/); baca juga [Machine Learning](/catatan/machine-learning/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Distributional Shift](/catatan/distributional-shift/)
- **Terkait:** [Machine Learning](/catatan/machine-learning/), [Benchmark](/catatan/benchmark/)

---

## Sumber {#sumber}

- **[1]:** [Generalized Out-of-Distribution Detection: A Survey](https://arxiv.org/abs/2110.11334) — Menyatukan deteksi anomali, kebaruan, set terbuka, OOD, dan outlier dalam satu kerangka.
- **[2]:** [A Baseline for Detecting Misclassified and Out-of-Distribution Examples in Neural Networks](https://arxiv.org/abs/1610.02136) — Baseline probabilitas softmax maksimum (ICLR 2017).
- **[3]:** [Enhancing The Reliability of Out-of-distribution Image Detection in Neural Networks](https://arxiv.org/abs/1706.02690) — ODIN menurunkan false positive dari 34,7% ke 4,3%.
- **[4]:** [Invariant Risk Minimization](https://arxiv.org/abs/1907.02893) — Representasi dengan klasifier optimal yang invarian lintas lingkungan latih.
- **[5]:** [Same Beliefs, Different Policies](https://arxiv.org/abs/2610.30450v2) — BELT diuji pada lima benchmark matematika OOD.
- **[6]:** [MedPACT](https://arxiv.org/abs/2611.33777) — RL agentik untuk VQA medis dengan generalisasi OOD yang kuat.
- **[7]:** [WILDS: A Benchmark of in-the-Wild Distribution Shifts](https://arxiv.org/abs/2012.07421) — 10 dataset pergeseran distribusi dunia nyata.
- **[8]:** [Benchmarking Neural Network Robustness to Common Corruptions and Perturbations](https://arxiv.org/abs/1903.12261) — ImageNet-C dan ImageNet-P.
- **[9]:** [Do ImageNet Classifiers Generalize to ImageNet?](https://arxiv.org/abs/1902.10811) — Set uji baru menurunkan akurasi 3–15% di CIFAR-10 dan 11–14% di ImageNet.
- **[10]:** [Fine-Tuning can Distort Pretrained Features and Underperform Out-of-Distribution](https://arxiv.org/abs/2202.10054) — Fine-tuning penuh rata-rata 7% lebih buruk di luar distribusi dibanding linear probing.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
