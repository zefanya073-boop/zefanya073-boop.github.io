---
layout: note
title: "Credit Assignment"
permalink: /catatan/credit-assignment/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Masalah lama dalam [Reinforcement Learning](/catatan/reinforcement-learning/) untuk mengaitkan tindakan atau observasi dengan konsekuensi jangka panjangnya. Masalah ini makin penting saat reward tertunda, berisik, dan minim informasi sebab-akibat, termasuk pada pelatihan LLM penalaran dan sistem multi-agen.

---

## Poin Utama {#poin-utama}

- **Definisi:** *Credit Assignment Problem* (CAP) dapat dirumuskan sebagai mempelajari pengaruh suatu tindakan terhadap hasil dari pengalaman yang terbatas. [1]
- **Tantangan:** Efek tertunda, transposisi, dan kurangnya pengaruh tindakan membuat hasil kebetulan sulit dibedakan dari keputusan yang tepat. [1]
- **Temporal vs Multi-Agen:** Kredit temporal menelusuri tindakan sepanjang trajektori, sedangkan kredit multi-agen memisahkan kontribusi tiap agen dalam [Multi-Agent System](/catatan/multi-agent-system/). [1][2]

| Metode | Ide Inti | Sumber |
|---|---|---|
| **GAE** | Estimator advantage berbobot eksponensial mirip TD(λ) untuk menekan varians | [3] |
| **RUDDER** | Redistribusi reward agar reward masa depan yang diharapkan mendekati nol | [4] |
| **Hindsight CA** | Memberi kredit pada keputusan lampau berdasarkan peluangnya menghasilkan hasil teramati | [5] |
| **COMA** | Baseline kontrafaktual yang meminggirkan aksi satu agen | [2] |
| **QMIX** | Faktorisasi nilai gabungan monoton dari nilai per agen | [6] |
| **VinePPO** | Estimasi Monte Carlo tak bias pengganti jaringan nilai pada LLM | [7] |
| **MedPACT** | Kredit observasi langsung dan prospektif dalam [GRPO](/catatan/grpo/) | [8] |

> **⚠️ Batasan / Risiko**
>
> Pada tugas LLM berbasis penalaran, jaringan nilai PPO sering memberi estimasi return buruk dan nyaris tidak lebih baik dari baseline acak saat membandingkan langkah alternatif. [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **LLM Penalaran:** VinePPO mengungguli PPO pada MATH dan GSM8K dengan waktu hingga 3x lebih cepat dan generalisasi per sampel lebih baik. [7]
- **Agen Multi-Giliran:** RL satu giliran tidak mampu melakukan penugasan kredit lintas giliran, sehingga ArCHer memakai RL hierarkis. [9]
- **VQA Medis:** [MedPACT](/catatan/medpact/) menempatkan kredit observasi pada token pemanggilan alat yang sesuai di samping supervisi hasil tingkat trajektori. [8]
- **Di Wiki Ini:** Dirujuk oleh [MedPACT](/catatan/medpact/) dan [Reinforcement Learning](/catatan/reinforcement-learning/); baca juga [Reward Signal](/catatan/reward-signal/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reinforcement Learning](/catatan/reinforcement-learning/)
- **Terkait:** [Reward Signal](/catatan/reward-signal/), [Agentic Reinforcement Learning](/catatan/agentic-reinforcement-learning/), [GRPO](/catatan/grpo/), [Multi-Agent System](/catatan/multi-agent-system/)

---

## Sumber {#sumber}

- **[1]:** [A Survey of Temporal Credit Assignment in Deep Reinforcement Learning](https://arxiv.org/abs/2312.01072v2) — Survei masalah penugasan kredit temporal: mengaitkan tindakan agen RL dengan konsekuensi jangka panjangnya.
- **[2]:** [Counterfactual Multi-Agent Policy Gradients](https://arxiv.org/abs/1705.08926) — COMA memakai baseline kontrafaktual untuk menugaskan kredit pada tiap agen dalam RL multi-agen kooperatif.
- **[3]:** [High-Dimensional Continuous Control Using Generalized Advantage Estimation](https://arxiv.org/abs/1506.02438) — Memperkenalkan GAE, estimator advantage berbobot eksponensial untuk menekan varians policy gradient.
- **[4]:** [RUDDER: Return Decomposition for Delayed Rewards](https://arxiv.org/abs/1806.07857) — Pendekatan RL untuk reward tertunda yang meredistribusi reward agar reward masa depan yang diharapkan mendekati nol.
- **[5]:** [Hindsight Credit Assignment](https://arxiv.org/abs/1912.02503) — Memberi kredit pada keputusan lampau berdasarkan peluangnya menghasilkan hasil yang teramati.
- **[6]:** [QMIX](https://arxiv.org/abs/1803.11485) — Metode berbasis nilai yang memfaktorkan nilai aksi gabungan menjadi kombinasi monoton nilai per agen.
- **[7]:** [VinePPO: Refining Credit Assignment in RL Training of LLMs](https://arxiv.org/abs/2410.01679) — Menunjukkan jaringan nilai PPO lemah pada tugas penalaran LLM dan menggantinya dengan estimasi Monte Carlo tak bias.
- **[8]:** [Agentic Reinforcement Learning with Immediate and Prospective Credit Assignment for Medical Visual Reasoning](https://arxiv.org/abs/2611.33777) — MedPACT melatih kebijakan observasi selektif untuk VQA medis dengan kredit langsung dan prospektif.
- **[9]:** [ArCHer: Training Language Model Agents via Hierarchical Multi-Turn RL](https://arxiv.org/abs/2402.19446) — Kerangka RL hierarkis untuk melatih agen LLM mengambil keputusan lintas banyak giliran interaksi.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
