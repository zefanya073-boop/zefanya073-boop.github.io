---
layout: note
title: "Transformer"
permalink: /catatan/transformer/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Keluarga arsitektur jaringan saraf berbasis multi-head attention. Terkait dengan [Machine Learning](/catatan/machine-learning/) dan [Looped Language Model](/catatan/looped-language-model/).

---

## Poin Utama {#poin-utama}

- **Token:** Masukan diubah menjadi token, lalu vektor melalui lapisan embedding.
- **Keunggulan:** Lebih mudah diparalelkan daripada recurrence dan menjadi dasar [Large Language Model](/catatan/large-language-model/).
- **Kaitan:** Lihat [Looped Language Model](/catatan/looped-language-model/).
- **Varian Encoder:** BERT memakai encoder transformer dua arah yang dilatih dengan masked language modeling.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Large Language Model](/catatan/large-language-model/); baca juga [Looped Language Model](/catatan/looped-language-model/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Machine Learning](/catatan/machine-learning/)
- **Terkait:** [Looped Language Model](/catatan/looped-language-model/), [Natural Language Processing](/catatan/natural-language-processing/)

---

## Sumber {#sumber}

- **Makalah:** [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — Memperkenalkan Transformer, arsitektur berbasis attention tanpa rekurensi atau konvolusi.
- **Ensiklopedia:** [Transformer (deep learning) (Wikipedia)](https://en.wikipedia.org/wiki/Transformer_%28deep_learning%29) — Ensiklopedia tentang keluarga arsitektur Transformer berbasis multi-head attention atas token.
- **Makalah:** [BERT: Pre-training of Deep Bidirectional Transformers](https://arxiv.org/abs/1810.04805) — BERT melakukan pretraining representasi dua arah dalam dengan masked language modeling.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
