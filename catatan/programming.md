---
layout: note
title: "Programming"
permalink: /catatan/programming/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Penyusunan instruksi atau program yang dapat dijalankan komputer, mencakup perancangan algoritma, penulisan kode, pengujian, dan pemeliharaan. Sejak LLM dilatih pada kode, pemrograman makin dibantu [Coding Agent](/catatan/coding-agent/) dan diukur dengan benchmark rekayasa perangkat lunak nyata.

---

## Poin Utama {#poin-utama}

- **LLM untuk Kode:** Codex menyelesaikan 28,8% soal HumanEval (GPT-3 0%) dan 70,2% bila mengambil 100 sampel per soal. [1]
- **Pemrograman Kompetitif:** AlphaCode rata-rata berada di 54,3% teratas dalam kontes Codeforces simulasi. [2]
- **Isu GitHub Nyata:** SWE-bench berisi 2.294 masalah dari 12 repositori Python; model terbaik saat itu hanya menyelesaikan 1,96%. [3]
- **Antarmuka Agen:** SWE-agent dengan antarmuka agen-komputer khusus mencapai 12,5% di SWE-bench. [4]

| Evaluasi & Studi | Temuan | Sumber |
|---|---|---|
| **SWE-Bench Pro** | 1.865 tugas jangka panjang dari 41 repositori | [5] |
| **GitHub Copilot** | Tugas server HTTP selesai 55,8% lebih cepat | [6] |
| **AI awal 2025** | Pengembang berpengalaman 19% lebih lambat | [7] |
| **git-harness** | Harness agen yang menyimpan riwayat sebagai objek Git | [8] |

> **⚠️ Batasan / Risiko**
>
> Bantuan AI tidak selalu mempercepat pekerjaan: pengembang berpengalaman justru 19% lebih lambat padahal memperkirakan 24% lebih cepat. [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Agen Pengembang:** Coding agent menulis, men-debug, dan menguji kode pada repositori nyata. [4][5]
- **Di Wiki Ini:** Dirujuk oleh [Reasoning Model](/catatan/reasoning-model/); baca juga [Coding Agent](/catatan/coding-agent/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Computer Science](/catatan/computer-science/)
- **Terkait:** [Coding Agent](/catatan/coding-agent/), [SWE-bench Pro](/catatan/swe-bench-pro/)

---

## Sumber {#sumber}

- **[1]:** [Evaluating Large Language Models Trained on Code](https://arxiv.org/abs/2107.03374) — Codex dan benchmark HumanEval.
- **[2]:** [Competition-Level Code Generation with AlphaCode](https://arxiv.org/abs/2203.07814) — AlphaCode di 54,3% teratas kontes Codeforces.
- **[3]:** [SWE-bench](https://arxiv.org/abs/2310.06770) — 2.294 masalah GitHub nyata untuk model bahasa.
- **[4]:** [SWE-agent](https://arxiv.org/abs/2405.15793) — Antarmuka agen-komputer untuk rekayasa perangkat lunak otomatis.
- **[5]:** [SWE-Bench Pro](https://arxiv.org/abs/2509.16941) — 1.865 tugas rekayasa perangkat lunak jangka panjang.
- **[6]:** [The Impact of AI on Developer Productivity: Evidence from GitHub Copilot](https://arxiv.org/abs/2302.06590) — Eksperimen terkontrol produktivitas Copilot.
- **[7]:** [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://arxiv.org/abs/2507.09089) — RCT: AI menambah waktu penyelesaian 19%.
- **[8]:** [Everything Is a Commit: git-harness](https://arxiv.org/abs/2611.40368v1) — Harness coding agent berbasis Git.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
