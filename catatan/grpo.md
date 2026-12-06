---
layout: note
title: "GRPO"
permalink: /catatan/grpo/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Group Relative Policy Optimization, algoritma [Reinforcement Learning](/catatan/reinforcement-learning/) yang diperkenalkan bersama DeepSeekMath. Terkait dengan [Proximal Policy Optimization](/catatan/proximal-policy-optimization/).

---

## Poin Utama {#poin-utama}

- **Hasil:** DeepSeekMath 7B mencapai 51,7% pada MATH.
- **Biaya:** Metode semacam ini kerap membutuhkan ribuan rollout, alasan yang diajukan [GEPA](/catatan/gepa/).
- **Kaitan:** Lihat [Proximal Policy Optimization](/catatan/proximal-policy-optimization/).
- **Tanpa Critic:** GRPO menaksir baseline dari rata-rata reward sekelompok jawaban, sehingga tidak perlu model nilai terpisah; DeepSeek-R1 memakainya untuk melatih penalaran.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [MedPACT](/catatan/medpact/) dan [Reinforcement Learning](/catatan/reinforcement-learning/); baca juga [Proximal Policy Optimization](/catatan/proximal-policy-optimization/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reinforcement Learning](/catatan/reinforcement-learning/)
- **Terkait:** [Proximal Policy Optimization](/catatan/proximal-policy-optimization/), [Reasoning Model](/catatan/reasoning-model/)

---

## Sumber {#sumber}

- **Makalah:** [DeepSeekMath](https://arxiv.org/abs/2402.03300v3) — Makalah yang memperkenalkan DeepSeekMath 7B dan algoritma GRPO untuk meningkatkan penalaran matematis model bahasa.
- **Makalah:** [GEPA](https://arxiv.org/abs/2507.19457v2) — Optimizer prompt berbasis refleksi bahasa alami yang dibandingkan kinerjanya terhadap reinforcement learning seperti GRPO.
- **Makalah:** [DeepSeek-R1](https://arxiv.org/abs/2501.12948) — Demonstrasi bahwa kemampuan penalaran LLM dapat dipicu melalui reinforcement learning murni tanpa banyak demonstrasi manusia.
- **Implementasi:** [GRPO Trainer (Hugging Face TRL)](https://huggingface.co/docs/trl/main/en/grpo_trainer) — Dokumentasi resmi pelatihan GRPO dalam pustaka TRL dari Hugging Face.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
