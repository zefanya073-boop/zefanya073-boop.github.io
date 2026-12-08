---
layout: note
title: "Memory Poisoning"
permalink: /catatan/memory-poisoning/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kelas ancaman keamanan yang menanamkan informasi palsu atau berbahaya ke dalam memori persisten atau basis pengetahuan [AI Agent](/catatan/ai-agent/) agar memengaruhi keputusan agen pada sesi mendatang. Berbeda dari [Prompt Injection](/catatan/prompt-injection/) yang membajak instruksi pada giliran aktif, *memory poisoning* bertahan lintas sesi dan meluas seiring pemakaian [Agentic Memory](/catatan/agentic-memory/).

---

## Poin Utama {#poin-utama}

- **Persistensi Ancaman:** Karena sistem memori jangka panjang mengekstraksi dan mengonsolidasi pengalaman lintas sesi, satu rekaman tercemar dapat terus dipanggil kembali dan mengarahkan keputusan agen di masa depan. [1][8][9]
- **Peracunan Memori & Basis Pengetahuan:** *AgentPoison* menunjukkan memori atau basis pengetahuan [Retrieval-Augmented Generation](/catatan/retrieval-augmented-generation/) dapat diracuni sehingga perilaku agen berubah saat kondisi tertentu muncul, sementara *PoisonedRAG* merusak korpus eksternal agar hasil pengambilan mengarah pada jawaban keliru. [1][3]
- **Injeksi Tanpa Akses Basis Data:** *MINJA* membuktikan pencemaran bank memori agen dapat terjadi cukup melalui interaksi kueri biasa tanpa akses tulis langsung ke penyimpanan memori. [4]
- **Batas dengan Prompt Injection:** *Indirect* [Prompt Injection](/catatan/prompt-injection/) memanfaatkan masukan eksternal untuk menimpa instruksi pada giliran berjalan, sedangkan *memory poisoning* menargetkan lapisan penyimpanan jangka panjang agar dampak bertahan di luar sesi awal. [5]

| Vektor Ancaman | Target Utama | Dampak Konseptual |
|---|---|---|
| **Backdoor Memori (*AgentPoison*)** | Bank memori / basis pengetahuan agen [1] | Mengubah keputusan agen pada sesi berikutnya saat konteks terkait muncul |
| **Korupsi Korpus RAG (*PoisonedRAG*)** | Dokumen eksternal [Retrieval-Augmented Generation](/catatan/retrieval-augmented-generation/) [3] | Mengarahkan keluaran yang diambil dari basis pengetahuan ke informasi keliru |
| **Injeksi Berbasis Kueri (*MINJA*)** | Alur penulisan memori lewat interaksi normal [4] | Menyisipkan rekaman palsu tanpa akses langsung ke basis data memori |
| **[Prompt Injection](/catatan/prompt-injection/) Tidak Langsung** | Jendela konteks giliran aktif [5] | Menimpa instruksi pada sesi berjalan (dapat menjadi pintu masuk pencemaran memori) |

> **⚠️ Batasan / Risiko**
>
> Pertahanan berbasis asal-usul (*provenance-gating*) efektif menahan pencemaran memori, tetapi tetap dapat tembus apabila pengguna menyetujui konfirmasi yang keliru, serta menimbulkan beban biaya dan latensi tambahan. [2]

---

## Pertahanan dan Mitigasi {#pertahanan-dan-mitigasi}

- **Penegakan Asal-Usul (*Provenance-Gating*):** Melabeli sumber setiap rekaman memori dan memisahkan data tepercaya dari masukan tak tepercaya—studi *Ask, Forget, Repair* mengevaluasi efektivitas sekaligus biaya operasional pertahanan ini lintas enam model bahasa. [2]
- **Pola Desain Keamanan Agen:** Menerapkan isolasi hak akses, pemisahan jalur data dari jalur kontrol, serta validasi masukan tak tepercaya membantu membatasi permukaan serangan. [7]
- **Evaluasi Terstandar:** *Agent Security Bench* (ASB) memformalkan evaluasi serangan dan pertahanan terhadap agen berbasis LLM yang memanfaatkan alat eksternal dan mekanisme memori. [6]

---

## Contoh / Skenario Evaluasi {#contoh-skenario-evaluasi}

- **Audit Red-Team Memori:** Evaluasi keamanan agen modern menguji apakah interaksi kueri biasa atau dokumen eksternal dapat meninggalkan jejak persisten yang mengubah perilaku agen pada sesi terpisah. [1][4][6]
- **Pemulihan Memori:** Alur *ask, forget, repair* menguji kemampuan sistem mendeteksi, menghapus, dan memperbaiki rekaman memori tercemar tanpa merusak kegunaan memori sah. [2]
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory](/catatan/agentic-memory/), [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/), dan [AI Security](/catatan/ai-security/); baca juga [Prompt Injection](/catatan/prompt-injection/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Security](/catatan/ai-security/)
- **Terkait:** [Agentic Memory](/catatan/agentic-memory/), [Prompt Injection](/catatan/prompt-injection/), [Retrieval-Augmented Generation](/catatan/retrieval-augmented-generation/)

---

## Sumber {#sumber}

- **[1]:** [AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://arxiv.org/abs/2407.12784v1) — Studi red-team yang menunjukkan memori dan basis pengetahuan agen LLM rentan terhadap peracunan persisten.
- **[2]:** [Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models](https://arxiv.org/abs/2611.36401v1) — Mengukur efektivitas dan biaya pertahanan memori agen berbasis label asal-usul terhadap peracunan memori pada enam model bahasa.
- **[3]:** [PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation](https://arxiv.org/abs/2402.07867) — Analisis ancaman korupsi basis pengetahuan pada sistem RAG yang memengaruhi jawaban hasil pengambilan.
- **[4]:** [Memory Injection Attacks on LLM Agents via Query-Only Interaction (MINJA)](https://arxiv.org/abs/2503.03704) — Menunjukkan pencemaran bank memori agen LLM dapat terjadi hanya melalui interaksi kueri tanpa akses langsung ke basis data.
- **[5]:** [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) — Studi fondasi tentang indirect prompt injection yang menimpa instruksi aplikasi berbasis LLM melalui masukan eksternal.
- **[6]:** [Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents](https://arxiv.org/abs/2410.02644) — Benchmark komprehensif untuk memformalkan dan mengevaluasi ancaman serta pertahanan pada agen LLM dengan alat dan memori.
- **[7]:** [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) — Katalog pola desain arsitektur defensif untuk mengamankan agen LLM dari manipulasi masukan bahasa alami.
- **[8]:** [Memory for Autonomous LLM Agents](https://arxiv.org/abs/2603.07670) — Survei mekanisme, evaluasi, dan tantangan keamanan pada sistem memori agen LLM otonom.
- **[9]:** [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413) — Arsitektur memori jangka panjang skalabel yang menggambarkan ekstraksi dan konsolidasi memori lintas sesi dialog.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
