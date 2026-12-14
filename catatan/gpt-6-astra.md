---
layout: note
title: "GPT-6 Astra"
permalink: /catatan/gpt-6-astra/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Model penalaran OpenAI kelas atas dengan jendela konteks 1.050.000 token. Ia meraih rata-rata Pass@1 tertinggi di [ShellBench](/catatan/shellbench/) (62,5%) dan dievaluasi luas sebagai kebijakan robot, agen navigasi, dan sistem visi.

---

## Poin Utama {#poin-utama}

- **Spesifikasi:** ID `gpt-6-astra`, konteks 1.050.000 token, input maks 922.000, dan keluaran maks 128.000 token. [1]
- **Harga:** Input $10, input ter-cache $1, dan output $50 per 1 juta token, lima kali harga [GPT-6.1 Sol](/catatan/gpt-6-1-sol/). [1][3]
- **Fitur API:** Menambahkan pemanggilan tool asinkron, pengarahan di tengah giliran, dan pemantauan misalignment. [2]
- **ShellBench:** Pass@1 62,5%, Pass@3 75,1%, dan Pass^3 48,8%; GPT-6.1 Sol mencapai 61,4% dengan biaya sekitar seperenamnya. [4]

| Evaluasi | Hasil | Sumber |
|---|---|---|
| **RoboDojo** | Skor 28,97 dan SR rata-rata 22,48% dalam 2.100 percobaan, peringkat pertama | [5] |
| **Kontrol Robot Langsung** | 26,92% di RoboDojo dan 76,0% di RoboTwin 2.0 | [6] |
| **Navigasi VLN-CE** | SR 81,3% di R2R-CE-100 dengan penalaran ultra | [7] |
| **Embodied (12 benchmark)** | Kompeten secara embodied, tetapi belum cerdas secara praktis | [8] |
| **Visi Komputer** | Unggul dalam penalaran visual dan spasial di 55 benchmark | [9] |

> **⚠️ Batasan / Risiko**
>
> Pada LIBERO-GeoMotion GPT-6 Astra hanya mencapai 11,1% secara zero-shot [6], dan angka RoboDojo berbeda antarmakalah karena setelan evaluasinya berbeda. [5][6]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Kebijakan Robot Beku:** LLM tanpa pelatihan ulang dipakai langsung sebagai kebijakan manipulasi. [5][6]
- **Di Wiki Ini:** Dirujuk oleh [ShellBench](/catatan/shellbench/); baca juga [Claude Fable 5.2](/catatan/claude-fable-5-2/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Large Language Model](/catatan/large-language-model/)
- **Terkait:** [Claude Fable 5.2](/catatan/claude-fable-5-2/), [GPT-6.1 Sol](/catatan/gpt-6-1-sol/), [ShellBench](/catatan/shellbench/)

---

## Sumber {#sumber}

- **[1]:** [GPT-6 Astra Model (OpenAI API)](https://developers.openai.com/api/docs/models/gpt-6-astra) — Halaman model resmi: konteks 1.050.000 token, keluaran 128.000 token, dan harga $10/$50 per 1 juta token.
- **[2]:** [Using GPT-6 (OpenAI API)](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6-astra) — Panduan GPT-6 yang menjelaskan tool asinkron, pengarahan di tengah giliran, dan pemantauan misalignment pada Astra.
- **[3]:** [OpenAI API Pricing](https://developers.openai.com/api/docs/pricing) — Halaman harga resmi API OpenAI per model dan jenis token.
- **[4]:** [ShellBench](https://arxiv.org/html/2611.32946v1) — 100 tugas harian untuk membandingkan model dan harness agen; GPT-6 Astra memimpin dengan Pass@1 62,5%.
- **[5]:** [An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond](https://arxiv.org/abs/2609.24170) — GPT-6 Astra sebagai kebijakan robot beku meraih skor 28,97 dan SR 22,48%, peringkat pertama di RoboDojo-Sim.
- **[6]:** [Large Multimodal Models for Direct Robot Control: GPT-6 as a Beginning](https://arxiv.org/abs/2610.28259) — Evaluasi kontrol robot lingkar tertutup di lima benchmark dan benchmark baru LIBERO-GeoMotion.
- **[7]:** [GPT-6-Astra Lights Up Embodied Navigation](https://arxiv.org/abs/2609.29861) — Navigasi visi-bahasa zero-shot hanya dengan RGB monokular, SR 81,3% di R2R-CE-100.
- **[8]:** [Has GPT-6-Astra Achieved Embodied Intelligence?](https://arxiv.org/abs/2610.22471) — Evaluasi embodied di 12 benchmark dan 8 konfigurasi robot.
- **[9]:** [Hard Vision, Easy Vision: What GPT-6 Astra Reveals Across Computer Vision](https://arxiv.org/abs/2609.35718) — Membandingkan GPT-6 Astra dengan lima sistem lain di 34 kapabilitas dan 55 benchmark visi.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
