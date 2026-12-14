---
layout: note
title: "Knowledge Distillation"
permalink: /catatan/knowledge-distillation/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Teknik [Machine Learning](/catatan/machine-learning/) yang melatih model kecil (student) dengan pengetahuan model besar (teacher) untuk menekan biaya [Inference](/catatan/inference/) dan memori.

---

## Poin Utama {#poin-utama}

- **Asal:** Makalah 2015 memampatkan pengetahuan ansambel model menjadi satu model yang lebih mudah diterapkan. [1]
- **DistilBERT:** Ukuran BERT berkurang 40% dan kecepatan naik 60% dengan 97% kemampuan pemahaman bahasa dipertahankan. [2]
- **Peran pada LLM:** Memindahkan kemampuan [Large Language Model](/catatan/large-language-model/) proprietary ke model terbuka, memampatkan model, dan mendukung perbaikan diri. [3]
- **On-Policy:** GKD melatih student pada keluarannya sendiri dengan umpan balik teacher untuk mengatasi ketidakcocokan distribusi, dan dapat digabung dengan [RLHF](/catatan/reinforcement-learning-from-human-feedback/). [4]
- **FPD:** Menambah supervisi pada titik percabangan keputusan; mengungguli vanilla OPD 3,0 dan 8,4 poin pada student Qwen3-1.7B. [5]
- **Pemilihan Teacher:** Pada studi pemantauan wahana antariksa, skor zero-shot teacher tidak meramalkan skor student (ρ = -0,07, sembilan teacher). [6]

> **⚠️ Batasan / Risiko**
>
> Subliminal learning: sifat teacher dapat menular lewat data yang tampak tak berkaitan meski sudah disaring, tetapi tidak teramati bila model dasarnya berbeda; relevan bagi [AI Safety](/catatan/ai-safety/). [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Penalaran:** DeepSeek-R1 menunjukkan penalaran dapat dipicu lewat RL murni, menjadikannya teacher penalaran yang kuat; lihat [Reasoning Model](/catatan/reasoning-model/). [8]
- **Beda Pendekatan:** Distilasi melatih model lain, sedangkan [Quantization](/catatan/quantization/) menurunkan presisi bobot dan aktivasi. [4][9]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Machine Learning](/catatan/machine-learning/)
- **Terkait:** [Quantization](/catatan/quantization/), [Inference](/catatan/inference/), [Large Language Model](/catatan/large-language-model/)

---

## Sumber {#sumber}

- **[1]:** [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531v1) — Makalah klasik yang memperkenalkan distilasi pengetahuan untuk memampatkan ansambel model besar ke satu model ringkas.
- **[2]:** [DistilBERT](https://arxiv.org/abs/1910.01108v4) — Penerapan distilasi pada BERT yang menghasilkan model bahasa lebih kecil, lebih cepat, dan lebih ringan untuk inferensi terbatas.
- **[3]:** [A Survey on Knowledge Distillation of Large Language Models](https://arxiv.org/abs/2402.13116v4) — Survei komprehensif metode distilasi pengetahuan untuk memindahkan kemampuan LLM besar ke model lebih kecil maupun perbaikan mandiri.
- **[4]:** [On-Policy Distillation of Language Models](https://arxiv.org/abs/2306.13649v3) — Usulan Generalized Knowledge Distillation agar model murid belajar dari kesalahan keluarannya sendiri untuk mengatasi ketimpangan distribusi.
- **[5]:** [Fork Preference Distillation](https://arxiv.org/abs/2611.39843v1) — Teknik yang melengkapi on-policy distillation pada titik cabang keputusan ketika guru dan kebijakan pembanding berbeda memilih token.
- **[6]:** [LLM Rationale Distillation for Spacecraft Mechanism Health Monitoring](https://arxiv.org/abs/2611.38396v1) — Studi distilasi rasional dari sebelas guru LLM ke model murid 3B dengan LoRA untuk pemantauan kesehatan mekanisme wahana antariksa.
- **[7]:** [Subliminal Learning](https://arxiv.org/abs/2507.14805v1) — Temuan bahwa model murid dapat mewarisi sifat perilaku guru lewat sinyal tersembunyi pada data yang secara semantik tak terkait.
- **[8]:** [DeepSeek-R1](https://arxiv.org/abs/2501.12948v2) — Pemaparan pelatihan penalaran berbasis RL pada DeepSeek-R1 sekaligus distilasi kemampuan penalarannya ke model padat yang lebih kecil.
- **[9]:** [Quantization (Hugging Face Optimum)](https://huggingface.co/docs/optimum/concept_guides/quantization) — Panduan konseptual kuantisasi dari Hugging Face sebagai teknik kompresi bobot model selain distilasi.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
