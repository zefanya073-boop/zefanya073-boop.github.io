---
layout: note
title: "Credit Assignment"
permalink: /catatan/credit-assignment/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Penentuan tindakan atau observasi mana yang berjasa atas hasil akhir dalam [Reinforcement Learning](/catatan/reinforcement-learning/). Terkait dengan [Reward Signal](/catatan/reward-signal/).

---

## Poin Utama {#poin-utama}

- **Masalah:** Reward jawaban akhir tidak menunjukkan observasi yang mendukung jawaban.
- **Solusi:** [MedPACT](/catatan/medpact/) menggabungkan kredit langsung dan prospektif dalam [GRPO](/catatan/grpo/).
- **Temporal & Multi-Agen:** Penentuan kredit temporal menelusuri tindakan tertunda sepanjang trajektori, sedangkan metode kontrafaktual memisahkan kontribusi tiap agen pada [Multi-Agent System](/catatan/multi-agent-system/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [MedPACT](/catatan/medpact/) dan [Reinforcement Learning](/catatan/reinforcement-learning/); baca juga [Reward Signal](/catatan/reward-signal/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reinforcement Learning](/catatan/reinforcement-learning/)
- **Terkait:** [Reward Signal](/catatan/reward-signal/), [Agentic Reinforcement Learning](/catatan/agentic-reinforcement-learning/)

---

## Sumber {#sumber}

- **Makalah:** [Agentic Reinforcement Learning with Immediate and Prospective Credit Assignment for Medical Visual Reasoning](https://arxiv.org/abs/2611.33777) — MedPACT melatih kebijakan observasi selektif untuk VQA medis dengan kredit langsung dan prospektif.
- **Survei:** [A Survey of Temporal Credit Assignment in Deep Reinforcement Learning](https://arxiv.org/abs/2312.01072v2) — Survei masalah penugasan kredit temporal: mengaitkan tindakan agen RL dengan konsekuensi jangka panjangnya.
- **Makalah:** [Counterfactual Multi-Agent Policy Gradients](https://arxiv.org/abs/1705.08926) — COMA memakai baseline kontrafaktual untuk menugaskan kredit pada tiap agen dalam RL multi-agen kooperatif.
- **Ensiklopedia:** [Reinforcement learning (Wikipedia)](https://en.wikipedia.org/wiki/Reinforcement_learning) — Ensiklopedia tentang RL, yaitu cara agen bertindak di lingkungan dinamis untuk memaksimalkan sinyal reward.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
