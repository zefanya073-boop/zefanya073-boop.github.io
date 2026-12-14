---
layout: note
title: "Perkembangan AI Agent November 2026"
permalink: /catatan/perkembangan-ai-agent-november-2026/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Rangkuman delapan abstrak makalah arXiv (23–30 November 2026) tentang arsitektur, memori, alat, dan evaluasi [AI Agent](/catatan/ai-agent/). Ini sampel terpilih, bukan tinjauan menyeluruh; semuanya [Preprint](/catatan/preprint/) di arXiv.

---

## Poin Utama {#poin-utama}

- **Arsitektur:** git-harness menyimpan giliran dan snapshot sebagai objek Git; hasilnya 79/89 dibanding 76/89 milik Pi di Terminal-Bench v2.1 (tidak berbeda signifikan, p = 0,549) dengan biaya API rata-rata 16% lebih rendah. [1]
- **Multi-Agen:** MASH mengoptimalkan [Agent Harness](/catatan/agent-harness/) pada tiga tingkat: individu (node), kolaborasi (edge), dan kelompok (graph). [2]
- **Memori:** Ekspansi kueri selektif untuk [Agentic Memory](/catatan/agentic-memory/) mencapai Recall@5 69,4%, tetapi kenaikannya atas dense retrieval hanya 0,9 poin dan Recall@1 turun. [3]
- **Penggunaan Alat:** TAE-Bench menguji 27 model pada 191 tugas [Tool Calling](/catatan/tool-calling/); model dari perusahaan yang sama memakai kombinasi alat yang lebih mirip. [4]
- **Protokol Alat:** Pada 60 tugas perbaikan server MCP, agen sadar-MCP menyelesaikan 41 dalam tiga percobaan, dibanding 26 oleh baseline. [5]
- **Evaluasi:** [Benchmark](/catatan/benchmark/) MultiVerse menyimulasikan 35 layanan dengan 809 alat untuk menguji delegasi tugas lintas layanan. [6]

> **⚠️ Batasan / Risiko**
>
> Mengubah hash seed saja dapat mengubah hingga 17% putusan keamanan suatu agen di Agent Security Bench, sedangkan tingkat keberhasilan serangan bergeser paling banyak 5 poin. [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Ketergantungan Skill:** Pada kontrak proxy ClawShiftBench, rata-rata keberhasilan [AI Agent](/catatan/ai-agent/) 0,413 tanpa skill, 0,418 dengan skill salah, dan 0,988 dengan skill benar. [8]
- **Lintas Harness:** Rata-rata harness pengguna akhir berkinerja hampir sama dengan harness polos, tetapi tidak ada harness yang selalu terbaik dan beberapa pasangan model-harness menunjukkan untung-rugi besar; pasangan terkuat mencapai keberhasilan 70,0%. [6]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/), [ShellBench](/catatan/shellbench/), [Tool Calling](/catatan/tool-calling/), [Standar dan Praktik AI Agent 2026](/catatan/standar-dan-praktik-ai-agent-2026/)

---

## Sumber {#sumber}

- **[1]:** [Everything Is a Commit: git-harness, a Git-Native Coding Agent Harness](https://arxiv.org/abs/2611.40368v1) — git-harness menyatukan riwayat sesi, snapshot file, pemadatan, worktree subagen, dan memori agen ke dalam Git.
- **[2]:** [Multi-Agent Harness Optimization Across Node, Edge, and Graph](https://arxiv.org/abs/2611.38998v1) — MASH mengoptimalkan harness multi-agen secara otomatis pada tingkat node, edge, dan graph.
- **[3]:** [When Does Query Expansion Help Agent Memory?](https://arxiv.org/abs/2611.40323v1) — Mengkaji kapan ekspansi kueri oleh LLM membantu pengambilan memori jejak eksekusi agen perangkat lunak.
- **[4]:** [Beyond Task Success: A Tool-Use Agent Efficiency Benchmark](https://arxiv.org/abs/2611.38972v1) — Benchmark efisiensi agen pengguna alat yang menilai cara kerja, bukan hanya keberhasilan tugas.
- **[5]:** [Repairing Model Context Protocol Software](https://arxiv.org/abs/2611.39113v1) — Menganalisis 221 issue server MCP beserta perbaikannya dan menilai kemampuan perbaikan otomatis.
- **[6]:** [MultiVerse: A Trustworthy Tool-Use Benchmark](https://arxiv.org/abs/2611.37957v1) — MultiVerse: benchmark penggunaan alat lintas layanan yang menguji klarifikasi dan kepatuhan instruksi.
- **[7]:** [Attributing Security Outcomes in LLM-Agent Evaluations](https://arxiv.org/abs/2611.30259v1) — Menunjukkan vonis benchmark keamanan agen juga dipengaruhi faktor di luar agen, serangan, dan pertahanan.
- **[8]:** [ClawShiftBench](https://arxiv.org/abs/2611.35510v1) — ClawShiftBench menguji tugas agen yang harus menggabungkan aturan dari skill eksternal dengan bukti di workspace.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
