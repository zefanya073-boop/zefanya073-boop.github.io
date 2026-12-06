---
layout: note
title: "Local LLM"
permalink: /catatan/local-llm/
---
*Status: `mature` · Diperbarui: 2026-12-06*

> **💡 Inti**
>
> Menjalankan [Large Language Model](/catatan/large-language-model/) langsung di laptop atau PC sendiri tanpa layanan cloud, sehingga data tetap di perangkat, bisa dipakai offline, dan bebas biaya per token. Kuncinya adalah runtime efisien seperti llama.cpp dan model yang dikecilkan lewat [Quantization](/catatan/quantization/) agar muat di RAM atau VRAM.

---

## Poin Utama {#poin-utama}

- **Runtime Inti:** llama.cpp bertujuan menjalankan inferensi LLM dengan pengaturan minimal dan kinerja mutakhir di beragam perangkat keras, dan menyediakan server API yang kompatibel dengan OpenAI.
- **Format GGUF:** Format biner penerus GGML, GGMF, dan GGJT yang memuat semua informasi untuk memuat model dalam satu file, cepat dimuat, dan mendukung `mmap`.
- **Aplikasi Siap Pakai:** Ollama menjalankan model dengan satu perintah (`ollama run`) dan REST API di `localhost:11434`, sedangkan LM Studio menyediakan antarmuka chat, unduhan model dari Hugging Face, dan endpoint mirip OpenAI di macOS, Windows, dan Linux.
- **Kuantisasi:** Menurunkan presisi bobot (misalnya dari float 32-bit ke integer 4-bit) memperkecil model dan dapat mempercepat inferensi, dengan penurunan akurasi yang diukur lewat perplexity atau KL divergence.

| Metode Kuantisasi | Ide Inti | Hasil Kunci |
|---|---|---|
| LLM.int8() | Perkalian matriks Int8 dengan penanganan fitur outlier | Memori inferensi turun separuh tanpa penurunan kinerja |
| GPTQ | Kuantisasi satu kali berbasis informasi orde kedua | 3–4 bit per bobot; model 175B muat di satu GPU |
| AWQ | Melindungi bobot penting berdasarkan distribusi aktivasi | Melindungi 1% bobot penting sangat menekan galat |
| GGUF `Q4_K_M` dll. | Tipe kuantisasi bawaan llama.cpp lewat `llama-quantize` | Ukuran turun, akurasi dipantau dengan perplexity/KLD |

> **⚠️ Batasan / Risiko**
>
> Model lokal dibatasi RAM dan VRAM: LM Studio menyarankan minimal 16 GB RAM dan 4 GB VRAM khusus, sehingga perangkat kecil harus memakai model lebih kecil atau kuantisasi lebih agresif yang dapat menurunkan kualitas dibanding model cloud.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Chat Pribadi Offline:** `ollama run <model>` atau LM Studio menjalankan asisten chat sepenuhnya di perangkat sehingga dokumen sensitif tidak dikirim ke server pihak ketiga.
- **Backend Aplikasi Lokal:** Server llama.cpp atau REST API Ollama dapat menggantikan API cloud untuk [AI Agent](/catatan/ai-agent/) dan [Retrieval-Augmented Generation](/catatan/retrieval-augmented-generation/) yang berjalan di mesin sendiri.
- **Fine-tuning Hemat:** QLoRA melatih adaptor LoRA di atas model 4-bit sehingga model 65B dapat di-fine-tune di satu GPU 48 GB.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Large Language Model](/catatan/large-language-model/)
- **Terkait:** [On-Device AI](/catatan/on-device-ai/), [Quantization](/catatan/quantization/), [Knowledge Distillation](/catatan/knowledge-distillation/), [Machine Learning](/catatan/machine-learning/)

---

## Sumber {#sumber}

- **[1]:** [llama.cpp (GitHub)](https://github.com/ggml-org/llama.cpp) — Pustaka inferensi LLM C/C++ yang bertujuan berjalan dengan pengaturan minimal dan kinerja mutakhir di beragam perangkat keras.
- **[2]:** [GGUF specification (ggml)](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md) — Spesifikasi format biner GGUF, penerus GGML/GGMF/GGJT yang memuat semua informasi model dan mendukung pemuatan cepat lewat mmap.
- **[3]:** [llama.cpp quantize README](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md) — Panduan `llama-quantize` yang menjelaskan kuantisasi bobot, tipe seperti Q4_K_M, dan pengukuran akurasi lewat perplexity serta KLD.
- **[4]:** [Ollama (GitHub)](https://github.com/ollama/ollama) — Alat untuk menjalankan model terbuka secara lokal dengan perintah `ollama run` dan REST API di localhost:11434.
- **[5]:** [LM Studio Docs](https://lmstudio.ai/docs/app) — Aplikasi desktop untuk mengunduh, menjalankan, dan menyajikan LLM lokal di macOS, Windows, dan Linux, dengan kebutuhan sistem yang disarankan.
- **[6]:** [LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale](https://arxiv.org/abs/2208.07339) — Perkalian matriks Int8 yang memangkas separuh memori inferensi transformer tanpa penurunan kinerja.
- **[7]:** [GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers](https://arxiv.org/abs/2210.17323) — Kuantisasi satu kali ke 3–4 bit per bobot yang memungkinkan model 175 miliar parameter berjalan di satu GPU.
- **[8]:** [AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration](https://arxiv.org/abs/2306.00978) — Kuantisasi bobot bit rendah ramah perangkat keras yang melindungi 1% bobot penting berdasarkan distribusi aktivasi untuk LLM di perangkat.
- **[9]:** [QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314) — Fine-tuning adaptor LoRA di atas model 4-bit beku sehingga model 65B dapat dilatih di satu GPU 48 GB.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
