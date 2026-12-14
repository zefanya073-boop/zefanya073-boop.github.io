---
layout: note
title: "GPT-6.1 Sol"
permalink: /catatan/gpt-6-1-sol/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Model OpenAI berbiaya lebih rendah yang diposisikan mendekati kinerja [GPT-6 Astra](/catatan/gpt-6-astra/). Di [ShellBench](/catatan/shellbench/) ia mencapai Pass@1 61,4% dengan biaya token sekitar seperenam GPT-6 Astra.

---

## Poin Utama {#poin-utama}

- **Spesifikasi:** ID `gpt-6.1-sol`, jendela konteks 1.050.000 token, keluaran maks 128.000 token, batas pengetahuan 30 April 2026, input teks dan gambar. [1]
- **Penalaran:** Mendukung tingkat `reasoning.effort` dari `low` hingga `max`; tidak mendukung `none`. [1][2]
- **Harga:** Input $2 dan output $10 per 1 juta token, dibanding $10 dan $50 untuk GPT-6 Astra. [3]
- **Benchmark Agen:** Pass@1 61,4% di ShellBench, rata-rata lintas harness, dengan biaya sekitar seperenam GPT-6 Astra. [4]

| Evaluasi | Hasil | Sumber |
|---|---|---|
| **MathArena** | Model terbaik, 80,6% kinerja harapan | [5] |
| **RadTrace** | Diagnosis 89,6% tetapi kasus lengkap 56,4% | [6] |
| **SeeWorld** | 96,4% pada soal tertulis, hanya 25,6% pada video dunia nyata | [7] |

> **⚠️ Batasan / Risiko**
>
> Akurasi tinggi pada soal tertulis tidak menjamin konsistensi pada citra medis dan video nyata [6][7]; skor ShellBench juga bergantung pada harness yang dipakai. [4]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Juri Evaluasi:** ShellBench memakai GPT-6.1 Sol sebagai [LLM Judge](/catatan/llm-judge/) dan untuk membantu menyusun tugas [4]; pendekatan ini bersandar pada temuan bahwa juri LLM kuat mencapai kesepakatan di atas 80% dengan preferensi manusia. [8]
- **Di Wiki Ini:** Dirujuk oleh [ShellBench](/catatan/shellbench/); baca juga [GPT-6 Astra](/catatan/gpt-6-astra/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Large Language Model](/catatan/large-language-model/)
- **Terkait:** [GPT-6 Astra](/catatan/gpt-6-astra/), [LLM Judge](/catatan/llm-judge/), [ShellBench](/catatan/shellbench/)

---

## Sumber {#sumber}

- **[1]:** [GPT-6.1 Sol Model (OpenAI API)](https://developers.openai.com/api/docs/models/gpt-6.1-sol) — Halaman model resmi: kinerja mendekati Astra dengan biaya lebih rendah, konteks 1,05 juta token, dan fitur yang didukung.
- **[2]:** [Using GPT-6 (OpenAI API)](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6-astra) — Panduan GPT-6 yang merekomendasikan Sol untuk pekerjaan kompleks berbiaya rendah dan menjelaskan migrasi tingkat penalaran.
- **[3]:** [OpenAI API Pricing](https://developers.openai.com/api/docs/pricing) — Halaman harga resmi API OpenAI per model dan jenis token.
- **[4]:** [ShellBench](https://arxiv.org/html/2611.32946v1) — 100 tugas harian dari lebih dari 10 juta permintaan pengguna untuk membandingkan konfigurasi model dan harness agen.
- **[5]:** [Beyond Benchmarks: MathArena as an Evaluation Platform for Mathematics with LLMs](https://arxiv.org/abs/2605.00674) — Platform evaluasi matematika riset berkelanjutan; GPT-6.1 Sol tercatat sebagai model terbaik dengan 80,6%.
- **[6]:** [RadTrace: Probing Medical Visual Reasoning Across Space and Time](https://arxiv.org/abs/2612.14094) — Benchmark 1.000 kasus radiologi longitudinal yang menguji konsistensi diagnosis dan detail citra.
- **[7]:** [SeeWorld: From Solving Physics to Seeing Physics](https://arxiv.org/abs/2612.14728) — 551 triplet soal fisika (tertulis, video simulasi, video nyata) yang menunjukkan VLM jauh lebih lemah pada video.
- **[8]:** [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) — Juri LLM kuat seperti GPT-4 mencapai kesepakatan di atas 80% dengan preferensi manusia.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
