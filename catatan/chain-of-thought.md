---
layout: note
title: "Chain-of-Thought"
permalink: /catatan/chain-of-thought/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Rangkaian langkah penalaran antara yang dihasilkan [Large Language Model](/catatan/large-language-model/) sebelum menjawab, yang meningkatkan kinerja pada tugas aritmetika, akal sehat, dan simbolik. CoT berkembang dari teknik prompting menjadi fondasi [Reasoning Model](/catatan/reasoning-model/), tetapi kesetiaannya terhadap proses nalar model yang sebenarnya masih dipertanyakan.

---

## Poin Utama {#poin-utama}

- **Prompting Few-Shot:** Delapan contoh CoT membuat model 540B mencapai akurasi SOTA di GSM8K saat itu; kemampuan ini muncul pada model yang cukup besar. [1]
- **Zero-Shot:** Menambahkan "Let's think step by step" sebelum jawaban sudah memicu penalaran bertahap tanpa contoh. [2]
- **Tanpa Prompt:** Jalur CoT sering sudah ada di antara token alternatif top-k dan dapat dimunculkan hanya dengan mengubah proses decoding. [3]

| Perluasan | Ide Inti | Sumber |
|---|---|---|
| **Self-Consistency** | Mengambil beragam jalur penalaran lalu memilih jawaban paling konsisten | [4] |
| **Tree of Thoughts** | Menjelajahi banyak jalur pemikiran dan mengevaluasi pilihan secara mandiri | [5] |
| **Supervisi Proses** | Umpan balik per langkah mengungguli supervisi hasil akhir pada soal MATH | [6] |
| **CRoS** | Reward kausalitas pada CoT teracak agar CoT benar-benar memengaruhi jawaban dalam RLVR | [7] |

> **⚠️ Batasan / Risiko**
>
> Penjelasan CoT dapat secara sistematis tidak mencerminkan alasan prediksi yang sebenarnya, misalnya mengabaikan bias pada input [8], dan model bervariasi besar dalam seberapa kuat jawabannya bergantung pada CoT [9].

---

## Contoh / Penerapan {#contoh-penerapan}

- **Aritmetika dan Logika:** CoT meningkatkan kinerja pada beragam tugas aritmetika, akal sehat, dan simbolik pada tiga LLM besar. [1]
- **Pemantauan Keselamatan:** Karena CoT tampak transparan, ia menarik untuk pengawasan, tetapi transparansi ini hanya berguna bila CoT setia. [8][9]
- **Di Wiki Ini:** Dirujuk oleh [Reasoning Model](/catatan/reasoning-model/) dan [BELT](/catatan/belt/); baca juga [Few-Shot Learning](/catatan/few-shot-learning/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reasoning Model](/catatan/reasoning-model/)
- **Terkait:** [Few-Shot Learning](/catatan/few-shot-learning/), [Interpretability](/catatan/interpretability/), [BELT](/catatan/belt/)

---

## Sumber {#sumber}

- **[1]:** [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903) — Menunjukkan rangkaian langkah penalaran antara dalam prompt meningkatkan penalaran kompleks pada LLM besar.
- **[2]:** [Large Language Models are Zero-Shot Reasoners](https://arxiv.org/abs/2205.11916) — Menunjukkan frasa "Let's think step by step" memicu penalaran bertahap zero-shot pada LLM.
- **[3]:** [Chain-of-Thought Reasoning Without Prompting](https://arxiv.org/abs/2402.10200) — Menemukan jalur CoT dapat dimunculkan dari LLM pralatih hanya dengan memeriksa token alternatif top-k saat decoding.
- **[4]:** [Self-Consistency Improves Chain of Thought Reasoning](https://arxiv.org/abs/2203.11171) — Self-consistency mengambil beragam jalur penalaran lalu memilih jawaban paling konsisten untuk meningkatkan akurasi.
- **[5]:** [Tree of Thoughts](https://arxiv.org/abs/2305.10601) — Menggeneralisasi CoT menjadi penjelajahan banyak jalur pemikiran dengan evaluasi diri untuk pemecahan masalah yang disengaja.
- **[6]:** [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050) — Menemukan supervisi proses per langkah jauh mengungguli supervisi hasil untuk melatih model memecahkan soal MATH.
- **[7]:** [CRoS](https://arxiv.org/abs/2610.42054) — CRoS memberi reward agar CoT benar-benar berkontribusi kausal pada jawaban akhir dalam pelatihan RLVR.
- **[8]:** [Language Models Don't Always Say What They Think](https://arxiv.org/abs/2305.04388) — Menunjukkan penjelasan CoT dapat salah merepresentasikan alasan prediksi model ketika input diberi fitur bias.
- **[9]:** [Measuring Faithfulness in Chain-of-Thought Reasoning](https://arxiv.org/abs/2307.13702) — Mengintervensi CoT untuk mengukur seberapa kuat jawaban model bergantung padanya, dengan variasi besar antartugas.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
