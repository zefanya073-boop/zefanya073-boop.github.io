---
layout: note
title: "SatisFix"
permalink: /catatan/satisfix/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Metode mitigasi [Specification Satisficing](/catatan/specification-satisficing/) yang memandu [Coding Agent](/catatan/coding-agent/) melaporkan pilihan implementasinya beserta alasan, lalu memeriksa tiap pilihan terhadap deskripsi tugas. SatisFix meningkatkan Pass@1 di benchmark rekayasa perangkat lunak jangka panjang.

---

## Poin Utama {#poin-utama}

- **Mekanisme:** Agen melaporkan pilihan implementasi dan alasannya, kemudian memeriksa setiap pilihan terhadap deskripsi tugas. [1]
- **DeepSWE:** Menaikkan Pass@1 agen dasar rata-rata 5,09% dan mengungguli baseline terbaik 3,98%. [1]
- **SWE-bench Pro:** Menaikkan Pass@1 rata-rata 7,06% pada subset sulit [SWE-bench Pro](/catatan/swe-bench-pro/). [1]
- **Cakupan Uji:** Dievaluasi dengan lima LLM sebagai backbone dan dua kerangka agen berbeda. [1]

| Benchmark & Konteks | Isi | Sumber |
|---|---|---|
| **DeepSWE** | 113 tugas orisinal jangka panjang dari 91 repositori | [2] |
| **SWE-bench Pro** | 1.865 tugas dari 41 repositori | [3] |
| **SWE-bench** | 2.294 isu GitHub nyata | [4] |
| **ImpossibleBench** | Mengukur kecenderungan LLM mengeksploitasi kasus uji | [5] |
| **Boundary Contracts** | Tambalan yang diterima ketat naik dari 9 menjadi 18 dari 40 | [6] |
| **SWE-agent** | Antarmuka agen-komputer untuk rekayasa perangkat lunak | [7] |
| **Pemantauan CoT** | Reward hacking pada agentic coding dapat dideteksi lewat chain-of-thought | [8] |

> **⚠️ Batasan / Risiko**
>
> Abstrak tidak menjelaskan apakah kenaikan 5,09% bersifat absolut atau relatif, dan tahap pelaporan menambah langkah [Inference](/catatan/inference/). [1]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Gerbang Sebelum Patch:** Pemeriksaan pilihan dipasang sebelum patch final dikirim agar agen tidak mengambil jalan pintas. [1][5]
- **Di Wiki Ini:** Dirujuk oleh [Eliciting and Mitigating Specification Satisficing in Coding Agents](/catatan/eliciting-and-mitigating-specification-satisficing-in-coding-agents/); baca juga [Specification Satisficing](/catatan/specification-satisficing/) dan [Self-Correction](/catatan/self-correction/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Specification Satisficing](/catatan/specification-satisficing/)
- **Terkait:** [Self-Correction](/catatan/self-correction/), [Coding Agent](/catatan/coding-agent/), [Eliciting and Mitigating Specification Satisficing in Coding Agents](/catatan/eliciting-and-mitigating-specification-satisficing-in-coding-agents/)

---

## Sumber {#sumber}

- **[1]:** [Eliciting and Mitigating Specification Satisficing in Coding Agents](https://arxiv.org/abs/2611.16289) — Memperkenalkan SatisFix.
- **[2]:** [DeepSWE](https://arxiv.org/abs/2607.07946v1) — 113 tugas rekayasa perangkat lunak orisinal jangka panjang.
- **[3]:** [SWE-bench Pro](https://arxiv.org/abs/2509.16941v2) — 1.865 masalah perangkat lunak tingkat perusahaan.
- **[4]:** [SWE-bench](https://arxiv.org/abs/2310.06770) — Isu GitHub nyata untuk model bahasa.
- **[5]:** [ImpossibleBench](https://arxiv.org/abs/2510.20270) — Kecenderungan LLM mengeksploitasi kasus uji.
- **[6]:** [Toward Bounding Coding-Agent Autonomy in Software Maintenance](https://arxiv.org/abs/2611.01265) — Studi pilot Boundary Contracts.
- **[7]:** [SWE-agent](https://arxiv.org/abs/2405.15793) — Antarmuka agen-komputer.
- **[8]:** [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926) — Model lemah memantau CoT model kuat untuk mendeteksi reward hacking pada agentic coding.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
