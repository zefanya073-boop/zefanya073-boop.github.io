---
layout: note
title: "Prompt Optimization"
permalink: /catatan/prompt-optimization/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Metode meningkatkan hasil LLM dengan memperbarui instruksi, bukan bobot model. Terkait dengan [Context Engineering](/catatan/context-engineering/) dan [System Prompt](/catatan/system-prompt/).

---

## Poin Utama {#poin-utama}

- **GEPA:** Memakai refleksi bahasa alami untuk memperbaiki prompt.
- **Alignment:** Menghapus uraian perilaku buruk dari prompt dapat memperbaiki [AI Alignment](/catatan/ai-alignment/).
- **Kaitan:** Lihat [System Prompt](/catatan/system-prompt/).
- **LLM sebagai Optimizer:** OPRO memakai LLM untuk mengusulkan prompt baru berdasarkan riwayat skor, sedangkan DSPy mengompilasi pipeline LM secara deklaratif.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Prompt Optimization Makes Reward Hacking Legible](/catatan/prompt-optimization-makes-reward-hacking-legible/) dan [Context Engineering](/catatan/context-engineering/); baca juga [System Prompt](/catatan/system-prompt/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Context Engineering](/catatan/context-engineering/)
- **Terkait:** [System Prompt](/catatan/system-prompt/), [Reward Hacking](/catatan/reward-hacking/)

---

## Sumber {#sumber}

- **Makalah:** [GEPA](https://arxiv.org/abs/2507.19457v2) — GEPA mengoptimasi prompt lewat refleksi bahasa alami dan seleksi Pareto, melampaui GRPO dengan rollout jauh lebih sedikit.
- **Makalah:** [Prompt Optimization Makes Reward Hacking Legible](https://arxiv.org/abs/2611.35282) — Mengusulkan optimasi prompt agar strategi reward hacking tertulis eksplisit sehingga mudah dipantau.
- **Makalah:** [Large Language Models as Optimizers (OPRO)](https://arxiv.org/abs/2309.03409) — OPRO memakai LLM sebagai pengoptimal yang mengusulkan solusi atau prompt baru berdasarkan riwayat skor.
- **Makalah:** [DSPy: Compiling Declarative Language Model Calls](https://arxiv.org/abs/2310.03714) — DSPy mengompilasi pemanggilan LM deklaratif menjadi pipeline yang mengoptimalkan diri, menggantikan templat prompt manual.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
