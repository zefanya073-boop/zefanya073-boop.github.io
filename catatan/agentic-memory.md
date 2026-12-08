---
layout: note
title: "Agentic Memory"
permalink: /catatan/agentic-memory/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Mekanisme agar [AI Agent](/catatan/ai-agent/) menyimpan, mengonsolidasi, mengambil, dan memakai ulang pengalaman secara persisten lintas interaksi dan tugas. Pendekatan ini berbeda dari memori parametrik bawaan LLM, RAG statis, maupun [Context Compaction](/catatan/context-compaction/) yang hanya memadatkan riwayat di dalam batas jendela konteks aktif.

---

## Poin Utama {#poin-utama}

- **Taksonomi Memori:** Kerangka arsitektur kognitif (CoALA) dan survei memori agen memetakan memori ke dalam memori kerja jangka pendek serta memori jangka panjang (episodik, semantik, dan prosedural) yang saling berinteraksi dengan pengambilan keputusan. [3][4][5][6]
- **Bentuk dan Dinamika:** Survei 2025–2026 membedakan memori agentik dari RAG dan [Context Engineering](/catatan/context-engineering/) karena memori bersifat dinamis—terus diekstraksi, diperbarui, dan dikonsolidasi dari pengalaman agen sendiri. [3][4][5]
- **Pembeda dengan Topik Terkait:** [Latent Memory](/catatan/latent-memory/) menginternalisasi pengalaman ke representasi ruang laten (seperti TIMA) [2], [Self-Evolving Memory](/catatan/self-evolving-memory/) menyoroti evolusi mandiri struktur memori, sedangkan [Memory Poisoning](/catatan/memory-poisoning/) mengkaji serangan injeksi pada memori persisten. [3][4]

| Jenis / Struktur Memori | Peran Utama | Contoh Representasi |
|---|---|---|
| **Memori Kerja (*Working*)** | Menyimpan state aktif tugas berjalan di jendela konteks | Riwayat giliran aktif, keluaran alat sementara [6] |
| **Memori Episodik** | Merekam pengalaman konkret dan urutan peristiwa masa lalu | Aliran memori (*memory stream*) & catatan refleksi [7][8] |
| **Memori Semantik** | Menyimpan fakta, entitas, dan pengetahuan abstrak lintas sesi | Jaringan catatan tertaut (A-MEM) & ekstraksi fakta (Mem0) [1][10] |
| **Memori Prosedural** | Menyimpan keterampilan, aturan kerja, dan pola aksi | Kode alat, prompt teruji, dan kebijakan tindakan [6] |
| **Graf Pengetahuan Temporal** | Melacak perubahan fakta dan relasi dari waktu ke waktu | Graf temporal berbasis waktu (Zep) [9] |

> **⚠️ Batasan / Risiko**
>
> Survei empiris mencatat banyak benchmark memori mulai jenuh sementara biaya komputasi dan latensi sistem tinggi; di sisi lain, memori persisten membuka permukaan serangan [Memory Poisoning](/catatan/memory-poisoning/) yang dapat memengaruhi keputusan sesi berikutnya. [3][4]

---

## Siklus Hidup dan Arsitektur Sistem {#siklus-hidup-dan-arsitektur-sistem}

- **Siklus Hidup Memori:** Sistem memori agentik umumnya mencakup ekstraksi informasi relevan dari interaksi, konsolidasi pengalaman episodik menjadi pengetahuan semantik, pengambilan (*retrieval*) kontekstual, serta pembaruan atau pelupaan informasi usang. [3][5][10]
- **Arsitektur Kognitif & Refleksi:** CoALA menyusun kerangka sistematis agen bahasa berbasis memori modular dan ruang aksi [6], *Generative Agents* memadukan aliran memori dengan refleksi untuk menghasilkan perilaku konsisten [7], dan Reflexion menyimpan umpan balik verbal episodik agar agen belajar dari kesalahan tanpa memperbarui bobot model [8].
- **Arsitektur Produksi & Jaringan:** A-MEM mengorganisasi memori secara dinamis sebagai jaringan catatan tertaut ala Zettelkasten [1], Zep membangun layanan lapisan memori berbasis graf pengetahuan temporal untuk kebutuhan perusahaan [9], sedangkan Mem0 mengekstraksi dan mengonsolidasi memori jangka panjang secara skalabel lintas sesi dialog [10].

---

## Contoh / Penerapan {#contoh-penerapan}

- **Asisten Lintas Sesi:** Memori jangka panjang menjaga konsistensi preferensi pengguna, fakta entitas, dan hasil keputusan di seluruh sesi percakapan panjang. [9][10]
- **Belajar dari Uji Coba:** Agen berbasis refleksi menyimpan catatan kegagalan dari lingkungan eksternal (seperti kompilator atau API) untuk memperbaiki percobaan berikutnya. [8]
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/), [Self-Evolving Memory](/catatan/self-evolving-memory/), dan [Context Compaction](/catatan/context-compaction/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Context Compaction](/catatan/context-compaction/), [Context Management](/catatan/context-management/), [Memory Poisoning](/catatan/memory-poisoning/), [Latent Memory](/catatan/latent-memory/), [Self-Evolving Memory](/catatan/self-evolving-memory/), [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/)

---

## Sumber {#sumber}

- **[1]:** [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110v11) — A-MEM mengorganisasi memori agen LLM secara dinamis sebagai jaringan catatan tertaut yang terinspirasi Zettelkasten.
- **[2]:** [TIMA: Test-Time Internalization for Agentic Memory](https://arxiv.org/abs/2611.35707v1) — TIMA menginternalisasi pengalaman agen ke dalam memori laten yang diperbarui pada waktu uji.
- **[3]:** [Memory for Autonomous LLM Agents](https://arxiv.org/abs/2603.07670) — Survei mekanisme, evaluasi, dan arah riset memori untuk agen LLM otonom.
- **[4]:** [Anatomy of Agentic Memory](https://arxiv.org/abs/2602.19320) — Taksonomi memori agentik dan analisis empiris kelemahan benchmark, metrik, serta biaya sistem.
- **[5]:** [Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564) — Survei yang merapikan bentuk, fungsi, dan dinamika memori agen serta membedakannya dari RAG dan context engineering.
- **[6]:** [Cognitive Architectures for Language Agents (CoALA)](https://arxiv.org/abs/2309.02427) — Kerangka arsitektur kognitif untuk agen bahasa yang memetakan memori modular, ruang aksi, dan proses pengambilan keputusan.
- **[7]:** [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442) — Memperkenalkan agen generatif yang menyimpan pengalaman dalam aliran memori dan menyintesiskannya menjadi refleksi untuk simulasi perilaku konsisten.
- **[8]:** [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) — Kerangka pembelajaran berbasis umpan balik verbal yang disimpan dalam memori episodik agar agen belajar dari kesalahan tanpa mengubah bobot LLM.
- **[9]:** [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956) — Layanan lapisan memori agen AI berbasis graf pengetahuan temporal yang dirancang untuk skenario evaluasi dan penggunaan perusahaan.
- **[10]:** [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413) — Arsitektur memori skalabel yang secara dinamis mengekstraksi dan mengonsolidasi informasi untuk menjaga konsistensi dialog multi-sesi.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
