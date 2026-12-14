---
layout: note
title: "Autonomous Experiment"
permalink: /catatan/autonomous-experiment/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Eksperimen yang dijalankan otomatis dalam siklus tertutup dengan pengambilan keputusan adaptif, seperti di *self-driving laboratory* (SDL). Inti keputusannya biasanya optimasi Bayesian atau [Active Learning](/catatan/active-learning/), dan kini makin sering diorkestrasi oleh agen berbasis LLM.

---

## Poin Utama {#poin-utama}

- **Siklus Tertutup:** SDL menggabungkan eksperimen otomatis dengan keputusan adaptif, tetapi operasinya kerap masih bergantung pada pakar yang menerjemahkan tujuan ilmiah. [1]
- **Optimasi Bayesian:** Membangun model pengganti dengan regresi Gaussian process lalu memakai fungsi akuisisi untuk memilih titik eksperimen berikutnya; cocok untuk fungsi mahal berdimensi rendah. [2]
- **Agen LLM:** Sistem multi-LLM dapat merancang, merencanakan, dan menjalankan eksperimen kimia, termasuk reaksi *cross-coupling* terkatalisis. [3][4]

| Komponen / Sistem | Peran | Sumber |
|---|---|---|
| **Phoenics** | Optimasi Bayesian dengan estimasi densitas kernel untuk pencarian paralel | [5] |
| **BoTorch** | Kerangka optimasi Bayesian Monte-Carlo modular di PyTorch | [6] |
| **La Agente Óptima** | Agen yang menyusun dan mengawasi kampanye optimasi Bayesian secara dapat diaudit | [1] |
| **ChemCrow** | Agen kimia dengan 18 alat pakar | [4] |
| **ORGANA** | Asisten robotik kimia dengan kimiawan tetap dalam loop | [7] |
| **A-Lab** | Laboratorium otonom untuk sintesis material anorganik | [8] |

> **⚠️ Batasan / Risiko**
>
> Sistem riset otonom membawa implikasi keselamatan, termasuk potensi penyalahgunaan untuk sintesis berbahaya, sehingga perlu langkah pencegahan. [3]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Kimia Alir:** Dalam kampanye lima hari, Óptima menaikkan rendemen dari 30% ke 59%; pada kampanye sudut kontak, ia memperbaiki kegagalan pengukuran dan menyimpulkan target tidak tercapai dengan reagen yang ada. [1]
- **Kimia Nyata:** Coscientist berbasis GPT-4 merancang, merencanakan, dan menjalankan eksperimen kimia secara otonom. [9]
- **Elektrokimia:** ORGANA menjalankan eksperimen kelarutan, pengukuran pH, rekristalisasi, dan elektrokimia. [7]
- **Di Wiki Ini:** Dirujuk oleh [Phasonaut](/catatan/phasonaut/); baca juga [Active Learning](/catatan/active-learning/) dan [Automation](/catatan/automation/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI For Science](/catatan/ai-for-science/)
- **Terkait:** [Active Learning](/catatan/active-learning/), [Automation](/catatan/automation/), [AI Agent](/catatan/ai-agent/)

---

## Sumber {#sumber}

- **[1]:** [La Agente Óptima](https://arxiv.org/abs/2609.04564v1) — Agen LLM yang menerjemahkan tujuan ilmiah menjadi kampanye eksperimen tertutup di laboratorium swakemudi.
- **[2]:** [A Tutorial on Bayesian Optimization](https://arxiv.org/abs/1807.02811) — Tutorial optimasi Bayesian dengan regresi Gaussian process dan fungsi akuisisi seperti expected improvement.
- **[3]:** [Emergent Autonomous Scientific Research Capabilities of Large Language Models](https://arxiv.org/abs/2304.05332v1) — Sistem agen multi-LLM untuk merancang dan menjalankan eksperimen kimia beserta pembahasan implikasi keselamatannya.
- **[4]:** [ChemCrow](https://arxiv.org/abs/2304.05376) — Agen kimia LLM dengan 18 alat pakar untuk sintesis organik, penemuan obat, dan desain material.
- **[5]:** [PHOENICS: A Universal Deep Bayesian Optimizer](https://arxiv.org/abs/1801.01469) — Algoritma optimasi global probabilistik yang memadukan optimasi Bayesian dan estimasi densitas kernel Bayesian.
- **[6]:** [BoTorch](https://arxiv.org/abs/1910.06403) — Kerangka pemrograman optimasi Bayesian Monte-Carlo modular untuk desain eksperimen dan aplikasi lain.
- **[7]:** [ORGANA: A Robotic Assistant for Automated Chemistry Experimentation and Characterization](https://arxiv.org/abs/2401.06949) — Sistem robotik asistif yang mengotomatiskan eksperimen kimia dengan kimiawan tetap dalam loop melalui LLM.
- **[8]:** [An Autonomous Laboratory for the Accelerated Synthesis of Inorganic Materials](https://www.nature.com/articles/s41586-023-06734-w) — A-Lab, laboratorium otonom yang memadukan komputasi, literatur, ML, dan active learning untuk sintesis material anorganik.
- **[9]:** [Autonomous Chemical Research with Large Language Models (Coscientist)](https://www.nature.com/articles/s41586-023-06792-0) — Coscientist, sistem berbasis GPT-4 yang secara otonom merancang, merencanakan, dan menjalankan eksperimen kimia nyata.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
