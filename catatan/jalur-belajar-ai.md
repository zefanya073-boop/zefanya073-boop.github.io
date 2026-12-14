---
layout: note
title: "Jalur Belajar AI"
permalink: /catatan/jalur-belajar-ai/
---
*Status: `mature` · Diperbarui: 2026-12-11*

> **💡 Inti**
>
> Urutan membaca catatan wiki ini untuk belajar AI bertahap, dari dasar [Machine Learning](/catatan/machine-learning/) hingga [AI Agent](/catatan/ai-agent/) dan [AI Safety](/catatan/ai-safety/). Tiap tahap dibangun di atas tahap sebelumnya dan disertai satu makalah kunci.

---

## Poin Utama {#poin-utama}

| Tahap | Catatan yang Dibaca | Makalah Kunci |
|---|---|---|
| **1. Dasar** | [Artificial Intelligence](/catatan/artificial-intelligence/), [Machine Learning](/catatan/machine-learning/), [Supervised Learning](/catatan/supervised-learning/), [Unsupervised Learning](/catatan/unsupervised-learning/) | [1] |
| **2. Arsitektur** | [Transformer](/catatan/transformer/), [Natural Language Processing](/catatan/natural-language-processing/) | [2] |
| **3. Model Bahasa** | [Large Language Model](/catatan/large-language-model/), [Few-Shot Learning](/catatan/few-shot-learning/) | [3][4] |
| **4. Penyelarasan** | [Reinforcement Learning](/catatan/reinforcement-learning/), [Reinforcement Learning From Human Feedback](/catatan/reinforcement-learning-from-human-feedback/) | [5][6] |
| **5. Penalaran** | [Chain-of-Thought](/catatan/chain-of-thought/), [Reasoning Model](/catatan/reasoning-model/), [Retrieval-Augmented Generation](/catatan/retrieval-augmented-generation/) | [7][8] |
| **6. Agen** | [Tool Calling](/catatan/tool-calling/), [ReAct](/catatan/react/), [AI Agent](/catatan/ai-agent/), [Agent Harness](/catatan/agent-harness/) | [9] |
| **7. Evaluasi** | [Benchmark](/catatan/benchmark/), [LLM Judge](/catatan/llm-judge/) | [10] |
| **8. Keselamatan** | [AI Safety](/catatan/ai-safety/), [AI Alignment](/catatan/ai-alignment/), [Reward Hacking](/catatan/reward-hacking/), [Jailbreak](/catatan/jailbreak/) | [11] |

- **Dasar Dulu:** Pahami data berlabel vs tak berlabel sebelum arsitektur; panduan scikit-learn memberi peta metodenya. [1]
- **Inti Modern:** Transformer [2] dan penskalaan [4] menjelaskan mengapa LLM dapat belajar few-shot. [3]
- **Dari Model ke Agen:** RLHF membuat model mengikuti instruksi [5], lalu ReAct menggabungkan penalaran dengan tindakan. [9]

> **Catatan Penting**
>
> Baca satu tahap sampai tuntas sebelum lanjut, dan ikuti tautan "Terkait" di tiap catatan bila ingin mendalami.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Belajar 8 Pekan:** Satu tahap per pekan, ditutup dengan membaca abstrak makalah kuncinya.
- **Di Wiki Ini:** Melengkapi Panduan Menjelajah Wiki yang menjelaskan cara memakai Obsidian.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** Panduan Menjelajah Wiki, Personal Knowledge Management

---

## Sumber {#sumber}

- **[1]:** [Supervised learning (scikit-learn User Guide)](https://scikit-learn.org/stable/supervised_learning.html) — Panduan metode supervised scikit-learn.
- **[2]:** [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — Memperkenalkan arsitektur Transformer.
- **[3]:** [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) — GPT-3 dengan 175 miliar parameter belajar few-shot.
- **[4]:** [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) — Loss mengikuti hukum pangkat terhadap ukuran model, data, dan compute.
- **[5]:** [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) — InstructGPT 1,3B lebih disukai daripada GPT-3 175B.
- **[6]:** [Direct Preference Optimization](https://arxiv.org/abs/2305.18290v3) — Alternatif RLHF dengan loss klasifikasi sederhana.
- **[7]:** [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) — Contoh penalaran bertahap meningkatkan penalaran LLM.
- **[8]:** [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) — Memadukan memori parametrik dan non-parametrik.
- **[9]:** [ReAct](https://arxiv.org/abs/2210.03629) — Menyelingi penalaran dan tindakan pada LLM.
- **[10]:** [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) — Juri LLM kuat sepakat lebih dari 80% dengan manusia.
- **[11]:** [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565) — Lima masalah praktis keselamatan AI.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
