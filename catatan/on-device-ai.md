---
layout: note
title: "On-Device AI"
permalink: /catatan/on-device-ai/
---
*Status: `mature` · Diperbarui: 2026-12-06*

> **💡 Inti**
>
> Eksekusi [Inference](/catatan/inference/) model [Machine Learning](/catatan/machine-learning/) dan [Large Language Model](/catatan/large-language-model/) langsung di perangkat pengguna—seperti ponsel Android dan perangkat *edge*—alih-alih mengirim data ke server *cloud*. Pendekatan ini meningkatkan privasi, mendukung kerja luring (*offline*), menekan latensi, serta memangkas biaya komputasi *cloud*, melengkapi [Local LLM](/catatan/local-llm/) pada laptop atau PC.

---

## Poin Utama {#poin-utama}

- **Manfaat Utama:** Data pengguna tidak meninggalkan perangkat sehingga privasi terjaga, respons tetap berjalan tanpa koneksi internet (*offline*), latensi jaringan hilang, dan biaya *server* *cloud* berkurang.
- **Perangkat Keras Mobile:** Akselerasi inferensi memanfaatkan CPU, GPU, dan NPU (*Neural Processing Unit*) khusus pada *chipset* ponsel, dengan kapasitas RAM perangkat sebagai pembatas utama ukuran model yang dapat dimuat.
- **Teknik Agar Muat:** Agar model berjalan di memori terbatas ponsel, pengembang memadukan [Quantization](/catatan/quantization/) (menurunkan presisi bobot), [Knowledge Distillation](/catatan/knowledge-distillation/), serta perancangan arsitektur model kecil seperti Phi-3-mini (3,8B parameter) dan MobileLLM (sub-miliar parameter).
- **Ekosistem Runtime Android:** Pengembang dapat memakai layanan sistem seperti Gemini Nano via AICore/ML Kit GenAI, kerangka lintas akselerator seperti LiteRT/MediaPipe dan ExecuTorch, atau mesin kompilasi/C++ seperti MLC LLM dan `llama.cpp`.

| Runtime / Kerangka | Pendekatan Inti | Akselerasi / Fokus |
|---|---|---|
| Gemini Nano (AICore / ML Kit GenAI) | Layanan sistem Android dengan API GenAI tingkat tinggi | Model bersama di OS; privasi bawaan Android |
| LiteRT / MediaPipe LLM Inference | Kerangka Google AI Edge (eks TensorFlow Lite) | Akselerasi CPU, GPU, dan NPU di perangkat |
| ExecuTorch | Runtime *on-device* resmi ekosistem PyTorch | Mobile, *embedded*, dan perangkat *edge* |
| MLC LLM | Mesin kompilasi ML universal untuk LLM | Deployment lintas platform & GPU mobile |
| `llama.cpp` | Inferensi LLM ringan berbasis C/C++ | Portabel ke Android (NDK) dengan model terkuantisasi |

> **⚠️ Batasan / Risiko**
>
> Keterbatasan RAM, konsumsi baterai, pembatasan panas (*thermal throttling*), serta celah kualitas dibanding model *cloud* berskala besar tetap menjadi kendala utama; kuantisasi agresif juga menunjukkan kompromi akurasi pada tugas yang lebih sulit.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Android & ML Kit GenAI:** Aplikasi Android memanggil Gemini Nano melalui AICore untuk tugas generatif lokal (seperti peringkasan atau penulisan ulang) tanpa mengelola distribusi bobot model sendiri.
- **Model Kecil di Ponsel:** Phi-3-mini (3,8B parameter, dilatih pada 3,3 triliun token) meraih 69% di [MMLU](/catatan/mmlu/) dan 8,38 di [MT-Bench](/catatan/mt-bench/) meski cukup kecil untuk dijalankan lokal di ponsel, sementara MobileLLM mengoptimalkan arsitektur model di bawah 1 miliar parameter untuk penggunaan mobile.
- **Kaitan Ekosistem Lokal:** Berdampingan dengan [Local LLM](/catatan/local-llm/) yang berfokus pada laptop/PC desktop dengan memori lebih lega.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Machine Learning](/catatan/machine-learning/)
- **Terkait:** [Local LLM](/catatan/local-llm/), [Large Language Model](/catatan/large-language-model/), [Quantization](/catatan/quantization/), [Knowledge Distillation](/catatan/knowledge-distillation/)

---

## Sumber {#sumber}

- **[1]:** [Gemini Nano & AICore (Android Developers)](https://developer.android.com/ai/aicore) — Dokumentasi resmi Android tentang ML Kit GenAI APIs berbasis Gemini Nano dan layanan sistem AICore untuk AI generatif on-device yang menjaga privasi.
- **[2]:** [MediaPipe LLM Inference API (Google AI Edge)](https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference) — Dokumentasi Google AI Edge untuk menjalankan inferensi model bahasa besar secara lokal pada perangkat.
- **[3]:** [LiteRT (Google AI Edge)](https://ai.google.dev/edge/litert) — Dokumentasi resmi LiteRT (sebelumnya TensorFlow Lite) untuk menjalankan model ML dan AI generatif di perangkat dengan akselerasi CPU, GPU, dan NPU.
- **[4]:** [pytorch/executorch (GitHub)](https://github.com/pytorch/executorch) — Repositori resmi ExecuTorch untuk menjalankan model PyTorch secara on-device pada perangkat mobile, embedded, dan edge.
- **[5]:** [mlc-ai/mlc-llm (GitHub)](https://github.com/mlc-ai/mlc-llm) — Mesin deployment LLM universal berbasis kompilasi pembelajaran mesin untuk berbagai perangkat keras termasuk ponsel.
- **[6]:** [ggml-org/llama.cpp (GitHub)](https://github.com/ggml-org/llama.cpp) — Implementasi inferensi LLM berbasis C/C++ yang ringan dan dapat dijalankan pada perangkat keras lokal maupun Android.
- **[7]:** [Phi-3 Technical Report: A Highly Capable Language Model Locally on Your Phone](https://arxiv.org/abs/2404.14219) — Memperkenalkan phi-3-mini (3,8B parameter, 3,3 triliun token) yang mencapai 69% di MMLU dan 8,38 di MT-Bench serta muat dijalankan lokal di ponsel.
- **[8]:** [Exploring the Trade-Offs: Quantization Methods, Task Difficulty, and Model Size in Large Language Models From Edge to Giant](https://arxiv.org/abs/2409.11055) — Evaluasi menyeluruh kompromi metode kuantisasi, tingkat kesulitan tugas, dan ukuran model dari 1B (edge) hingga 405B parameter.
- **[9]:** [MobileLLM: Optimizing Sub-billion Parameter Language Models for On-Device Use Cases](https://arxiv.org/abs/2402.14905) — Riset perancangan arsitektur LLM di bawah satu miliar parameter yang efisien untuk kebutuhan on-device di ponsel.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
