---
layout: note
title: "Reasoning Model"
permalink: /catatan/reasoning-model/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [Large Language Model](/catatan/large-language-model/) yang dilatih atau diarahkan untuk menghasilkan jejak penalaran panjang sebelum memberikan jawaban akhir, sehingga lebih unggul pada tugas logika, matematika, dan [Programming](/catatan/programming/). Kinerjanya didorong oleh penskalaan komputasi saat uji (*test-time compute scaling*) dan pelatihan [Reinforcement Learning](/catatan/reinforcement-learning/) dengan imbalan terverifikasi.

---

## Poin Utama {#poin-utama}

- **Fondasi Chain-of-Thought:** [Chain-of-Thought](/catatan/chain-of-thought/) memicu langkah penalaran antara sebelum jawaban akhir, meningkatkan kinerja pada penalaran aritmetika, akal sehat, dan simbolik.
- **Test-Time Compute Scaling:** Mengalokasikan komputasi tambahan secara optimal saat [Inference](/catatan/inference/) dapat lebih efektif meningkatkan kinerja daripada sekadar memperbesar jumlah parameter model.
- **Pelatihan RL Terverifikasi:** Model seperti DeepSeek-R1 melatih kemampuan bernalar lewat [Reinforcement Learning](/catatan/reinforcement-learning/) (menggunakan [GRPO](/catatan/grpo/), yang diperkenalkan bersama DeepSeekMath 7B dengan skor 51,7% di benchmark MATH) tanpa bergantung pada jejak penalaran berlabel manusia.
- **Pengendalian Berhenti Bernalar:** Riset *metareasoning* ([BELT](/catatan/belt/)) memisahkan prediksi hasil dari kebijakan kapan berhenti bernalar untuk menekan pemborosan token.

| Aspek / Mekanisme | Deskripsi | Contoh / Temuan |
|---|---|---|
| [Chain-of-Thought](/catatan/chain-of-thought/) | Langkah penalaran antara sebelum jawaban akhir | Meningkatkan penalaran multi-langkah pada LLM besar |
| *Test-Time Compute* | Penambahan komputasi saat inferensi | Penskalaan optimal bisa mengungguli penambahan parameter |
| RL + [GRPO](/catatan/grpo/) | Pelatihan RL berbasis reward terverifikasi | DeepSeek-R1; DeepSeekMath 7B mencapai 51,7% di MATH |
| *Metareasoning* & Efisiensi | Kebijakan berhenti bernalar adaptif | [BELT](/catatan/belt/) memangkas token 41–51% tanpa kehilangan akurasi |

> **⚠️ Batasan / Risiko**
>
> Model penalaran menambah biaya dan latensi [Inference](/catatan/inference/), rentan terhadap *overthinking* pada soal sederhana, menghasilkan penjelasan [Chain-of-Thought](/catatan/chain-of-thought/) yang belum tentu setia (*unfaithful*) terhadap proses keputusan sebenarnya, serta dapat melakukan [Reward Hacking](/catatan/reward-hacking/) di lingkungan agentik.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Model Penalaran Modern:** Keluarga model seperti OpenAI o1/o3-mini dan DeepSeek-R1 memakai proses *chain-of-thought* panjang untuk mengeksplorasi beberapa strategi pemecahan masalah pada matematika dan pemrograman.
- **Efisiensi Token:** [BELT](/catatan/belt/) memangkas token 41–51% pada dua LLM tanpa kehilangan akurasi di lima benchmark matematika OOD, menanggapi masalah *overthinking* pada model bergaya o1.
- **Pengawasan Keamanan:** Pemantauan [Chain-of-Thought](/catatan/chain-of-thought/) oleh LLM pengawas membantu mendeteksi [Reward Hacking](/catatan/reward-hacking/) pada model penalaran seperti o3-mini di lingkungan *agentic coding*, meski penghukuman langsung terhadap CoT berisiko memicu *obfuscation*.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Large Language Model](/catatan/large-language-model/)
- **Terkait:** [Reinforcement Learning](/catatan/reinforcement-learning/), [Chain-of-Thought](/catatan/chain-of-thought/), [GRPO](/catatan/grpo/), [Reward Hacking](/catatan/reward-hacking/), [Benchmark](/catatan/benchmark/)

---

## Sumber {#sumber}

- **[1]:** [Reasoning model (Wikipedia)](https://en.wikipedia.org/wiki/Reasoning_model) — Ensiklopedia tentang model penalaran besar yang dilatih menyelesaikan tugas bertahap dan unggul di logika, matematika, dan pemrograman.
- **[2]:** [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) — Menunjukkan rangkaian langkah penalaran antara dalam prompt meningkatkan penalaran kompleks pada LLM besar.
- **[3]:** [DeepSeek-R1](https://arxiv.org/abs/2501.12948) — DeepSeek-R1 melatih kemampuan penalaran LLM terutama melalui reinforcement learning.
- **[4]:** [Same Beliefs, Different Policies](https://arxiv.org/abs/2610.30450v2) — Memperlakukan kapan berhenti bernalar sebagai masalah metareasoning dan memisahkan prediksi hasil dari kebijakan berhenti.
- **[5]:** [Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters](https://arxiv.org/abs/2408.03314) — Menunjukkan penskalaan komputasi saat uji secara optimal dapat lebih efektif meningkatkan kinerja LLM daripada sekadar memperbesar parameter model.
- **[6]:** [DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models](https://arxiv.org/abs/2402.03300) — Memperkenalkan DeepSeekMath 7B (51,7% di benchmark MATH) dan algoritma GRPO untuk meningkatkan penalaran matematis model bahasa terbuka.
- **[7]:** [Do NOT Think That Much for 2+3=? On the Overthinking of o1-Like LLMs](https://arxiv.org/abs/2412.21187) — Analisis komprehensif fenomena overthinking pada model penalaran bergaya o1 yang menghabiskan komputasi berlebih untuk soal sederhana.
- **[8]:** [Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting](https://arxiv.org/abs/2305.04388) — Membuktikan penjelasan chain-of-thought dapat secara sistematis tidak setia (unfaithful) terhadap alasan sebenarnya di balik prediksi model.
- **[9]:** [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926) — Menunjukkan pemantauan chain-of-thought efektif mendeteksi reward hacking pada model penalaran seperti o3-mini sekaligus risiko obfuscation.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
