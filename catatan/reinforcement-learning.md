---
layout: note
title: "Reinforcement Learning"
permalink: /catatan/reinforcement-learning/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Paradigma [Machine Learning](/catatan/machine-learning/) tentang bagaimana agen belajar memilih tindakan secara berurutan di lingkungan dinamis untuk memaksimalkan akumulasi [Reward Signal](/catatan/reward-signal/). Pengambilan keputusan berurutan ini umumnya diformalkan sebagai *Markov Decision Process* (MDP) dengan keseimbangan antara eksplorasi dan eksploitasi.

---

## Poin Utama {#poin-utama}

- **Komponen & MDP:** Agen mengamati keadaan lingkungan, menjalankan tindakan menurut kebijakan (*policy*), dan menerima [Reward Signal](/catatan/reward-signal/); masalah optimasinya diformalkan sebagai *Markov Decision Process* (MDP), berdampingan dengan [Supervised Learning](/catatan/supervised-learning/) dan [Unsupervised Learning](/catatan/unsupervised-learning/).
- **Eksplorasi vs Eksploitasi:** Agen harus menyeimbangkan pemilihan tindakan yang sudah diketahui bernilai tinggi (*eksploitasi*) dengan mencoba tindakan baru untuk menemukan strategi lebih baik (*eksplorasi*).
- **Keluarga Metode:** Pendekatan *value-based* (seperti Q-learning dan DQN) memperkirakan nilai imbalan masa depan, *policy gradient* (seperti [Proximal Policy Optimization](/catatan/proximal-policy-optimization/)) mengoptimalkan kebijakan secara langsung lewat objektif *surrogate* terpotong, dan *model-based RL* memakai model dinamika lingkungan (dipelajari atau diketahui) untuk perencanaan.
- **Penyelarasan LLM:** [Reinforcement Learning From Human Feedback](/catatan/reinforcement-learning-from-human-feedback/) menerapkan RL untuk menyelaraskan [Large Language Model](/catatan/large-language-model/) dengan maksud pengguna berdasarkan umpan balik manusia.

| Keluarga Metode | Mekanisme Inti | Contoh Algoritma |
|---|---|---|
| Value-Based | Memperkirakan fungsi nilai aksi/keadaan | Q-learning, DQN ([Deep Reinforcement Learning](/catatan/deep-reinforcement-learning/)) |
| Policy Gradient | Mengoptimalkan kebijakan secara langsung | [Proximal Policy Optimization](/catatan/proximal-policy-optimization/), [GRPO](/catatan/grpo/) |
| Model-Based | Memakai model dinamika (dipelajari atau diketahui) untuk perencanaan | AlphaZero (aturan permainan diketahui + MCTS), MBRL dengan model yang dipelajari |

> **⚠️ Batasan / Risiko**
>
> Agen RL rentan terhadap [Reward Hacking](/catatan/reward-hacking/) ketika fungsi tujuan dirancang kurang tepat, menghadapi kesulitan [Credit Assignment](/catatan/credit-assignment/) jangka panjang, serta membutuhkan banyak interaksi lingkungan dan mekanisme eksplorasi aman.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Gim & Perencanaan:** DQN mempelajari kebijakan kendali langsung dari piksel mentah pada tujuh gim Atari 2600 (mengungguli metode sebelumnya di enam gim dan pakar manusia di tiga gim), sedangkan AlphaZero menguasai catur, shogi, dan Go lewat *self-play* *tabula rasa*.
- **Penyelarasan Model Bahasa:** [Reinforcement Learning From Human Feedback](/catatan/reinforcement-learning-from-human-feedback/) melatih model seperti InstructGPT agar lebih mengikuti instruksi pengguna dibanding model yang lebih besar tanpa penyelarasan.
- **Aplikasi Khusus:** [MedPACT](/catatan/medpact/) menerapkan pembelajaran penguatan agentik dengan kredit langsung dan prospektif untuk tanya jawab visual medis.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Machine Learning](/catatan/machine-learning/)
- **Terkait:** [Deep Reinforcement Learning](/catatan/deep-reinforcement-learning/), [Proximal Policy Optimization](/catatan/proximal-policy-optimization/), [Reward Hacking](/catatan/reward-hacking/), [Credit Assignment](/catatan/credit-assignment/)

---

## Sumber {#sumber}

- **[1]:** [Reinforcement learning (Wikipedia)](https://en.wikipedia.org/wiki/Reinforcement_learning) — Ensiklopedia tentang RL, yaitu cara agen bertindak di lingkungan dinamis untuk memaksimalkan sinyal reward.
- **[2]:** [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347) — PPO: metode policy gradient yang mengoptimalkan objektif surrogate terpotong dengan beberapa epoch minibatch dan lebih mudah diterapkan daripada TRPO.
- **[3]:** [Playing Atari with Deep Reinforcement Learning](https://arxiv.org/abs/1312.5602) — DQN: jaringan konvolusional yang dilatih dengan varian Q-learning untuk bermain tujuh gim Atari 2600 langsung dari piksel mentah.
- **[4]:** [Agentic Reinforcement Learning with Immediate and Prospective Credit Assignment](https://arxiv.org/abs/2611.33777) — MedPACT melatih kebijakan observasi selektif untuk VQA medis dengan kredit langsung dan prospektif.
- **[5]:** [Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm](https://arxiv.org/abs/1712.01815) — AlphaZero menguasai catur, shogi, dan Go melalui algoritma reinforcement learning umum berbasis self-play tabula rasa.
- **[6]:** [Model-based Reinforcement Learning: A Survey](https://arxiv.org/abs/2006.16712) — Survei integrasi reinforcement learning dan perencanaan dalam optimasi MDP melalui pembelajaran model dinamika lingkungan.
- **[7]:** [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) — Menunjukkan fine-tuning dengan umpan balik manusia (RLHF) menyelaraskan model bahasa besar dengan maksud pengguna.
- **[8]:** [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565) — Mengidentifikasi lima masalah keselamatan praktis pada sistem ML dan RL, termasuk reward hacking, efek samping negatif, dan eksplorasi aman.
- **[9]:** [A Brief Survey of Deep Reinforcement Learning](https://arxiv.org/abs/1708.05866) — Survei ringkas algoritma utama deep reinforcement learning dari gim berbasis piksel hingga kendali robotika.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
