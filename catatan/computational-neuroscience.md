---
layout: note
title: "Computational Neuroscience"
permalink: /catatan/computational-neuroscience/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Cabang ilmu saraf yang memakai model matematis dan komputasi untuk memahami cara sistem saraf memproses informasi, dari neuron tunggal hingga jaringan dan kognisi. Bidang ini dan [Machine Learning](/catatan/machine-learning/) saling memengaruhi, dan keduanya bertemu di forum seperti [NeurIPS](/catatan/neurips/).

---

## Poin Utama {#poin-utama}

- **Model Neuron Klasik:** Hodgkin dan Huxley (1952) memberi deskripsi kuantitatif arus membran serta penerapannya pada konduksi dan eksitasi saraf. [1]
- **Cakupan:** Ilmu saraf komputasional dan teoretis membahas pertanyaan seperti apa yang memicu neuron mengirim sinyal, apa kode saraf, dan bagaimana keputusan terbentuk di otak. [2]
- **Pertemuan dengan Deep Learning:** Arsitektur terstruktur dan fungsi biaya yang beragam di ML membuka jalan untuk memandang otak sebagai sistem yang mengoptimalkan fungsi biaya. [3]

| Arah Riset | Ide Inti | Sumber |
|---|---|---|
| **Model Visual Mirip Otak** | ANN rekuren dangkal (CORnet) yang lebih selaras anatomi otak tetap berkinerja tinggi | [4] |
| **Spiking Neural Network** | Neuron diskrit berbasis spike yang lebih realistis secara biologis dan hemat energi | [5][6] |
| **NeuroAI** | Uji Turing terwujud: model hewan AI berinteraksi dengan dunia sensorimotor setara hewan nyata | [7] |
| **Filsafat Ilmu Saraf** | Kajian konsep dan teka-teki khas ilmu saraf, termasuk peran model komputasi | [8] |

> **⚠️ Batasan / Risiko**
>
> Melatih spiking neural network sulit karena sifat spike yang biner dan dinamis, sehingga perlu teknik seperti *surrogate gradient*. [5]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Buku Teks Terbuka:** *Neuronal Dynamics* (Gerstner dkk.) menyediakan buku daring, latihan Python, dan video kuliah dari neuron tunggal hingga model kognisi. [2]
- **Hardware Neuromorfik:** Prosesor SNN neuromorfik meniru jaringan saraf biologis untuk pemrosesan sinyal yang tahan galat dan hemat energi. [5]
- **Konferensi:** NeurIPS 2026 (ke-40) digelar di Sydney dengan satelit di Atlanta dan Paris. [9]
- **Di Wiki Ini:** Dirujuk oleh [NeurIPS](/catatan/neurips/); baca juga [Machine Learning](/catatan/machine-learning/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Computer Science](/catatan/computer-science/)
- **Terkait:** [NeurIPS](/catatan/neurips/), [Machine Learning](/catatan/machine-learning/)

---

## Sumber {#sumber}

- **[1]:** [A Quantitative Description of Membrane Current and its Application to Conduction and Excitation in Nerve](https://pmc.ncbi.nlm.nih.gov/articles/PMC1392413/) — Makalah Hodgkin dan Huxley (J Physiol, 1952) yang memodelkan arus membran untuk menjelaskan konduksi dan eksitasi saraf.
- **[2]:** [Neuronal Dynamics](https://neuronaldynamics.epfl.ch/) — Buku teks daring Gerstner, Kistler, Naud, dan Paninski tentang ilmu saraf komputasional dan teoretis dari neuron hingga kognisi.
- **[3]:** [Towards an Integration of Deep Learning and Neuroscience](https://arxiv.org/abs/1606.03813) — Menghubungkan arsitektur terstruktur dan fungsi biaya beragam di ML dengan hipotesis bahwa otak mengoptimalkan fungsi biaya.
- **[4]:** [Brain-Like Object Recognition with High-Performing Shallow Recurrent ANNs](https://arxiv.org/abs/1909.06161) — Menunjukkan ANN rekuren dangkal dapat selaras dengan anatomi otak sekaligus berkinerja tinggi pada pengenalan objek.
- **[5]:** [Surrogate Gradient Learning in Spiking Neural Networks](https://arxiv.org/abs/1901.09948) — Panduan langkah demi langkah mengatasi tantangan pelatihan SNN yang biner dan dinamis.
- **[6]:** [Deep Learning in Spiking Neural Networks](https://arxiv.org/abs/1804.08150) — Tinjauan deep learning pada SNN yang lebih realistis secara biologis dan hemat energi dibanding ANN.
- **[7]:** [Toward Next-Generation Artificial Intelligence: Catalyzing the NeuroAI Revolution](https://arxiv.org/abs/2210.08340) — Mengusulkan riset NeuroAI dan uji Turing terwujud sebagai peta jalan AI generasi berikutnya.
- **[8]:** [The Philosophy of Neuroscience (Stanford Encyclopedia of Philosophy)](https://plato.stanford.edu/entries/neuroscience/) — Entri ensiklopedia filsafat tentang konsep, isu, dan teka-teki khas ilmu saraf.
- **[9]:** [NeurIPS 2026](https://neurips.cc/) — Situs resmi konferensi tahunan ke-40 Neural Information Processing Systems.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
