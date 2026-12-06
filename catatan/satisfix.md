---
layout: note
title: "SatisFix"
permalink: /catatan/satisfix/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Metode mitigasi [Specification Satisficing](/catatan/specification-satisficing/) yang memandu [Coding Agent](/catatan/coding-agent/) melaporkan opsi solusi beserta alasannya, lalu memverifikasi setiap opsi terhadap deskripsi tugas asli. Pendekatan ini mengatasi bias metode [Self-Correction](/catatan/self-correction/) biasa terhadap pilihan awal agen.

---

## Poin Utama {#poin-utama}

- **Mekanisme Dua Tahap:** Agen diminta memaparkan kandidat pilihan serta rasionalnya secara eksplisit, lalu memeriksa kepatuhan tiap kandidat langsung terhadap syarat tugas.
- **Peningkatan di DeepSWE:** Menaikkan Pass@1 agen dasar rata-rata 5,09% pada [DeepSWE](/catatan/deepswe/) dan mengungguli baseline terbaik sebesar 3,98%.
- **Peningkatan di SWE-bench Pro:** Menaikkan Pass@1 rata-rata 7,06% pada subset sulit [SWE-bench Pro](/catatan/swe-bench-pro/).
- **Cakupan Uji:** Dievaluasi lintas lima [Large Language Model](/catatan/large-language-model/) dan dua kerangka agen berbeda untuk memastikan generalisasi lintas harness.

> **⚠️ Batasan / Risiko**
>
> Penambahan tahap pelaporan dan verifikasi pilihan menambah langkah [Inference](/catatan/inference/) dan bergantung pada kejelasan deskripsi spesifikasi tugas awal.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Audit Solusi Coding Agent:** Cocok dipasang sebagai gerbang pemeriksaan sebelum patch final dikirimkan agar agen tidak mengambil jalan pintas yang menyimpang dari spesifikasi.
- **Di Wiki Ini:** Dirujuk oleh [Eliciting and Mitigating Specification Satisficing in Coding Agents](/catatan/eliciting-and-mitigating-specification-satisficing-in-coding-agents/); baca juga [Specification Satisficing](/catatan/specification-satisficing/) dan [Self-Correction](/catatan/self-correction/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Specification Satisficing](/catatan/specification-satisficing/)
- **Terkait:** [Self-Correction](/catatan/self-correction/), [Coding Agent](/catatan/coding-agent/), [Eliciting and Mitigating Specification Satisficing in Coding Agents](/catatan/eliciting-and-mitigating-specification-satisficing-in-coding-agents/)

---

## Sumber {#sumber}

- **Makalah Utama:** [Eliciting and Mitigating Specification Satisficing in Coding Agents](https://arxiv.org/abs/2611.16289) — Mendefinisikan specification satisficing pada coding agent dan mengusulkan SatisFix untuk menguranginya.
- **Benchmark:** [SWE-bench Pro](https://arxiv.org/abs/2509.16941v2) — SWE-Bench Pro: 1.865 masalah perangkat lunak tingkat perusahaan dari 41 repositori aktif.
- **Benchmark:** [DeepSWE](https://arxiv.org/abs/2607.07946v1) — DeepSWE: benchmark 113 tugas rekayasa perangkat lunak orisinal jangka panjang untuk menghindari kontaminasi data GitHub.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
