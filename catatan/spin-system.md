---
layout: note
title: "Spin System"
permalink: /catatan/spin-system/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Model matematis fisika statistik, seperti model Ising, yang menjelaskan kemagnetan lewat interaksi spin pada kisi. Sistem spin klasik dan kuantum menjadi bahan uji utama pembelajaran mesin untuk mengenali fase dan menyusun [Phase Diagram](/catatan/phase-diagram/).

---

## Poin Utama {#poin-utama}

- **Penemuan Otomatis:** [Phasonaut](/catatan/phasonaut/) memakai dua agen LLM untuk menyusun diagram fase sistem spin klasik dan kuantum secara otomatis. [1]
- **Mengenali Fase:** Jaringan saraf feed-forward mendeteksi parameter urutan dari konfigurasi Monte Carlo, dan jaringan konvolusi mendeteksi fase topologis. [2]
- **Tanpa Label:** PCA hingga VAE pada model Ising 2D dan XY 3D mempelajari parameter yang cocok dengan parameter urutan [3]; metode "confusion" melatih pada label yang sengaja salah untuk menemukan transisi. [4]
- **Kuantum:** Fungsi gelombang jaringan saraf menyelesaikan model spin banyak-benda 1D dan 2D. [5]

| Pendekatan ML-Fisika | Temuan | Sumber |
|---|---|---|
| **CNN + Quantum Monte Carlo** | Memetakan transisi orde pertama, kedua, dan Kosterlitz-Thouless | [6] |
| **Regresi Simbolik** | Memulihkan hukum gaya dan Hamiltonian dari GNN | [7] |
| **Tinjauan** | ML dan ilmu fisika (Rev. Mod. Phys. 2019) | [8] |

> **⚠️ Batasan / Risiko**
>
> Banyak metode diuji pada model yang fasenya sudah diketahui; keandalan pada sistem baru tanpa ground truth tetap perlu verifikasi fisika. [1][4]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Model Ising:** Menjadi tolok ukur standar bagi metode deteksi transisi fase. [3][4]
- **Di Wiki Ini:** Dirujuk oleh [Phasonaut](/catatan/phasonaut/); baca juga [AI For Science](/catatan/ai-for-science/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Phase Diagram](/catatan/phase-diagram/)
- **Terkait:** [AI For Science](/catatan/ai-for-science/), [Phasonaut](/catatan/phasonaut/)

---

## Sumber {#sumber}

- **[1]:** [Fully Automated Discovery of Phase Diagrams Using Agentic Large Language Models](https://arxiv.org/abs/2611.26749) — Sistem Phasonaut.
- **[2]:** [Machine learning phases of matter](https://arxiv.org/abs/1605.01735) — Jaringan saraf mengenali fase materi.
- **[3]:** [Unsupervised learning of phase transitions](https://arxiv.org/abs/1703.02435) — Dari PCA ke VAE.
- **[4]:** [Learning phase transitions by confusion](https://arxiv.org/abs/1610.02048) — Menemukan transisi lewat label yang sengaja salah.
- **[5]:** [Solving the Quantum Many-Body Problem with Artificial Neural Networks](https://arxiv.org/abs/1606.02318) — Fungsi gelombang jaringan saraf.
- **[6]:** [Quantum phase recognition via unsupervised machine learning](https://arxiv.org/abs/1707.00663) — Pengenalan fase kuantum tanpa label.
- **[7]:** [Discovering Symbolic Models from Deep Learning with Inductive Biases](https://arxiv.org/abs/2006.11287) — Regresi simbolik dari GNN.
- **[8]:** [Machine learning and the physical sciences](https://arxiv.org/abs/1903.10563) — Tinjauan ML dan fisika.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
