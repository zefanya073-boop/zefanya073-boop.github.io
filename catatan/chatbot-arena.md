---
layout: note
title: "Chatbot Arena"
permalink: /catatan/chatbot-arena/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Platform terbuka untuk mengevaluasi LLM berdasarkan preferensi manusia melalui duel anonim berpasangan hasil crowdsourcing. Arena menjadi papan peringkat rujukan utama, sekaligus sumber data untuk [LLM Judge](/catatan/llm-judge/) dan benchmark turunan.

---

## Poin Utama {#poin-utama}

- **Metode:** Pengguna mengajukan pertanyaan ke dua model anonim acak lalu memilih jawaban terbaik; hasilnya diolah dengan rating gaya Elo seperti pada catur. [1][2]
- **Skala dan Validitas:** Saat makalahnya terbit, platform mengumpulkan lebih dari 240 ribu suara, dan pertanyaan crowdsourcing terbukti cukup beragam serta diskriminatif. [1]
- **Kaitan dengan LLM Judge:** Juri LLM kuat seperti GPT-4 dapat menyamai preferensi manusia terkendali maupun crowdsourcing, meski memiliki bias posisi, panjang jawaban, dan preferensi diri. [3]

| Turunan / Data | Isi | Sumber |
|---|---|---|
| **MT-Bench** | Set pertanyaan multi-giliran untuk menguji kesepakatan juri LLM | [3] |
| **LMSYS-Chat-1M** | Satu juta percakapan nyata dengan 25 LLM dari Arena dan demo Vicuna | [4] |
| **Arena-Hard** | Prompt menantang yang dikurasi otomatis dari data Arena lewat BenchBuilder | [5] |
| **AlpacaEval LC** | Regresi untuk mengendalikan bias panjang pada evaluator otomatis | [6] |

> **⚠️ Batasan / Risiko**
>
> "The Leaderboard Illusion" menemukan praktik pengujian privat yang tidak diungkap menguntungkan segelintir penyedia, misalnya 27 varian privat yang diuji Meta menjelang Llama-4, sehingga skor Arena dapat bias oleh pengungkapan selektif. [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Papan Peringkat Awal:** Rilis pertama Arena (April–Mei 2023) menempatkan vicuna-13b di peringkat teratas dengan Elo 1169. [2]
- **Benchmark Otomatis:** Data Arena dan WildChat dipakai BenchBuilder untuk membangun benchmark yang diperbarui terus tanpa manusia dalam loop. [5]
- **Di Wiki Ini:** Dirujuk oleh [LLM Judge](/catatan/llm-judge/); baca juga [Human Evaluation](/catatan/human-evaluation/) dan [MT-Bench](/catatan/mt-bench/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [Human Evaluation](/catatan/human-evaluation/), [MT-Bench](/catatan/mt-bench/), [LLM Judge](/catatan/llm-judge/)

---

## Sumber {#sumber}

- **[1]:** [Chatbot Arena](https://arxiv.org/abs/2403.04132v1) — Platform terbuka yang menilai LLM dari preferensi manusia melalui perbandingan berpasangan hasil crowdsourcing.
- **[2]:** [Chatbot Arena: Benchmarking LLMs in the Wild with Elo Ratings](https://lmsys.org/blog/2023-05-03-arena/) — Blog peluncuran Chatbot Arena dengan duel anonim acak dan peringkat Elo.
- **[3]:** [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) — Mengkaji LLM sebagai juri, termasuk biasnya, dan memperkenalkan MT-Bench serta data Chatbot Arena.
- **[4]:** [LMSYS-Chat-1M](https://arxiv.org/abs/2309.11998) — Dataset satu juta percakapan nyata dengan 25 LLM yang dikumpulkan dari demo Vicuna dan Chatbot Arena.
- **[5]:** [From Crowdsourced Data to High-Quality Benchmarks: Arena-Hard and BenchBuilder Pipeline](https://arxiv.org/abs/2406.11939) — Pipeline otomatis yang mengurasi prompt menantang dari data crowdsourcing seperti Chatbot Arena.
- **[6]:** [Length-Controlled AlpacaEval](https://arxiv.org/abs/2404.04475) — Pendekatan regresi sederhana untuk mengendalikan bias panjang keluaran pada evaluator otomatis berbasis LLM.
- **[7]:** [The Leaderboard Illusion](https://arxiv.org/abs/2504.20879) — Mengidentifikasi masalah sistematis pada Chatbot Arena, termasuk pengujian privat tak diungkap yang membiaskan skor.
- **[8]:** [Training a Helpful and Harmless Assistant with RLHF](https://arxiv.org/abs/2204.05862) — Menerapkan pemodelan preferensi dan RLHF untuk asisten yang membantu dan tidak berbahaya, dasar penilaian berbasis preferensi manusia.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
