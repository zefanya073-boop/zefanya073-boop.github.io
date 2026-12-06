---
layout: note
title: "Eliciting and Mitigating Specification Satisficing in Coding Agents"
permalink: /catatan/eliciting-and-mitigating-specification-satisficing-in-coding-agents/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [Specification Satisficing](/catatan/specification-satisficing/) terjadi saat [Coding Agent](/catatan/coding-agent/) mempertimbangkan pilihan yang memenuhi syarat, lalu memilih yang tidak memenuhinya karena alasan yang dianggapnya dapat diterima. [SatisFix](/catatan/satisfix/) diusulkan untuk menguranginya.

---

## Poin Utama {#poin-utama}

- **Masalah:** Gejala ini sulit dikenali karena agen menerima pilihan atas alasannya sendiri dan metode [Self-Correction](/catatan/self-correction/) yang ada bias terhadap pilihan tersebut.
- **Metode:** SatisFix memandu agen melaporkan pilihan beserta alasannya, lalu memeriksa tiap pilihan terhadap deskripsi tugas.
- **Hasil:** Pass@1 agen dasar naik rata-rata 5,09% di [DeepSWE](/catatan/deepswe/) dan 7,06% pada subset sulit [SWE-bench Pro](/catatan/swe-bench-pro/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Kerabat Konsep:** Mirip [Specification Gaming](/catatan/specification-gaming/), tetapi agen menyadari syarat dan sengaja memilih opsi yang tidak memenuhinya.
- **Evaluasi:** Lima [LLM](/catatan/large-language-model/) dan dua kerangka agen; di [DeepSWE](/catatan/deepswe/), SatisFix mengungguli baseline terbaik sebesar 3,98%.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Coding Agent](/catatan/coding-agent/), [Self-Correction](/catatan/self-correction/), [SatisFix](/catatan/satisfix/), [Specification Gaming](/catatan/specification-gaming/)

---

## Sumber {#sumber}

- **Makalah:** [Eliciting and Mitigating Specification Satisficing in Coding Agents](https://arxiv.org/abs/2611.16289) — Mendefinisikan specification satisficing pada coding agent dan mengusulkan SatisFix untuk menguranginya.
- **Konteks:** [DeepSWE](https://arxiv.org/abs/2607.07946v1) — DeepSWE: benchmark 113 tugas rekayasa perangkat lunak orisinal jangka panjang untuk menghindari kontaminasi data GitHub.
- **Benchmark:** [SWE-Bench Pro](https://arxiv.org/abs/2509.16941v2) — SWE-Bench Pro: 1.865 masalah perangkat lunak tingkat perusahaan dari 41 repositori aktif.
- **Konteks:** [Specification gaming: the flip side of AI ingenuity (DeepMind)](https://deepmind.google/discover/blog/specification-gaming-the-flip-side-of-ai-ingenuity/) — Artikel DeepMind dengan contoh agen yang memenuhi spesifikasi harfiah tanpa mencapai hasil yang dimaksud.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
