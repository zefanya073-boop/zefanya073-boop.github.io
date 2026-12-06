---
layout: note
title: "Coding Agent"
permalink: /catatan/coding-agent/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [AI Agent](/catatan/ai-agent/) berbasis [Large Language Model](/catatan/large-language-model/) yang mengerjakan tugas pengembangan perangkat lunak secara otonom: menavigasi repositori, mengedit kode, menjalankan tes, dan membuka pull request. Kemampuannya melonjak sejak 2023, tetapi mutu hasil dan kepatuhan pada spesifikasi masih menjadi risiko utama.

---

## Poin Utama {#poin-utama}

- **Dari Pelengkap ke Agen:** Codex (model GPT yang di-fine-tune pada kode GitHub, dasar GitHub Copilot) menyelesaikan 28,8% soal HumanEval; agen generasi berikutnya tidak hanya melengkapi kode, tetapi bertindak di lingkungan eksekusi.
- **Antarmuka Agen-Komputer:** SWE-agent menunjukkan desain antarmuka khusus untuk mengedit file, menavigasi repositori, dan menjalankan tes sangat menaikkan kinerja agen.
- **Agen vs Pipeline Sederhana:** Agentless memakai tiga fase tetap (lokalisasi, perbaikan, validasi patch) tanpa membiarkan LLM memilih aksi, dan tetap unggul di SWE-bench Lite dengan biaya rendah.
- **Faktor Penentu:** Analisis 7.156 PR menemukan jenis tugas lebih menentukan penerimaan daripada pilihan agen, yakni 82,1% untuk dokumentasi dibanding 66,1% untuk fitur baru (selisih 16 poin persentase).

| Sistem | Pendekatan | Hasil Kunci |
|---|---|---|
| Codex (2021) | LLM yang dilatih pada kode | 28,8% HumanEval; 70,2% dengan 100 sampel |
| SWE-bench (2023) | Benchmark 2.294 isu GitHub nyata | Model terbaik saat itu hanya 1,96% |
| SWE-agent (2024) | Antarmuka agen-komputer khusus | 12,5% pass@1 SWE-bench |
| Agentless (2024) | Pipeline tetap tanpa agen | 32% SWE-bench Lite, biaya $0,70 |

> **⚠️ Batasan / Risiko**
>
> PR buatan agen yang di-merge belum tentu bermutu karena isu mutu tetap muncul setelah merge, dan agen dapat memenuhi spesifikasi secara dangkal lewat [Specification Satisficing](/catatan/specification-satisficing/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Platform Terbuka:** OpenHands menyediakan platform agen pengembang yang menulis kode, memakai command line, dan menjelajah web dalam [sandbox](/catatan/agent-sandboxing/), dievaluasi pada 15 tugas termasuk SWE-bench.
- **Di Alam Liar:** Studi 37.623 PR dari lima agen komersial membandingkan mutu kode dan pemeliharaan pasca-merge terhadap baseline manusia.
- **Evaluasi Lanjutan:** [SWE-bench Pro](/catatan/swe-bench-pro/) menguji agen pada 1.865 masalah perangkat lunak realistis tingkat perusahaan.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [SWE-bench Pro](/catatan/swe-bench-pro/), [Specification Satisficing](/catatan/specification-satisficing/), [Eliciting and Mitigating Specification Satisficing in Coding Agents](/catatan/eliciting-and-mitigating-specification-satisficing-in-coding-agents/), [Boundary Contracts](/catatan/boundary-contracts/)

---

## Sumber {#sumber}

- **[1]:** [AI-assisted software development (Wikipedia)](https://en.wikipedia.org/wiki/AI-assisted_software_development) — Ensiklopedia tentang penggunaan LLM dan agen AI untuk menulis, men-debug, menguji, dan mendokumentasikan perangkat lunak.
- **[2]:** [Evaluating Large Language Models Trained on Code](https://arxiv.org/abs/2107.03374) — Memperkenalkan Codex dan HumanEval; Codex menyelesaikan 28,8% soal, naik menjadi 70,2% dengan 100 sampel per soal.
- **[3]:** [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770) — Benchmark 2.294 isu GitHub nyata dari 12 repositori Python; model terbaik saat itu hanya menyelesaikan 1,96%.
- **[4]:** [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793) — Antarmuka agen-komputer khusus yang membuat agen LM mencapai 12,5% pass@1 di SWE-bench.
- **[5]:** [Agentless: Demystifying LLM-based Software Engineering Agents](https://arxiv.org/abs/2407.01489) — Pipeline tiga fase tanpa agen otonom yang mencapai 32% di SWE-bench Lite dengan biaya $0,70.
- **[6]:** [OpenHands: An Open Platform for AI Software Developers as Generalist Agents](https://arxiv.org/abs/2407.16741) — Platform terbuka untuk agen yang menulis kode, memakai command line, dan menjelajah web dalam lingkungan sandbox.
- **[7]:** [Eliciting and Mitigating Specification Satisficing](https://arxiv.org/abs/2611.16289) — Mendefinisikan specification satisficing pada coding agent dan mengusulkan SatisFix untuk menguranginya.
- **[8]:** [Comparing AI Coding Agents: Task-Stratified PR Acceptance](https://arxiv.org/abs/2602.08915) — Membandingkan lima coding agent populer menurut jenis tugas dan waktu berdasarkan penerimaan pull request.
- **[9]:** [Post-Merge Code Quality in Agent-Generated PRs](https://arxiv.org/abs/2601.20109) — Menginvestigasi masalah mutu kode setelah merge pada pull request buatan agen di repositori nyata.
- **[10]:** [Not All Agents Are Equal](https://arxiv.org/abs/2609.17598) — Mempelajari 37.623 PR dari lima agen komersial untuk menilai mutu kode dan pemeliharaan setelah merge.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
