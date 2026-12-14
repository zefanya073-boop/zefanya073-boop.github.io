---
layout: note
title: "Natural Language Processing"
permalink: /catatan/natural-language-processing/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Bidang yang membuat komputer memproses dan menghasilkan bahasa alami, irisan linguistik komputasional dan [Computer Science](/catatan/computer-science/). NLP berkembang dari vektor kata dan model rekuren menuju [Transformer](/catatan/transformer/) dan [Large Language Model](/catatan/large-language-model/).

---

## Poin Utama {#poin-utama}

- **Buku Teks:** Draf edisi ketiga Jurafsky dan Martin kini menempatkan LLM di bab-bab awal dan menambah bab interpretabilitas. [1]
- **Representasi Kata:** Word2vec (CBOW dan skip-gram) mempelajari vektor kata dari korpus 1,6 miliar kata dalam kurang dari sehari. [2]
- **Seq2seq & Atensi:** Encoder-decoder LSTM mencapai 34,8 BLEU pada WMT'14 Inggris-Prancis [3]; penyelarasan lunak menghilangkan hambatan vektor berpanjang tetap. [4]
- **Transformer:** Arsitektur berbasis atensi saja mencapai 28,4 BLEU Inggris-Jerman dan 41,8 BLEU Inggris-Prancis. [5]

| Tonggak | Kontribusi | Sumber |
|---|---|---|
| **GLUE** | Benchmark multitugas pemahaman bahasa | [6] |
| **BERT** | Pra-latih dua arah; GLUE 80,5% | [7] |
| **T5** | Semua tugas teks sebagai teks-ke-teks | [8] |
| **GPT-3** | 175 miliar parameter, kuat secara few-shot | [9] |

> **⚠️ Batasan / Risiko**
>
> Teks GPT-3 sulit dibedakan manusia dari tulisan manusia [9], sehingga NLP modern juga membawa risiko penyalahgunaan dan [Hallucination](/catatan/hallucination/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Terjemahan Mesin:** Seq2seq, atensi, dan Transformer awalnya diuji pada terjemahan WMT. [3][4][5]
- **Di Wiki Ini:** Dirujuk oleh [Large Language Model](/catatan/large-language-model/); baca juga [Summarization](/catatan/summarization/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** [Summarization](/catatan/summarization/), [Chatbot](/catatan/chatbot/)

---

## Sumber {#sumber}

- **[1]:** [Speech and Language Processing (Jurafsky & Martin)](https://web.stanford.edu/~jurafsky/slp3/) — Draf edisi ketiga buku teks NLP, versi 19 Agustus 2026.
- **[2]:** [Efficient Estimation of Word Representations in Vector Space](https://arxiv.org/abs/1301.3781) — Arsitektur CBOW dan skip-gram untuk vektor kata.
- **[3]:** [Sequence to Sequence Learning with Neural Networks](https://arxiv.org/abs/1409.3215) — Encoder-decoder LSTM dengan 34,8 BLEU pada WMT'14 Inggris-Prancis.
- **[4]:** [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473) — Mekanisme atensi untuk terjemahan mesin saraf.
- **[5]:** [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — Memperkenalkan Transformer berbasis atensi saja.
- **[6]:** [GLUE](https://arxiv.org/abs/1804.07461) — Benchmark multitugas dan platform analisis pemahaman bahasa (ICLR 2019).
- **[7]:** [BERT](https://arxiv.org/abs/1810.04805) — Pra-latih Transformer dua arah untuk pemahaman bahasa.
- **[8]:** [Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer](https://arxiv.org/abs/1910.10683) — T5: kerangka teks-ke-teks terpadu.
- **[9]:** [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) — GPT-3 dengan 175 miliar parameter.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
