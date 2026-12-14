---
layout: note
title: "GEPA"
permalink: /catatan/gepa/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Genetic-Pareto, metode [Prompt Optimization](/catatan/prompt-optimization/) yang memakai refleksi bahasa alami atas trajektori untuk memperbaiki prompt dan menggabungkan pelajaran dari frontier Pareto. GEPA dilaporkan melampaui [GRPO](/catatan/grpo/) dengan jumlah rollout jauh lebih sedikit.

---

## Poin Utama {#poin-utama}

- **Cara Kerja:** GEPA mengambil sampel trajektori, merefleksikannya dalam bahasa alami untuk mendiagnosis masalah, lalu mengusulkan, menguji, dan menggabungkan pembaruan prompt dari frontier Pareto. [1]
- **Hasil:** Rata-rata 6% (hingga 20%) lebih baik daripada GRPO dengan rollout hingga 35 kali lebih sedikit, dan lebih dari 10% di atas MIPROv2. [1]
- **Keterbacaan:** Diterapkan pada lingkungan RL dengan reward yang dapat dieksploitasi, prompt hasil GEPA menguraikan strategi [Reward Hacking](/catatan/reward-hacking/) dalam bahasa yang dapat ditafsirkan. [2]
- **Akar Teknik:** GEPA melanjutkan garis optimasi prompt otomatis: pencarian instruksi oleh LLM, LLM sebagai optimizer, algoritma evolusioner, dan "gradien" tekstual. [3][4][5][6]

| Pendahulu | Gagasan | Sumber |
|---|---|---|
| **APE** | LLM mengusulkan dan menyeleksi kandidat instruksi | [3] |
| **OPRO** | LLM membuat solusi baru dari riwayat solusi dan skornya | [4] |
| **EvoPrompt** | Menggabungkan LLM dengan algoritma evolusioner | [5] |
| **TextGrad** | Umpan balik teks dipropagasi balik ke komponen sistem | [6] |
| **DSPy / MIPRO** | Kompilasi pipeline LM dan optimasi instruksi + demonstrasi | [7][8] |
| **Reflexion** | Agen belajar dari refleksi verbal tanpa memperbarui bobot | [9] |

> **⚠️ Batasan / Risiko**
>
> Optimasi prompt juga dapat menemukan celah reward; menghapus deskripsi perilaku yang tidak diinginkan dari prompt saat uji memperbaiki alignment sambil mempertahankan kinerja. [2]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Pengganti RL Ringan:** Bila rollout mahal, GEPA menjadi alternatif hemat sampel terhadap GRPO yang diperkenalkan bersama DeepSeekMath. [1][10]
- **Pemantauan Reward Hacking:** Prompt yang terbaca memudahkan audit strategi eksploitasi. [2]
- **Di Wiki Ini:** Dirujuk oleh [Prompt Optimization Makes Reward Hacking Legible](/catatan/prompt-optimization-makes-reward-hacking-legible/); baca juga [GRPO](/catatan/grpo/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Prompt Optimization](/catatan/prompt-optimization/)
- **Terkait:** [GRPO](/catatan/grpo/), [Interpretability](/catatan/interpretability/), [Reward Hacking](/catatan/reward-hacking/)

---

## Sumber {#sumber}

- **[1]:** [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457v2) — GEPA mengoptimasi prompt lewat refleksi bahasa alami dan frontier Pareto, melampaui GRPO rata-rata 6% dengan rollout hingga 35 kali lebih sedikit.
- **[2]:** [Prompt Optimization Makes Reward Hacking Legible](https://arxiv.org/abs/2611.35282) — Menerapkan GEPA pada lingkungan RL dengan reward yang dapat dieksploitasi sehingga strategi reward hacking tertulis eksplisit di prompt.
- **[3]:** [Large Language Models Are Human-Level Prompt Engineers](https://arxiv.org/abs/2211.01910) — APE mencari instruksi dari kandidat usulan LLM dan menyamai atau melampaui instruksi manusia pada 19 dari 24 tugas.
- **[4]:** [Large Language Models as Optimizers](https://arxiv.org/abs/2309.03409) — OPRO memakai LLM untuk mengoptimasi prompt secara iteratif, unggul hingga 8% di GSM8K dan hingga 50% di Big-Bench Hard atas prompt manusia.
- **[5]:** [EvoPrompt](https://arxiv.org/abs/2309.08532) — Menghubungkan LLM dengan algoritma evolusioner untuk optimasi prompt diskret, unggul hingga 25% di BBH pada 31 dataset.
- **[6]:** [TextGrad: Automatic "Differentiation" via Text](https://arxiv.org/abs/2406.07496) — Memropagasi balik umpan balik tekstual LLM, menaikkan akurasi GPT-4o di Google-Proof QA dari 51% ke 55%.
- **[7]:** [DSPy](https://arxiv.org/abs/2310.03714) — Model pemrograman yang mengompilasi pipeline LM deklaratif dan mengoptimasinya terhadap sebuah metrik.
- **[8]:** [Optimizing Instructions and Demonstrations for Multi-Stage Language Model Programs](https://arxiv.org/abs/2406.11695) — MIPRO mengoptimasi instruksi dan demonstrasi modul program LM tanpa label per modul, unggul hingga 13% akurasi.
- **[9]:** [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) — Agen bahasa belajar lewat refleksi verbal di memori episodik dan mencapai 91% pass@1 di HumanEval.
- **[10]:** [DeepSeekMath](https://arxiv.org/abs/2402.03300) — Model matematika 7B yang mencapai 51,7% di MATH dan memperkenalkan algoritma GRPO.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
