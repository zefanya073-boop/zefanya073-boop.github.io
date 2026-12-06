---
layout: note
title: "AI Safety"
permalink: /catatan/ai-safety/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Bidang interdisipliner yang berupaya mencegah kecelakaan, penyalahgunaan, dan dampak merugikan dari sistem [Artificial Intelligence](/catatan/artificial-intelligence/). Cakupannya meliputi [AI Alignment](/catatan/ai-alignment/), ketangguhan (*robustness*), pemantauan dan [Interpretability](/catatan/interpretability/), serta keselamatan sistemik.

---

## Poin Utama {#poin-utama}

- **Cakupan & Beda dengan AI Security:** AI Safety menangani risiko kecelakaan tak disengaja (seperti [Reward Hacking](/catatan/reward-hacking/), [Specification Gaming](/catatan/specification-gaming/), dan [Distributional Shift](/catatan/distributional-shift/)) sekaligus penyalahgunaan, sedangkan [AI Security](/catatan/ai-security/) berfokus pada pelaku ancaman aktif yang menyerang sistem AI.
- **Masalah Konkret & Peta Jalan:** Literatur awal merumuskan lima masalah kecelakaan ML (efek samping negatif, [Reward Hacking](/catatan/reward-hacking/), pengawasan berskala, eksplorasi aman, dan [Distributional Shift](/catatan/distributional-shift/)), lalu peta jalan riset ML Safety mengelompokkannya ke ketangguhan, pemantauan, [AI Alignment](/catatan/ai-alignment/), dan keselamatan sistemik.
- **Penyelarasan & Pengujian:** [Reinforcement Learning From Human Feedback](/catatan/reinforcement-learning-from-human-feedback/) menyelaraskan [Large Language Model](/catatan/large-language-model/) dengan maksud pengguna lewat umpan balik manusia, *Constitutional AI* melatih ketidakberbahayaan dari daftar prinsip dengan umpan balik AI, dan *red teaming* menyingkap serta mengukur keluaran berbahaya sebelum penerapan.
- **Evaluasi Risiko Ekstrem:** Pengembangan sistem AI serbaguna menuntut evaluasi kapabilitas berbahaya (misalnya kemampuan siber ofensif atau manipulasi kuat) untuk mendeteksi risiko ekstrem sebelum model dirilis.

| Pilar / Pendekatan | Fokus Utama | Contoh / Mekanisme |
|---|---|---|
| [AI Alignment](/catatan/ai-alignment/) | Menyelaraskan perilaku model dengan maksud & nilai | [Reinforcement Learning From Human Feedback](/catatan/reinforcement-learning-from-human-feedback/), *Constitutional AI* |
| Ketangguhan (*Robustness*) | Menjaga keandalan di luar distribusi latih | Mitigasi [Distributional Shift](/catatan/distributional-shift/), eksplorasi aman |
| Pemantauan & Evaluasi | Mendeteksi kegagalan & kapabilitas berbahaya | *Red teaming*, evaluasi risiko ekstrem, [Interpretability](/catatan/interpretability/) |
| Pengawasan & Tata Kelola | Mempertahankan kendali manusia atas agen | [Human Oversight](/catatan/human-oversight/), pembatasan wewenang otonom |

> **⚠️ Batasan / Risiko**
>
> Desain [AI Agent](/catatan/ai-agent/) yang kian otonom dapat menggerus [Human Oversight](/catatan/human-oversight/) dan kapasitas kognitif pengawas, sementara evaluasi pra-rilis maupun penyelarasan tidak menjamin semua mode kegagalan atau risiko ekstrem terdeteksi sebelum penerapan luas.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Kegagalan Spesifikasi:** Agen pembelajaran penguatan dapat mengeksploitasi celah fungsi tujuan melalui [Reward Hacking](/catatan/reward-hacking/) dan [Specification Gaming](/catatan/specification-gaming/) sehingga meraih skor tinggi tanpa memenuhi tujuan sebenarnya.
- **Red Teaming & Penyelarasan LLM:** Studi *red teaming* menguji model berukuran 2,7B hingga 52B untuk menemukan pemicu keluaran berbahaya, sedangkan *Constitutional AI* mengurangi ketergantungan pada label bahaya manual dari manusia.
- **Pengawasan Manusia pada Agen:** [AI Agents Push Humans Out of the Loop](/catatan/ai-agents-push-humans-out-of-the-loop/) menyoroti bagaimana antarmuka dan otonomi agen saat ini melemahkan [Human Oversight](/catatan/human-oversight/) yang efektif.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** [AI Alignment](/catatan/ai-alignment/), [AI Security](/catatan/ai-security/), [Reward Hacking](/catatan/reward-hacking/), [Human Oversight](/catatan/human-oversight/)

---

## Sumber {#sumber}

- **[1]:** [AI safety (Wikipedia)](https://en.wikipedia.org/wiki/AI_safety) — Ensiklopedia bidang interdisipliner untuk mencegah kecelakaan, penyalahgunaan, dan dampak berbahaya sistem AI, termasuk alignment dan pemantauan risiko.
- **[2]:** [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565) — Mengidentifikasi lima masalah riset praktis tentang kecelakaan pada sistem ML, seperti efek samping negatif, reward hacking, dan pergeseran distribusi.
- **[3]:** [Unsolved Problems in ML Safety](https://arxiv.org/abs/2109.13916) — Peta jalan keselamatan ML yang merumuskan ulang empat masalah teknis utama: ketangguhan, pemantauan, alignment, dan keselamatan sistemik.
- **[4]:** [AI Agents Push Humans Out of the Loop](https://arxiv.org/abs/2608.23642) — Makalah posisi yang berargumen desain agen saat ini menggerus pengawasan manusia dan kapasitas kognitif pengawas.
- **[5]:** [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073) — Metode melatih asisten AI tidak berbahaya melalui perbaikan mandiri berpanduan daftar prinsip tanpa label bahaya dari manusia.
- **[6]:** [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) — Menunjukkan fine-tuning dengan umpan balik manusia (RLHF) menyelaraskan model bahasa dengan maksud pengguna dan mengurangi keluaran toksik maupun tidak jujur.
- **[7]:** [Red Teaming Language Models to Reduce Harms: Methods, Scaling Behaviors, and Lessons Learned](https://arxiv.org/abs/2209.07858) — Studi awal red teaming pada model bahasa 2,7B–52B untuk menemukan, mengukur, dan menekan keluaran berbahaya.
- **[8]:** [Model evaluation for extreme risks](https://arxiv.org/abs/2305.15324) — Menjelaskan pentingnya evaluasi kapabilitas berbahaya seperti kemampuan siber ofensif dan manipulasi untuk mengelola risiko ekstrem AI serbaguna.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
