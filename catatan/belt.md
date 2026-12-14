---
layout: note
title: "BELT"
permalink: /catatan/belt/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> BELief-based Termination, metode penghentian dini untuk [Reasoning Model](/catatan/reasoning-model/) yang memisahkan prediksi hasil dari kontrol berhenti. BELT mempelajari keyakinan tentang jawaban dari hidden state LLM beku, lalu memasang kebijakan berhenti linear yang dapat disetel ulang untuk berbagai harga token tanpa melatih ulang probe.

---

## Poin Utama {#poin-utama}

- **Masalah:** Model penalaran sering terus bernalar setelah mencapai jawaban benar, membuang komputasi dan kadang menggantinya dengan jawaban salah; memutuskan kapan berhenti adalah masalah metareasoning. [1]
- **Cara Kerja:** Probe memprediksi kebenaran jawaban kini dan mendatang; karena target prediksi tidak bergantung harga token, satu probe mendukung banyak titik kompromi akurasi-biaya. [1]
- **Hasil:** Pada lima benchmark matematika OOD, token turun 41% (Qwen3-1.7B) dan 51% (OLMo-3-7B-Think) tanpa kehilangan akurasi, dan tetap kompetitif saat ditransfer ke tugas kode dan agentik. [1]
- **Efisiensi Pelatihan:** Probe BELT memiliki 21,2x lebih sedikit parameter dan butuh 55x lebih sedikit GPU-jam pelatihan dibanding OS-Pruner. [1]

| Pendekatan Penalaran Efisien | Mekanisme | Sumber |
|---|---|---|
| **Probe Hidden State** | Hidden state menyandikan kebenaran jawaban, termasuk jawaban mendatang | [1][2] |
| **Early Exit Dinamis** | Berhenti saat model sangat yakin pada jawaban percobaan, tanpa pelatihan | [3] |
| **Pemangkasan via RL** | Batas token dalam RL; pemikiran yang melewatinya diberi reward nol | [4] |
| **Budget Forcing** | Memaksa berhenti atau memperpanjang pemikiran dengan menambahkan "Wait" | [5] |

> **⚠️ Batasan / Risiko**
>
> Penghentian dini menyeimbangkan dua risiko: *overthinking* membuang komputasi pada soal mudah [6], sedangkan berhenti terlalu cepat mengorbankan manfaat komputasi saat uji yang dapat mengungguli penambahan parameter [7].

---

## Contoh / Penerapan {#contoh-penerapan}

- **Kontrol Harga Token:** Satu probe BELT dapat melayani berbagai anggaran biaya cukup dengan menyetel ulang kebijakan di CPU atau mengubah ambang. [1]
- **Konteks Survei:** Survei penalaran efisien memetakan metode untuk mengurangi keluaran CoT yang panjang dan redundan pada model penalaran besar. [8]
- **Di Wiki Ini:** Dirujuk oleh [Reasoning Model](/catatan/reasoning-model/); baca juga [Inference](/catatan/inference/) dan [Chain-of-Thought](/catatan/chain-of-thought/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reasoning Model](/catatan/reasoning-model/)
- **Terkait:** [Inference](/catatan/inference/), [Chain-of-Thought](/catatan/chain-of-thought/)

---

## Sumber {#sumber}

- **[1]:** [Same Beliefs, Different Policies](https://arxiv.org/abs/2610.30450v2) — Memperlakukan kapan berhenti bernalar sebagai masalah metareasoning dan memisahkan prediksi hasil dari kebijakan berhenti.
- **[2]:** [Reasoning Models Know When They're Right](https://arxiv.org/abs/2504.05419) — Menunjukkan hidden state model penalaran menyandikan kebenaran jawaban antara sehingga probe dapat dipakai sebagai verifikator.
- **[3]:** [Dynamic Early Exit in Reasoning Models](https://arxiv.org/abs/2504.15895) — Metode tanpa pelatihan yang menghentikan CoT saat model yakin, memangkas panjang 19,1–80,1% sambil menaikkan akurasi.
- **[4]:** [ThinkPrune](https://arxiv.org/abs/2504.01296) — Memangkas panjang pemikiran LLM lewat RL dengan batas token yang memberi reward nol pada pemikiran tak selesai.
- **[5]:** [s1: Simple Test-Time Scaling](https://arxiv.org/abs/2501.19393) — Memperkenalkan budget forcing untuk mengendalikan komputasi saat uji dengan memaksa berhenti atau memperpanjang pemikiran.
- **[6]:** [Do NOT Think That Much for 2+3=?](https://arxiv.org/abs/2412.21187v2) — Mengkaji overthinking pada model mirip o1 yang menghabiskan komputasi berlebih untuk soal sederhana.
- **[7]:** [Scaling LLM Test-Time Compute Optimally](https://arxiv.org/abs/2408.03314) — Mengkaji bagaimana komputasi saat uji yang dialokasikan optimal dapat lebih efektif daripada menambah parameter model.
- **[8]:** [Stop Overthinking: A Survey on Efficient Reasoning for LLMs](https://arxiv.org/abs/2503.16419) — Survei metode penalaran efisien untuk mengurangi overthinking pada model penalaran besar.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
