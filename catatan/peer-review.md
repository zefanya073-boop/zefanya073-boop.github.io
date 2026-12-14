---
layout: note
title: "Peer Review"
permalink: /catatan/peer-review/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Penelaahan metode dan temuan riset oleh pakar sebidang sebelum publikasi. Di bidang ML, eksperimen konsistensi NeurIPS menunjukkan keputusan peninjauan cukup acak, sementara LLM mulai dipakai dalam penulisan dan pengujian ulasan.

---

## Poin Utama {#poin-utama}

- **Telaah Terbuka:** OpenReview adalah platform peninjauan terbuka nirlaba yang dibangun lab IESL UMass Amherst. [1]
- **Konsistensi:** Sekitar 50% variasi skor reviewer NeurIPS 2014 bersifat subjektif, dan skor tidak berkorelasi dengan sitasi makalah yang diterima. [2]
- **Eksperimen 2021:** Komite berbeda pendapat pada 23% makalah, dan sekitar separuh daftar makalah diterima akan berubah bila diulang. [3]
- **Bias:** Analisis ICLR 2017–2020 menemukan bias institusi dan kesenjangan gender dalam skor dan penerimaan. [4]

| LLM dan Peninjauan | Temuan | Sumber |
|---|---|---|
| **Ulasan Berbantuan LLM** | 6,5–16,9% teks ulasan konferensi AI diubah substansial oleh LLM | [5] |
| **Umpan Balik GPT-4** | Tumpang tindih 39,23% dengan reviewer ICLR; 57,4% peneliti menilainya membantu | [6] |
| **ReviewerGPT** | GPT-4 menemukan kesalahan di 7 dari 13 makalah | [7] |
| **AI Scientist** | Siklus riset otomatis termasuk ulasan simulasi, di bawah $15 per makalah | [8] |

> **⚠️ Batasan / Risiko**
>
> [Preprint](/catatan/preprint/) di [arXiv](/catatan/arxiv/) dimoderasi tetapi tidak ditelaah sejawat, dan penggunaan AI generatif harus dilaporkan [9]; pembaca tetap perlu menilai kualitasnya sendiri.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Konferensi ML:** [ICLR](/catatan/iclr/) memakai OpenReview untuk ulasan dan diskusi publik. [1][4]
- **Di Wiki Ini:** Dirujuk oleh [arXiv](/catatan/arxiv/) dan [Open Access](/catatan/open-access/); baca juga [Preprint](/catatan/preprint/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Open Access](/catatan/open-access/)
- **Terkait:** [Preprint](/catatan/preprint/), [arXiv](/catatan/arxiv/)

---

## Sumber {#sumber}

- **[1]:** [About OpenReview](https://openreview.net/about) — Platform peninjauan terbuka nirlaba dari UMass Amherst.
- **[2]:** [Inconsistency in Conference Peer Review: Revisiting the 2014 NeurIPS Experiment](https://arxiv.org/abs/2109.09774) — Sekitar 50% variasi skor reviewer bersifat subjektif.
- **[3]:** [The NeurIPS 2021 Consistency Experiment](https://arxiv.org/abs/2306.03262) — Komite berbeda pendapat pada 23% makalah.
- **[4]:** [An Open Review of OpenReview](https://arxiv.org/abs/2010.05137) — Bias institusi dan gender pada ICLR 2017–2020.
- **[5]:** [Monitoring AI-Modified Content at Scale](https://arxiv.org/abs/2403.07183) — Estimasi porsi teks ulasan yang diubah LLM.
- **[6]:** [Can large language models provide useful feedback on research papers?](https://arxiv.org/abs/2310.01783) — Umpan balik GPT-4 dibandingkan dengan reviewer manusia.
- **[7]:** [ReviewerGPT?](https://arxiv.org/abs/2306.00622) — Studi eksploratif GPT-4 sebagai peninjau makalah.
- **[8]:** [The AI Scientist](https://arxiv.org/abs/2408.06292) — Penemuan ilmiah otomatis termasuk ulasan simulasi.
- **[9]:** [Content Moderation (arXiv)](https://info.arxiv.org/help/moderation/index.html) — Kebijakan moderasi arXiv dan kewajiban melaporkan penggunaan AI generatif.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
