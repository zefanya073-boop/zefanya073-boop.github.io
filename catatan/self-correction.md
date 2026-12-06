---
layout: note
title: "Self-Correction"
permalink: /catatan/self-correction/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kemampuan [Large Language Model](/catatan/large-language-model/) mengevaluasi dan merevisi keluaran awalnya sendiri untuk meningkatkan ketepatan. Efektivitasnya sangat bergantung pada keberadaan umpan balik eksternal dibandingkan koreksi intrinsik semata.

---

## Poin Utama {#poin-utama}

- **Batas Koreksi Intrinsik:** Tanpa umpan balik eksternal (seperti tes, kompiler, atau alat), LLM kesulitan memperbaiki penalaran secara intrinsik dan kinerjanya justru bisa menurun.
- **Refinemen Iteratif:** Pendekatan seperti Self-Refine menggilir generasi, umpan balik mandiri, dan penyempurnaan berulang pada tugas terstruktur maupun penulisan.
- **Pelatihan RL (SCoRe):** Pembelajaran penguatan multi-giliran (*multi-turn RL*) dapat melatih perilaku koreksi diri lebih efektif daripada penyetelan terawasi standar.
- **Bias pada Coding Agent:** Metode koreksi diri biasa cenderung memihak pilihan awal agen pada kasus [Specification Satisficing](/catatan/specification-satisficing/), sehingga membutuhkan verifikasi eksplisit seperti [SatisFix](/catatan/satisfix/).

> **⚠️ Batasan / Risiko**
>
> Tanpa verifikator objektif, koreksi diri dapat mengubah jawaban yang semula benar menjadi salah akibat bias konfirmasi atau perintah refleksi yang keliru.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Coding & Penalaran:** Paling efektif saat dipasangkan dengan hasil uji unit, linter, atau pesan galat dari [Agent Harness](/catatan/agent-harness/) pada [Coding Agent](/catatan/coding-agent/) dan [Reasoning Model](/catatan/reasoning-model/).
- **Di Wiki Ini:** Dirujuk oleh [Eliciting and Mitigating Specification Satisficing in Coding Agents](/catatan/eliciting-and-mitigating-specification-satisficing-in-coding-agents/), [Self-Evolving Memory](/catatan/self-evolving-memory/), dan [SatisFix](/catatan/satisfix/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Large Language Model](/catatan/large-language-model/)
- **Terkait:** [Reasoning Model](/catatan/reasoning-model/), [SatisFix](/catatan/satisfix/), [Specification Satisficing](/catatan/specification-satisficing/)

---

## Sumber {#sumber}

- **Makalah:** [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798v2) — Menunjukkan LLM belum mampu mengoreksi penalaran sendiri tanpa umpan balik eksternal, bahkan dapat memperburuk jawaban.
- **Makalah:** [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) — Self-Refine memperbaiki keluaran LLM secara iteratif dengan umpan balik dari model yang sama.
- **Makalah:** [Training Language Models to Self-Correct via Reinforcement Learning (SCoRe)](https://arxiv.org/abs/2409.12917) — SCoRe melatih kemampuan koreksi diri dengan RL multi-giliran memakai data buatan model sendiri.
- **Survei:** [Automatically Correcting Large Language Models: Surveying the Landscape](https://arxiv.org/abs/2308.03188) — Survei strategi koreksi otomatis LLM berdasarkan sumber umpan balik dan waktu koreksi.
- **Makalah:** [Eliciting and Mitigating Specification Satisficing in Coding Agents](https://arxiv.org/abs/2611.16289) — Mendefinisikan specification satisficing pada coding agent dan mengusulkan SatisFix untuk menguranginya.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
