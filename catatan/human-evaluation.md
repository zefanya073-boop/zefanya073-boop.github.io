---
layout: note
title: "Human Evaluation"
permalink: /catatan/human-evaluation/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Penilaian keluaran model berdasarkan penilaian atau preferensi manusia. Terkait dengan [Benchmark](/catatan/benchmark/) dan [LLM Judge](/catatan/llm-judge/).

---

## Poin Utama {#poin-utama}

- **Platform:** [Chatbot Arena](/catatan/chatbot-arena/) memakai perbandingan berpasangan dari kerumunan pengguna.
- **Alternatif:** [LLM Judge](/catatan/llm-judge/) kuat sepakat dengan manusia lebih dari 80%.
- **Data Pelatihan:** Pada InstructGPT, peringkat keluaran oleh pelabel manusia menjadi dasar reward model untuk RLHF.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [LLM Judge](/catatan/llm-judge/); baca juga [Human Oversight](/catatan/human-oversight/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [LLM Judge](/catatan/llm-judge/), [Human Oversight](/catatan/human-oversight/), [Chatbot Arena](/catatan/chatbot-arena/)

---

## Sumber {#sumber}

- **Makalah:** [Chatbot Arena](https://arxiv.org/abs/2403.04132v1) — Platform terbuka yang menilai LLM dari preferensi manusia melalui perbandingan berpasangan hasil crowdsourcing.
- **Makalah:** [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685) — Mengkaji LLM sebagai juri, termasuk biasnya, dan memperkenalkan MT-Bench serta data Chatbot Arena.
- **Makalah:** [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155) — InstructGPT: menyelaraskan model bahasa dengan maksud pengguna melalui fine-tuning dan RLHF dari umpan balik manusia.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
