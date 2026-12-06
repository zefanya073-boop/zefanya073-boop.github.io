---
layout: note
title: "GraphRAG"
permalink: /catatan/graphrag/
---
*Status: `mature` · Diperbarui: 2026-12-03*

> **💡 Inti**
>
> Pendekatan [Retrieval-Augmented Generation](/catatan/retrieval-augmented-generation/) yang membangun graf pengetahuan berstruktur dari teks untuk menjawab kueri lokal, *multi-hop*, maupun tematik global lintas seluruh korpus dokumen. Teknik ini melengkapi pencarian vektor datar pada [Large Language Model](/catatan/large-language-model/) melalui struktur entitas-relasi dan pengelompokan komunitas hierarkis.

---

## Poin Utama {#poin-utama}

- **Ekstraksi Graf Pengetahuan:** [Large Language Model](/catatan/large-language-model/) mengekstrak entitas, relasi, dan klaim dari korpus teks mentah untuk membentuk graf pengetahuan terstruktur.
- **Komunitas Hierarkis:** Algoritma deteksi komunitas seperti Leiden mempartisi graf menjadi komunitas yang terjamin terhubung baik secara bertingkat, mengatasi cacat konektivitas pada Louvain.
- **Tiga Tahap Kerangka:** Survei literatur memetakan GraphRAG ke pengindeksan berbasis graf, pengambilan dipandu topologi graf (*subgraph*), dan pembangkitan jawaban terstruktur.
- **Pencarian Lokal & Global:** *Local Search* menggabungkan lingkungan entitas dengan potongan teks terkait, sedangkan *Global Search* menjalankan *map-reduce* atas ringkasan komunitas untuk [Summarization](/catatan/summarization/) berbasis kueri.

| Pendekatan | Mekanisme Inti | Keunggulan Utama |
|---|---|---|
| RAG Vektor Standar | Pencarian kemiripan embedding atas potongan teks datar | Cepat dan murah; lemah pada kueri global lintas korpus |
| Microsoft GraphRAG | Graf entitas-relasi + komunitas Leiden + ringkasan hierarkis | Unggul pada kueri tematik global (*query-focused summarization*) |
| LightRAG | Pengambilan dua tingkat (*low-level* & *high-level*) + graf-vektor | Mendukung pembaruan indeks inkremental tanpa bangun ulang penuh |
| HippoRAG | Graf pengetahuan + *Personalized PageRank* ala indeks hipokampus | Unggul hingga 20% di QA *multi-hop*, 10–30× lebih hemat dari IRCoT |

> **⚠️ Batasan / Risiko**
>
> Pembangunan indeks graf penuh dan ringkasan komunitas memerlukan biaya token [Inference](/catatan/inference/) serta waktu prapemrosesan jauh lebih tinggi daripada RAG vektor biasa, terutama pada korpus dinamis bila tanpa pembaruan inkremental.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Microsoft GraphRAG:** Kerangka sumber terbuka modular untuk analisis korpus privat berskala besar yang menyediakan alur pengindeksan, penyetelan prompt, serta kueri lokal dan global.
- **Ekosistem Basis Data Graf:** Paket `neo4j-graphrag-python` memadukan graf pengetahuan Neo4j dengan pencarian vektor untuk membangun jalur pengambilan hibrida di Python.
- **Memori & Basis Pengetahuan:** Relevan untuk mengelola jejaring catatan terhubung seperti Personal Knowledge Management dan pengayaan [Agentic Memory](/catatan/agentic-memory/) guna menekan [Hallucination](/catatan/hallucination/) pada penalaran *multi-hop*.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Retrieval-Augmented Generation](/catatan/retrieval-augmented-generation/)
- **Terkait:** [Large Language Model](/catatan/large-language-model/), [Summarization](/catatan/summarization/), [Context Engineering](/catatan/context-engineering/), [Agentic Memory](/catatan/agentic-memory/)

---

## Sumber {#sumber}

- **[1]:** [From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130) — Usulan GraphRAG dari Microsoft yang memadukan ekstraksi graf pengetahuan dan ringkasan komunitas hierarkis untuk menjawab kueri global lintas korpus.
- **[2]:** [Graph Retrieval-Augmented Generation: A Survey](https://arxiv.org/abs/2408.08921) — Survei sistematis metodologi GraphRAG yang memetakan pengindeksan berbasis graf, pengambilan *subgraph*, dan pembangkitan jawaban untuk mengatasi keterbatasan RAG standar.
- **[3]:** [microsoft/graphrag (GitHub)](https://github.com/microsoft/graphrag) — Repositori sumber terbuka sistem Retrieval-Augmented Generation berbasis graf modular dari Microsoft.
- **[4]:** [Microsoft GraphRAG Documentation](https://microsoft.github.io/graphrag/) — Dokumentasi resmi arsitektur, alur pengindeksan, penyetelan prompt, dan mode kueri lokal maupun global di Microsoft GraphRAG.
- **[5]:** [LightRAG: Simple and Fast Retrieval-Augmented Generation](https://arxiv.org/abs/2410.05779) — Kerangka GraphRAG dengan pengambilan dua tingkat (*low-level* dan *high-level*), integrasi graf-vektor, dan algoritma pembaruan inkremental untuk data yang cepat berubah.
- **[6]:** [HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models](https://arxiv.org/abs/2405.14831) — Kerangka pengambilan terinspirasi indeks hipokampus yang memadukan LLM, graf pengetahuan, dan *Personalized PageRank* hingga 20% lebih unggul pada QA *multi-hop* serta 10–30× lebih hemat dari IRCoT.
- **[7]:** [From Louvain to Leiden: guaranteeing well-connected communities](https://www.nature.com/articles/s41598-019-41695-z) — Makalah *Scientific Reports* yang memperkenalkan algoritma Leiden untuk menjamin komunitas graf terhubung baik dan memperbaiki cacat konektivitas algoritma Louvain.
- **[8]:** [neo4j/neo4j-graphrag-python (GitHub)](https://github.com/neo4j/neo4j-graphrag-python) — Paket Python resmi Neo4j untuk membangun aplikasi GraphRAG berbasis graf pengetahuan dan pencarian vektor.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
