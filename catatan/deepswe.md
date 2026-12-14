---
layout: note
title: "DeepSWE"
permalink: /catatan/deepswe/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [Benchmark](/catatan/benchmark/) berisi 113 tugas rekayasa perangkat lunak orisinal berjangka panjang untuk mengevaluasi [Coding Agent](/catatan/coding-agent/). DeepSWE dirancang untuk menghindari dua kelemahan benchmark gaya SWE-bench: kontaminasi data pelatihan dan penilaian yang bergantung pada tes bawaan satu perbaikan tertentu.

---

## Poin Utama {#poin-utama}

- **Data Orisinal:** Tugas ditulis dari nol pada 91 repositori sumber terbuka aktif dalam lima bahasa dan tidak pernah dikirim ke repositori asal, sehingga solusi rujukan tidak masuk data latih. [1]
- **Verifikator Manual:** Setiap tugas dinilai verifikator tulisan tangan yang memeriksa fungsionalitas yang diminta dan menerima implementasi apa pun yang menyediakannya. [1]
- **Penilaian Lebih Andal:** Juri LLM independen berbeda pendapat dengan verifikator DeepSWE hanya 1,4%, dibanding 32,4% dengan tes bawaan SWE-Bench Pro. [1]
- **Lebih Berat:** Meski prompt-nya sekitar separuh panjang prompt SWE-Bench Pro, solusi rujukannya menyentuh kode 5,5x lebih banyak. [1]

| Benchmark | Sumber Tugas | Skala | Sumber |
|---|---|---|---|
| **SWE-bench** | Issue dan pull request GitHub nyata | 2.294 masalah, 12 repositori Python | [2] |
| **[SWE-bench Pro](/catatan/swe-bench-pro/)** | Repositori tingkat perusahaan, sebagian tertutup | 1.865 masalah, 41 repositori | [3] |
| **DeepSWE** | Ditulis dari nol, tidak dipublikasikan ke hulu | 113 tugas, 91 repositori, 5 bahasa | [1] |

> **⚠️ Batasan / Risiko**
>
> Tes bawaan dari perbaikan yang di-merge ditulis untuk mengonfirmasi satu solusi tertentu, sehingga dapat menggagalkan solusi alternatif yang benar atau meloloskan solusi yang belum lengkap. [1]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Specification Satisficing:** DeepSWE dipakai bersama SWE-bench Pro untuk mengevaluasi [SatisFix](/catatan/satisfix/) dengan lima LLM dan dua kerangka agen. [4]
- **Kerangka Agen:** Antarmuka agen-komputer khusus SWE-agent [5], platform terbuka OpenHands [6], dan pendekatan Agentless tanpa agen otonom [7] adalah pendekatan umum yang diuji pada benchmark gaya SWE-bench.
- **Horizon Tugas:** Tugas rekayasa panjang menjadi ukuran kemajuan AI; horizon tugas 50% model frontier berlipat ganda sekitar tiap tujuh bulan. [8]
- **Di Wiki Ini:** Dirujuk oleh [Eliciting and Mitigating Specification Satisficing in Coding Agents](/catatan/eliciting-and-mitigating-specification-satisficing-in-coding-agents/) dan [SatisFix](/catatan/satisfix/); baca juga [Specification Satisficing](/catatan/specification-satisficing/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [SWE-bench Pro](/catatan/swe-bench-pro/), [SatisFix](/catatan/satisfix/), [Coding Agent](/catatan/coding-agent/), [Specification Satisficing](/catatan/specification-satisficing/)

---

## Sumber {#sumber}

- **[1]:** [DeepSWE: Measuring Frontier Coding Agents on Original, Long-Horizon Engineering Tasks](https://arxiv.org/abs/2607.07946v1) — DeepSWE: benchmark 113 tugas rekayasa perangkat lunak orisinal jangka panjang untuk menghindari kontaminasi data GitHub.
- **[2]:** [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770v3) — SWE-bench: 2.294 masalah dari issue GitHub nyata di 12 repositori Python untuk menguji model bahasa.
- **[3]:** [SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks?](https://arxiv.org/abs/2509.16941v2) — SWE-Bench Pro: 1.865 masalah perangkat lunak tingkat perusahaan dari 41 repositori aktif.
- **[4]:** [Eliciting and Mitigating Specification Satisficing in Coding Agents](https://arxiv.org/abs/2611.16289) — Mendefinisikan specification satisficing pada coding agent dan mengusulkan SatisFix untuk menguranginya.
- **[5]:** [SWE-agent](https://arxiv.org/abs/2405.15793) — Menunjukkan antarmuka agen-komputer khusus meningkatkan kemampuan agen LM menyelesaikan tugas rekayasa perangkat lunak.
- **[6]:** [OpenHands](https://arxiv.org/abs/2407.16741) — Platform terbuka untuk agen AI pengembang perangkat lunak yang menulis kode, memakai command line, dan menjelajah web.
- **[7]:** [Agentless](https://arxiv.org/abs/2407.01489) — Mempertanyakan perlunya agen otonom kompleks dengan pendekatan tanpa agen untuk menyelesaikan masalah perangkat lunak.
- **[8]:** [Measuring AI Ability to Complete Long Software Tasks](https://arxiv.org/abs/2503.14499) — Mengusulkan metrik horizon tugas 50% dan menemukan horizon model frontier berlipat ganda sekitar tiap tujuh bulan.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
