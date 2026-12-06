---
layout: note
title: "Benchmark"
permalink: /catatan/benchmark/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Uji terstandar yang dirancang untuk mengukur, mendiagnosis, dan membandingkan kinerja sistem AI—khususnya [Large Language Model](/catatan/large-language-model/) dan [AI Agent](/catatan/ai-agent/)—secara objektif pada ragam tugas. Evolusinya bergerak dari uji pengetahuan statis menuju evaluasi holistik multi-metrik, pemecahan masalah rekayasa nyata, hingga tolok ukur dinamis.

---

## Poin Utama {#poin-utama}

- **Evaluasi Multitugas & Holistik:** [MMLU](/catatan/mmlu/) menguji akurasi pengetahuan lintas 57 bidang, BIG-bench memetakan kemampuan baru seiring skala model, dan [HELM](/catatan/helm/) mengukur 7 metrik pada 16 skenario inti (termasuk akurasi, bias, dan efisiensi) demi transparansi.
- **Penalaran & Pemrograman:** *HumanEval* mengukur kebenaran fungsional sintesis program Python dari *docstring*, sedangkan *GSM8K* menyediakan 8,5 ribu soal cerita matematika sekolah dasar untuk menguji penalaran matematis multi-langkah.
- **Evaluasi Agen & Rekayasa Nyata:** *SWE-bench* menghimpun 2.294 masalah GitHub nyata, diperluas oleh [SWE-bench Pro](/catatan/swe-bench-pro/) (1.865 masalah tingkat perusahaan dari 41 repositori) dan [ShellBench](/catatan/shellbench/) (100 tugas harian) untuk menilai [Coding Agent](/catatan/coding-agent/) dan agen otonom.
- **Tolok Ukur Dinamis:** *Dynabench* memakai pembuatan dataset berbasis *human-and-model-in-the-loop* agar soal baru terus menantang model dan tidak cepat usang.

| Benchmark | Fokus Evaluasi | Skala / Karakteristik |
|---|---|---|
| [MMLU](/catatan/mmlu/) | Pengetahuan & pemahaman multitugas | 57 bidang, dari matematika dasar hingga hukum |
| HumanEval | Sintesis kode Python | Kebenaran fungsional program dari *docstring* |
| GSM8K | Penalaran matematika multi-langkah | 8,5 ribu soal cerita matematika sekolah dasar |
| SWE-bench / [SWE-bench Pro](/catatan/swe-bench-pro/) | Rekayasa perangkat lunak nyata | 2.294 isu GitHub / 1.865 masalah tingkat perusahaan |
| [HELM](/catatan/helm/) | Evaluasi holistik multi-metrik | 7 metrik pada 16 skenario inti (akurasi, bias, efisiensi) |

> **⚠️ Batasan / Risiko**
>
> Tolok ukur statis rentan terhadap kontaminasi data latih, saturasi skor yang cepat saat model makin besar, serta [Goodhart Law](/catatan/goodhart-law/) ketika optimasi skor benchmark menggantikan perbaikan kemampuan dunia nyata.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Diagnostik Penalaran & Kode:** *HumanEval* digunakan sejak evaluasi Codex (28,8% vs 0% GPT-3) dan *GSM8K* menjadi standar pembanding teknik seperti [Chain-of-Thought](/catatan/chain-of-thought/).
- **Evaluasi Agen:** [ShellBench](/catatan/shellbench/) membandingkan konfigurasi model dan harness pada tugas sehari-hari, sedangkan [SWE-bench Pro](/catatan/swe-bench-pro/) menilai ketangguhan agen pada repositori perusahaan.
- **Pembaruan Dataset Berkelanjutan:** Platform *Dynabench* melibatkan anotator manusia untuk menyusun contoh yang masih mengecoh model mutakhir.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** [LLM Judge](/catatan/llm-judge/), [ShellBench](/catatan/shellbench/), [Large Language Model](/catatan/large-language-model/), [Goodhart Law](/catatan/goodhart-law/)

---

## Sumber {#sumber}

- **[1]:** [Language model benchmark (Wikipedia)](https://en.wikipedia.org/wiki/Language_model_benchmark) — Ensiklopedia tentang uji standar untuk membandingkan kemampuan model bahasa dalam pemahaman, pembangkitan, dan penalaran.
- **[2]:** [Measuring Massive Multitask Language Understanding](https://arxiv.org/abs/2009.03300) — MMLU: uji akurasi multitugas pada 57 bidang, dari matematika dasar hingga hukum.
- **[3]:** [Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110) — HELM: evaluasi holistik model bahasa lintas skenario dan metrik demi transparansi.
- **[4]:** [ShellBench](https://arxiv.org/html/2611.32946v1) — ShellBench: 100 tugas harian dari lebih dari 10 juta permintaan pengguna untuk membandingkan konfigurasi model dan harness agen.
- **[5]:** [SWE-Bench Pro](https://arxiv.org/abs/2509.16941v2) — SWE-Bench Pro: 1.865 masalah perangkat lunak tingkat perusahaan dari 41 repositori aktif.
- **[6]:** [Evaluating Large Language Models Trained on Code](https://arxiv.org/abs/2107.03374) — Memperkenalkan Codex dan set evaluasi HumanEval untuk mengukur kebenaran fungsional sintesis program Python dari docstring.
- **[7]:** [Training Verifiers to Solve Math Word Problems](https://arxiv.org/abs/2110.14168) — Memperkenalkan GSM8K, dataset 8,5 ribu soal cerita matematika sekolah dasar untuk mendiagnosis penalaran matematis multi-langkah.
- **[8]:** [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770) — Kerangka evaluasi berisi 2.294 masalah rekayasa perangkat lunak yang diambil dari isu GitHub nyata.
- **[9]:** [Beyond the Imitation Game: Quantifying and extrapolating the capabilities of language models](https://arxiv.org/abs/2206.04615) — BIG-bench: tolok ukur kolaboratif untuk mengukur dan mengekstrapolasi kemampuan kuantitatif maupun kualitatif model bahasa seiring skala.
- **[10]:** [Dynabench: Rethinking Benchmarking in NLP](https://arxiv.org/abs/2104.14337) — Platform sumber terbuka untuk pembuatan dataset dan tolok ukur dinamis berbasis human-and-model-in-the-loop guna mengatasi saturasi benchmark statis.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
