---
layout: note
title: "Active Learning"
permalink: /catatan/active-learning/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Cabang [Machine Learning](/catatan/machine-learning/) ketika model secara interaktif memilih titik data mana yang perlu dilabeli oleh pakar (*oracle*), agar kinerja maksimal tercapai dengan label sesedikit mungkin. Pendekatan ini memperluas [Supervised Learning](/catatan/supervised-learning/) untuk kondisi anggaran anotasi terbatas.

---

## Poin Utama {#poin-utama}

- **Strategi Kueri Klasik:** Memilih sampel paling tidak pasti, yang paling diperdebatkan komite model, atau yang diperkirakan paling mengubah model. [2]
- **Tantangan Deep Learning:** Deep learning butuh banyak data dan jarang merepresentasikan ketidakpastian model, sehingga banyak heuristik klasik kurang efektif pada CNN dalam mode batch. [1][4][5]

| Strategi | Ide Inti | Contoh Metode |
|---|---|---|
| **Ketidakpastian Bayesian** | Memilih sampel yang memaksimalkan informasi tentang parameter model | BALD [3], Deep Bayesian AL [4] |
| **Representativitas** | Memilih subset yang mewakili geometri seluruh data (*core-set*) | Core-Set [5] |
| **Hibrida** | Menyeimbangkan ketidakpastian dan keragaman dalam satu batch | BADGE [6] |
| **Prediksi Loss** | Modul kecil memprediksi loss sampel tak berlabel | Learning Loss [7] |
| **Adversarial** | VAE dan diskriminator membedakan data berlabel dan tak berlabel | VAAL [8] |

> **⚠️ Batasan / Risiko**
>
> Hasil metode deep active learning sensitif terhadap pengaturan eksperimen seperti ukuran batch dan jumlah epoch, sehingga perbandingan yang adil memerlukan toolkit terstandar. [9]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Klasifikasi Citra:** Deep Bayesian AL memakai CNN Bayesian untuk active learning pada data citra berdimensi tinggi. [4]
- **Tugas Visi Beragam:** Learning Loss dan VAAL bersifat agnostik tugas; VAAL diuji pada klasifikasi citra dan segmentasi semantik. [7][8]
- **Preferensi:** BALD diperluas ke pembelajaran preferensi dengan merumuskannya sebagai masalah klasifikasi. [3]
- **Di Wiki Ini:** Dirujuk oleh [Phasonaut](/catatan/phasonaut/) dan [Autonomous Experiment](/catatan/autonomous-experiment/); baca juga [Human In The Loop](/catatan/human-in-the-loop/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Machine Learning](/catatan/machine-learning/)
- **Terkait:** [Supervised Learning](/catatan/supervised-learning/), [Human In The Loop](/catatan/human-in-the-loop/), [Autonomous Experiment](/catatan/autonomous-experiment/)

---

## Sumber {#sumber}

- **[1]:** [A Survey of Deep Active Learning](https://arxiv.org/abs/2009.00236v2) — Survei metode deep active learning untuk memaksimalkan kinerja model dengan jumlah sampel berlabel seminimal mungkin.
- **[2]:** [Active Learning Literature Survey (Settles)](https://web.archive.org/web/20261130100900/https://burrsettles.com/pub/settles.activelearning.pdf) — Laporan survei klasik tentang skenario dan strategi kueri dalam literatur active learning.
- **[3]:** [Bayesian Active Learning for Classification and Preference Learning](https://arxiv.org/abs/1112.5745) — Menyatakan perolehan informasi dalam entropi prediktif (BALD) untuk klasifikasi Gaussian Process dan pembelajaran preferensi.
- **[4]:** [Deep Bayesian Active Learning with Image Data](https://arxiv.org/abs/1703.02910) — Menggabungkan deep learning Bayesian ke kerangka active learning untuk data citra berdimensi tinggi.
- **[5]:** [Active Learning for Convolutional Neural Networks: A Core-Set Approach](https://arxiv.org/abs/1708.00489) — Merumuskan active learning sebagai pemilihan core-set setelah menemukan banyak heuristik lama tidak efektif untuk CNN dalam mode batch.
- **[6]:** [Deep Batch Active Learning by Diverse, Uncertain Gradient Lower Bounds](https://arxiv.org/abs/1906.03671) — BADGE memilih batch titik yang beragam dan bermagnitudo tinggi dalam ruang gradien untuk menyeimbangkan ketidakpastian dan keragaman.
- **[7]:** [Learning Loss for Active Learning](https://arxiv.org/abs/1905.03677) — Menambahkan modul prediksi loss pada jaringan target untuk memilih data yang kemungkinan salah diprediksi.
- **[8]:** [Variational Adversarial Active Learning](https://arxiv.org/abs/1904.00370) — Active learning berbasis pool yang mempelajari mekanisme sampling secara adversarial dengan VAE dan diskriminator.
- **[9]:** [A Comparative Survey of Deep Active Learning](https://arxiv.org/abs/2203.13450) — Membangun toolkit DeepAL+ yang mengimplementasikan ulang 19 metode untuk perbandingan adil dan menganalisis faktor yang memengaruhi kinerja.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
