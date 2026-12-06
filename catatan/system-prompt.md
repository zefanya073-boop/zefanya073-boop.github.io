---
layout: note
title: "System Prompt"
permalink: /catatan/system-prompt/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Instruksi dari pengembang aplikasi untuk [Large Language Model](/catatan/large-language-model/), yang semestinya berprioritas lebih tinggi daripada masukan pengguna dalam [Instruction Hierarchy](/catatan/instruction-hierarchy/).

---

## Poin Utama {#poin-utama}

- **Masalah:** LLM kerap memberi system prompt prioritas setara teks tak tepercaya, sehingga rentan [Prompt Injection](/catatan/prompt-injection/) dan [Jailbreak](/catatan/jailbreak/).
- **Mitigasi:** Melatih GPT-3.5 dengan hierarki instruksi meningkatkan ketangguhan secara drastis.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Audit:** [Nevan](/catatan/nevan/) memperoleh flag dari system prompt pada 296 dari 363 model.
- **Uji Aturan:** [RuLES](/catatan/rules/) memuat 14 skenario teks untuk mengukur kepatuhan aturan.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Large Language Model](/catatan/large-language-model/)
- **Terkait:** [Instruction Hierarchy](/catatan/instruction-hierarchy/), [Prompt Injection](/catatan/prompt-injection/), [Prompt Optimization](/catatan/prompt-optimization/)

---

## Sumber {#sumber}

- **Makalah:** [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) — Melatih LLM memprioritaskan instruksi berprivilese agar tahan terhadap prompt injection dan jailbreak.
- **Makalah:** [Can LLMs Follow Simple Rules?](https://arxiv.org/abs/2311.04235) — RuLES menguji apakah LLM dapat mengikuti aturan sederhana dari pengembang dalam skenario terprogram.
- **Makalah:** [Eight in Ten LLMs Leak System-Prompt Secrets](https://arxiv.org/abs/2611.21956) — Audit 363 model OpenRouter yang menemukan delapan dari sepuluh LLM membocorkan rahasia di system prompt.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
