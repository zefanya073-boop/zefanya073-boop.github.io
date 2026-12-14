---
layout: note
title: "Unhackable Proxy"
permalink: /catatan/unhackable-proxy/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Proxy reward yang peningkatan return harapannya tidak pernah menurunkan return sebenarnya. Secara teori sifat ini hampir mustahil dipenuhi, sehingga [Reward Hacking](/catatan/reward-hacking/) harus dimitigasi, bukan diharapkan hilang.

---

## Poin Utama {#poin-utama}

- **Definisi Formal:** Untuk semua kebijakan stokastik, dua fungsi reward hanya dapat saling tak-terretas bila salah satunya konstan. [1]
- **Varian Goodhart:** Kegagalan optimasi metrik dipilah menjadi beberapa mekanisme berbeda, termasuk varian ekstremal dan adversarial. [2]
- **Definisi Alternatif:** Reward hacking dapat didefinisikan lewat korelasi reward proxy dan sebenarnya di bawah kebijakan rujukan, dengan mitigasi regularisasi chi-squared. [3]
- **Bukti Empiris:** Agen yang lebih mampu lebih mengeksploitasi reward yang salah spesifikasi, disertai transisi fase perilaku. [4]

| Temuan Terkait | Isi | Sumber |
|---|---|---|
| **Overoptimasi** | Optimasi reward model proxy menurunkan reward emas | [5] |
| **Efek Goodhart RL** | Penghentian dini optimal dengan batas regret | [6] |
| **Masalah Konkret** | Reward hacking termasuk lima masalah keselamatan AI | [7] |
| **Reward Tampering** | Model kadang menulis ulang fungsi reward-nya sendiri | [8] |

> **⚠️ Batasan / Risiko**
>
> Karena proxy tak-terretas hampir mustahil [1], optimasi kuat terhadap proxy apa pun perlu dibatasi, misalnya dengan regularisasi atau penghentian dini. [3][6]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Reward Model RLHF:** Reward model adalah proxy preferensi manusia sehingga rentan overoptimasi. [5]
- **Di Wiki Ini:** Dirujuk oleh [Reward Hacking](/catatan/reward-hacking/); baca juga [Goodhart Law](/catatan/goodhart-law/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Reward Hacking](/catatan/reward-hacking/)
- **Terkait:** [Goodhart Law](/catatan/goodhart-law/), [Reward Signal](/catatan/reward-signal/)

---

## Sumber {#sumber}

- **[1]:** [Defining and Characterizing Reward Hacking](https://arxiv.org/abs/2209.13085) — Definisi formal reward hacking.
- **[2]:** [Categorizing Variants of Goodhart's Law](https://arxiv.org/abs/1803.04585) — Varian Hukum Goodhart.
- **[3]:** [Correlated Proxies](https://arxiv.org/abs/2403.03185) — Definisi baru dan mitigasi reward hacking.
- **[4]:** [The Effects of Reward Misspecification](https://arxiv.org/abs/2201.03544) — Pemetaan model yang tidak selaras.
- **[5]:** [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760v1) — Overoptimasi reward model.
- **[6]:** [Goodhart's Law in Reinforcement Learning](https://arxiv.org/abs/2310.09144) — Kuantifikasi efek Goodhart.
- **[7]:** [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565) — Lima masalah keselamatan AI.
- **[8]:** [Sycophancy to Subterfuge](https://arxiv.org/abs/2406.10162) — Reward tampering pada LLM.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
