---
layout: note
title: "Audio-Visual Question Answering"
permalink: /catatan/audio-visual-question-answering/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Tugas menjawab pertanyaan tentang objek visual, suara, dan hubungan keduanya dalam video, yang menuntut pemahaman multimodal serta penalaran spasial-temporal. Pendekatannya berkembang dari jaringan *grounding* khusus menuju LLM multimodal dan agen omni-modal berbasis [Tool Calling](/catatan/tool-calling/).

---

## Poin Utama {#poin-utama}

- **Definisi dan Benchmark:** MUSIC-AVQA berisi lebih dari 45 ribu pasangan tanya-jawab dari 33 templat pertanyaan lintas modalitas. [1]
- **Grounding Spasial-Temporal:** Model awal memakai *grounding* spasial dan temporal; TSG/JTG memfokuskan isyarat audio-visual pada subjek pertanyaan dan menyatukan fusi audio-visual dalam satu aliran. [1][2]
- **LLM Multimodal:** CAT mengumpulkan petunjuk terkait pertanyaan dan memakai DPO sadar-ambiguitas; video-SALMONN menambahkan pemahaman ucapan ke LLM audio-visual. [3][4]
- **Agen Omni-Modal:** Agen dua alat (captioning dan QA omni-modal) setara atau lebih akurat daripada agen beralat khusus dengan biaya inferensi jauh lebih rendah. [5]

| Benchmark | Fokus | Sumber |
|---|---|---|
| **MUSIC-AVQA** | Video musik; objek, suara, dan relasinya | [1] |
| **MUSIC-AVQA v2.0** | Versi seimbang yang mengurangi bias jawaban | [6] |
| **Pano-AVQA** | Video 360° dengan relasi spasial sferis dan audio-visual | [7] |
| **AV-Odyssey** | 4.555 soal pilihan ganda; DeafTest untuk kenyaringan dan nada | [8] |
| **OmniBench** | Penalaran simultan atas gambar, audio, dan teks | [9] |

> **⚠️ Batasan / Risiko**
>
> Bias jawaban yang kuat pada satu modalitas membuat model mengabaikan modalitas lain [6], dan MLLM sering gagal pada tugas pendengaran sederhana seperti membandingkan kenyaringan atau nada [8].

---

## Contoh / Penerapan {#contoh-penerapan}

- **Musik:** AVQA musik memerlukan pemrosesan input khusus, arsitektur spasial-temporal khusus, dan pemodelan spesifik musik karena audionya kontinu dan berlapis padat. [10]
- **Video Berbicara:** video-SALMONN meningkatkan akurasi lebih dari 30 poin pada tugas QA audio-visual yang melibatkan ucapan manusia. [4]
- **Di Wiki Ini:** Dirujuk oleh [Riset AI arXiv 1-28 Oktober 2026](/catatan/riset-ai-arxiv-1-28-oktober-2026/); baca juga [Vision-Language Model](/catatan/vision-language-model/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** [Tool Calling](/catatan/tool-calling/), [Vision-Language Model](/catatan/vision-language-model/), [Benchmark](/catatan/benchmark/)

---

## Sumber {#sumber}

- **[1]:** [Learning to Answer Questions in Dynamic Audio-Visual Scenarios](https://arxiv.org/abs/2203.14072v2) — Memperkenalkan tugas dan benchmark MUSIC-AVQA untuk menjawab pertanyaan tentang objek, suara, dan relasinya dalam video.
- **[2]:** [Target-Aware Spatio-Temporal Reasoning via Answering Questions in Dynamics Audio-Visual Scenarios](https://arxiv.org/abs/2305.12397) — Mengusulkan jaringan grounding spasial-temporal sadar-target dengan modul TSG dan JTG untuk AVQA.
- **[3]:** [CAT: Enhancing Multimodal Large Language Model to Answer Questions in Dynamic Audio-Visual Scenarios](https://arxiv.org/abs/2403.04640) — Meningkatkan MLLM untuk AVQA dengan agregator petunjuk, dataset AVinstruct, dan DPO sadar-ambiguitas.
- **[4]:** [video-SALMONN: Speech-Enhanced Audio-Visual Large Language Models](https://arxiv.org/abs/2406.15704) — LLM audio-visual end-to-end yang memahami bingkai visual, peristiwa audio, musik, dan ucapan.
- **[5]:** [Efficient Agentic Audio-Visual Question Answering through Toolset Pruning and Modality Consolidation](https://arxiv.org/abs/2610.38960v2) — Meneliti efisiensi agen omni-modal untuk AVQA melalui pemangkasan perangkat alat dan konsolidasi modalitas.
- **[6]:** [Tackling Data Bias in MUSIC-AVQA](https://arxiv.org/abs/2310.06238) — Membangun MUSIC-AVQA v2.0 yang seimbang untuk mengurangi bias jawaban yang membuat model mengabaikan modalitas lain.
- **[7]:** [Pano-AVQA: Grounded Audio-Visual Question Answering on 360° Videos](https://arxiv.org/abs/2110.05122) — Benchmark AVQA berbasis 5,4 ribu klip video 360° dengan pertanyaan relasi spasial sferis dan audio-visual.
- **[8]:** [AV-Odyssey Bench](https://arxiv.org/abs/2412.02611) — Benchmark 4.555 soal audio-visual yang menunjukkan MLLM sering gagal pada tugas pendengaran sederhana.
- **[9]:** [OmniBench: Towards The Future of Universal Omni-Language Models](https://arxiv.org/abs/2409.15272) — Benchmark penalaran simultan atas input visual, akustik, dan teks untuk model bahasa omni.
- **[10]:** [Music Audio-Visual Question Answering Requires Specialized Multimodal Designs](https://arxiv.org/abs/2505.20638) — Berargumen bahwa AVQA musik membutuhkan desain multimodal khusus karena audionya kontinu dan berlapis padat.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
