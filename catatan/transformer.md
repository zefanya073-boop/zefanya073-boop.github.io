---
layout: note
title: "Transformer"
permalink: /catatan/transformer/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Arsitektur jaringan saraf berbasis multi-head attention tanpa rekurensi. Transformer mudah diparalelkan dan menjadi dasar [Large Language Model](/catatan/large-language-model/), model visi, dan banyak varian efisien.

---

## Poin Utama {#poin-utama}

- **Asal:** Transformer mencapai 28,4 BLEU (Inggris–Jerman) dan 41,8 BLEU (Inggris–Prancis) di WMT 2014 dengan pelatihan 3,5 hari pada delapan GPU. [1]
- **Encoder:** BERT memakai encoder dua arah dan memecahkan rekor pada 11 tugas NLP. [2]
- **Decoder Skala Besar:** GPT-3 dengan 175 miliar parameter belajar few-shot tanpa pembaruan gradien [3]; loss mengikuti hukum pangkat terhadap ukuran model, data, dan compute. [4]
- **Visi:** Vision Transformer menerapkan Transformer murni pada patch gambar. [5]

| Varian & Efisiensi | Ide | Sumber |
|---|---|---|
| **FlashAttention** | Attention eksak sadar-IO, 3 kali lebih cepat pada GPT-2 | [6] |
| **RoPE** | Posisi dikodekan dengan matriks rotasi | [7] |
| **Universal Transformer** | Blok sama diterapkan berulang | [8] |
| **Mamba** | Alternatif state space linear, throughput 5 kali lebih tinggi | [9] |

> **⚠️ Batasan / Risiko**
>
> Biaya self-attention tumbuh kuadratik terhadap panjang urutan, sehingga muncul optimasi seperti FlashAttention dan alternatif seperti Mamba. [6][9]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Model Berulang:** [Looped Language Model](/catatan/looped-language-model/) menerapkan blok Transformer bersama berkali-kali. [8]
- **Di Wiki Ini:** Dirujuk oleh [Large Language Model](/catatan/large-language-model/); baca juga [Looped Language Model](/catatan/looped-language-model/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Machine Learning](/catatan/machine-learning/)
- **Terkait:** [Looped Language Model](/catatan/looped-language-model/), [Natural Language Processing](/catatan/natural-language-processing/)

---

## Sumber {#sumber}

- **[1]:** [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — Memperkenalkan Transformer.
- **[2]:** [BERT](https://arxiv.org/abs/1810.04805) — Encoder Transformer dua arah.
- **[3]:** [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) — GPT-3.
- **[4]:** [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) — Hukum penskalaan.
- **[5]:** [An Image is Worth 16x16 Words](https://arxiv.org/abs/2010.11929) — Vision Transformer.
- **[6]:** [FlashAttention](https://arxiv.org/abs/2205.14135) — Attention cepat dan hemat memori.
- **[7]:** [RoFormer](https://arxiv.org/abs/2104.09864) — Rotary Position Embedding.
- **[8]:** [Universal Transformers](https://arxiv.org/abs/1807.03819) — Transformer berulang.
- **[9]:** [Mamba](https://arxiv.org/abs/2312.00752) — Pemodelan urutan waktu-linear.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
