---
layout: note
title: "Chatbot"
permalink: /catatan/chatbot/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Aplikasi atau antarmuka untuk bercakap dengan manusia melalui teks atau suara. Chatbot modern berkembang dari model dialog neural domain terbuka menjadi asisten berbasis [Large Language Model](/catatan/large-language-model/) yang diselaraskan dengan umpan balik manusia.

---

## Poin Utama {#poin-utama}

- **Generasi Neural:** DialoGPT dilatih pada 147 juta pertukaran mirip percakapan dari Reddit dan mendekati kinerja manusia pada dialog satu giliran. [1]
- **Ukuran Kemanusiaan:** Meena (2,6B) memperkenalkan metrik SSA (*sensibleness and specificity*) dan menunjukkan korelasi kuat antara perplexity dan SSA. [2]
- **Bukan Sekadar Skala:** BlenderBot menunjukkan percakapan yang baik juga butuh keterampilan seperti empati, pengetahuan, dan persona konsisten, bukan hanya model besar. [3]

| Tahap | Contoh | Ciri Utama | Sumber |
|---|---|---|---|
| **Dialog Neural** | DialoGPT, Meena, BlenderBot | Pralatih pada percakapan media sosial | [1][2][3] |
| **Dialog + Pengetahuan** | LaMDA | Hingga 137B parameter, konsultasi sumber eksternal untuk grounding fakta | [4] |
| **Asisten Selaras** | Sparrow, asisten HH Anthropic | RLHF dengan aturan dan preferensi manusia | [5][6] |
| **Asisten Publik** | ChatGPT | Saudara InstructGPT yang dilatih untuk percakapan | [7] |

> **⚠️ Batasan / Risiko**
>
> Penskalaan saja kurang meningkatkan keselamatan dan grounding faktual; fine-tuning beranotasi dan akses sumber eksternal diperlukan untuk kedua tantangan itu. [4]

---

## Contoh / Penerapan {#contoh-penerapan}

- **ChatGPT:** Dirilis 30 November 2022; format dialog memungkinkannya menjawab pertanyaan lanjutan, mengakui kesalahan, menolak premis keliru, dan menolak permintaan tidak pantas. [7]
- **Data Percakapan Nyata:** LMSYS-Chat-1M merekam satu juta percakapan nyata dengan 25 LLM untuk mempelajari cara orang berinteraksi dengan chatbot. [8]
- **Di Wiki Ini:** Dirujuk oleh [Artificial Intelligence](/catatan/artificial-intelligence/) dan [Large Language Model](/catatan/large-language-model/); baca juga [Natural Language Processing](/catatan/natural-language-processing/) dan [System Prompt](/catatan/system-prompt/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** [Natural Language Processing](/catatan/natural-language-processing/), [System Prompt](/catatan/system-prompt/), [Reinforcement Learning From Human Feedback](/catatan/reinforcement-learning-from-human-feedback/), [Chatbot Arena](/catatan/chatbot-arena/)

---

## Sumber {#sumber}

- **[1]:** [DialoGPT](https://arxiv.org/abs/1911.00536) — Model generasi respons percakapan yang dilatih pada 147 juta pertukaran dari Reddit dan mendekati kinerja manusia pada dialog satu giliran.
- **[2]:** [Towards a Human-like Open-Domain Chatbot](https://arxiv.org/abs/2001.09977) — Memperkenalkan chatbot Meena dan metrik SSA, serta menunjukkan korelasi kuat antara perplexity dan SSA.
- **[3]:** [Recipes for Building an Open-Domain Chatbot](https://arxiv.org/abs/2004.13637) — Menunjukkan chatbot yang baik membutuhkan perpaduan keterampilan percakapan dan strategi generasi, bukan hanya skala.
- **[4]:** [LaMDA: Language Models for Dialog Applications](https://arxiv.org/abs/2201.08239) — Keluarga model dialog hingga 137B parameter yang ditingkatkan keselamatan dan grounding faktualnya lewat fine-tuning dan sumber eksternal.
- **[5]:** [Improving Alignment of Dialogue Agents via Targeted Human Judgements](https://arxiv.org/abs/2209.14375) — Sparrow, agen dialog yang dilatih dengan RLHF berbasis aturan dan bukti pendukung agar lebih membantu dan tidak berbahaya.
- **[6]:** [Training a Helpful and Harmless Assistant with RLHF](https://arxiv.org/abs/2204.05862) — Menerapkan pemodelan preferensi dan RLHF untuk melatih asisten yang membantu dan tidak berbahaya.
- **[7]:** [Introducing ChatGPT (OpenAI)](https://openai.com/index/chatgpt/) — Pengumuman OpenAI tentang ChatGPT yang dapat menjawab pertanyaan lanjutan, mengakui kesalahan, dan menolak permintaan tidak pantas.
- **[8]:** [LMSYS-Chat-1M](https://arxiv.org/abs/2309.11998) — Dataset satu juta percakapan nyata dengan 25 LLM yang dikumpulkan dari demo Vicuna dan Chatbot Arena.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
