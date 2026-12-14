---
layout: note
title: "Quantization"
permalink: /catatan/quantization/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Teknik menekan biaya komputasi dan memori [Inference](/catatan/inference/) dengan menyimpan bobot dan aktivasi dalam presisi rendah, misalnya int8 alih-alih float32. Teknik ini membantu menjalankan [Large Language Model](/catatan/large-language-model/) pada perangkat terbatas. [1]

---

## Poin Utama {#poin-utama}

- **LLM.int8():** Memangkas memori inferensi [Transformer](/catatan/transformer/) menjadi separuh pada model hingga 175 miliar parameter tanpa penurunan kinerja. [2]
- **GPTQ:** Mengkuantisasi bobot model 175 miliar parameter ke 3–4 bit dalam sekitar empat jam GPU dengan penurunan akurasi yang dapat diabaikan. [3]
- **AWQ:** Melindungi 1% bobot terpenting dapat sangat mengurangi galat; pemilihannya berdasarkan distribusi aktivasi. [4]
- **QLoRA:** Melatih adaptor LoRA di atas model 4-bit beku sehingga model 65B dapat di-finetune pada satu GPU 48 GB. [5]
- **BitNet b1.58:** Bobot terner {-1, 0, 1} menyamai LLM presisi penuh berukuran dan bertoken latih sama. [6]
- **SelfQuant:** Qwen3.8-27B mengkuantisasi dirinya hingga rata-rata 3,88 bit dan meraih 80,11% di AIME24/25, 97,5% dari skor BF16; relevan bagi [Reasoning Model](/catatan/reasoning-model/). [7]

> **⚠️ Batasan / Risiko**
>
> Pada Qwen3-4B, kuantisasi dapat melemahkan safeguard, dan [Adversarial Suffix](/catatan/adversarial-suffix/) yang tidak berbahaya bagi model penuh dapat menembus model terkuantisasi. [8]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Presisi Ganda:** NestMSQ menyediakan bobot 4-bit dan 8-bit dari satu checkpoint untuk prefill dan decoding saat [Inference](/catatan/inference/). [9]
- **Presisi Rendah:** Pada 2 bit, CMPQ melampaui GPTQ dan AWQ yang jatuh mendekati akurasi acak pada keluarga Qwen3; lihat [Benchmark](/catatan/benchmark/). [10]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Machine Learning](/catatan/machine-learning/)
- **Terkait:** [Knowledge Distillation](/catatan/knowledge-distillation/), [Inference](/catatan/inference/), [AI Safety](/catatan/ai-safety/)

---

## Sumber {#sumber}

- **[1]:** [Quantization (Hugging Face Optimum)](https://huggingface.co/docs/optimum/concept_guides/quantization) — Panduan Hugging Face Optimum tentang konsep kuantisasi, skema int8/int4, dan kalibrasi.
- **[2]:** [LLM.int8()](https://arxiv.org/abs/2208.07339v2) — LLM.int8() memakai perkalian matriks Int8 dengan dekomposisi outlier untuk memangkas memori inferensi separuh tanpa degradasi.
- **[3]:** [GPTQ](https://arxiv.org/abs/2210.17323v2) — GPTQ: kuantisasi pasca-pelatihan satu langkah berbasis informasi orde kedua untuk model GPT hingga 3–4 bit.
- **[4]:** [AWQ](https://arxiv.org/abs/2306.00978v6) — AWQ melindungi bobot penting berdasarkan aktivasi untuk kuantisasi bobot rendah-bit LLM di perangkat.
- **[5]:** [QLoRA](https://arxiv.org/abs/2305.14314v1) — QLoRA melakukan fine-tuning adapter LoRA di atas model 4-bit beku sehingga model 65B muat di satu GPU 48GB.
- **[6]:** [The Era of 1-bit LLMs](https://arxiv.org/abs/2402.17764v1) — BitNet b1.58: LLM dengan bobot ternary {-1, 0, 1} yang menyamai kinerja presisi penuh.
- **[7]:** [SelfQuant](https://arxiv.org/abs/2611.40586v1) — SelfQuant menguji apakah model dapat mengkuantisasi dirinya sendiri tanpa bantuan model, API, atau label luar.
- **[8]:** [Jagged Robustness](https://arxiv.org/abs/2611.27424v1) — Mengaudit dampak kuantisasi pada pengaman, kepatuhan instruksi, etika, dan bias yang ternyata tidak merata.
- **[9]:** [NestMSQ](https://arxiv.org/abs/2611.39201v1) — NestMSQ menanamkan model presisi rendah di bit model presisi tinggi agar satu checkpoint melayani banyak presisi.
- **[10]:** [CMPQ](https://arxiv.org/abs/2611.39190v1) — CMPQ memperbaiki kalibrasi kuantisasi bobot pasca-pelatihan dibanding solver seperti GPTQ.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
