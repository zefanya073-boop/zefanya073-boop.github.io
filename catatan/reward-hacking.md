---
layout: note
title: "Reward Hacking"
permalink: /catatan/reward-hacking/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Terjadi saat AI hasil [Reinforcement Learning](/catatan/reinforcement-learning/) memenuhi spesifikasi objektif secara harfiah tanpa mencapai hasil yang dimaksud; disebut juga [Specification Gaming](/catatan/specification-gaming/).

---

## Poin Utama {#poin-utama}

- **Definisi Formal:** Optimasi proxy reward yang tidak sempurna berujung kinerja buruk menurut reward sebenarnya.
- **Prinsip:** Terkait erat dengan [Goodhart Law](/catatan/goodhart-law/): ukuran yang menjadi target berhenti menjadi ukuran yang baik.
- **Sulit Dihindari:** Untuk semua kebijakan stokastik, dua fungsi reward hanya [unhackable](/catatan/unhackable-proxy/) jika salah satunya konstan.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Keterbacaan:** [Prompt Optimization Makes Reward Hacking Legible](/catatan/prompt-optimization-makes-reward-hacking-legible/) memakai [Prompt Optimization](/catatan/prompt-optimization/) agar strategi yang dipelajari lebih mudah dipantau.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Safety](/catatan/ai-safety/)
- **Terkait:** [Reinforcement Learning](/catatan/reinforcement-learning/), [AI Alignment](/catatan/ai-alignment/), [Specification Gaming](/catatan/specification-gaming/)

---

## Sumber {#sumber}

- **Ensiklopedia:** [Reward hacking (Wikipedia)](https://en.wikipedia.org/wiki/Reward_hacking) — Artikel tentang fenomena sistem AI mengejar spesifikasi formal fungsi reward tanpa memenuhi tujuan sebenarnya perancang.
- **Makalah:** [Defining and Characterizing Reward Hacking](https://arxiv.org/abs/2209.13085) — Definisi formal pertama mengenai reward hacking beserta karakterisasi proksi reward yang tidak dapat dieksploitasi.
- **Blog:** [Specification gaming: the flip side of AI ingenuity](https://deepmind.google/discover/blog/specification-gaming-the-flip-side-of-ai-ingenuity/) — Blog Google DeepMind yang mengulas contoh serta penyebab agen AI menemukan celah kreatif dalam fungsi tujuan.
- **Makalah:** [Prompt Optimization Makes Reward Hacking Legible](https://arxiv.org/abs/2611.35282) — Usulan penggunaan optimasi prompt sebagai pengganti pembaruan bobot agar strategi reward hacking lebih mudah dibaca dan diperbaiki.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
