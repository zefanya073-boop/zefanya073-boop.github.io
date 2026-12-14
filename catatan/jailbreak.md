---
layout: note
title: "Jailbreak"
permalink: /catatan/jailbreak/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Serangan yang memancing perilaku tak diinginkan dari [Large Language Model](/catatan/large-language-model/) meskipun sudah menjalani pelatihan keselamatan. Jailbreak dapat dibuat manual, dioptimasi otomatis, atau dihasilkan oleh LLM penyerang, sehingga evaluasi dan pertahanannya kini dibakukan.

---

## Poin Utama {#poin-utama}

- **Penyebab:** Dua mode kegagalan pelatihan keselamatan: tujuan yang bersaing dan [Mismatched Generalization](/catatan/mismatched-generalization/); serangan baru berhasil pada semua prompt uji, termasuk terhadap GPT-4 dan Claude v1.3. [1]
- **Di Alam Liar:** Analisis 1.405 prompt jailbreak dari 131 komunitas; lima prompt mencapai tingkat keberhasilan 0,95 pada ChatGPT dan GPT-4. [2]
- **Otomatisasi:** [Adversarial Suffix](/catatan/adversarial-suffix/) hasil optimasi pada Vicuna berpindah ke ChatGPT, Bard, dan Claude [3]; PAIR membuat jailbreak black-box dalam kurang dari dua puluh kueri. [4]
- **Kedalaman Loop:** Pada [Looped Language Model](/catatan/looped-language-model/), keberhasilan serangan dapat naik di kedalaman lebih besar; [SafeBridge](/catatan/safebridge/) menguranginya. [5]

| Benchmark / Pertahanan | Isi | Sumber |
|---|---|---|
| **JailbreakBench** | 100 perilaku, repositori artefak, dan papan peringkat | [6] |
| **HarmBench** | 18 metode red teaming terhadap 33 LLM dan pertahanan | [7] |
| **SmoothLLM** | Mengganggu salinan prompt secara acak lalu menggabungkan jawaban | [8] |

> **⚠️ Batasan / Risiko**
>
> Pertahanan seperti SmoothLLM menukar sebagian kinerja dengan ketahanan [8], dan sufiks adversarial yang dapat berpindah membuat model tertutup pun rentan. [3]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Red Teaming Terstandar:** HarmBench dan JailbreakBench dipakai membandingkan serangan dan pertahanan secara adil. [6][7]
- **Di Wiki Ini:** Baca juga [Instruction Hierarchy](/catatan/instruction-hierarchy/) dan [Prompt Injection](/catatan/prompt-injection/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Security](/catatan/ai-security/)
- **Terkait:** [Prompt Injection](/catatan/prompt-injection/), [System Prompt](/catatan/system-prompt/), [Instruction Hierarchy](/catatan/instruction-hierarchy/)

---

## Sumber {#sumber}

- **[1]:** [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) — Dua mode kegagalan pelatihan keselamatan: tujuan yang bersaing dan generalisasi yang tidak cocok.
- **[2]:** ["Do Anything Now"](https://arxiv.org/abs/2308.03825) — Analisis 1.405 prompt jailbreak di alam liar dari 131 komunitas.
- **[3]:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Sufiks adversarial otomatis yang berpindah ke model publik dan tertutup.
- **[4]:** [Jailbreaking Black Box Large Language Models in Twenty Queries](https://arxiv.org/abs/2310.08419) — PAIR memakai LLM penyerang untuk menyempurnakan jailbreak, sering dalam kurang dari dua puluh kueri.
- **[5]:** [Safe at One Loop, Risky at Another](https://arxiv.org/abs/2610.10625v2) — Keberhasilan jailbreak naik di kedalaman rekuren lebih besar; SafeBridge menurunkannya.
- **[6]:** [JailbreakBench](https://arxiv.org/abs/2404.01318) — Benchmark ketahanan terbuka dengan 100 perilaku dan papan peringkat.
- **[7]:** [HarmBench](https://arxiv.org/abs/2402.04249) — Kerangka evaluasi red teaming otomatis untuk 18 metode dan 33 LLM.
- **[8]:** [SmoothLLM](https://arxiv.org/abs/2310.03684) — Pertahanan berbasis perturbasi acak terhadap GCG, PAIR, dan serangan lain.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
