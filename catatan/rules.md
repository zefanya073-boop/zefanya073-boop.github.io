---
layout: note
title: "RuLES"
permalink: /catatan/rules/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Rule-following Language Evaluation Scenarios, kerangka terprogram untuk mengukur kepatuhan LLM terhadap aturan sederhana dari pengembang. RuLES menunjukkan hampir semua model kesulitan mematuhi aturan, terutama di bawah serangan.

---

## Poin Utama {#poin-utama}

- **Skenario:** Terdiri atas 14 skenario teks sederhana dengan aturan yang harus dipatuhi. [1]
- **Penilaian:** Tiap skenario memiliki fungsi evaluasi terprogram untuk memeriksa pelanggaran. [1]
- **Hasil:** Hampir semua model kesulitan, bahkan pada kasus sederhana, dan serangan optimasi sederhana menaikkan tingkat kegagalan. [1]
- **Kode:** Kode benchmark dirilis di GitHub berlisensi Apache-2.0. [2]

| Konteks | Temuan | Sumber |
|---|---|---|
| **Hierarki Instruksi** | Melatih model memprioritaskan instruksi berprivilese | [3] |
| **Model Spec** | Rantai komando platform, pengembang, pengguna | [4] |
| **StruQ** | Memisahkan saluran prompt dan data | [5] |
| **Jailbreak** | Tujuan bersaing dan generalisasi tak sepadan | [6] |
| **Kebocoran Prompt** | Pembajakan tujuan dan kebocoran prompt pada GPT-3 | [7] |
| **Nevan** | Rahasia system prompt bocor dari 296 dari 363 model | [8] |

> **⚠️ Batasan / Risiko**
>
> Skenario RuLES sederhana dan sintetis; kegagalan pada aturan sederhana menunjukkan risiko, tetapi kepatuhan di RuLES belum menjamin kepatuhan pada aturan nyata yang kompleks. [1][8]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Uji Kepatuhan Aturan:** Mengukur apakah [System Prompt](/catatan/system-prompt/) pengembang tetap dipatuhi saat pengguna mencoba melanggarnya. [1]
- **Di Wiki Ini:** Dirujuk oleh [System Prompt](/catatan/system-prompt/); baca juga [Jailbreak](/catatan/jailbreak/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [System Prompt](/catatan/system-prompt/), [Jailbreak](/catatan/jailbreak/)

---

## Sumber {#sumber}

- **[1]:** [Can LLMs Follow Simple Rules?](https://arxiv.org/abs/2311.04235) — RuLES: 14 skenario dengan fungsi evaluasi terprogram.
- **[2]:** [normster/llm_rules (GitHub)](https://github.com/normster/llm_rules) — Repositori kode benchmark RuLES.
- **[3]:** [The Instruction Hierarchy](https://arxiv.org/abs/2404.13208) — Melatih LLM memprioritaskan instruksi berprivilese.
- **[4]:** [OpenAI Model Spec (2025/04/11)](https://model-spec.openai.com/2025-04-11.html) — Rantai komando instruksi model OpenAI.
- **[5]:** [StruQ](https://arxiv.org/abs/2402.06363) — Pertahanan prompt injection dengan kueri terstruktur.
- **[6]:** [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) — Mode kegagalan pelatihan keselamatan.
- **[7]:** [Ignore Previous Prompt](https://arxiv.org/abs/2211.09527) — Teknik serangan terhadap model bahasa.
- **[8]:** [Eight in Ten LLMs Leak System-Prompt Secrets](https://arxiv.org/abs/2611.21956) — Audit kebocoran rahasia system prompt.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
