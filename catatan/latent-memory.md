---
layout: note
title: "Latent Memory"
permalink: /catatan/latent-memory/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Representasi memori pengalaman [AI Agent](/catatan/ai-agent/) dalam ruang laten (vektor atau bobot saraf) yang ringkas tanpa memenuhi jendela konteks teks mentah. Pendekatan ini melengkapi [Agentic Memory](/catatan/agentic-memory/) berbasis dokumen dan mendukung [Context Management](/catatan/context-management/).

---

## Poin Utama {#poin-utama}

- **TIMA:** Memperbarui representasi memori laten secara bertahap dari trajektori agen selama interaksi berlangsung.
- **Titans:** Modul memori saraf jangka panjang yang belajar menghafal dan mengingat konteks historis saat waktu [Inference](/catatan/inference/).
- **Kompresi & Kolam Memori:** MemoryLLM menyimpan informasi jangka panjang dalam kolam parameter laten terpisah, sedangkan Infini-attention memadukan memori terkompresi langsung ke mekanisme atensi [Transformer](/catatan/transformer/).
- **Efisiensi Konteks:** Mengurangi biaya token dan latensi pengambilan dibanding menyimpan seluruh transkrip percakapan sebagai teks.

> **⚠️ Batasan / Risiko**
>
> Memori laten sulit diaudit atau disunting secara eksplisit oleh manusia dibanding memori teks, sehingga berisiko menurunkan [Interpretability](/catatan/interpretability/) dan memicu degradasi saat pembaruan berulang.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Agen Jangka Panjang:** Memungkinkan [AI Agent](/catatan/ai-agent/) mempertahankan pola pengalaman lintas tugas tanpa terus-menerus menjalankan [Context Compaction](/catatan/context-compaction/).
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/); bandingkan dengan [Self-Evolving Memory](/catatan/self-evolving-memory/) dan [GraphRAG](/catatan/graphrag/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Agentic Memory](/catatan/agentic-memory/)
- **Terkait:** [Context Management](/catatan/context-management/), [Self-Evolving Memory](/catatan/self-evolving-memory/), [Context Compaction](/catatan/context-compaction/)

---

## Sumber {#sumber}

- **Makalah:** [TIMA](https://arxiv.org/abs/2611.35707v1) — TIMA menginternalisasi pengalaman agen ke memori laten yang diperbarui saat uji.
- **Makalah:** [Titans: Learning to Memorize at Test Time](https://arxiv.org/abs/2501.00663v1) — Titans menambahkan modul memori jangka panjang neural yang belajar menghafal saat uji di samping attention.
- **Makalah:** [MemoryLLM: Towards Self-Updatable Large Language Models](https://arxiv.org/abs/2402.04624) — MemoryLLM membangun model dengan parameter memori yang dapat memperbarui diri untuk menyerap pengetahuan baru.
- **Makalah:** [Leave No Context Behind: Efficient Infinite Context Transformers with Infini-attention](https://arxiv.org/abs/2404.07143) — Infini-attention menggabungkan memori kompresif ke attention agar Transformer menangani masukan sangat panjang dengan memori terbatas.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
