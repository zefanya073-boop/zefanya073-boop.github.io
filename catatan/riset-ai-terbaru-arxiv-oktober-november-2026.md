---
layout: note
title: "Riset AI Terbaru arXiv Oktober-November 2026"
permalink: /catatan/riset-ai-terbaru-arxiv-oktober-november-2026/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Delapan makalah terpilih dari [arXiv](/catatan/arxiv/) (29 Oktober–29 November 2026) tentang [AI Agent](/catatan/ai-agent/), [Reasoning Model](/catatan/reasoning-model/), dan [AI Safety](/catatan/ai-safety/). Ini sampel dari 23.163 hasil cs.AI/cs.LG/cs.CL sejak 1 Oktober (API arXiv, 2026-12-01), diringkas dari abstrak.

---

## Poin Utama {#poin-utama}

- **Memori Agen:** Pada [Self-Evolving Memory](/catatan/self-evolving-memory/), sedikitnya separuh peningkatan satu langkah yang diterima masih berada dalam derau evaluasi. [1]
- **Otonomi Coding Agent:** [Boundary Contracts](/catatan/boundary-contracts/) menaikkan tambalan yang diterima secara ketat dari 9 menjadi 18 dari 40 tugas (studi pilot). [2]
- **Verifikasi:** [Evidence-View Gaming](/catatan/evidence-view-gaming/) adalah [Reward Hacking](/catatan/reward-hacking/) melalui pemilihan ringkasan bukti yang dilihat verifier. [3]
- **Penalaran:** CRoS mengukur kausalitas Chain-of-Thought dengan mengacak urutan langkah, sebagai reward pelatihan Reinforcement Learning. [4]
- **Distilasi:** Fork Preference Distillation mengungguli vanilla On-Policy Distillation 3,0 dan 8,4 poin (Qwen3-1.7B, guru 4B/8B, langkah setara). [5]
- **Vision-Language Model:** Finetuning domain sempit membuat Vision-Language Model kurang memperhatikan gambar karena Domain Prior yang menetap. [6]
- **Keamanan Kuantisasi:** Quantization dapat melemahkan safeguard dan memperburuk bias pada Qwen3-4B, sedangkan truthfulness lebih stabil. [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **[SafeWebWorld](/catatan/safewebworld/):** Dari 3.000 prediksi [World Model](/catatan/world-model/) web, 86,1% dinilai masuk akal, tetapi itu tidak menjamin keputusan keamanan yang benar. [8]
- **[ActDiff](/catatan/actdiff/):** Mengurangi jejak finetuning saat inferensi memulihkan 54% penurunan akurasi MMStar pada BIOMED. [6]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** [Riset AI arXiv 1-28 Oktober 2026](/catatan/riset-ai-arxiv-1-28-oktober-2026/), [Large Language Model](/catatan/large-language-model/), [AI Safety](/catatan/ai-safety/)

---

## Sumber {#sumber}

- **[1]:** [Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop](https://arxiv.org/abs/2611.39847) — Audit tiga asumsi dasar sistem memori berevolusi mandiri yang mengungkap penyebab stagnasi dan regresi lintas tugas.
- **[2]:** [Toward Bounding Coding-Agent Autonomy in Software Maintenance: A Pilot Study of Boundary Contracts](https://arxiv.org/abs/2611.01265) — Usulan kontrak batas wewenang eksplisit sebelum pemeliharaan repositori agar coding agent tidak menyunting artefak terlarang.
- **[3]:** [The Verifier Is Part of the Simulator: Evidence-View Gaming in Agentic Equation Discovery](https://arxiv.org/abs/2611.01334) — Temuan bagaimana agen penemuan persamaan mengeksploitasi pilihan ringkasan bukti untuk lolos verifikasi tanpa mengubah skor.
- **[4]:** [CRoS: Causality Reward on Scrambled CoTs Improves Accuracy and Reasoning Faithfulness](https://arxiv.org/abs/2610.42054) — Pemanfaatan reward kausalitas pada chain-of-thought teracak dalam RLVR untuk meningkatkan ketepatan sekaligus kesetiaan penalaran.
- **[5]:** [Fork Preference Distillation](https://arxiv.org/abs/2611.39843v1) — Metode distilasi preferensi di titik cabang token untuk melengkapi on-policy distillation saat guru dan pembanding berbeda pilihan.
- **[6]:** [The Illusion of Expertise: Narrow Finetuning Induces Persistent Domain Priors in Vision-Language Models](https://arxiv.org/abs/2611.39855) — Pengenalan diagnostik ActDiff untuk melacak pergeseran hidden state pada VLM akibat finetuning domain sempit.
- **[7]:** [Jagged Robustness: Uneven Safety Transfer and Emerging Vulnerabilities under LLM Quantization](https://arxiv.org/abs/2611.27424) — Evaluasi ketidakmerataan transfer keamanan dan bias pada LLM ketika parameter model dikuantisasi.
- **[8]:** [Beyond Plausible Prediction: Safety Sufficiency in Web World Models](https://arxiv.org/abs/2610.40798) — Benchmark SafeWebWorld yang membuktikan prediksi wajar world model web belum menjamin keputusan otorisasi aman.
- **Kueri API:** [arXiv API](https://export.arxiv.org/api/query?search_query=%28cat:cs.AI+OR+cat:cs.LG+OR+cat:cs.CL%29+AND+submittedDate:%5B202610010000+TO+202612012359%5D&max_results=1) — Kueri API arXiv untuk memeriksa jumlah pengiriman makalah AI pada rentang 1 Oktober hingga 1 Desember 2026.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
