---
layout: note
title: "Supervised Learning"
permalink: /catatan/supervised-learning/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Paradigma [Machine Learning](/catatan/machine-learning/) yang mempelajari pemetaan masukan ke keluaran dari contoh berlabel. Supervised learning mencakup klasifikasi dan regresi, dan menjadi dasar banyak kemajuan deep learning.

---

## Poin Utama {#poin-utama}

- **Ragam Metode:** Panduan scikit-learn mencakup 17 keluarga metode, dari model linear hingga jaringan saraf. [1]
- **Kedalaman:** Jaringan konvolusi 16–19 lapis menjuarai ImageNet 2014 [2]; ResNet hingga 152 lapis mencapai galat top-5 3,57%. [3]
- **Data Tabular:** XGBoost menskalakan tree boosting hingga miliaran contoh. [4]
- **Generalisasi:** CNN besar dapat menghafal label acak, sehingga penjelasan generalisasi tradisional tidak cukup. [5]

| Teknik Pelatihan | Temuan | Sumber |
|---|---|---|
| **Dropout** | Menghilangkan acak separuh detektor fitur tiap contoh | [6] |
| **Batch Normalization** | Akurasi sama dengan 14 kali lebih sedikit langkah | [7] |
| **Adam** | Optimizer stokastik dengan momen adaptif | [8] |

> **⚠️ Batasan / Risiko**
>
> Membutuhkan data berlabel yang mahal, dan model dapat menghafal label salah tanpa tanda kegagalan yang jelas. [5]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Klasifikasi Gambar:** Kompetisi ImageNet mendorong arsitektur supervised yang makin dalam. [2][3]
- **Di Wiki Ini:** Dirujuk oleh [Reinforcement Learning](/catatan/reinforcement-learning/); baca juga [Unsupervised Learning](/catatan/unsupervised-learning/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Machine Learning](/catatan/machine-learning/)
- **Terkait:** [Unsupervised Learning](/catatan/unsupervised-learning/), [Few-Shot Learning](/catatan/few-shot-learning/)

---

## Sumber {#sumber}

- **[1]:** [Supervised learning (scikit-learn User Guide)](https://scikit-learn.org/stable/supervised_learning.html) — Panduan metode supervised scikit-learn.
- **[2]:** [Very Deep Convolutional Networks for Large-Scale Image Recognition](https://arxiv.org/abs/1409.1556) — VGG.
- **[3]:** [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385) — ResNet.
- **[4]:** [XGBoost](https://arxiv.org/abs/1603.02754) — Sistem tree boosting skalabel.
- **[5]:** [Understanding deep learning requires rethinking generalization](https://arxiv.org/abs/1611.03530) — Menghafal label acak.
- **[6]:** [Improving neural networks by preventing co-adaptation of feature detectors](https://arxiv.org/abs/1207.0580) — Dropout.
- **[7]:** [Batch Normalization](https://arxiv.org/abs/1502.03167) — Normalisasi batch.
- **[8]:** [Adam: A Method for Stochastic Optimization](https://arxiv.org/abs/1412.6980) — Optimizer Adam.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
