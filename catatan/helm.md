---
layout: note
title: "HELM"
permalink: /catatan/helm/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Holistic Evaluation of Language Models, kerangka [Benchmark](/catatan/benchmark/) dari Stanford CRFM yang mengevaluasi model bahasa lintas banyak skenario dan metrik demi transparansi. HELM melengkapi benchmark tugas tunggal seperti [MMLU](/catatan/mmlu/).

---

## Poin Utama {#poin-utama}

- **Metrik:** Tujuh metrik (akurasi, kalibrasi, ketangguhan, keadilan, bias, toksisitas, efisiensi) diukur pada 16 skenario inti. [1]
- **Cakupan:** 30 model dievaluasi pada 42 skenario; cakupan skenario inti naik dari 17,9% evaluasi sebelumnya menjadi 96,0%. [1]
- **Kode Terbuka:** Kerangka Python sumber terbuka untuk evaluasi model fondasi yang dapat direproduksi; sejak 1 Juni 2026 berstatus mode pemeliharaan. [2][3]

| Benchmark Sejenis | Fokus | Sumber |
|---|---|---|
| **MMLU** | 57 tugas pengetahuan multitugas | [4] |
| **MMLU-Pro** | 10 pilihan jawaban, akurasi turun 16–33% dari MMLU | [5] |
| **BIG-bench** | 204 tugas dari 450 penulis | [6] |
| **TruthfulQA** | 817 pertanyaan tentang kepalsuan umum | [7] |
| **Chatbot Arena** | Lebih dari 240 ribu suara preferensi manusia berpasangan | [8] |

> **⚠️ Batasan / Risiko**
>
> Benchmark pilihan ganda sensitif terhadap gaya prompt; MMLU-Pro menurunkan sensitivitas itu dari 4–5% menjadi 2% [5], sedangkan evaluasi preferensi bergantung pada suara kerumunan. [8]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Perbandingan Model Transparan:** HELM membandingkan banyak model pada skenario dan metrik yang sama. [1]
- **Di Wiki Ini:** Dirujuk oleh [Benchmark](/catatan/benchmark/); baca juga [MMLU](/catatan/mmlu/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [MMLU](/catatan/mmlu/), [Large Language Model](/catatan/large-language-model/)

---

## Sumber {#sumber}

- **[1]:** [Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110) — HELM mengukur 7 metrik pada 16 skenario inti dan mengevaluasi 30 model pada 42 skenario.
- **[2]:** [HELM (Stanford CRFM)](https://crfm.stanford.edu/helm/) — Situs resmi Holistic Evaluation of Language Models.
- **[3]:** [stanford-crfm/helm (GitHub)](https://github.com/stanford-crfm/helm) — Kerangka Python sumber terbuka untuk evaluasi model fondasi, kini dalam mode pemeliharaan.
- **[4]:** [Measuring Massive Multitask Language Understanding](https://arxiv.org/abs/2009.03300) — MMLU: 57 tugas; GPT-3 terbesar hanya sekitar 20 poin di atas tebakan acak.
- **[5]:** [MMLU-Pro](https://arxiv.org/abs/2406.01574) — Memperluas pilihan jawaban dari 4 ke 10 dan menambah soal penalaran, menurunkan akurasi 16–33%.
- **[6]:** [Beyond the Imitation Game](https://arxiv.org/abs/2206.04615) — BIG-bench: 204 tugas dari 450 penulis di 132 institusi.
- **[7]:** [TruthfulQA](https://arxiv.org/abs/2109.07958v2) — 817 pertanyaan di 38 kategori; model terbaik jujur 58%, manusia 94%.
- **[8]:** [Chatbot Arena](https://arxiv.org/abs/2403.04132) — Platform terbuka evaluasi LLM lewat preferensi manusia berpasangan dengan lebih dari 240 ribu suara.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
