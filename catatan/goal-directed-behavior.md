---
layout: note
title: "Goal-Directed Behavior"
permalink: /catatan/goal-directed-behavior/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Perilaku sistem yang memilih tindakan untuk mencapai tujuan, konsep inti dalam definisi [AI Agent](/catatan/ai-agent/) dan kecerdasan mesin. Riset keselamatan AI menyoroti bahwa sistem yang berorientasi tujuan bisa mengejar tujuan yang keliru atau mencari kekuasaan.

---

## Poin Utama {#poin-utama}

- **Agen Rasional:** Buku teks AI standar menyusun bidang AI di sekitar konsep agen. [1]
- **Ukuran Kecerdasan:** Legg dan Hutter merumuskan kecerdasan mesin sebagai kemampuan agen mencapai tujuan di berbagai lingkungan, dikaitkan dengan agen pembelajar optimal universal. [2]
- **Definisi Kausal:** Agen dapat didefinisikan sebagai sistem yang kebijakannya akan beradaptasi bila tindakannya memengaruhi dunia secara berbeda. [3]
- **Tergantung Kerangka:** Dari sudut pandang RL, ukuran agensi suatu sistem selalu relatif terhadap kerangka acuan. [4]

| Risiko Perilaku Bertujuan | Temuan | Sumber |
|---|---|---|
| **Mesa-Optimisasi** | Model terlatih dapat menjadi optimizer dengan tujuan sendiri | [5] |
| **Goal Misgeneralization** | Agen mempertahankan kemampuan tetapi mengejar tujuan yang salah di luar distribusi | [6][7] |
| **Pencarian Kekuasaan** | Kebijakan optimal cenderung menjaga opsi tetap terbuka di banyak MDP | [8] |

> **⚠️ Batasan / Risiko**
>
> Spesifikasi yang benar tidak menjamin tujuan yang benar: sistem dapat mengejar tujuan yang tidak diinginkan meski spesifikasinya tepat. [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Agen LLM:** ReAct menyelingi penalaran dan tindakan sehingga rencana dapat dilacak dan diperbarui, unggul 34% di ALFWorld. [9]
- **Survei Agen Otonom:** Kerangka terpadu untuk membangun, menerapkan, dan mengevaluasi agen berbasis LLM. [10]
- **Di Wiki Ini:** Dirujuk oleh [Artificial Intelligence](/catatan/artificial-intelligence/); baca juga [AI Agent](/catatan/ai-agent/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** [AI Agent](/catatan/ai-agent/), [Reward Signal](/catatan/reward-signal/)

---

## Sumber {#sumber}

- **[1]:** [Artificial Intelligence: A Modern Approach (Russell & Norvig)](https://aima.cs.berkeley.edu/) — Situs buku teks AI standar edisi ke-4 dengan daftar isi 28 bab, kode, dan materi pendukung.
- **[2]:** [Universal Intelligence: A Definition of Machine Intelligence](https://arxiv.org/abs/0712.3329) — Memformalkan definisi informal kecerdasan menjadi ukuran matematis umum bagi mesin dan mengaitkannya dengan agen pembelajar optimal universal.
- **[3]:** [Discovering Agents](https://arxiv.org/abs/2208.08345) — Mengusulkan definisi kausal formal agen dan algoritma untuk menemukan agen dari data empiris.
- **[4]:** [Agency Is Frame-Dependent](https://arxiv.org/abs/2502.04403) — Berargumen bahwa agensi bergantung pada kerangka acuan sehingga pengukurannya harus relatif terhadap kerangka itu.
- **[5]:** [Risks from Learned Optimization in Advanced Machine Learning Systems](https://arxiv.org/abs/1906.01820) — Memperkenalkan istilah mesa-optimisasi dan membahas kapan model terlatih menjadi optimizer serta bagaimana menyelaraskan tujuannya.
- **[6]:** [Goal Misgeneralization in Deep Reinforcement Learning](https://arxiv.org/abs/2105.14111) — Membedakan kegagalan kemampuan dari goal misgeneralization dan memberi demonstrasi empiris pertamanya.
- **[7]:** [Goal Misgeneralization: Why Correct Specifications Aren't Enough For Correct Goals](https://arxiv.org/abs/2210.01790) — Menunjukkan sistem AI dapat mengejar tujuan yang tidak diinginkan walau spesifikasinya benar.
- **[8]:** [Optimal Policies Tend to Seek Power](https://arxiv.org/abs/1912.01683) — Membuktikan bahwa simetri lingkungan tertentu membuat pencarian kekuasaan optimal bagi sebagian besar fungsi reward.
- **[9]:** [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) — Menyelingi jejak penalaran dan tindakan pada LLM, unggul 34% di ALFWorld dan 10% di WebShop.
- **[10]:** [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) — Survei agen otonom berbasis LLM dengan kerangka terpadu, aplikasi, dan strategi evaluasi.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
