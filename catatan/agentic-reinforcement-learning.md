---
layout: note
title: "Agentic Reinforcement Learning"
permalink: /catatan/agentic-reinforcement-learning/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Pendekatan [Reinforcement Learning](/catatan/reinforcement-learning/) yang memandang LLM sebagai agen pengambil keputusan di dunia dinamis, bukan pembangkit urutan pasif. Terkait dengan [AI Agent](/catatan/ai-agent/).

---

## Poin Utama {#poin-utama}

- **Formalisasi:** Berbasis POMDP berjangka panjang, berbeda dari MDP satu langkah pada RL untuk LLM biasa.
- **Kemampuan:** Mencakup perencanaan, [Tool Calling](/catatan/tool-calling/), memori, penalaran, perbaikan diri, dan persepsi.
- **Pencarian Agenik:** Survei RL untuk pencarian otonom memetakan optimasi kueri multi-langkah dan interaksi web berbasis [Reward Signal](/catatan/reward-signal/).
- **Kaitan:** Lihat [AI Agent](/catatan/ai-agent/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [MedPACT](/catatan/medpact/); baca juga [AI Agent](/catatan/ai-agent/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reinforcement Learning](/catatan/reinforcement-learning/)
- **Terkait:** [AI Agent](/catatan/ai-agent/), [Credit Assignment](/catatan/credit-assignment/)

---

## Sumber {#sumber}

- **Makalah:** [The Landscape of Agentic Reinforcement Learning for LLMs: A Survey](https://arxiv.org/abs/2509.02547v5) — Survei yang membedakan RL agentik dari RL LLM satu langkah dengan merumuskan LLM sebagai agen pengambil keputusan dalam MDP.
- **Konteks:** [Agentic Reinforcement Learning with Immediate and Prospective Credit Assignment for Medical Visual Reasoning](https://arxiv.org/abs/2611.33777) — MedPACT melatih kebijakan observasi selektif untuk VQA medis dengan kredit langsung dan prospektif.
- **Survei:** [A Comprehensive Survey on Reinforcement Learning-based Agentic Search](https://arxiv.org/abs/2510.16724) — Survei pencarian agentik berbasis RL yang melatih LLM melakukan penelusuran dan penalaran multi-langkah.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
