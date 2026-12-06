---
layout: note
title: "Machine Learning"
permalink: /catatan/machine-learning/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Bidang [Artificial Intelligence](/catatan/artificial-intelligence/) yang mengembangkan algoritma statistik untuk mempelajari pola dari data lalu menggeneralisasi ke data baru tanpa diprogram secara eksplisit. Kinerjanya sangat bergantung pada representasi data, sehingga *deep learning* yang mempelajari representasi berlapis kini menjadi pendekatan dominan.

---

## Poin Utama {#poin-utama}

- **Fondasi:** Statistika dan optimasi matematis; model dilatih meminimalkan *loss* pada data latih, umumnya dengan *stochastic gradient descent*.
- **Paradigma:** [Supervised Learning](/catatan/supervised-learning/) belajar dari data berlabel, [Unsupervised Learning](/catatan/unsupervised-learning/) mencari struktur tanpa label, dan [Reinforcement Learning](/catatan/reinforcement-learning/) belajar dari imbalan interaksi dengan lingkungan.
- **Representasi:** Keberhasilan algoritma ML bergantung pada representasi data; *deep learning* memakai banyak lapisan pemrosesan dan *backpropagation* untuk mempelajari representasi berjenjang secara otomatis.
- **Generalisasi:** Jaringan saraf besar dapat menghafal label acak sepenuhnya, sehingga regularisasi klasik saja tidak menjelaskan mengapa model besar tetap menggeneralisasi dengan baik.

| Paradigma | Sinyal Belajar | Contoh Tugas |
|---|---|---|
| [Supervised Learning](/catatan/supervised-learning/) | Pasangan masukan dan label | Klasifikasi gambar, regresi harga |
| [Unsupervised Learning](/catatan/unsupervised-learning/) | Struktur data tanpa label | Klasterisasi, pembelajaran fitur |
| [Reinforcement Learning](/catatan/reinforcement-learning/) | Imbalan dari lingkungan | Bermain game Atari, kendali robot |

> **⚠️ Batasan / Risiko**
>
> Model dapat *overfitting* pada data latih dan kualitas generalisasinya bisa turun akibat pilihan pelatihan, misalnya *batch* sangat besar yang cenderung berakhir di minimum tajam; evaluasi pada data uji terpisah tetap wajib.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Visi Komputer:** ResNet memakai *residual learning* untuk melatih jaringan hingga 152 lapisan, delapan kali lebih dalam dari VGG, dan memenangi ImageNet 2015.
- **Kendali dari Piksel:** DQN mempelajari kebijakan langsung dari piksel mentah dan mengungguli pakar manusia pada tiga game Atari 2600 (lihat [Deep Reinforcement Learning](/catatan/deep-reinforcement-learning/)).
- **Model Fondasi:** Model yang dilatih pada data luas berskala besar, seperti BERT dan GPT-3, diadaptasi ke banyak tugas hilir dan menjadi dasar [Large Language Model](/catatan/large-language-model/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** [Deep Reinforcement Learning](/catatan/deep-reinforcement-learning/), [Large Language Model](/catatan/large-language-model/), [Computer Science](/catatan/computer-science/)

---

## Sumber {#sumber}

- **[1]:** [Machine learning (Wikipedia)](https://en.wikipedia.org/wiki/Machine_learning) — Ensiklopedia tentang ML sebagai algoritma statistik yang mempelajari pola data dan menggeneralisasi ke data baru.
- **[2]:** [What is Machine Learning? (IBM)](https://www.ibm.com/think/topics/machine-learning) — Artikel IBM tentang ML sebagai cabang AI yang mempelajari pola data latih untuk inferensi akurat.
- **[3]:** [Machine Learning Crash Course (Google)](https://developers.google.com/machine-learning/crash-course) — Kursus kilat Google tentang konsep inti ML seperti regresi, klasifikasi, data, dan generalisasi.
- **[4]:** [Deep learning (Nature)](https://www.nature.com/articles/nature14539) — Ulasan LeCun, Bengio, dan Hinton tentang model berlapis yang mempelajari representasi berjenjang lewat backpropagation.
- **[5]:** [Representation Learning: A Review and New Perspectives](https://arxiv.org/abs/1206.5538) — Ulasan yang berargumen keberhasilan algoritma ML bergantung pada representasi data dan meninjau pembelajaran fitur tanpa label serta deep learning.
- **[6]:** [Understanding deep learning requires rethinking generalization](https://arxiv.org/abs/1611.03530) — Eksperimen yang menunjukkan jaringan konvolusi mutakhir mudah menghafal label acak sehingga teori generalisasi tradisional tidak memadai.
- **[7]:** [On Large-Batch Training for Deep Learning: Generalization Gap and Sharp Minima](https://arxiv.org/abs/1609.04836) — Menyelidiki penurunan generalisasi pada pelatihan batch besar yang cenderung berakhir di minimum tajam.
- **[8]:** [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385) — Kerangka residual learning yang memudahkan pelatihan jaringan sangat dalam hingga 152 lapisan pada ImageNet.
- **[9]:** [Playing Atari with Deep Reinforcement Learning](https://arxiv.org/abs/1312.5602) — Model deep learning pertama yang mempelajari kebijakan kendali langsung dari piksel mentah lewat varian Q-learning.
- **[10]:** [On the Opportunities and Risks of Foundation Models](https://arxiv.org/abs/2108.07258) — Laporan tentang model yang dilatih pada data luas berskala besar dan dapat diadaptasi ke banyak tugas hilir, beserta peluang dan risikonya.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
