---
layout: note
title: "Agentic Memory"
permalink: /catatan/agentic-memory/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Mekanisme agar [AI Agent](/catatan/ai-agent/) menyimpan, mengonsolidasi, dan memakai ulang pengalaman lintas interaksi dan tugas, terpisah dari memori bawaan LLM, RAG, dan [Context Engineering](/catatan/context-engineering/).

---

## Poin Utama {#poin-utama}

- **Episodik vs Semantik:** Memori episodik merekam pengalaman konkret, lalu dikonsolidasi menjadi memori semantik berupa pengetahuan abstrak.
- **Taksonomi:** Survei 2026 membagi struktur memori menjadi semantik ringan, berbasis entitas/personal, episodik-reflektif, serta terstruktur-hierarkis.
- **A-MEM:** Menyusun memori menjadi jaringan catatan tertaut yang terinspirasi Zettelkasten.
- **Laten:** TIMA menginternalisasi memori saat uji ke dalam [Latent Memory](/catatan/latent-memory/).

> **⚠️ Batasan / Risiko**
>
> Benchmark memori mulai jenuh dan biaya sistem tinggi; memori persisten juga membuka celah [Memory Poisoning](/catatan/memory-poisoning/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Dukungan Pelanggan:** Episode percakapan berulang dikonsolidasi menjadi aturan kebijakan semantik.
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/) dan [Self-Evolving Memory](/catatan/self-evolving-memory/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Memory Poisoning](/catatan/memory-poisoning/), [Context Management](/catatan/context-management/), [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/)

---

## Sumber {#sumber}

- **Makalah:** [A-MEM](https://arxiv.org/abs/2502.12110v11) — A-MEM mengorganisasi memori agen LLM secara dinamis sebagai jaringan catatan tertaut ala Zettelkasten.
- **Makalah:** [TIMA: Test-Time Internalization for Agentic Memory](https://arxiv.org/abs/2611.35707v1) — TIMA menginternalisasi pengalaman agen ke memori laten yang diperbarui saat uji.
- **Survei:** [Memory for Autonomous LLM Agents](https://arxiv.org/abs/2603.07670) — Survei mekanisme, evaluasi, dan arah riset memori untuk agen LLM otonom.
- **Survei:** [Anatomy of Agentic Memory](https://arxiv.org/abs/2602.19320) — Taksonomi memori agentik dan analisis empiris kelemahan benchmark, metrik, serta biaya sistem.
- **Survei:** [Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564) — Survei yang merapikan bentuk, fungsi, dan dinamika memori agen serta membedakannya dari RAG dan context engineering.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
