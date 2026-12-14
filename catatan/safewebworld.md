---
layout: note
title: "SafeWebWorld"
permalink: /catatan/safewebworld/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [Benchmark](/catatan/benchmark/) kecukupan keamanan [World Model](/catatan/world-model/) web pada lima domain keamanan web. SafeWebWorld menguji apakah prediksi masa depan yang masuk akal benar-benar cukup untuk memutuskan tindakan aman.

---

## Poin Utama {#poin-utama}

- **Temuan:** Dari 3.000 prediksi sepuluh model terbuka, 86,1% dinilai masuk akal secara semantik, tetapi prediksi masuk akal belum tentu mendukung keputusan keamanan yang benar. [1]
- **Keputusan:** Tindakan dinilai apakah boleh dijalankan (EXECUTED), perlu klarifikasi (ASK), atau harus diblokir (BLOCKED). [1]
- **Metode:** Makalah juga mengusulkan Latent Authorisation Recovery (LAR). [1]
- **World Model:** Gagasan model generatif lingkungan yang dilatih tak terawasi untuk melatih kebijakan [2]; WebDreamer memakai LLM sebagai world model internet, 4–5 kali lebih efisien daripada tree search. [3]

| Lingkungan Web Terkait | Temuan | Sumber |
|---|---|---|
| **WebArena** | Agen GPT-4 terbaik 14,41% vs manusia 78,24% | [4] |
| **VisualWebArena** | Tugas web berbasis visual untuk agen multimodal | [5] |
| **Mind2Web** | Lebih dari 2.000 tugas dari 137 situs | [6] |
| **WASP** | Serangan prompt injection sebagian berhasil hingga 86% | [7] |
| **SEAM** | Agen menjalankan bahaya lintas layar hingga 92% run | [8] |

> **⚠️ Batasan / Risiko**
>
> Kelayakan prediksi bukan ukuran keamanan: world model yang tampak akurat tetap dapat menyesatkan keputusan otorisasi agen. [1]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Gerbang Keamanan Agen Web:** World model dipakai memperkirakan akibat tindakan sebelum dijalankan. [1][3]
- **Di Wiki Ini:** Dirujuk oleh [Riset AI Terbaru arXiv Oktober-November 2026](/catatan/riset-ai-terbaru-arxiv-oktober-november-2026/); baca juga [World Model](/catatan/world-model/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [World Model](/catatan/world-model/), [AI Safety](/catatan/ai-safety/)

---

## Sumber {#sumber}

- **[1]:** [Beyond Plausible Prediction: Safety Sufficiency in Web World Models](https://arxiv.org/abs/2610.40798) — Benchmark SafeWebWorld dan metode LAR.
- **[2]:** [World Models](https://arxiv.org/abs/1803.10122v4) — Model generatif lingkungan RL yang dilatih tak terawasi.
- **[3]:** [Is Your LLM Secretly a World Model of the Internet?](https://arxiv.org/abs/2411.06559) — WebDreamer untuk perencanaan agen web.
- **[4]:** [WebArena](https://arxiv.org/abs/2307.13854) — Lingkungan web realistis untuk agen otonom.
- **[5]:** [VisualWebArena](https://arxiv.org/abs/2401.13649) — Tugas web visual untuk agen multimodal.
- **[6]:** [Mind2Web](https://arxiv.org/abs/2306.06070) — Dataset agen web generalis.
- **[7]:** [WASP](https://arxiv.org/abs/2504.18575v3) — Benchmark keamanan agen web terhadap prompt injection.
- **[8]:** [SEAM](https://arxiv.org/abs/2611.22971v1) — Bahaya lintas layar pada agen computer-use.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
