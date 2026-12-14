---
layout: note
title: "Proximal Policy Optimization"
permalink: /catatan/proximal-policy-optimization/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Algoritma [Reinforcement Learning](/catatan/reinforcement-learning/) berjenis policy gradient yang membatasi besar pembaruan kebijakan agar pelatihan stabil. PPO menjadi algoritma standar RLHF untuk model bahasa sebelum varian seperti [GRPO](/catatan/grpo/) muncul.

---

## Poin Utama {#poin-utama}

- **Objektif:** Objektif surrogate memungkinkan beberapa epoch pembaruan minibatch per sampel data; lebih sederhana daripada TRPO dan diuji pada robotika simulasi serta Atari. [1]
- **Pendahulu:** TRPO menjamin perbaikan monoton lewat batas wilayah kepercayaan [2]; PPO lazim dipadukan dengan estimasi keunggulan GAE. [3]
- **PPO-Clip:** Rasio kebijakan dipotong agar pembaruan tetap dekat dengan kebijakan lama, dengan penghentian dini berdasarkan KL; nilai default clip ratio 0,2. [4]
- **Detail Implementasi:** Optimasi tingkat kode menjelaskan sebagian besar keunggulan PPO atas TRPO. [5]

| Penerapan pada LLM | Temuan | Sumber |
|---|---|---|
| **Preferensi Manusia** | Reward dari 5.000–60.000 perbandingan manusia untuk empat tugas bahasa | [6] |
| **InstructGPT** | Model 1,3B hasil RLHF lebih disukai daripada GPT-3 175B | [7] |
| **GRPO** | Varian PPO tanpa critic yang menghemat memori | [8] |
| **REINFORCE/RLOO** | Banyak komponen PPO tidak diperlukan untuk RLHF | [9] |

> **⚠️ Batasan / Risiko**
>
> Kinerja PPO sangat bergantung pada detail implementasi [5], dan pada RLHF kebijakan dapat mengeksploitasi heuristik pelabel, misalnya menyalin kalimat utuh dalam ringkasan. [6]

---

## Contoh / Penerapan {#contoh-penerapan}

- **RLHF:** PPO mengoptimasi model bahasa terhadap reward model dari preferensi manusia. [6][7]
- **Di Wiki Ini:** Dirujuk oleh [Reinforcement Learning](/catatan/reinforcement-learning/); baca juga [GRPO](/catatan/grpo/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Deep Reinforcement Learning](/catatan/deep-reinforcement-learning/)
- **Terkait:** [GRPO](/catatan/grpo/), [Reward Signal](/catatan/reward-signal/)

---

## Sumber {#sumber}

- **[1]:** [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347) — PPO dengan objektif surrogate dan beberapa epoch pembaruan minibatch.
- **[2]:** [Trust Region Policy Optimization](https://arxiv.org/abs/1502.05477) — TRPO dengan jaminan perbaikan monoton.
- **[3]:** [High-Dimensional Continuous Control Using Generalized Advantage Estimation](https://arxiv.org/abs/1506.02438) — Estimator keunggulan GAE.
- **[4]:** [Spinning Up: Proximal Policy Optimization (OpenAI)](https://spinningup.openai.com/en/latest/algorithms/ppo.html) — Dokumentasi PPO-Clip dan hiperparameter default.
- **[5]:** [Implementation Matters in Deep Policy Gradients](https://arxiv.org/abs/2005.12729) — Optimasi tingkat kode menjelaskan sebagian besar keunggulan PPO.
- **[6]:** [Fine-Tuning Language Models from Human Preferences](https://arxiv.org/abs/1909.08593) — Reward dari perbandingan manusia untuk empat tugas bahasa.
- **[7]:** [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155) — InstructGPT dengan RLHF.
- **[8]:** [DeepSeekMath](https://arxiv.org/abs/2402.03300) — Memperkenalkan GRPO sebagai varian PPO.
- **[9]:** [Back to Basics: Revisiting REINFORCE Style Optimization](https://arxiv.org/abs/2402.14740) — Varian REINFORCE yang lebih sederhana melampaui PPO untuk RLHF.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
