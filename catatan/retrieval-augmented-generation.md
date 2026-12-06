---
layout: note
title: "Retrieval-Augmented Generation"
permalink: /catatan/retrieval-augmented-generation/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Teknik agar [Large Language Model](/catatan/large-language-model/) mengambil dan memakai informasi baru dari sumber eksternal. Terkait dengan [Agentic Memory](/catatan/agentic-memory/).

---

## Poin Utama {#poin-utama}

- **Alur:** Model merujuk dokumen tertentu, lalu menjawab kueri.
- **Memori:** BRIDGE, RAG minimal, setara SOTA sebelumnya pada dua uji [Agentic Memory](/catatan/agentic-memory/).
- **Kaitan:** Lihat [Memory Poisoning](/catatan/memory-poisoning/).
- **Asal:** Lewis dkk. (2020) menggabungkan memori parametrik model seq2seq dengan memori non-parametrik berupa indeks vektor Wikipedia.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/); baca juga [Agentic Memory](/catatan/agentic-memory/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Large Language Model](/catatan/large-language-model/)
- **Terkait:** [Agentic Memory](/catatan/agentic-memory/), [Memory Poisoning](/catatan/memory-poisoning/)

---

## Sumber {#sumber}

- **Ensiklopedia:** [Retrieval-augmented generation (Wikipedia)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation) — Ensiklopedia tentang RAG, teknik agar LLM mengambil dokumen eksternal sebelum menjawab.
- **Makalah:** [RAG in a Trenchcoat](https://arxiv.org/abs/2611.22179v1) — Menunjukkan memori RAG minimal (BRIDGE) setara sistem memori agen yang lebih kompleks pada benchmark yang diuji.
- **Makalah:** [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) — RAG menggabungkan memori parametrik dengan pengambilan dokumen untuk tugas padat pengetahuan.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
