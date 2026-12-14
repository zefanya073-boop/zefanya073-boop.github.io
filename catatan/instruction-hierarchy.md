---
layout: note
title: "Instruction Hierarchy"
permalink: /catatan/instruction-hierarchy/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Aturan perilaku model ketika instruksi dengan prioritas berbeda saling bertentangan: [System Prompt](/catatan/system-prompt/) dari pengembang didahulukan atas input pengguna dan teks pihak ketiga. Hierarki ini menjadi pertahanan utama terhadap [Prompt Injection](/catatan/prompt-injection/) dan [Jailbreak](/catatan/jailbreak/).

---

## Poin Utama {#poin-utama}

- **Masalah:** LLM kerap menyamakan prioritas system prompt dengan teks tak tepercaya; melatih GPT-3.5 dengan hierarki instruksi sangat meningkatkan ketangguhan dengan penurunan kemampuan minimal. [1]
- **Rantai Komando:** Model Spec OpenAI menetapkan urutan platform, pengembang, pengguna, dan pedoman; data dari alat dan teks kutipan tidak berotoritas secara default. [2]
- **Ikuti Aturan Sederhana:** Benchmark RuLES dengan 14 skenario menunjukkan hampir semua model kesulitan mengikuti aturan pengembang. [3]
- **Pemisahan Saluran:** StruQ memisahkan prompt dan data ke saluran berbeda agar instruksi di data diabaikan. [4]

| Serangan yang Dicegah | Temuan | Sumber |
|---|---|---|
| **Prompt Injection Langsung** | Pembajakan tujuan dan kebocoran prompt pada GPT-3 | [5] |
| **Prompt Injection Tidak Langsung** | Instruksi di data yang diambil dapat mengendalikan aplikasi LLM | [6] |
| **Jailbreak** | Tujuan yang bersaing dan generalisasi yang tidak cocok membuat pelatihan keselamatan gagal | [7] |
| **Sufiks Adversarial** | Sufiks otomatis berpindah ke ChatGPT, Bard, dan Claude | [8] |

> **⚠️ Batasan / Risiko**
>
> Serangan optimasi sederhana tetap menaikkan tingkat kegagalan mengikuti aturan [3], dan sufiks adversarial dapat berpindah antarmodel. [8]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Agen dengan Alat:** Keluaran alat diperlakukan sebagai data, bukan perintah. [2][6]
- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](/catatan/jailbreak/) dan [Nevan](/catatan/nevan/); baca juga [System Prompt](/catatan/system-prompt/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Security](/catatan/ai-security/)
- **Terkait:** [System Prompt](/catatan/system-prompt/), [Prompt Injection](/catatan/prompt-injection/), [Jailbreak](/catatan/jailbreak/)

---

## Sumber {#sumber}

- **[1]:** [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) — Melatih LLM memprioritaskan instruksi berprivilese; pada GPT-3.5 ketangguhan naik tajam.
- **[2]:** [OpenAI Model Spec (2025/04/11)](https://model-spec.openai.com/2025-04-11.html) — Spesifikasi perilaku model OpenAI dengan rantai komando platform, pengembang, pengguna, dan pedoman.
- **[3]:** [Can LLMs Follow Simple Rules?](https://arxiv.org/abs/2311.04235) — RuLES: 14 skenario teks dengan pemeriksaan aturan terprogram; hampir semua model kesulitan.
- **[4]:** [StruQ: Defending Against Prompt Injection with Structured Queries](https://arxiv.org/abs/2402.06363) — Memisahkan prompt dan data ke saluran berbeda untuk menahan prompt injection.
- **[5]:** [Ignore Previous Prompt: Attack Techniques For Language Models](https://arxiv.org/abs/2211.09527) — PromptInject menunjukkan pembajakan tujuan dan kebocoran prompt pada GPT-3.
- **[6]:** [Not what you've signed up for](https://arxiv.org/abs/2302.12173) — Prompt injection tidak langsung lewat data yang diambil, didemonstrasikan pada Bing Chat.
- **[7]:** [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) — Dua mode kegagalan pelatihan keselamatan: tujuan yang bersaing dan generalisasi yang tidak cocok.
- **[8]:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Sufiks adversarial otomatis yang berpindah ke ChatGPT, Bard, dan Claude.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
