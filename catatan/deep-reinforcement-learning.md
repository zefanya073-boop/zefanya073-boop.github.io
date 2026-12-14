---
layout: note
title: "Deep Reinforcement Learning"
permalink: /catatan/deep-reinforcement-learning/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Gabungan [Reinforcement Learning](/catatan/reinforcement-learning/) dan deep learning yang memungkinkan agen belajar kebijakan langsung dari input berdimensi tinggi seperti piksel. Pendekatan ini membuat masalah yang sebelumnya tidak terpecahkan, dari game video hingga kontrol robot, menjadi dapat dipelajari.

---

## Poin Utama {#poin-utama}

- **Terobosan DQN:** Model pertama yang belajar kebijakan kontrol langsung dari piksel mentah; jaringan konvolusional yang dilatih dengan varian Q-learning mengungguli semua pendekatan sebelumnya pada enam dari tujuh game Atari. [1]
- **Dua Arus Utama:** Survei deep RL membagi algoritma menjadi metode berbasis nilai dan berbasis kebijakan, termasuk DQN, TRPO, dan A3C. [2]
- **Masalah Overestimasi:** DQN melebih-lebihkan nilai aksi pada sebagian game Atari; Double DQN menguranginya dan meningkatkan kinerja. [3]

| Keluarga | Algoritma | Ide Kunci | Sumber |
|---|---|---|---|
| **Berbasis Nilai** | DQN, Double DQN | Q-learning dengan jaringan saraf | [1][3] |
| **Policy Gradient** | TRPO | Optimasi trust region dengan perbaikan monoton | [4] |
| **Policy Gradient** | [Proximal Policy Optimization](/catatan/proximal-policy-optimization/) | Objektif surrogate terpotong dengan banyak epoch minibatch | [5] |
| **Actor-Critic** | A3C | Aktor-pembelajar paralel asinkron yang menstabilkan pelatihan | [6] |
| **Actor-Critic** | SAC | Off-policy dengan entropi maksimum | [7] |
| **Self-Play** | AlphaZero | RL tabula rasa dari permainan melawan diri sendiri | [8] |

> **⚠️ Batasan / Risiko**
>
> Metode model-free umumnya boros sampel dan konvergensinya rapuh, sehingga butuh penyetelan hiperparameter yang teliti. [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Game:** AlphaZero mencapai tingkat superhuman dalam catur dan shogi dalam 24 jam hanya dengan aturan permainan. [8]
- **Robotika:** Deep RL dipakai untuk mempelajari kebijakan kontrol robot langsung dari input kamera di dunia nyata. [2]
- **LLM:** PPO menjadi algoritma RL umum untuk fine-tuning LLM; lihat [Credit Assignment](/catatan/credit-assignment/). [5][9]
- **Di Wiki Ini:** Dirujuk oleh [Reinforcement Learning](/catatan/reinforcement-learning/); baca juga [Proximal Policy Optimization](/catatan/proximal-policy-optimization/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reinforcement Learning](/catatan/reinforcement-learning/)
- **Terkait:** [Proximal Policy Optimization](/catatan/proximal-policy-optimization/), [Reward Signal](/catatan/reward-signal/), [Credit Assignment](/catatan/credit-assignment/)

---

## Sumber {#sumber}

- **[1]:** [Playing Atari with Deep Reinforcement Learning](https://arxiv.org/abs/1312.5602) — DQN: jaringan konvolusional yang dilatih dengan varian Q-learning untuk bermain game Atari langsung dari piksel.
- **[2]:** [A Brief Survey of Deep Reinforcement Learning](https://arxiv.org/abs/1708.05866) — Survei singkat algoritma utama deep RL, termasuk metode berbasis nilai dan policy gradient.
- **[3]:** [Deep Reinforcement Learning with Double Q-learning](https://arxiv.org/abs/1509.06461) — Menunjukkan DQN melebih-lebihkan nilai aksi dan mengusulkan adaptasi Double Q-learning untuk menguranginya.
- **[4]:** [Trust Region Policy Optimization](https://arxiv.org/abs/1502.05477) — Algoritma optimasi kebijakan iteratif dengan jaminan perbaikan monoton untuk kebijakan jaringan saraf besar.
- **[5]:** [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347) — PPO: metode policy gradient yang mengoptimalkan objektif surrogate terpotong dengan beberapa epoch minibatch.
- **[6]:** [Asynchronous Methods for Deep Reinforcement Learning](https://arxiv.org/abs/1602.01783) — Kerangka deep RL asinkron dengan aktor-pembelajar paralel yang menstabilkan pelatihan.
- **[7]:** [Soft Actor-Critic](https://arxiv.org/abs/1801.01290) — Algoritma actor-critic off-policy berbasis entropi maksimum untuk mengatasi kompleksitas sampel dan konvergensi rapuh.
- **[8]:** [Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm](https://arxiv.org/abs/1712.01815) — AlphaZero mencapai tingkat superhuman di catur dan shogi dari permainan melawan diri sendiri tanpa pengetahuan domain.
- **[9]:** [VinePPO](https://arxiv.org/abs/2410.01679) — Menyebut PPO sebagai algoritma RL umum untuk fine-tuning LLM dan mengkaji kelemahan jaringan nilainya.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
