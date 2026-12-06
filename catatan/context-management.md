---
layout: note
title: "Context Management"
permalink: /catatan/context-management/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Penentuan informasi yang dipertahankan [AI Agent](/catatan/ai-agent/) dalam jendela konteks terbatas. Terkait dengan [Context Engineering](/catatan/context-engineering/).

---

## Poin Utama {#poin-utama}

- **MEMENTO:** Melatih Qwen3-8B menulis catatan ringkas melalui [Context Compaction](/catatan/context-compaction/).
- **CTXAgent:** Memberi model wewenang memutuskan kapan dan apa yang dipadatkan.
- **Lossy:** CompAct-Bench menunjukkan pemadatan tetap menurunkan akurasi tugas lanjutan, bahkan pada model frontier.
- **Memori Minimal:** BRIDGE, RAG sederhana, setara SOTA sebelumnya pada LongMemEval-S dan BEAM.
- **Kaitan:** Lihat [Context Engineering](/catatan/context-engineering/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/); baca juga [Context Engineering](/catatan/context-engineering/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Context Engineering](/catatan/context-engineering/), [Agentic Memory](/catatan/agentic-memory/), [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/)

---

## Sumber {#sumber}

- **Makalah:** [MEMENTO](https://arxiv.org/abs/2611.00244v1) — MEMENTO melatih model menulis catatan pemadatan yang efektif untuk agen pemroses konteks panjang.
- **Makalah:** [CTXAgent](https://arxiv.org/abs/2610.34425v1) — Menguji model yang mengelola konteksnya sendiri dengan dua alat untuk memutuskan kapan dan apa yang dipadatkan.
- **Makalah:** [CompAct-Bench](https://arxiv.org/abs/2611.25673v1) — Benchmark kemampuan LLM memadatkan konteks kerja pada tugas agen jangka panjang.
- **Makalah:** [RAG in a Trenchcoat](https://arxiv.org/abs/2611.22179v1) — Menunjukkan memori RAG minimal (BRIDGE) setara sistem memori agen yang lebih kompleks pada benchmark yang diuji.
- **Panduan:** [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — Artikel Anthropic tentang strategi mengkurasi dan mengelola konteks agen AI secara efektif.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
