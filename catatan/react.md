---
layout: note
title: "ReAct"
permalink: /catatan/react/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Paradigma *Reasoning and Acting* yang menyelingi jejak penalaran eksplisit (*Thought*) dengan tindakan ke lingkungan (*Action*) dan pengamatan hasilnya. ReAct menjadi pola dasar banyak [AI Agent](/catatan/ai-agent/) dan [Tool Calling](/catatan/tool-calling/).

---

## Poin Utama {#poin-utama}

- **Sinergi:** Penalaran membantu menyusun dan memperbarui rencana, sedangkan tindakan mengambil informasi dari sumber eksternal seperti API Wikipedia. [1]
- **Hasil:** Dengan satu atau dua contoh dalam konteks, ReAct unggul 34% di ALFWorld dan 10% di WebShop atas metode imitasi dan RL, serta mengurangi halusinasi dibanding chain-of-thought di HotpotQA dan Fever. [1][2]
- **Akar Penalaran:** Chain-of-thought dengan delapan contoh membuat model 540B mencapai akurasi terbaik di GSM8K. [3]
- **Perluasan:** Reflexion menambah refleksi verbal di memori episodik dan mencapai 91% pass@1 di HumanEval [4]; Tree of Thoughts menaikkan keberhasilan Game of 24 dari 4% menjadi 74%. [5]

| Lingkungan & Kerabat | Isi | Sumber |
|---|---|---|
| **HotpotQA** | 113 ribu tanya-jawab multi-langkah | [6] |
| **ALFWorld** | Kebijakan teks yang dijalankan di lingkungan visual | [7] |
| **WebShop** | 1,18 juta produk; agen terbaik 29%, pakar manusia 59% | [8] |
| **Toolformer** | Model belajar sendiri kapan memanggil API | [9] |
| **WebGPT** | Menjawab dengan menjelajah web dan mengutip sumber | [10] |

> **⚠️ Batasan / Risiko**
>
> Agen berbasis ReAct masih jauh di bawah manusia pada tugas web realistis seperti WebShop [8], dan loop panjang memerlukan batasan dari [Agent Harness](/catatan/agent-harness/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Agen Pencarian:** Pola Thought–Action–Observation dipakai agen yang mencari dan mengutip informasi. [1][10]
- **Di Wiki Ini:** Menjadi pola inti [AI Agent](/catatan/ai-agent/) dan [Tool Calling](/catatan/tool-calling/); lihat juga [Chain-of-Thought](/catatan/chain-of-thought/) dan [Self-Correction](/catatan/self-correction/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Tool Calling](/catatan/tool-calling/), [Chain-of-Thought](/catatan/chain-of-thought/), [Agent Harness](/catatan/agent-harness/)

---

## Sumber {#sumber}

- **[1]:** [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) — Menyelingi penalaran dan tindakan pada LLM.
- **[2]:** [ReAct Project Page](https://react-lm.github.io/) — Ringkasan metode dan hasil ReAct.
- **[3]:** [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) — Contoh penalaran bertahap meningkatkan penalaran LLM.
- **[4]:** [Reflexion](https://arxiv.org/abs/2303.11366) — Agen bahasa belajar dari refleksi verbal.
- **[5]:** [Tree of Thoughts](https://arxiv.org/abs/2305.10601) — Pencarian pohon atas "pikiran" antara.
- **[6]:** [HotpotQA](https://arxiv.org/abs/1809.09600) — Dataset tanya-jawab multi-langkah.
- **[7]:** [ALFWorld](https://arxiv.org/abs/2010.03768) — Menyelaraskan lingkungan teks dan embodied.
- **[8]:** [WebShop](https://arxiv.org/abs/2207.01206) — Lingkungan belanja web simulasi untuk agen bahasa.
- **[9]:** [Toolformer](https://arxiv.org/abs/2302.04761) — Model bahasa belajar sendiri memakai alat.
- **[10]:** [WebGPT](https://arxiv.org/abs/2112.09332) — Tanya-jawab berbantuan peramban dengan umpan balik manusia.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
