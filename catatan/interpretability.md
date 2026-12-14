---
layout: note
title: "Interpretability"
permalink: /catatan/interpretability/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Upaya memahami alasan dan cara kerja internal sistem AI, dari atribusi fitur pada prediksi hingga rekayasa balik sirkuit jaringan saraf. Interpretabilitas mendukung [AI Safety](/catatan/ai-safety/) dan [Human Oversight](/catatan/human-oversight/).

---

## Poin Utama {#poin-utama}

- **Landasan:** Interpretabilitas perlu didefinisikan dan dievaluasi secara ketat, termasuk kapan ia benar-benar dibutuhkan. [1]
- **Atribusi Fitur:** LIME menjelaskan prediksi lewat model lokal yang dapat ditafsirkan, SHAP menyatukan enam metode atribusi aditif, dan Integrated Gradients berpijak pada aksioma. [2][3][4]
- **Mekanistik:** Perilaku identifikasi objek tak langsung di GPT-2 small dijelaskan oleh sirkuit 26 attention head dalam 7 kelas. [5]
- **Fitur Monosemantik:** Sparse autoencoder pada aktivasi model bahasa menemukan fitur yang lebih mudah ditafsirkan dan monosemantik. [6]

| Pendekatan | Contoh | Sumber |
|---|---|---|
| **Penjelasan Lokal** | LIME untuk teks dan gambar | [2] |
| **Nilai Shapley** | SHAP | [3] |
| **Analisis Sirkuit** | Sirkuit IOI di GPT-2 small | [5] |
| **Pengeditan Pengetahuan** | ROME menyunting asosiasi faktual di modul feed-forward lapisan tengah | [7] |
| **Prompt yang Terbaca** | Optimasi prompt menuliskan strategi reward hacking secara eksplisit | [8] |

> **⚠️ Batasan / Risiko**
>
> Tanpa definisi dan metode evaluasi yang ketat, klaim interpretabilitas sulit diuji [1]; penjelasan sirkuit pun perlu diukur kesetiaan, kelengkapan, dan minimalitasnya. [5]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Audit Model:** Atribusi fitur membantu menilai apakah prediksi model layak dipercaya. [2][4]
- **Di Wiki Ini:** Dirujuk oleh [Prompt Optimization Makes Reward Hacking Legible](/catatan/prompt-optimization-makes-reward-hacking-legible/); baca juga [Human Oversight](/catatan/human-oversight/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Safety](/catatan/ai-safety/)
- **Terkait:** [Human Oversight](/catatan/human-oversight/), [Chain-of-Thought](/catatan/chain-of-thought/)

---

## Sumber {#sumber}

- **[1]:** [Towards A Rigorous Science of Interpretable Machine Learning](https://arxiv.org/abs/1702.08608) — Makalah posisi yang mendefinisikan interpretabilitas dan mengusulkan taksonomi evaluasinya.
- **[2]:** ["Why Should I Trust You?": Explaining the Predictions of Any Classifier](https://arxiv.org/abs/1602.04938) — LIME menjelaskan prediksi klasifier apa pun dengan model lokal yang dapat ditafsirkan.
- **[3]:** [A Unified Approach to Interpreting Model Predictions](https://arxiv.org/abs/1705.07874) — SHAP menyatukan enam metode atribusi fitur aditif dengan solusi unik.
- **[4]:** [Axiomatic Attribution for Deep Networks](https://arxiv.org/abs/1703.01365) — Integrated Gradients berdasarkan aksioma Sensitivity dan Implementation Invariance.
- **[5]:** [Interpretability in the Wild](https://arxiv.org/abs/2211.00593) — Sirkuit 26 attention head untuk identifikasi objek tak langsung di GPT-2 small.
- **[6]:** [Sparse Autoencoders Find Highly Interpretable Features in Language Models](https://arxiv.org/abs/2309.08600) — Sparse autoencoder menemukan fitur model bahasa yang lebih monosemantik.
- **[7]:** [Locating and Editing Factual Associations in GPT](https://arxiv.org/abs/2202.05262) — Ingatan faktual dimediasi modul feed-forward lapisan tengah; ROME menyuntingnya dengan pembaruan rank-one.
- **[8]:** [Prompt Optimization Makes Reward Hacking Legible](https://arxiv.org/abs/2611.35282) — Prompt hasil optimasi menguraikan strategi reward hacking dalam bahasa yang dapat ditafsirkan.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
