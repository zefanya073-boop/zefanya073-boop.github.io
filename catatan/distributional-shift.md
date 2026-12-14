---
layout: note
title: "Distributional Shift"
permalink: /catatan/distributional-shift/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Keadaan ketika distribusi data saat penerapan berbeda dari data pelatihan [Machine Learning](/catatan/machine-learning/), yang dapat menurunkan akurasi secara substansial. Ketahanan terhadap pergeseran ini termasuk salah satu masalah konkret dalam [AI Safety](/catatan/ai-safety/).

---

## Poin Utama {#poin-utama}

- **Masalah Keselamatan:** Ketahanan terhadap pergeseran distribusi adalah salah satu dari lima masalah riset praktis tentang kecelakaan pada sistem ML. [1]
- **Pergeseran Alami:** WILDS mengumpulkan 10 dataset dengan pergeseran nyata, misalnya antar rumah sakit, kamera jebakan satwa, serta waktu dan lokasi citra satelit; pelatihan standar menghasilkan kinerja OOD jauh di bawah kinerja in-distribution. [2]
- **Pergeseran Halus Pun Berdampak:** Test set baru yang mengikuti prosedur pembuatan asli menurunkan akurasi 3–15% pada CIFAR-10 dan 11–14% pada ImageNet. [3]
- **Ketidakpastian Ikut Rusak:** Estimasi ketidakpastian prediktif perlu diuji di bawah pergeseran dataset karena kalibrasinya menentukan kapan keluaran model dapat dipercaya. [4]

| Pendekatan | Ide Inti | Sumber |
|---|---|---|
| **Deteksi OOD** | Probabilitas softmax maksimum lebih rendah pada contoh salah klasifikasi dan OOD | [5] |
| **Ketahanan Korupsi** | ImageNet-C dan ImageNet-P mengukur ketahanan terhadap korupsi dan perturbasi umum | [6] |
| **Adaptasi Domain** | Fitur yang tidak dapat membedakan domain sumber dan target (DANN) | [7] |
| **Group DRO** | Meminimalkan loss kelompok terburuk dengan regularisasi kuat | [8] |
| **IRM** | Representasi dengan pengklasifikasi optimal yang sama di semua distribusi latih | [9] |

> **⚠️ Batasan / Risiko**
>
> Celah kinerja OOD di WILDS tetap ada bahkan pada model yang dilatih dengan metode khusus pergeseran distribusi. [2]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Medis:** Identifikasi tumor yang dilatih di satu rumah sakit dapat menurun saat diterapkan di rumah sakit lain. [2]
- **Korelasi Palsu:** Jaringan overparameterized akurat rata-rata tetapi gagal pada kelompok atipikal karena mempelajari korelasi palsu. [8]
- **Fine-Tuning:** Fine-tuning penuh dapat mendistorsi fitur pralatih dan berkinerja lebih buruk di luar distribusi dibanding linear probing. [10]
- **Di Wiki Ini:** Dirujuk oleh [AI Safety](/catatan/ai-safety/); baca juga [Out-Of-Distribution](/catatan/out-of-distribution/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Machine Learning](/catatan/machine-learning/)
- **Terkait:** [Out-Of-Distribution](/catatan/out-of-distribution/), [AI Safety](/catatan/ai-safety/)

---

## Sumber {#sumber}

- **[1]:** [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565) — Mengidentifikasi lima masalah riset praktis tentang kecelakaan pada sistem ML, termasuk ketahanan terhadap pergeseran distribusi.
- **[2]:** [WILDS: A Benchmark of in-the-Wild Distribution Shifts](https://arxiv.org/abs/2012.07421) — WILDS: benchmark 10 dataset dengan pergeseran distribusi alami, seperti antar rumah sakit dan lokasi.
- **[3]:** [Do ImageNet Classifiers Generalize to ImageNet?](https://arxiv.org/abs/1902.10811) — Membangun test set baru CIFAR-10 dan ImageNet dan menemukan penurunan akurasi 3–15% serta 11–14%.
- **[4]:** [Can You Trust Your Model's Uncertainty?](https://arxiv.org/abs/1906.02530) — Perbandingan empiris skala besar metode ketidakpastian prediktif di bawah pergeseran dataset.
- **[5]:** [A Baseline for Detecting Misclassified and Out-of-Distribution Examples in Neural Networks](https://arxiv.org/abs/1610.02136) — Baseline deteksi contoh salah klasifikasi dan OOD berbasis probabilitas softmax maksimum.
- **[6]:** [Benchmarking Neural Network Robustness to Common Corruptions and Perturbations](https://arxiv.org/abs/1903.12261) — Memperkenalkan ImageNet-C dan ImageNet-P untuk mengukur ketahanan pengklasifikasi citra.
- **[7]:** [Domain-Adversarial Training of Neural Networks](https://arxiv.org/abs/1505.07818) — Adaptasi domain dengan mempelajari fitur yang diskriminatif untuk tugas tetapi tidak membedakan domain.
- **[8]:** [Distributionally Robust Neural Networks for Group Shifts](https://arxiv.org/abs/1911.08731) — Menunjukkan group DRO memerlukan regularisasi kuat untuk meningkatkan akurasi kelompok terburuk.
- **[9]:** [Invariant Risk Minimization](https://arxiv.org/abs/1907.02893) — Paradigma pembelajaran korelasi invarian lintas distribusi latih untuk generalisasi di luar distribusi.
- **[10]:** [Fine-Tuning can Distort Pretrained Features and Underperform Out-of-Distribution](https://arxiv.org/abs/2202.10054) — Menunjukkan fine-tuning penuh rata-rata 2% lebih akurat di dalam distribusi tetapi 7% lebih buruk di luar distribusi dibanding linear probing.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
