---
layout: note
title: "Reward Signal"
permalink: /catatan/reward-signal/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Sinyal skalar yang dimaksimalkan agen dalam [Reinforcement Learning](/catatan/reinforcement-learning/). Sinyal reward dapat dirancang manual, dipelajari dari preferensi manusia, atau diberikan per langkah, dan sinyal yang cacat membuka peluang [Reward Hacking](/catatan/reward-hacking/).

---

## Poin Utama {#poin-utama}

- **Hipotesis Reward:** Bowling dkk. merumuskan syarat-syarat implisit agar tujuan agen dapat dinyatakan sebagai maksimisasi reward. [1]
- **Dari Preferensi:** Reward dapat dipelajari dari preferensi manusia awam atas pasangan trajektori, dengan umpan balik pada kurang dari 1% interaksi [2]; InstructGPT memakai reward model dari peringkat manusia. [3]
- **Proses vs Hasil:** Supervisi proses per langkah mengungguli supervisi hasil akhir di MATH; model menyelesaikan 78% subset uji dan dataset PRM800K dirilis. [4]
- **Definisi Peretasan:** Reward hacking didefinisikan formal, dan proksi yang tidak dapat di-hack atas semua kebijakan stokastik hanya mungkin bila salah satu reward konstan. [5]

| Kegagalan Sinyal | Temuan | Sumber |
|---|---|---|
| **Reward Hacking** | Salah satu dari lima masalah konkret keselamatan AI | [6] |
| **Salah Spesifikasi** | Agen lebih mampu lebih mengeksploitasi reward yang salah | [7] |
| **Overoptimasi** | Optimasi reward model proksi menurunkan skor reward emas | [8] |
| **Efek Goodhart** | Dapat dikuantifikasi dan dicegah dengan penghentian dini | [9] |

> **⚠️ Batasan / Risiko**
>
> Reward proksi hampir selalu tidak sempurna, sehingga optimasi kuat terhadapnya dapat menurunkan kinerja sebenarnya; lihat [Goodhart Law](/catatan/goodhart-law/) dan [Unhackable Proxy](/catatan/unhackable-proxy/). [5][8]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Reward Model untuk LLM:** RLHF mengubah preferensi manusia menjadi sinyal reward untuk melatih model bahasa. [3]
- **Di Wiki Ini:** Dirujuk oleh [Reinforcement Learning](/catatan/reinforcement-learning/); baca juga [Credit Assignment](/catatan/credit-assignment/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reinforcement Learning](/catatan/reinforcement-learning/)
- **Terkait:** [Credit Assignment](/catatan/credit-assignment/), [Unhackable Proxy](/catatan/unhackable-proxy/)

---

## Sumber {#sumber}

- **[1]:** [Settling the Reward Hypothesis](https://arxiv.org/abs/2212.10420) — Syarat implisit agar hipotesis reward berlaku.
- **[2]:** [Deep reinforcement learning from human preferences](https://arxiv.org/abs/1706.03741) — Reward dari preferensi manusia awam.
- **[3]:** [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) — InstructGPT dengan reward model dari peringkat manusia.
- **[4]:** [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050) — Supervisi proses mengungguli supervisi hasil di MATH.
- **[5]:** [Defining and Characterizing Reward Hacking](https://arxiv.org/abs/2209.13085) — Definisi formal reward hacking.
- **[6]:** [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565) — Lima masalah keselamatan AI.
- **[7]:** [The Effects of Reward Misspecification](https://arxiv.org/abs/2201.03544) — Transisi fase pada reward yang salah spesifikasi.
- **[8]:** [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760v1) — Overoptimasi reward model proksi.
- **[9]:** [Goodhart's Law in Reinforcement Learning](https://arxiv.org/abs/2310.09144) — Efek Goodhart pada RL.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
