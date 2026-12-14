---
layout: note
title: "MT-Bench"
permalink: /catatan/mt-bench/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kumpulan pertanyaan terbuka multi-giliran untuk menilai asisten chat dengan [LLM Judge](/catatan/llm-judge/) dan memeriksa kesepakatannya dengan manusia. MT-Bench kemudian diikuti benchmark otomatis yang lebih sulit dan lebih tahan bias.

---

## Poin Utama {#poin-utama}

- **Hasil:** Juri kuat seperti GPT-4 mencapai kesepakatan lebih dari 80% dengan preferensi manusia, setara antarmanusia. [1]
- **Bias:** Makalahnya memeriksa bias posisi, verbosity, dan [Self-Enhancement Bias](/catatan/self-enhancement-bias/) pada juri LLM. [1]
- **Kode & Data:** Paket llm_judge di FastChat berisi skrip jawaban model, penilaian GPT-4, serta 3,3 ribu anotasi manusia atas 80 pertanyaan MT-Bench. [2]
- **Platform Pendamping:** [Chatbot Arena](/catatan/chatbot-arena/) mengumpulkan lebih dari 240 ribu suara preferensi berpasangan. [3]

| Penerus / Varian | Temuan | Sumber |
|---|---|---|
| **MT-Bench-101** | 4.208 giliran dalam 1.388 dialog di 13 tugas | [4] |
| **Arena-Hard-Auto** | 500 prompt, pemisahan 3 kali MT-Bench, korelasi 98,6% dengan manusia | [5] |
| **WildBench** | 1.024 tugas dari log pengguna nyata | [6] |
| **AlpacaEval LC** | Kontrol panjang menaikkan korelasi dengan Arena dari 0,94 ke 0,98 | [7] |

> **⚠️ Batasan / Risiko**
>
> Juri LLM dapat dimanipulasi urutan jawaban [8] dan memihak jawaban panjang, sehingga AlpacaEval memerlukan kontrol panjang. [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Evaluasi Asisten Chat:** Skor MT-Bench dipakai membandingkan model obrolan secara murah. [1][2]
- **Di Wiki Ini:** Dirujuk oleh [LLM Judge](/catatan/llm-judge/); baca juga [Chatbot Arena](/catatan/chatbot-arena/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [LLM Judge](/catatan/llm-judge/), [Chatbot Arena](/catatan/chatbot-arena/)

---

## Sumber {#sumber}

- **[1]:** [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685) — Memperkenalkan MT-Bench dan mengkaji bias juri LLM.
- **[2]:** [FastChat llm_judge (GitHub)](https://github.com/lm-sys/FastChat/tree/main/fastchat/llm_judge) — Kode penilaian MT-Bench dan data kesepakatan 3,3 ribu anotasi manusia.
- **[3]:** [Chatbot Arena](https://arxiv.org/abs/2403.04132v1) — Platform preferensi manusia berpasangan dengan lebih dari 240 ribu suara.
- **[4]:** [MT-Bench-101](https://arxiv.org/abs/2402.14762) — Benchmark dialog multi-giliran berbutir halus untuk 21 LLM.
- **[5]:** [Arena-Hard and BenchBuilder Pipeline](https://arxiv.org/abs/2406.11939) — Arena-Hard-Auto: 500 prompt dengan korelasi 98,6% terhadap peringkat manusia.
- **[6]:** [WildBench](https://arxiv.org/abs/2406.04770) — 1.024 tugas dari lebih dari sejuta log percakapan nyata.
- **[7]:** [Length-Controlled AlpacaEval](https://arxiv.org/abs/2404.04475) — Kontrol panjang mengurangi bias evaluator otomatis.
- **[8]:** [Large Language Models are not Fair Evaluators](https://arxiv.org/abs/2305.17926) — Peringkat juri LLM dapat dimanipulasi dengan urutan jawaban.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
