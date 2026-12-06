---
layout: note
title: "Human Oversight"
permalink: /catatan/human-oversight/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kemampuan manusia memantau, memahami, dan mengendalikan sistem AI, termasuk tindakan [AI Agent](/catatan/ai-agent/), agar risiko terhadap kesehatan, keselamatan, dan hak dasar dapat dicegah atau ditekan. Tantangannya makin berat ketika sistem melampaui kemampuan pengawasnya, sehingga riset *scalable oversight* mencari cara agar pengawasan tetap efektif.

---

## Poin Utama {#poin-utama}

- **Kewajiban Regulasi:** Pasal 14 EU AI Act mewajibkan sistem AI berisiko tinggi dirancang, termasuk dengan antarmuka manusia-mesin yang sesuai, agar dapat diawasi secara efektif oleh manusia selama digunakan.
- **Bias Otomasi:** Manusia cenderung menerima saran sistem otomatis dan mengabaikan informasi yang bertentangan meski benar; EU AI Act secara eksplisit meminta pengawas tetap sadar akan kecenderungan ini.
- **Erosi oleh Desain Agen:** Desain agen saat ini dinilai menggerus pengawasan yang efektif dan kapasitas kognitif pengawas, sehingga kebutuhan pengawas harus dianggap sama penting dengan kapabilitas agen.
- **Scalable Oversight:** Masalah mengawasi sistem yang berpotensi mengungguli manusia pada sebagian besar keterampilan tugas; pendekatannya antara lain amplifikasi, debat, dan permainan prover-verifier.

| Pendekatan | Ide Inti | Temuan Kunci |
|---|---|---|
| Iterated Amplification | Membangun sinyal latih dari solusi submasalah yang lebih mudah | Mempelajari perilaku kompleks tanpa fungsi reward eksternal |
| Debat | Dua agen berdebat, manusia menilai mana yang paling benar | Dengan permainan optimal dapat menjawab soal PSPACE dengan juri polinomial |
| Weak-to-Strong | Model lemah mengawasi model yang jauh lebih kuat | Model kuat konsisten melampaui pengawas lemahnya |
| Prover-Verifier | Verifier kecil dilatih memeriksa solusi prover | Melatih keterbacaan membantu manusia memeriksa jawaban |

> **⚠️ Batasan / Risiko**
>
> Pengawasan yang hanya formalitas, misalnya persetujuan cepat karena kelelahan, memberi rasa aman palsu; [Skill Atrophy](/catatan/skill-atrophy/) dan bias otomasi dapat membuat manusia gagal mendeteksi kesalahan justru ketika pengawasan paling dibutuhkan.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Asisten untuk Pengawas:** Pada MMLU dan QuALITY berbatas waktu, peserta yang berdialog dengan asisten LLM yang tidak andal mengungguli model itu sendiri maupun kinerja mereka tanpa bantuan.
- **Gesekan yang Disengaja:** Liputan IEEE Spectrum menyoroti usulan agar organisasi mencegah kelelahan dan "penyerahan kognitif" pengawas, misalnya dengan sesekali mengerjakan tugas tanpa agen.
- **Desain Sistem:** [Human In The Loop](/catatan/human-in-the-loop/) menempatkan persetujuan manusia pada aksi sensitif, sejalan dengan [Agent Sandboxing](/catatan/agent-sandboxing/) dan hak istimewa minimal di [AI Security](/catatan/ai-security/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Safety](/catatan/ai-safety/)
- **Terkait:** [Human In The Loop](/catatan/human-in-the-loop/), [Skill Atrophy](/catatan/skill-atrophy/), [AI Agents Push Humans Out of the Loop](/catatan/ai-agents-push-humans-out-of-the-loop/), [Reward Hacking](/catatan/reward-hacking/)

---

## Sumber {#sumber}

- **[1]:** [AI Agents Push Humans Out of the Loop](https://arxiv.org/abs/2608.23642) — Makalah posisi yang berargumen desain agen saat ini menggerus pengawasan manusia dan kapasitas kognitif pengawas.
- **[2]:** [EU AI Act, Article 14: Human Oversight](https://artificialintelligenceact.eu/article/14/) — Pasal 14 EU AI Act mewajibkan sistem AI berisiko tinggi dirancang agar dapat diawasi manusia secara efektif dan menyebut risiko bias otomasi.
- **[3]:** [IEEE Spectrum: Agentic AI and Humans in the Loop](https://spectrum.ieee.org/agentic-ai-humans-in-loop) — Liputan tentang bias otomasi, kelelahan pengawasan, dan gesekan yang disengaja agar manusia tetap waspada mengendalikan agen.
- **[4]:** [Automation bias (Wikipedia)](https://en.wikipedia.org/wiki/Automation_bias) — Ensiklopedia tentang kecenderungan manusia mengikuti saran sistem otomatis dan mengabaikan informasi bertentangan yang benar.
- **[5]:** [Measuring Progress on Scalable Oversight for Large Language Models](https://arxiv.org/abs/2211.03540) — Desain eksperimen scalable oversight; manusia yang dibantu asisten LLM tak andal mengungguli model dan diri mereka sendiri pada MMLU dan QuALITY.
- **[6]:** [Supervising strong learners by amplifying weak experts](https://arxiv.org/abs/1810.08575) — Iterated Amplification membangun sinyal latih untuk masalah sulit dari solusi submasalah yang lebih mudah tanpa fungsi reward eksternal.
- **[7]:** [AI safety via debate](https://arxiv.org/abs/1805.00899) — Melatih agen lewat permainan debat zero-sum yang dinilai manusia; dengan permainan optimal dapat menjawab soal PSPACE dengan juri polinomial.
- **[8]:** [Weak-to-Strong Generalization: Eliciting Strong Capabilities With Weak Supervision](https://arxiv.org/abs/2312.09390) — Model kuat yang di-fine-tune pada label model lemah konsisten melampaui pengawas lemahnya.
- **[9]:** [Prover-Verifier Games improve legibility of LLM outputs](https://arxiv.org/abs/2407.13692) — Pelatihan prover-verifier pada soal matematika yang menjaga keterbacaan solusi agar lebih mudah diperiksa.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
