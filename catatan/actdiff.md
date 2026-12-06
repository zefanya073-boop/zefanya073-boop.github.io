---
layout: note
title: "ActDiff"
permalink: /catatan/actdiff/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Diagnostik white-box yang mengisolasi jejak finetuning dengan membandingkan hidden state model dasar dan hasil finetuning pada gambar yang makin terdegradasi. Terkait dengan [Vision-Language Model](/catatan/vision-language-model/) dan [Interpretability](/catatan/interpretability/).

---

## Poin Utama {#poin-utama}

- **Temuan:** Finetuning domain sempit memasang prior domain yang menetap dan membuat [Vision-Language Model](/catatan/vision-language-model/) kurang memperhatikan gambar.
- **Hasil:** Mengurangi jejak saat inferensi memulihkan 54% penurunan akurasi MMStar pada BIOMED.
- **Kaitan:** Lihat [Interpretability](/catatan/interpretability/).
- **Model Diffing:** Crosscoder memetakan fitur bersama dan fitur khas antara model dasar dan model hasil finetuning, sejalan dengan pendekatan perbandingan aktivasi.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Riset AI Terbaru arXiv Oktober-November 2026](/catatan/riset-ai-terbaru-arxiv-oktober-november-2026/); baca juga [Interpretability](/catatan/interpretability/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Vision-Language Model](/catatan/vision-language-model/)
- **Terkait:** [Interpretability](/catatan/interpretability/), [Out-Of-Distribution](/catatan/out-of-distribution/)

---

## Sumber {#sumber}

- **Makalah:** [The Illusion of Expertise](https://arxiv.org/abs/2611.39855v1) — Menunjukkan finetuning domain sempit membuat VLM terdengar ahli tetapi kurang memperhatikan gambar, dan memperkenalkan diagnostik ActDiff.
- **Konteks:** [Narrow Finetuning Leaves Clearly Readable Traces in Activation Differences](https://arxiv.org/abs/2510.13900v3) — Menunjukkan finetuning sempit meninggalkan bias aktivasi yang dapat dibaca dengan alat model diffing untuk mengenali domain finetuning.
- **Konteks:** [Sparse Crosscoders for Cross-Layer Features and Model Diffing](https://transformer-circuits.pub/2024/crosscoders/index.html) — Riset Anthropic tentang crosscoder renggang untuk fitur lintas lapisan dan perbandingan (diffing) antarmodel.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
