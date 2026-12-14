---
layout: note
title: "MMLU"
permalink: /catatan/mmlu/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Measuring Massive Multitask Language Understanding, [Benchmark](/catatan/benchmark/) pilihan ganda yang menguji pengetahuan LLM pada 57 tugas. MMLU menjadi acuan populer, lalu melahirkan versi yang lebih sulit, lebih bersih, dan multibahasa.

---

## Poin Utama {#poin-utama}

- **Cakupan:** 57 tugas, termasuk matematika dasar, sejarah AS, ilmu komputer, dan hukum; GPT-3 terbesar hanya sekitar 20 poin di atas tebakan acak. [1]
- **Kesalahan Label:** Diperkirakan 6,49% soal MMLU mengandung kesalahan; MMLU-Redux menganotasi ulang 5.700 soal. [2]
- **Penerus:** MMLU-Pro menambah pilihan jawaban dari empat menjadi sepuluh dan menurunkan akurasi 16–33%. [3]
- **Multibahasa:** MMMLU menerjemahkan set uji MMLU ke 14 bahasa oleh penerjemah profesional [4]; Global MMLU mencakup 42 bahasa dan menemukan 28% soal butuh pengetahuan budaya. [5]

| Benchmark Terkait | Isi | Sumber |
|---|---|---|
| **GPQA** | 448 soal tingkat pascasarjana; pakar 65%, GPT-4 39% | [6] |
| **Humanity's Last Exam** | 2.500 soal pakar yang sulit bagi LLM terdepan | [7] |
| **HELM** | Evaluasi holistik 7 metrik pada 16 skenario inti | [8] |

> **⚠️ Batasan / Risiko**
>
> Soal yang keliru dan potensi kontaminasi data uji dapat mendistorsi skor [2][9]; Global MMLU juga menemukan 84,9% soal bergantung geografi berfokus pada Amerika Utara atau Eropa. [5]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Pelaporan Model:** Skor MMLU lazim dicantumkan untuk membandingkan pengetahuan umum LLM. [1][3]
- **Di Wiki Ini:** Dirujuk oleh [Benchmark](/catatan/benchmark/); baca juga [HELM](/catatan/helm/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [HELM](/catatan/helm/), [Large Language Model](/catatan/large-language-model/)

---

## Sumber {#sumber}

- **[1]:** [Measuring Massive Multitask Language Understanding](https://arxiv.org/abs/2009.03300) — MMLU: 57 tugas, dari matematika dasar hingga hukum (ICLR 2021).
- **[2]:** [Are We Done with MMLU?](https://arxiv.org/abs/2406.04127) — Memperkirakan 6,49% soal MMLU keliru dan merilis MMLU-Redux.
- **[3]:** [MMLU-Pro](https://arxiv.org/abs/2406.01574) — Sepuluh pilihan jawaban dan soal penalaran yang lebih sulit.
- **[4]:** [MMMLU (OpenAI, Hugging Face)](https://huggingface.co/datasets/openai/MMMLU) — Set uji MMLU yang diterjemahkan ke 14 bahasa oleh penerjemah profesional.
- **[5]:** [Global MMLU](https://arxiv.org/abs/2412.03304) — MMLU yang diperbaiki untuk 42 bahasa dengan analisis bias budaya.
- **[6]:** [GPQA: A Graduate-Level Google-Proof Q&A Benchmark](https://arxiv.org/abs/2311.12022) — 448 soal pakar biologi, fisika, dan kimia.
- **[7]:** [Humanity's Last Exam](https://arxiv.org/abs/2501.14249) — Benchmark multimodal 2.500 soal pakar.
- **[8]:** [Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110) — HELM: 7 metrik pada 16 skenario inti.
- **[9]:** [Proving Test Set Contamination in Black Box Language Models](https://arxiv.org/abs/2310.17623) — Uji kontaminasi set uji tanpa akses data pralatih atau bobot.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
