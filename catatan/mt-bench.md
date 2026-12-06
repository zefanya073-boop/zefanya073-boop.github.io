---
layout: note
title: "MT-Bench"
permalink: /catatan/mt-bench/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kumpulan pertanyaan multi-giliran untuk memeriksa kesepakatan [LLM Judge](/catatan/llm-judge/) dengan manusia. Terkait dengan [Benchmark](/catatan/benchmark/).

---

## Poin Utama {#poin-utama}

- **Hasil:** GPT-4 mencapai kesepakatan lebih dari 80%, setara antarmanusia.
- **Bias:** Makalahnya memeriksa bias posisi, verbosity, dan [Self-Enhancement Bias](/catatan/self-enhancement-bias/).
- **Kaitan:** Lihat [LLM Judge](/catatan/llm-judge/).
- **Isi:** Terdiri atas 80 pertanyaan multi-giliran; kode dan data penilaiannya dirilis dalam repositori FastChat.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [LLM Judge](/catatan/llm-judge/); baca juga [Chatbot Arena](/catatan/chatbot-arena/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [LLM Judge](/catatan/llm-judge/), [Chatbot Arena](/catatan/chatbot-arena/)

---

## Sumber {#sumber}

- **Makalah:** [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685) — Mengkaji LLM sebagai juri, termasuk biasnya, dan memperkenalkan MT-Bench serta data Chatbot Arena.
- **Konteks:** [Chatbot Arena](https://arxiv.org/abs/2403.04132v1) — Platform terbuka yang menilai LLM dari preferensi manusia melalui perbandingan berpasangan hasil crowdsourcing.
- **Kode:** [FastChat llm_judge (GitHub)](https://github.com/lm-sys/FastChat/tree/main/fastchat/llm_judge) — Kode dan data penilaian MT-Bench berisi 80 pertanyaan multi-giliran di repositori FastChat.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
