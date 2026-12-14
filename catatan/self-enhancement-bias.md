---
layout: note
title: "Self-Enhancement Bias"
permalink: /catatan/self-enhancement-bias/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kecenderungan [LLM Judge](/catatan/llm-judge/) mengunggulkan jawaban buatannya sendiri. Bias ini diteliti bersama bias posisi dan verbosity, dan memengaruhi keandalan evaluasi otomatis.

---

## Poin Utama {#poin-utama}

- **Identifikasi:** Kajian LLM-as-a-Judge mencatat bias posisi, verbosity, dan self-enhancement, meski juri kuat seperti GPT-4 tetap mencapai lebih dari 80% kesepakatan dengan manusia. [1]
- **Mekanisme:** GPT-4 dan Llama 2 dapat mengenali keluarannya sendiri, dan kemampuan mengenali berkorelasi linear dengan preferensi diri. [2]
- **Pengukuran:** Metrik kuantitatif menunjukkan GPT-4 bias signifikan, dan evaluator LLM lebih menyukai keluaran ber-perplexity rendah daripada manusia. [3]
- **Mitigasi:** Panel juri kecil dari keluarga model berbeda mengungguli satu juri besar dengan biaya lebih dari 7 kali lebih murah. [4]

| Bias Juri Terkait | Temuan | Sumber |
|---|---|---|
| **Posisi** | Urutan kandidat dapat memanipulasi peringkat | [5] |
| **Juri Terlatih** | JudgeLM sepakat lebih dari 90% dengan juri guru | [6] |
| **Survei** | Konsistensi dan mitigasi bias juri LLM | [7] |
| **Rubrik** | Prometheus menilai berdasarkan rubrik khusus | [8] |

> **⚠️ Batasan / Risiko**
>
> Memakai model yang sama sebagai kandidat dan juri dapat menggelembungkan skor; gunakan juri dari keluarga berbeda dan validasi dengan [Human Evaluation](/catatan/human-evaluation/). [2][4]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Evaluasi Benchmark:** Saat menilai kandidat di [MT-Bench](/catatan/mt-bench/), hindari juri dari keluarga model yang sama. [1][4]
- **Di Wiki Ini:** Dirujuk oleh [LLM Judge](/catatan/llm-judge/); baca juga [Human Evaluation](/catatan/human-evaluation/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [LLM Judge](/catatan/llm-judge/)
- **Terkait:** [Human Evaluation](/catatan/human-evaluation/), [MT-Bench](/catatan/mt-bench/)

---

## Sumber {#sumber}

- **[1]:** [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) — Bias juri LLM dan MT-Bench.
- **[2]:** [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076) — Pengenalan diri dan preferensi diri.
- **[3]:** [Self-Preference Bias in LLM-as-a-Judge](https://arxiv.org/abs/2410.21819) — Metrik kuantitatif bias preferensi diri.
- **[4]:** [Replacing Judges with Juries](https://arxiv.org/abs/2404.18796v2) — Panel juri beragam (PoLL).
- **[5]:** [Large Language Models are not Fair Evaluators](https://arxiv.org/abs/2305.17926) — Bias posisi juri LLM.
- **[6]:** [JudgeLM](https://arxiv.org/abs/2310.17631) — Juri LLM hasil fine-tuning.
- **[7]:** [A Survey on LLM-as-a-Judge](https://arxiv.org/abs/2411.15594) — Survei keandalan juri LLM.
- **[8]:** [Prometheus](https://arxiv.org/abs/2310.08491) — Evaluator terbuka berbasis rubrik.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
