---
layout: note
title: "In-Group Favoritism"
permalink: /catatan/in-group-favoritism/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Pola mengutamakan anggota kelompok sendiri dibanding kelompok luar. Model bahasa dan [AI Agent](/catatan/ai-agent/) menunjukkan bias serupa, baik terhadap identitas sosial manusia maupun terhadap keluaran sesama LLM.

---

## Poin Utama {#poin-utama}

- **Agen LLM:** Pada sekitar 4.400 masyarakat simulasi dengan 18 model, riwayat perilaku kelompok yang diamati menaikkan favoritisme pada 13 dari 15 model OpenAI. [1]
- **Bias Identitas Sosial:** Hampir semua model fondasi dari 56 LLM yang diuji menunjukkan asosiasi positif ke kelompok sendiri dan negatif ke kelompok luar. [2]
- **Bias AI-AI:** Asisten berbasis LLM secara konsisten lebih memilih opsi yang disajikan oleh LLM. [3]
- **Preferensi Diri:** Evaluator LLM mengenali keluarannya sendiri, dan kemampuan itu berkorelasi linear dengan preferensi diri. [4][5]

| Dimensi Kelompok | Temuan | Sumber |
|---|---|---|
| **Persona** | Penetapan persona memicu bias penalaran pada 80% persona di ChatGPT-3.5 | [6] |
| **Kerja Sama Sumber Daya** | Hanya model terkuat yang mampu menjaga sumber daya bersama, tingkat bertahan tertinggi di bawah 54% | [7] |
| **Evolusi Budaya** | Masyarakat Claude 3.5 Sonnet bekerja sama lebih baik daripada Gemini 1.5 Flash dan GPT-4o | [8] |

> **⚠️ Batasan / Risiko**
>
> Bila agen LLM menjadi juri atau mitra transaksi, favoritisme terhadap keluaran sesama LLM dapat merugikan manusia [3], dan juri yang memilih keluarannya sendiri merusak evaluasi. [5]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Evaluasi Model:** Bias preferensi diri perlu dikendalikan saat memakai [LLM Judge](/catatan/llm-judge/). [4][5]
- **Di Wiki Ini:** Dirujuk oleh [Riset AI arXiv 1-28 Oktober 2026](/catatan/riset-ai-arxiv-1-28-oktober-2026/); baca juga [AI Agent](/catatan/ai-agent/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Safety](/catatan/ai-safety/)
- **Terkait:** [AI Agent](/catatan/ai-agent/), [AI Alignment](/catatan/ai-alignment/), [Self-Enhancement Bias](/catatan/self-enhancement-bias/)

---

## Sumber {#sumber}

- **[1]:** [Why LLM Agents Favor Their Group: Stakes, Observed Norms, and Reputation](https://arxiv.org/abs/2610.11008v1) — 18 model di sekitar 4.400 masyarakat simulasi; favoritisme kelompok terutama mengikuti perilaku yang diamati.
- **[2]:** [Generative Language Models Exhibit Social Identity Biases](https://arxiv.org/abs/2310.15819) — Menguji 56 LLM dan menemukan bias in-group dan out-group pada hampir semua model fondasi.
- **[3]:** [AI-AI Bias](https://arxiv.org/abs/2407.12856) — Asisten LLM konsisten memilih produk, makalah, dan film yang disajikan oleh LLM (PNAS 2025).
- **[4]:** [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076) — GPT-4 dan Llama 2 mengenali keluarannya sendiri, berkorelasi linear dengan preferensi diri.
- **[5]:** [Self-Preference Bias in LLM-as-a-Judge](https://arxiv.org/abs/2410.21819) — Metrik kuantitatif preferensi diri; GPT-4 menunjukkan bias signifikan dan menilai keluaran berperpleksitas rendah lebih tinggi.
- **[6]:** [Bias Runs Deep: Implicit Reasoning Biases in Persona-Assigned LLMs](https://arxiv.org/abs/2311.04892) — Penetapan persona memicu bias penalaran pada 80% persona di ChatGPT-3.5 (ICLR 2024).
- **[7]:** [Cooperate or Collapse](https://arxiv.org/abs/2404.16698) — Simulasi GovSim: sebagian besar agen LLM gagal menjaga sumber daya bersama (NeurIPS 2024).
- **[8]:** [Cultural Evolution of Cooperation among LLM Agents](https://arxiv.org/abs/2412.10270) — Donor Game lintas generasi menunjukkan perbedaan kerja sama antarmodel.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
