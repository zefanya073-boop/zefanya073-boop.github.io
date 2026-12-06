---
layout: note
title: "Context Engineering"
permalink: /catatan/context-engineering/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Pengelolaan konteks yang diberikan kepada model, termasuk instruksi sistem, metadata, alat, dan token. Terkait dengan [AI Agent](/catatan/ai-agent/) dan [Prompt Optimization](/catatan/prompt-optimization/).

---

## Poin Utama {#poin-utama}

- **ACE:** Memperlakukan konteks sebagai playbook yang berkembang melalui pembuatan, refleksi, dan kurasi.
- **Kendala:** Pendekatan lama kerap mengalami brevity bias dan context collapse.
- **Batas Konsep:** Survei memori agen memisahkan context engineering dari [Agentic Memory](/catatan/agentic-memory/) dan RAG.
- **Kelola Mandiri:** CTXAgent memberi model alat untuk memutuskan sendiri kapan dan apa yang dipadatkan.
- **Kaitan:** Lihat [Prompt Optimization](/catatan/prompt-optimization/) dan [Context Management](/catatan/context-management/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/); baca juga [Prompt Optimization](/catatan/prompt-optimization/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Prompt Optimization](/catatan/prompt-optimization/), [Context Management](/catatan/context-management/)

---

## Sumber {#sumber}

- **Makalah:** [Agentic Context Engineering](https://arxiv.org/abs/2510.04618v3) — ACE memperlakukan konteks sebagai playbook yang berkembang untuk menghindari brevity bias dan context collapse.
- **Survei:** [Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564) — Survei yang merapikan bentuk, fungsi, dan dinamika memori agen serta membedakannya dari RAG dan context engineering.
- **Makalah:** [CTXAgent](https://arxiv.org/abs/2610.34425v1) — Menguji model yang mengelola konteksnya sendiri dengan dua alat untuk memutuskan kapan dan apa yang dipadatkan.
- **Situs Resmi:** [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — Artikel Anthropic tentang strategi mengkurasi dan mengelola konteks agen AI secara efektif.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
