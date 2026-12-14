---
layout: note
title: "Vision-Language Model"
permalink: /catatan/vision-language-model/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Sistem AI yang memahami gambar dan teks sekaligus, umumnya dengan menghubungkan encoder visual ke [Large Language Model](/catatan/large-language-model/). VLM berkembang dari pembelajaran kontrastif hingga asisten multimodal yang mengikuti instruksi.

---

## Poin Utama {#poin-utama}

- **Kontrastif:** CLIP dilatih pada 400 juta pasangan gambar-teks dan menyamai akurasi ResNet-50 di ImageNet secara zero-shot. [1]
- **Few-Shot:** Flamingo mengungguli model yang di-finetune dengan data ribuan kali lebih banyak. [2]
- **Penghubung Efisien:** BLIP-2 mengungguli Flamingo80B 8,7% di VQAv2 zero-shot dengan 54 kali lebih sedikit parameter terlatih. [3]
- **Instruction Tuning:** LLaVA mencapai skor relatif 85,1% terhadap GPT-4 dan 92,53% di ScienceQA. [4]

| Evaluasi & Risiko | Temuan | Sumber |
|---|---|---|
| **MME** | 14 subtugas persepsi dan kognisi, 30 MLLM | [5] |
| **MMMU** | 11,5 ribu soal; GPT-4V 56%, Gemini Ultra 59% | [6] |
| **POPE** | VLM besar banyak berhalusinasi objek | [7] |
| **Domain Prior** | Finetuning sempit mengurangi perhatian pada gambar | [8] |

> **⚠️ Batasan / Risiko**
>
> VLM dapat menyebut objek yang tidak ada di gambar [7], dan finetuning domain sempit membuatnya terdengar ahli sambil mengabaikan gambar; mengurangi jejak itu memulihkan 54% penurunan akurasi MMStar. [8]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Medis:** VLM dipakai untuk [Medical Visual Question Answering](/catatan/medical-visual-question-answering/), tetapi rentan bias domain. [8]
- **Di Wiki Ini:** Dirujuk oleh [MedPACT](/catatan/medpact/); baca juga [Medical Visual Question Answering](/catatan/medical-visual-question-answering/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Large Language Model](/catatan/large-language-model/)
- **Terkait:** [Medical Visual Question Answering](/catatan/medical-visual-question-answering/), [ActDiff](/catatan/actdiff/)

---

## Sumber {#sumber}

- **[1]:** [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020) — CLIP.
- **[2]:** [Flamingo](https://arxiv.org/abs/2204.14198) — VLM untuk few-shot learning.
- **[3]:** [BLIP-2](https://arxiv.org/abs/2301.12597) — Pralatih bahasa-gambar dengan encoder beku.
- **[4]:** [Visual Instruction Tuning](https://arxiv.org/abs/2304.08485) — LLaVA.
- **[5]:** [MME](https://arxiv.org/abs/2306.13394) — Benchmark evaluasi MLLM.
- **[6]:** [MMMU](https://arxiv.org/abs/2311.16502) — Benchmark multimodal multidisiplin.
- **[7]:** [Evaluating Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2305.10355) — POPE.
- **[8]:** [The Illusion of Expertise](https://arxiv.org/abs/2611.39855v1) — Domain prior akibat finetuning sempit.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
