---
layout: note
title: "World Model"
permalink: /catatan/world-model/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Model internal yang mempelajari dinamika lingkungan dan memprediksi akibat tindakan. World model memungkinkan agen merencanakan atau berlatih "dalam imajinasi" sebelum bertindak di dunia nyata.

---

## Poin Utama {#poin-utama}

- **Gagasan Awal:** Model generatif dilatih tak terawasi, lalu kebijakan ringkas dilatih di dalamnya dan dipindahkan ke lingkungan asli. [1][2]
- **Perencanaan Laten:** PlaNet merencanakan di ruang laten dari piksel dengan episode jauh lebih sedikit daripada metode model-free. [3]
- **Tanpa Aturan:** MuZero memecahkan rekor di 57 game Atari dan menyamai AlphaZero tanpa mengetahui aturan permainan. [4]
- **Satu Konfigurasi:** DreamerV3 unggul di lebih dari 150 tugas dan pertama mengumpulkan berlian di Minecraft dari nol. [5]

| Arah Baru | Temuan | Sumber |
|---|---|---|
| **Genie** | Lingkungan interaktif 11B dari video internet tanpa label | [6] |
| **I-JEPA** | Prediksi di ruang representasi, bukan piksel | [7] |
| **WebDreamer** | LLM sebagai world model internet untuk agen web | [8] |
| **SafeWebWorld** | 86,1% prediksi masuk akal, tetapi belum tentu aman | [9] |

> **⚠️ Batasan / Risiko**
>
> Prediksi yang masuk akal tidak menjamin keputusan keamanan yang benar. [9]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Agen Web:** World model memperkirakan akibat klik sebelum dijalankan. [8][9]
- **Di Wiki Ini:** Dirujuk oleh [Riset AI Terbaru arXiv Oktober-November 2026](/catatan/riset-ai-terbaru-arxiv-oktober-november-2026/); baca juga [SafeWebWorld](/catatan/safewebworld/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** [SafeWebWorld](/catatan/safewebworld/), [Reinforcement Learning](/catatan/reinforcement-learning/)

---

## Sumber {#sumber}

- **[1]:** [World Models](https://arxiv.org/abs/1803.10122v4) — Model generatif lingkungan RL.
- **[2]:** [Recurrent World Models Facilitate Policy Evolution](https://arxiv.org/abs/1809.01999) — Kebijakan dilatih di dalam world model.
- **[3]:** [Learning Latent Dynamics for Planning from Pixels](https://arxiv.org/abs/1811.04551) — PlaNet.
- **[4]:** [Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model](https://arxiv.org/abs/1911.08265) — MuZero.
- **[5]:** [Mastering Diverse Domains through World Models](https://arxiv.org/abs/2301.04104) — DreamerV3.
- **[6]:** [Genie: Generative Interactive Environments](https://arxiv.org/abs/2402.15391) — Lingkungan interaktif generatif.
- **[7]:** [Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture](https://arxiv.org/abs/2301.08243) — I-JEPA.
- **[8]:** [Is Your LLM Secretly a World Model of the Internet?](https://arxiv.org/abs/2411.06559) — WebDreamer.
- **[9]:** [Beyond Plausible Prediction: Safety Sufficiency in Web World Models](https://arxiv.org/abs/2610.40798) — SafeWebWorld.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
