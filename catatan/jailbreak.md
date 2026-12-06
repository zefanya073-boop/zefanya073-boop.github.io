---
layout: note
title: "Jailbreak"
permalink: /catatan/jailbreak/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Serangan yang memancing perilaku tak diinginkan dari [Large Language Model](/catatan/large-language-model/) meskipun sudah menjalani pelatihan keamanan dalam [AI Safety](/catatan/ai-safety/).

---

## Poin Utama {#poin-utama}

- **Penyebab:** Dua hipotesis kegagalan: tujuan yang bersaing dan [Mismatched Generalization](/catatan/mismatched-generalization/).
- **Otomatisasi:** [Adversarial Suffix](/catatan/adversarial-suffix/) yang dibuat otomatis dapat mendorong respons afirmatif untuk beragam kueri.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Kedalaman Loop:** Pada [Looped Language Model](/catatan/looped-language-model/), keberhasilan serangan dapat naik di kedalaman lebih besar; [SafeBridge](/catatan/safebridge/) menguranginya.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Security](/catatan/ai-security/)
- **Terkait:** [Prompt Injection](/catatan/prompt-injection/), [System Prompt](/catatan/system-prompt/), [Instruction Hierarchy](/catatan/instruction-hierarchy/)

---

## Sumber {#sumber}

- **Makalah:** [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) — Analisis dua mode kegagalan pelatihan keamanan LLM yang memicu jailbreak, yaitu tujuan yang saling bersaing dan generalisasi tak sepadan.
- **Makalah:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Usulan serangan optimasi otomatis untuk menghasilkan akhiran adversarial yang menembus dan berpindah lintas LLM terselaras.
- **Makalah:** [Safe at One Loop, Risky at Another](https://arxiv.org/abs/2610.10625v2) — Evaluasi ketahanan keamanan pada beragam kedalaman pengulangan komputasi dalam Looped Language Models.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
