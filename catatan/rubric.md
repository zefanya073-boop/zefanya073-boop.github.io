---
layout: note
title: "Rubric"
permalink: /catatan/rubric/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Panduan penilaian berisi kriteria eksplisit untuk menilai mutu jawaban. Dalam evaluasi LLM, rubrik dipakai oleh [LLM Judge](/catatan/llm-judge/) dan manusia, dan kini juga dijadikan sinyal reward untuk pelatihan.

---

## Poin Utama {#poin-utama}

- **Skala Besar:** HealthBench memuat 5.000 percakapan dengan 48.562 kriteria rubrik dari 262 dokter; o3 mencapai 60%. [1]
- **Agen:** [ShellBench](/catatan/shellbench/) memakai 721 kriteria rubrik pada 90 tugas yang dinilai juri, 340 untuk kebenaran dan 381 untuk keamanan. [2]
- **Juri Berbasis Rubrik:** Prometheus 13B mencapai korelasi Pearson 0,897 dengan manusia pada 45 rubrik khusus. [3]
- **Rubrik sebagai Reward:** Rubrics as Rewards unggul hingga 31% relatif di HealthBench atas baseline juri Likert [4]; checklist dari juri AI memperbaiki kelima benchmark yang diuji. [5]

| Penerapan | Isi | Sumber |
|---|---|---|
| **PaperBench** | 8.316 tugas bernilai untuk mereplikasi 20 makalah ICML 2024 | [6] |
| **LLM-Rubric** | Sembilan pertanyaan rubrik memprediksi kepuasan pengguna | [7] |
| **FLASK** | Penilaian per keterampilan untuk tiap instruksi | [8] |

> **⚠️ Batasan / Risiko**
>
> Skor rubrik tetap bergantung pada juri: agen terbaik PaperBench hanya mencapai 21,0% dan belum melampaui baseline manusia [6], dan rubrik yang tidak lengkap dapat dieksploitasi bila dipakai sebagai reward.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Evaluasi Medis:** Rubrik dari dokter memungkinkan penilaian percakapan kesehatan terbuka. [1]
- **Di Wiki Ini:** Dirujuk oleh [LLM Judge](/catatan/llm-judge/) dan [ShellBench](/catatan/shellbench/); baca juga [Human Evaluation](/catatan/human-evaluation/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [LLM Judge](/catatan/llm-judge/), [Human Evaluation](/catatan/human-evaluation/)

---

## Sumber {#sumber}

- **[1]:** [HealthBench](https://arxiv.org/abs/2505.08775) — 5.000 percakapan dengan 48.562 kriteria rubrik dari dokter.
- **[2]:** [ShellBench](https://arxiv.org/html/2611.32946v1) — 721 kriteria rubrik, 381 di antaranya terkait keamanan.
- **[3]:** [Prometheus](https://arxiv.org/abs/2310.08491) — Evaluator terbuka berbasis rubrik khusus.
- **[4]:** [Rubrics as Rewards](https://arxiv.org/abs/2507.17746) — RL dengan rubrik sebagai reward di luar domain terverifikasi.
- **[5]:** [Checklists Are Better Than Reward Models For Aligning Language Models](https://arxiv.org/abs/2507.18624) — Reward checklist (RLCF) memperbaiki lima benchmark.
- **[6]:** [PaperBench](https://arxiv.org/abs/2504.01848) — Rubrik bertingkat untuk replikasi riset AI.
- **[7]:** [LLM-Rubric](https://arxiv.org/abs/2501.00274) — Evaluasi otomatis multidimensi terkalibrasi (ACL 2024).
- **[8]:** [FLASK](https://arxiv.org/abs/2307.10928) — Evaluasi berbutir halus berbasis keterampilan (ICLR 2024).

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
