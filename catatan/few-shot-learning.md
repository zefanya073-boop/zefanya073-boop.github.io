---
layout: note
title: "Few-Shot Learning"
permalink: /catatan/few-shot-learning/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Pengaturan [Machine Learning](/catatan/machine-learning/) ketika model harus mempelajari tugas atau kelas baru dari sedikit contoh berlabel dengan memanfaatkan pengetahuan awal. Pada [Large Language Model](/catatan/large-language-model/), kemampuan ini muncul sebagai pembelajaran dalam konteks dari beberapa contoh di prompt.

---

## Poin Utama {#poin-utama}

- **Masalah Inti:** Dengan sedikit data, risiko empiris yang diminimalkan tidak dapat diandalkan; metode FSL memakai pengetahuan awal lewat data, model, atau algoritma. [1]
- **Meta-Learning:** MAML melatih parameter awal agar beberapa langkah gradien pada tugas baru sudah menghasilkan generalisasi baik. [2]
- **Metrik:** Matching Networks, Prototypical Networks, dan Relation Network mengklasifikasi contoh baru dengan membandingkannya terhadap set pendukung kecil. [3][4][5]
- **Dalam Konteks:** GPT-3 (175B) menunjukkan peningkatan skala sangat memperbaiki kinerja few-shot tanpa pembaruan gradien, cukup dengan contoh dalam teks. [6]

| Pendekatan | Cara Kerja | Sumber |
|---|---|---|
| **MAML** | Inisialisasi yang mudah di-fine-tune untuk tugas baru | [2] |
| **Matching Networks** | Memetakan set pendukung dan contoh tak berlabel ke label tanpa fine-tuning | [3] |
| **Prototypical Networks** | Jarak ke prototipe tiap kelas di ruang metrik | [4] |
| **Relation Network** | Mempelajari metrik jarak mendalam untuk membandingkan citra | [5] |
| **In-Context Learning** | Contoh demonstrasi di prompt LLM | [6][7] |

> **⚠️ Batasan / Risiko**
>
> Pada pembelajaran dalam konteks, label benar pada demonstrasi ternyata tidak terlalu penting; ruang label, distribusi input, dan format urutan justru pendorong utama kinerja. [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **One-Shot Vision:** Matching Networks menaikkan akurasi one-shot ImageNet dari 87,6% ke 93,2% dan Omniglot dari 88,0% ke 93,8%. [3]
- **Tugas Bahasa:** GPT-3 kuat pada terjemahan, tanya jawab, dan aritmetika tiga digit dalam pengaturan few-shot, tetapi masih kesulitan pada sejumlah dataset. [6]
- **Penalaran:** Delapan contoh [Chain-of-Thought](/catatan/chain-of-thought/) dalam prompt sudah cukup membuat model 540B mencapai SOTA di GSM8K saat itu. [8]
- **Di Wiki Ini:** Dirujuk oleh [Large Language Model](/catatan/large-language-model/); baca juga [Supervised Learning](/catatan/supervised-learning/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Machine Learning](/catatan/machine-learning/)
- **Terkait:** [Supervised Learning](/catatan/supervised-learning/), [Chain-of-Thought](/catatan/chain-of-thought/), [Large Language Model](/catatan/large-language-model/)

---

## Sumber {#sumber}

- **[1]:** [Generalizing from a Few Examples: A Survey on Few-Shot Learning](https://arxiv.org/abs/1904.05046) — Survei FSL yang mengkategorikan metode berdasarkan penggunaan pengetahuan awal pada data, model, dan algoritma.
- **[2]:** [Model-Agnostic Meta-Learning (MAML)](https://arxiv.org/abs/1703.03400) — MAML melatih parameter awal yang cepat beradaptasi pada tugas baru dengan sedikit langkah gradien.
- **[3]:** [Matching Networks for One Shot Learning](https://arxiv.org/abs/1606.04080) — Jaringan yang memetakan set pendukung berlabel kecil dan contoh tak berlabel ke label tanpa fine-tuning.
- **[4]:** [Prototypical Networks for Few-shot Learning](https://arxiv.org/abs/1703.05175) — Prototypical Networks mengklasifikasi kelas baru berdasarkan jarak ke prototipe kelas di ruang metrik.
- **[5]:** [Learning to Compare: Relation Network for Few-Shot Learning](https://arxiv.org/abs/1711.06025) — Relation Network mempelajari metrik jarak mendalam untuk mengenali kelas baru dari sedikit contoh.
- **[6]:** [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) — GPT-3 menunjukkan model bahasa besar dapat belajar tugas baru dari beberapa contoh dalam prompt tanpa fine-tuning.
- **[7]:** [Rethinking the Role of Demonstrations](https://arxiv.org/abs/2202.12837) — Menunjukkan label benar pada demonstrasi tidak terlalu penting bagi pembelajaran dalam konteks.
- **[8]:** [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903) — Menunjukkan rangkaian langkah penalaran antara dalam prompt meningkatkan penalaran kompleks pada LLM besar.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
