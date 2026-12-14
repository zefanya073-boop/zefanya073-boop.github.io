---
layout: note
title: "Inference"
permalink: /catatan/inference/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Dalam [Machine Learning](/catatan/machine-learning/), inferensi adalah pemakaian model terlatih untuk membuat prediksi pada data baru. Untuk LLM, efisiensi inferensi dan alokasi komputasi saat uji kini sama pentingnya dengan ukuran model, terutama pada [Reasoning Model](/catatan/reasoning-model/).

---

## Poin Utama {#poin-utama}

- **Definisi:** Inferensi AI adalah model terlatih memprediksi data baru dengan hanya lintasan maju, dapat berupa batch atau daring. [1]
- **Komputasi Saat Uji:** Alokasi komputasi saat uji yang optimal per prompt lebih dari 4 kali lebih efisien daripada best-of-N, dan model kecil dapat mengungguli model 14 kali lebih besar. [2]
- **Self-Consistency:** Mengambil jawaban paling konsisten dari banyak jalur penalaran menaikkan akurasi GSM8K sebesar 17,9%. [3]
- **Berhenti Lebih Awal:** [BELT](/catatan/belt/) mengurangi token yang dibangkitkan 41–51% pada dua model di lima benchmark matematika tanpa kehilangan akurasi. [4]

| Teknik Efisiensi | Hasil | Sumber |
|---|---|---|
| **Speculative Decoding** | 2–3 kali lebih cepat pada T5-XXL dengan keluaran identik | [5] |
| **PagedAttention (vLLM)** | Throughput 2–4 kali lebih tinggi pada latensi sama | [6] |
| **FlashAttention** | Atensi eksak sadar-IO, 3 kali lebih cepat pada GPT-2 | [7] |

> **⚠️ Batasan / Risiko**
>
> Model penalaran mirip o1 cenderung berpikir berlebihan pada soal sederhana, memboroskan komputasi inferensi. [8]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Penyajian LLM:** vLLM dan FlashAttention dipakai untuk menekan biaya memori dan waktu inferensi. [6][7]
- **Di Wiki Ini:** Dirujuk oleh [Riset AI arXiv 1-28 Oktober 2026](/catatan/riset-ai-arxiv-1-28-oktober-2026/); baca juga [Reasoning Model](/catatan/reasoning-model/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Machine Learning](/catatan/machine-learning/)
- **Terkait:** [Reasoning Model](/catatan/reasoning-model/), [BELT](/catatan/belt/)

---

## Sumber {#sumber}

- **[1]:** [What is AI inference? (IBM)](https://www.ibm.com/think/topics/ai-inference) — Inferensi AI sebagai model terlatih yang memprediksi data baru, beserta jenis dan lingkungan penerapannya.
- **[2]:** [Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters](https://arxiv.org/abs/2408.03314) — Alokasi komputasi saat uji yang optimal lebih dari 4 kali lebih efisien daripada best-of-N.
- **[3]:** [Self-Consistency Improves Chain of Thought Reasoning in Language Models](https://arxiv.org/abs/2203.11171) — Memilih jawaban paling konsisten dari banyak jalur penalaran, GSM8K naik 17,9%.
- **[4]:** [Same Beliefs, Different Policies](https://arxiv.org/abs/2610.30450v2) — BELT memangkas token 41% (Qwen3-1.7B) dan 51% (OLMo-3-7B-Think) tanpa kehilangan akurasi.
- **[5]:** [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192) — Percepatan 2–3 kali pada T5-XXL tanpa pelatihan ulang dan dengan keluaran identik.
- **[6]:** [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180) — PagedAttention dan vLLM menaikkan throughput 2–4 kali.
- **[7]:** [FlashAttention](https://arxiv.org/abs/2205.14135) — Atensi eksak sadar-IO yang mempercepat pelatihan dan inferensi Transformer.
- **[8]:** [Do NOT Think That Much for 2+3=?](https://arxiv.org/abs/2412.21187) — Mengkaji overthinking model mirip o1 dan strategi self-training untuk memangkas komputasi.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
