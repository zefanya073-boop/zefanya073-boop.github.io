---
layout: note
title: "Human Evaluation"
permalink: /catatan/human-evaluation/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Penilaian keluaran model berdasarkan penilaian atau preferensi manusia, menjadi acuan bagi [Benchmark](/catatan/benchmark/) dan data pelatihan RLHF. Karena mahal dan tidak selalu andal, ia makin sering didampingi [LLM Judge](/catatan/llm-judge/).

---

## Poin Utama {#poin-utama}

- **Platform:** [Chatbot Arena](/catatan/chatbot-arena/) menilai LLM dari perbandingan berpasangan hasil kerumunan pengguna, dengan lebih dari 240 ribu suara. [1]
- **Data Pelatihan:** Peringkat keluaran oleh pelabel manusia menjadi dasar reward model InstructGPT; model 1,3B lebih disukai daripada GPT-3 175B. [2]
- **Umpan Balik Ringkasan:** Reward model dari perbandingan manusia menghasilkan ringkasan yang mengungguli ringkasan referensi manusia. [3]
- **Tidak Selalu Emas:** Evaluator awam tanpa pelatihan hanya menebak acak saat membedakan teks GPT-3 dan teks manusia. [4]

| Alternatif Otomatis | Temuan | Sumber |
|---|---|---|
| **LLM-as-a-Judge** | Juri LLM kuat sepakat lebih dari 80% dengan manusia | [5] |
| **G-Eval** | GPT-4 dengan chain-of-thought berkorelasi Spearman 0,514 dengan manusia pada ringkasan | [6] |
| **AlpacaFarm** | Umpan balik simulasi LLM sekitar 50 kali lebih murah daripada pekerja kerumunan | [7] |

> **⚠️ Batasan / Risiko**
>
> Evaluator LLM dapat dimanipulasi oleh urutan jawaban: Vicuna-13B mengalahkan ChatGPT pada 66 dari 80 kueri saat ChatGPT menjadi juri [8], sehingga penilaian manusia tetap diperlukan sebagai pembanding.

---

## Contoh / Penerapan {#contoh-penerapan}

- **RLHF:** Preferensi manusia dikumpulkan untuk melatih reward model. [2][3]
- **Di Wiki Ini:** Dirujuk oleh [LLM Judge](/catatan/llm-judge/); baca juga [Human Oversight](/catatan/human-oversight/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [LLM Judge](/catatan/llm-judge/), [Human Oversight](/catatan/human-oversight/), [Chatbot Arena](/catatan/chatbot-arena/)

---

## Sumber {#sumber}

- **[1]:** [Chatbot Arena](https://arxiv.org/abs/2403.04132v1) — Platform terbuka yang menilai LLM dari preferensi manusia berpasangan, dengan lebih dari 240 ribu suara.
- **[2]:** [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155) — InstructGPT 1,3B hasil RLHF lebih disukai manusia daripada GPT-3 175B.
- **[3]:** [Learning to summarize from human feedback](https://arxiv.org/abs/2009.01325) — Reward model dari perbandingan manusia dipakai untuk melatih peringkas dengan RL.
- **[4]:** [All That's 'Human' Is Not Gold](https://arxiv.org/abs/2107.00061) — Evaluator awam membedakan teks GPT-3 dan manusia setara tebakan acak; pelatihan hanya menaikkan akurasi hingga 55%.
- **[5]:** [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685) — Juri LLM kuat mencapai kesepakatan di atas 80% dengan preferensi manusia; memperkenalkan MT-Bench.
- **[6]:** [G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment](https://arxiv.org/abs/2303.16634) — GPT-4 dengan chain-of-thought mencapai korelasi Spearman 0,514 dengan manusia pada ringkasan.
- **[7]:** [AlpacaFarm](https://arxiv.org/abs/2305.14387) — Kerangka simulasi umpan balik manusia dengan LLM yang sekitar 50 kali lebih murah daripada pekerja kerumunan.
- **[8]:** [Large Language Models are not Fair Evaluators](https://arxiv.org/abs/2305.17926) — Peringkat juri LLM dapat dimanipulasi dengan mengubah urutan jawaban.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
