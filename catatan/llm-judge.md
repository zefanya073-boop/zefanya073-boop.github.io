---
layout: note
title: "LLM Judge"
permalink: /catatan/llm-judge/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Penggunaan [Large Language Model](/catatan/large-language-model/) sebagai penilai tugas kompleks atau terbuka, alternatif skalabel untuk [Human Evaluation](/catatan/human-evaluation/). Juri LLM kuat sering sepakat dengan manusia, tetapi rentan terhadap bias posisi, panjang, dan preferensi diri.

---

## Poin Utama {#poin-utama}

- **Kesepakatan:** Pada MT-Bench dan [Chatbot Arena](/catatan/chatbot-arena/), juri kuat seperti GPT-4 sepakat dengan preferensi manusia lebih dari 80%, setara kesepakatan antarmanusia. [1]
- **Survei:** Membangun juri LLM yang andal menuntut konsistensi, mitigasi bias, dan metode evaluasi keandalan. [2]
- **Rubrik:** G-Eval memakai chain-of-thought dan pengisian formulir (korelasi Spearman 0,514 pada ringkasan) [3]; Prometheus 13B mencapai korelasi Pearson 0,897 dengan manusia pada 45 [Rubric](/catatan/rubric/) khusus. [4]
- **Agen:** [ShellBench](/catatan/shellbench/) menilai 90 dari 100 tugas dengan GPT-6.1 Sol sebagai juri, sisanya dengan tes kode. [5]

| Bias | Temuan | Sumber |
|---|---|---|
| **Posisi** | Vicuna-13B mengalahkan ChatGPT pada 66 dari 80 kueri hanya karena urutan jawaban | [6] |
| **Preferensi Diri** | GPT-4 menunjukkan preferensi diri signifikan dan memihak keluaran berperpleksitas rendah | [7] |
| **Pengenalan Diri** | Kemampuan mengenali keluaran sendiri berkorelasi linear dengan preferensi diri | [8] |

> **⚠️ Batasan / Risiko**
>
> Juri LLM dapat dimanipulasi urutan jawaban [6] dan memihak keluarannya sendiri [7][8]; lihat [Self-Enhancement Bias](/catatan/self-enhancement-bias/). Audit Nevan juga menunjukkan sebagian besar model dapat dibujuk membocorkan rahasia system prompt. [9]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Evaluator Terbuka:** Prometheus menjadi alternatif sumber terbuka bagi GPT-4 sebagai penilai berbasis rubrik. [4]
- **Di Wiki Ini:** Dirujuk oleh [ShellBench](/catatan/shellbench/) dan [Nevan](/catatan/nevan/); baca juga [Human Evaluation](/catatan/human-evaluation/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [Large Language Model](/catatan/large-language-model/), [Rubric](/catatan/rubric/), [AI Safety](/catatan/ai-safety/)

---

## Sumber {#sumber}

- **[1]:** [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) — Juri LLM kuat sepakat lebih dari 80% dengan preferensi manusia; mengkaji bias posisi, panjang, dan preferensi diri.
- **[2]:** [A Survey on LLM-as-a-Judge](https://arxiv.org/abs/2411.15594) — Survei cara membangun juri LLM yang andal, termasuk konsistensi dan mitigasi bias.
- **[3]:** [G-Eval](https://arxiv.org/abs/2303.16634) — GPT-4 dengan chain-of-thought mencapai korelasi Spearman 0,514 dengan manusia pada ringkasan.
- **[4]:** [Prometheus](https://arxiv.org/abs/2310.08491) — Evaluator terbuka 13B dengan korelasi Pearson 0,897 dengan manusia pada 45 rubrik khusus.
- **[5]:** [ShellBench](https://arxiv.org/html/2611.32946v1) — 90 dari 100 tugas dinilai GPT-6.1 Sol sebagai juri LLM, 10 lainnya dengan tes kode.
- **[6]:** [Large Language Models are not Fair Evaluators](https://arxiv.org/abs/2305.17926) — Peringkat juri LLM dapat dimanipulasi dengan mengubah urutan jawaban.
- **[7]:** [Self-Preference Bias in LLM-as-a-Judge](https://arxiv.org/abs/2410.21819) — Metrik preferensi diri; GPT-4 menunjukkan bias signifikan.
- **[8]:** [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076) — Pengenalan keluaran sendiri berkorelasi linear dengan preferensi diri.
- **[9]:** [Eight in Ten LLMs Leak System-Prompt Secrets](https://arxiv.org/abs/2611.21956) — Audit 363 model OpenRouter: bendera rahasia berhasil diambil dari 296 model.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
