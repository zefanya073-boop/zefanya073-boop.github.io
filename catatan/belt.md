---
layout: note
title: "BELT"
permalink: /catatan/belt/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> BELief-based Termination, metode penghentian dini untuk [Reasoning Model](/catatan/reasoning-model/) yang memisahkan prediksi hasil dari kontrol berhenti. Terkait dengan [Inference](/catatan/inference/).

---

## Poin Utama {#poin-utama}

- **Cara Kerja:** Mempelajari keyakinan tentang jawaban kini dan mendatang dari hidden state LLM beku.
- **Hasil:** Memangkas token 41% pada Qwen3-1.7B dan 51% pada OLMo-3-7B-Think tanpa kehilangan akurasi.
- **Kaitan:** Lihat [Inference](/catatan/inference/) dan [Chain-of-Thought](/catatan/chain-of-thought/).
- **Konteks:** Penghentian dini termasuk strategi penalaran efisien untuk mengurangi overthinking pada [Reasoning Model](/catatan/reasoning-model/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Reasoning Model](/catatan/reasoning-model/); baca juga [Inference](/catatan/inference/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reasoning Model](/catatan/reasoning-model/)
- **Terkait:** [Inference](/catatan/inference/), [Chain-of-Thought](/catatan/chain-of-thought/)

---

## Sumber {#sumber}

- **Makalah:** [Same Beliefs, Different Policies](https://arxiv.org/abs/2610.30450v2) — Memperlakukan kapan berhenti bernalar sebagai masalah metareasoning dan memisahkan prediksi hasil dari kebijakan berhenti.
- **Konteks:** [Do NOT Think That Much for 2+3=?](https://arxiv.org/abs/2412.21187v2) — Mengkaji overthinking pada model mirip o1 yang menghabiskan komputasi berlebih untuk soal sederhana.
- **Survei:** [Stop Overthinking: A Survey on Efficient Reasoning for LLMs](https://arxiv.org/abs/2503.16419) — Survei metode penalaran efisien untuk mengurangi overthinking pada model penalaran besar.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
