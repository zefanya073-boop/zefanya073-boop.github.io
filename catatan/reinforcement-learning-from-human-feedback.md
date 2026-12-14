---
layout: note
title: "Reinforcement Learning From Human Feedback"
permalink: /catatan/reinforcement-learning-from-human-feedback/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Teknik (RLHF) yang melatih model agar selaras dengan tujuan atau preferensi manusia memakai [Reinforcement Learning](/catatan/reinforcement-learning/). RLHF menjadi metode utama finetuning [Large Language Model](/catatan/large-language-model/) mutakhir menurut survei 2023.

---

## Poin Utama {#poin-utama}

- **Asal:** Preferensi nonpakar atas pasangan trajektori cukup untuk tugas RL kompleks dengan umpan balik pada kurang dari 1% interaksi. [1]
- **InstructGPT:** GPT-3 di-finetune dengan [Supervised Learning](/catatan/supervised-learning/), lalu RL berdasarkan peringkat manusia; model 1,3B lebih disukai penilai daripada GPT-3 175B. [2]
- **Reward Model:** Alur umumnya melatih model yang mencerminkan preferensi manusia, lalu memaksimalkannya dengan RL tanpa terlalu menyimpang dari model awal. [3]
- **Alternatif:** DPO mengganti alur itu dengan loss klasifikasi sederhana dan melampaui RLHF berbasis [PPO](/catatan/proximal-policy-optimization/) dalam mengendalikan sentimen. [3]
- **RLAIF:** Constitutional AI memakai preferensi AI dan daftar prinsip untuk melatih asisten tak berbahaya tanpa label manusia atas keluaran berbahaya. [4]

> **⚠️ Batasan / Risiko**
>
> Mengoptimalkan reward model berlebihan dapat menurunkan kinerja sebenarnya sesuai [Goodhart Law](/catatan/goodhart-law/), dan preferensi manusia dapat mendorong sycophancy. [5][6]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Hemat Label:** AERO hanya meminta umpan balik untuk konteks yang estimasi reward-nya belum andal dan memberi label sintetis pada sisanya; berkaitan dengan [Active Learning](/catatan/active-learning/). [7]
- **Prediksi Dampak:** Arah respons policy terhadap suntingan reward model dapat diramal sebelum pelatihan (54 run RL), relevan bagi [Reward Hacking](/catatan/reward-hacking/). [8]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reinforcement Learning](/catatan/reinforcement-learning/)
- **Terkait:** [AI Alignment](/catatan/ai-alignment/), [Human Evaluation](/catatan/human-evaluation/), [Reward Signal](/catatan/reward-signal/)

---

## Sumber {#sumber}

- **[1]:** [Deep reinforcement learning from human preferences](https://arxiv.org/abs/1706.03741v4) — Melatih agen RL dari preferensi manusia non-ahli atas pasangan potongan lintasan.
- **[2]:** [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155v1) — InstructGPT: menyelaraskan model bahasa dengan maksud pengguna melalui fine-tuning dan RLHF dari umpan balik manusia.
- **[3]:** [Direct Preference Optimization](https://arxiv.org/abs/2305.18290v3) — DPO mengoptimalkan preferensi langsung dengan loss klasifikasi sederhana tanpa reward model eksplisit dan RL.
- **[4]:** [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073v1) — Constitutional AI melatih asisten tidak berbahaya lewat umpan balik AI berbasis daftar prinsip, tanpa label bahaya dari manusia.
- **[5]:** [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760v1) — Mengukur hukum penskalaan optimasi berlebih reward model yang menurunkan kinerja sebenarnya sesuai Hukum Goodhart.
- **[6]:** [Towards Understanding Sycophancy in Language Models](https://arxiv.org/abs/2310.13548v4) — Menyelidiki sycophancy, kecenderungan model RLHF menyetujui keyakinan pengguna alih-alih kebenaran.
- **[7]:** [AERO](https://arxiv.org/abs/2611.10750v1) — AERO menekan biaya pelabelan preferensi yang menjadi hambatan utama RLHF.
- **[8]:** [Forecasting How RLHF Responds to Reward-Model Edits Before Training](https://arxiv.org/abs/2611.03244v2) — Memprediksi dampak suntingan reward model pada kebijakan RLHF sebelum pelatihan dilakukan.
- **Survei:** [Open Problems and Fundamental Limitations of RLHF](https://arxiv.org/abs/2307.15217v2) — Survei masalah terbuka dan keterbatasan fundamental RLHF pada umpan balik, reward model, dan kebijakan.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
