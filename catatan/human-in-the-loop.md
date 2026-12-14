---
layout: note
title: "Human In The Loop"
permalink: /catatan/human-in-the-loop/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Rancangan sistem yang melibatkan manusia dalam pengambilan keputusan atau pelatihan model, misalnya lewat umpan balik preferensi atau persetujuan tindakan. Konsep ini menjadi dasar [Human Oversight](/catatan/human-oversight/) dalam [AI Safety](/catatan/ai-safety/) dan regulasi.

---

## Poin Utama {#poin-utama}

- **Regulasi:** Pasal 14 EU AI Act mewajibkan sistem AI berisiko tinggi dirancang agar dapat diawasi manusia secara efektif. [1]
- **Erosi Pengawasan:** Desain agen AI saat ini dinilai menggerus pengawasan manusia yang efektif; perlu afordans desain dan protokol organisasi. [2]
- **Umpan Balik Preferensi:** Agen dapat belajar tujuan dari preferensi manusia awam dengan umpan balik pada kurang dari 1% interaksinya. [3]
- **Pengawasan Terskala:** Manusia yang berdialog dengan asisten LLM yang tidak andal mengungguli model sendirian maupun dirinya sendiri tanpa bantuan. [4]

| Pendekatan | Gagasan | Sumber |
|---|---|---|
| **Reward Modeling** | Fungsi reward dipelajari dari interaksi pengguna lalu dioptimasi dengan RL | [5] |
| **Iterated Amplification** | Sinyal pelatihan dibangun dari solusi subsoal yang lebih mudah | [6] |
| **Weak-to-Strong** | Pengawas lemah setara GPT-2 memulihkan kinerja mendekati GPT-3.5 pada GPT-4 | [7] |
| **RLHF** | Peringkat manusia menjadi dasar reward model InstructGPT | [8] |

> **⚠️ Batasan / Risiko**
>
> Model kuat yang dilatih dengan pengawasan lemah tidak mencapai kemampuan penuhnya [7], dan kehadiran manusia dalam loop tidak otomatis berarti pengawasan yang efektif. [2]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Identifikasi Biometrik:** EU AI Act mensyaratkan verifikasi oleh minimal dua orang untuk tindakan tertentu berbasis identifikasi biometrik. [1]
- **Di Wiki Ini:** Dirujuk oleh [AI Agents Push Humans Out of the Loop](/catatan/ai-agents-push-humans-out-of-the-loop/); baca juga [Human-Computer Interaction](/catatan/human-computer-interaction/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Safety](/catatan/ai-safety/)
- **Terkait:** [Human-Computer Interaction](/catatan/human-computer-interaction/), [Automation](/catatan/automation/), [Human Oversight](/catatan/human-oversight/)

---

## Sumber {#sumber}

- **[1]:** [EU AI Act, Article 14: Human Oversight](https://artificialintelligenceact.eu/article/14/) — Mewajibkan sistem AI berisiko tinggi dapat diawasi manusia secara efektif, termasuk verifikasi dua orang untuk identifikasi biometrik.
- **[2]:** [AI Agents Push Humans Out of the Loop](https://arxiv.org/abs/2608.23642) — Makalah posisi NeurIPS 2026 bahwa desain agen saat ini melemahkan pengawasan manusia yang efektif.
- **[3]:** [Deep reinforcement learning from human preferences](https://arxiv.org/abs/1706.03741) — Mempelajari tujuan dari preferensi manusia awam dengan umpan balik pada kurang dari 1% interaksi.
- **[4]:** [Measuring Progress on Scalable Oversight for Large Language Models](https://arxiv.org/abs/2211.03540) — Manusia yang dibantu asisten LLM tidak andal mengungguli model maupun dirinya sendiri pada MMLU dan QuALITY.
- **[5]:** [Scalable agent alignment via reward modeling](https://arxiv.org/abs/1811.07871) — Arah riset mempelajari fungsi reward dari interaksi pengguna lalu mengoptimasinya dengan RL.
- **[6]:** [Supervising strong learners by amplifying weak experts](https://arxiv.org/abs/1810.08575) — Iterated Amplification membangun sinyal pelatihan dari solusi subsoal yang lebih mudah.
- **[7]:** [Weak-to-Strong Generalization](https://arxiv.org/abs/2312.09390) — Model kuat yang dilatih pengawas lemah melampaui pengawasnya tetapi belum mencapai kemampuan penuh.
- **[8]:** [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) — InstructGPT: fine-tuning dan RLHF dari peringkat pelabel manusia.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
