---
layout: note
title: "Mixture of Experts"
permalink: /catatan/mixture-of-experts/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Arsitektur (MoE) yang memilih sebagian subjaringan (expert) untuk tiap masukan, sehingga kapasitas [Large Language Model](/catatan/large-language-model/) membesar tanpa kenaikan komputasi sebanding. Pada [Transformer](/catatan/transformer/), router menentukan expert yang memproses tiap token. [1][2]

---

## Poin Utama {#poin-utama}

- **Asal:** Lapisan sparsely-gated 2017 memakai hingga ribuan subjaringan dan gerbang yang dapat dilatih. [3]
- **Switch Transformer:** Menyederhanakan routing dan menskalakan pra-pelatihan hingga satu triliun parameter. [4]
- **Mixtral 8x7B:** Router memilih dua dari delapan expert per lapisan; tiap token mengakses 47 miliar parameter, tetapi hanya 13 miliar aktif saat [Inference](/catatan/inference/). [5]
- **DeepSeekMoE:** Memecah expert lebih halus dan memisahkan expert bersama; model 16B setara LLaMA2 7B dengan sekitar 40% komputasi. [6]
- **DeepSeek-V3:** Memiliki 671 miliar parameter dengan 37 miliar aktif per token. [7]
- **Looped MoE:** Model 69B dan 51B mengungguli baseline beranggaran setara rata-rata 1,16 dan 2,29 poin pada empat [Benchmark](/catatan/benchmark/). [8]

> **⚠️ Batasan / Risiko**
>
> Semua expert perlu dimuat ke memori sehingga kebutuhan VRAM tinggi, dan beban antar-rank yang tidak seimbang memperlambat inferensi. [2][9]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Kuantisasi:** RTAQ mempertahankan presisi sekitar 2% expert terkait penghentian penalaran dan menjaga 94–98% kinerja presisi penuh pada rata-rata 2 bit; lihat [Quantization](/catatan/quantization/) dan [Reasoning Model](/catatan/reasoning-model/). [10]
- **Penyajian:** RankCast menaikkan throughput prefill hingga 19% dan memangkas waktu decode per token hingga 10%. [9]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Transformer](/catatan/transformer/)
- **Terkait:** [Quantization](/catatan/quantization/), [Large Language Model](/catatan/large-language-model/), [Looped Language Model](/catatan/looped-language-model/)

---

## Sumber {#sumber}

- **[1]:** [A Survey on Mixture of Experts in Large Language Models](https://arxiv.org/abs/2407.06204v3) — Survei arsitektur, algoritma, dan aplikasi Mixture of Experts pada LLM.
- **[2]:** [Mixture of Experts Explained (Hugging Face)](https://huggingface.co/blog/moe) — Penjelasan Hugging Face tentang cara kerja MoE, pelatihan, dan kompromi inferensinya.
- **[3]:** [Outrageously Large Neural Networks](https://arxiv.org/abs/1701.06538v1) — Memperkenalkan lapisan MoE bergerbang renggang yang menaikkan kapasitas model tanpa kenaikan komputasi sebanding.
- **[4]:** [Switch Transformers](https://arxiv.org/abs/2101.03961v3) — Switch Transformers menyederhanakan routing MoE ke satu expert per token untuk melatih model triliunan parameter.
- **[5]:** [Mixtral of Experts](https://arxiv.org/abs/2401.04088v1) — Mixtral 8x7B: model SMoE yang memilih dua dari delapan expert per token di setiap lapisan.
- **[6]:** [DeepSeekMoE](https://arxiv.org/abs/2401.06066v1) — DeepSeekMoE meningkatkan spesialisasi expert lewat segmentasi expert halus dan expert bersama.
- **[7]:** [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437v2) — DeepSeek-V3: model MoE 671 miliar parameter dengan 37 miliar aktif per token, memakai MLA dan DeepSeekMoE.
- **[8]:** [Scaling Looped MoE Language Models under Matched Budgets](https://arxiv.org/abs/2611.34276v2) — Mengkaji prinsip desain looped MoE di bawah anggaran parameter dan FLOP yang setara.
- **[9]:** [RankCast](https://arxiv.org/abs/2611.33542v1) — RankCast mengurangi ketidakseimbangan beban expert parallelism pada inferensi MoE terdisagregasi.
- **[10]:** [RTAQ](https://arxiv.org/abs/2611.37751v1) — RTAQ mengatasi keruntuhan penalaran panjang pada model MoE yang dikuantisasi sekitar dua bit.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
