---
layout: note
title: "SafeBridge"
permalink: /catatan/safebridge/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Metode penyelarasan keselamatan untuk [Looped Language Model](/catatan/looped-language-model/) di berbagai kedalaman rekuren. SafeBridge mengatasi temuan bahwa keberhasilan [Jailbreak](/catatan/jailbreak/) dapat naik saat model diulang lebih dalam.

---

## Poin Utama {#poin-utama}

- **Masalah:** Keberhasilan serangan jailbreak dapat meningkat pada kedalaman inferensi yang lebih besar. [1]
- **Komponen:** Kontrol ringan spesifik-kedalaman pada lapisan rekuren bersama, penjembatanan state selektif, dan supervisi keselamatan gabungan lintas kedalaman. [1]
- **Hasil:** Menurunkan keberhasilan serangan secara substansial untuk serangan berkedalaman sama maupun lintas kedalaman; abstrak tidak menyebut angka. [1]
- **Latar Arsitektur:** Model berulang mewarisi Universal Transformers [2], dan kini dipakai untuk penalaran laten seperti model kedalaman rekuren 3,5B [3] dan keluarga Ouro. [4]

| Konteks Jailbreak | Temuan | Sumber |
|---|---|---|
| **Mode Kegagalan** | Tujuan bersaing dan generalisasi tak sepadan | [5] |
| **Sufiks Adversarial** | Sufiks otomatis berpindah antarmodel | [6] |
| **JailbreakBench** | Benchmark ketahanan terbuka 100 perilaku | [7] |
| **HarmBench** | 18 metode red teaming terhadap 33 LLM | [8] |

> **⚠️ Batasan / Risiko**
>
> Kode dan checkpoint baru akan dirilis setelah makalah diterima, sehingga hasilnya belum dapat direproduksi secara independen. [1]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Evaluasi per Kedalaman:** Keselamatan model berulang perlu diuji di setiap kedalaman inferensi, bukan hanya satu. [1]
- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](/catatan/jailbreak/) dan [Riset AI arXiv 1-28 Oktober 2026](/catatan/riset-ai-arxiv-1-28-oktober-2026/); baca juga [Looped Language Model](/catatan/looped-language-model/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Alignment](/catatan/ai-alignment/)
- **Terkait:** [Jailbreak](/catatan/jailbreak/), [Looped Language Model](/catatan/looped-language-model/)

---

## Sumber {#sumber}

- **[1]:** [Safe at One Loop, Risky at Another](https://arxiv.org/abs/2610.10625v2) — Keselamatan LoopLM berbeda antarkedalaman; SafeBridge menyelaraskannya.
- **[2]:** [Universal Transformers](https://arxiv.org/abs/1807.03819) — Blok Transformer bersama yang diterapkan berulang.
- **[3]:** [Scaling up Test-Time Compute with Latent Reasoning](https://arxiv.org/abs/2502.05171) — Model kedalaman rekuren 3,5B.
- **[4]:** [Scaling Latent Reasoning via Looped Language Models](https://arxiv.org/abs/2510.25741) — Keluarga Ouro.
- **[5]:** [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) — Mode kegagalan pelatihan keselamatan.
- **[6]:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Sufiks adversarial otomatis.
- **[7]:** [JailbreakBench](https://arxiv.org/abs/2404.01318) — Benchmark ketahanan jailbreak terbuka.
- **[8]:** [HarmBench](https://arxiv.org/abs/2402.04249) — Kerangka evaluasi red teaming otomatis.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
