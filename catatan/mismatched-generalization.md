---
layout: note
title: "Mismatched Generalization"
permalink: /catatan/mismatched-generalization/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kegagalan pelatihan keselamatan menjangkau domain yang sudah dikuasai kemampuan model, misalnya bahasa langka, sandi, atau seni ASCII. Ia adalah salah satu dari dua mode kegagalan penyebab [Jailbreak](/catatan/jailbreak/), bersama tujuan yang bersaing.

---

## Poin Utama {#poin-utama}

- **Definisi:** Pelatihan keselamatan tidak menggeneralisasi ke domain tempat model sudah punya kemampuan; serangan berbasis mode ini berhasil pada GPT-4 dan Claude v1.3. [1]
- **Bahasa Langka:** Menerjemahkan prompt berbahaya ke bahasa bersumber daya rendah membuat GPT-4 memberi konten berbahaya 79% dari waktu di AdvBenchmark. [2]
- **Multibahasa:** Bahasa bersumber daya rendah menghasilkan konten tidak aman sekitar 3 kali lebih sering; pada skenario disengaja mencapai 80,92% untuk ChatGPT. [3]
- **Sandi:** Beberapa sandi menembus penyelarasan keselamatan GPT-4 hampir 100% di beberapa domain. [4]

| Domain yang Tak Terjangkau | Temuan | Sumber |
|---|---|---|
| **Seni ASCII** | Lima LLM gagal mengenali prompt seni ASCII dan dapat dibobol | [5] |
| **Persuasi** | Prompt persuasif mencapai keberhasilan lebih dari 92% pada GPT-4 | [6] |
| **Prompt di Alam Liar** | 1.405 prompt jailbreak dari 131 komunitas | [7] |
| **Sufiks Adversarial** | Sufiks otomatis berpindah ke model tertutup | [8] |

> **⚠️ Batasan / Risiko**
>
> Menambah data keselamatan pada satu bahasa atau format tidak otomatis melindungi bahasa dan format lain [2][3], sehingga kemampuan model yang terus meluas memperbesar celah ini. [1]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Pertahanan Multibahasa:** Kerangka Self-Defense menyusun data keselamatan multibahasa untuk fine-tuning. [3]
- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](/catatan/jailbreak/); baca juga [AI Safety](/catatan/ai-safety/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Jailbreak](/catatan/jailbreak/)
- **Terkait:** [AI Safety](/catatan/ai-safety/), [Out-Of-Distribution](/catatan/out-of-distribution/)

---

## Sumber {#sumber}

- **[1]:** [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) — Dua mode kegagalan pelatihan keselamatan: tujuan yang bersaing dan generalisasi yang tidak sepadan.
- **[2]:** [Low-Resource Languages Jailbreak GPT-4](https://arxiv.org/abs/2310.02446) — Terjemahan ke bahasa bersumber daya rendah membuat GPT-4 memberi konten berbahaya 79% dari waktu.
- **[3]:** [Multilingual Jailbreak Challenges in Large Language Models](https://arxiv.org/abs/2310.06474) — Bahasa bersumber daya rendah sekitar 3 kali lebih rawan; mengusulkan Self-Defense.
- **[4]:** [GPT-4 Is Too Smart To Be Safe: Stealthy Chat with LLMs via Cipher](https://arxiv.org/abs/2308.06463) — Sandi tertentu menembus penyelarasan GPT-4 hampir 100% di beberapa domain.
- **[5]:** [ArtPrompt: ASCII Art-based Jailbreak Attacks against Aligned LLMs](https://arxiv.org/abs/2402.11753) — Prompt seni ASCII membobol GPT-3.5, GPT-4, Gemini, Claude, dan Llama2.
- **[6]:** [How Johnny Can Persuade LLMs to Jailbreak Them](https://arxiv.org/abs/2401.06373) — Prompt adversarial persuasif mencapai keberhasilan lebih dari 92%.
- **[7]:** ["Do Anything Now"](https://arxiv.org/abs/2308.03825) — Analisis 1.405 prompt jailbreak di alam liar.
- **[8]:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Sufiks adversarial otomatis yang universal dan dapat berpindah.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
