---
layout: note
title: "Agent Harness"
permalink: /catatan/agent-harness/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Perangkat lunak runtime yang membungkus [Large Language Model](/catatan/large-language-model/) dengan loop eksekusi, alat, pengelolaan konteks, kontrol keamanan, orkestrasi, dan state agar model dapat bertindak sebagai [AI Agent](/catatan/ai-agent/); populer dirumuskan sebagai Agent = Model + Harness. Disiplin perancangannya dikenal sejak awal 2026 sebagai *harness engineering*.

---

## Poin Utama {#poin-utama}

- **Tujuh Subsistem Kanonis:** Studi kode sumber sebelas [Coding Agent](/catatan/coding-agent/) produksi memetakan tujuh subsistem harness (loop eksekusi, [Tool Calling](/catatan/tool-calling/), [Context Management](/catatan/context-management/), kontrol keamanan, orkestrasi, state/memori, dan titik ekstensi), menghasilkan 13 observasi lintas sistem dan katalog 29 pola desain. [1]
- **Lapisan Vendor vs Pengguna:** Harness vendor menyediakan system prompt, skema alat, dan memori bawaan, sedangkan harness pengguna menambahkan aturan proyek (`AGENTS.md`), linter, tes, dan CI. [1][5]
- **Antarmuka Agen-Komputer (ACI):** Riset SWE-agent menunjukkan bahwa rancangan antarmuka khusus bagi agen—berbeda dari antarmuka manusia—meningkatkan kemampuan membaca repositori, menyunting kode, dan menjalankan tes secara signifikan. [8]
- **Batas Definisi:** Karena istilah "harness" kerap tumpang tindih dengan produk penuh, SDK, maupun kerangka evaluasi (seperti SWE-bench), analisis konseptual 2026 merumuskan syarat perlu dan cukup agar batasnya konsisten. [2]

| Aspek | Model (LLM) | Agent Harness |
|---|---|---|
| Peran inti | Penalaran dan pembangkitan token | Runtime eksekusi, state, dan antarmuka dunia luar |
| Memori & konteks | Jendela konteks terbatas per giliran | [Context Compaction](/catatan/context-compaction/), penyimpanan state, dan pengambilan |
| Keamanan | Pelatihan keselarasan dan [Instruction Hierarchy](/catatan/instruction-hierarchy/) | [Agent Sandboxing](/catatan/agent-sandboxing/), pembatasan izin, dan verifikasi aksi |
| Optimasi | Pelatihan bobot / RL | *Harness engineering*, [Prompt Optimization](/catatan/prompt-optimization/), dan Meta-Harness |

---

## Pengaruh Kinerja dan Optimasi {#pengaruh-kinerja-dan-optimasi}

- **Model vs Harness (ShellBench):** Pada 100 tugas sehari-hari (53.100 rollout pada 12 model × 5 harness), pilihan model mendominasi variasi kinerja, sementara pilihan harness hanya menjelaskan 0,36% variasi antarkonfigurasi. [4]
- **Harness Tax pada Agen GUI:** Memindahkan model tetap dari harness khusus ke harness lain dapat menurunkan kinerja secara tajam; kerangka evaluasi Harness² menguji 126 konfigurasi dan merangkum sensitivitasnya lewat *Harness Index*. [7]
- **Meta-Harness:** Sistem *outer-loop* berbasis agen yang mencari kode harness otomatis dengan membaca kode sumber, skor, dan jejak eksekusi kandidat sebelumnya; pada klasifikasi teks daring skor naik 7,7 poin dengan token konteks 4× lebih hemat, dan pada penalaran matematika tingkat IMO naik rata-rata 4,7 poin. [3]
- **Optimasi Multi-Agen (MASH):** Memperluas optimasi harness ke [Multi-Agent System](/catatan/multi-agent-system/) pada tiga tingkat—individu (*node*), kolaborasi (*edge*), dan koordinasi kelompok (*graph*)—untuk mengatasi duplikasi diagnosis kegagalan lintas agen. [10]

---

## Pola Arsitektur Jangka Panjang {#pola-arsitektur-jangka-panjang}

- **Agen Penyiap & Inkremental:** Panduan Anthropic memisahkan agen penyiap lingkungan dari agen pengkodean inkremental agar kemajuan kerja bertahan stabil lintas banyak jendela konteks. [6]
- **Harness Berbasis Git (`git-harness`):** Menyimpan setiap giliran, snapshot workspace, keluaran alat, dan cabang subagen sebagai objek Git tak berubah di namespace terisolasi; mendukung rewind atomik kode-dan-percakapan serta mempertahankan *KV-cache* prefix, menyamai Pi pada 89 tugas Terminal-Bench v2.1. [9]
- **Pengendalian Drift GUI (`openJiuwen`):** Untuk [Computer Use](/catatan/computer-use/) berjangka panjang, mekanisme harness menjaga fakta tugas pada posisi tetap, membatasi jumlah screenshot, dan memverifikasi state tanpa menambah panggilan model pada loop utama. [11]

> **⚠️ Batasan / Risiko**
>
> Harness yang dirancang khusus untuk satu model dapat menimbulkan *Harness Tax* saat model diganti, sedangkan pemadatan konteks otomatis maupun definisi alat yang membengkak berisiko mengikis aturan kepatuhan dan memperluas permukaan [Prompt Injection](/catatan/prompt-injection/). [4][7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Sebelas Sistem Produksi:** Studi kode sumber 2026 membedah Claude Code, Codex CLI, Gemini CLI, Mistral Vibe, OpenHands, Aider, Mini-SWE-Agent, Hermes, Pi, [OpenCode](/catatan/opencode/), dan OpenClaw, dengan Omnigent sebagai pembanding meta-harness pertama. [1]
- **Di Wiki Ini:** Dirujuk oleh [AI Agent](/catatan/ai-agent/), [ShellBench](/catatan/shellbench/), [Computer Use](/catatan/computer-use/), dan [Standar dan Praktik AI Agent 2026](/catatan/standar-dan-praktik-ai-agent-2026/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Tool Calling](/catatan/tool-calling/), [Context Management](/catatan/context-management/), [Agent Sandboxing](/catatan/agent-sandboxing/), [Agent-to-Agent Protocol](/catatan/agent-to-agent-protocol/)

---

## Sumber {#sumber}

- **[1]:** [Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents](https://arxiv.org/abs/2609.00006) — Studi kode sumber sebelas coding agent produksi yang memetakan tujuh subsistem harness, 13 observasi lintas sistem, dan 29 pola desain.
- **[2]:** [What Makes a Harness a Harness](https://arxiv.org/abs/2606.10106) — Analisis konseptual yang merumuskan syarat perlu dan cukup untuk membakukan definisi agent harness di luar kerangka evaluasi dan SDK.
- **[3]:** [Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/abs/2603.28052v1) — Sistem outer-loop berbasis agen yang mengoptimalkan kode harness LLM dari jejak eksekusi dan meningkatkan akurasi sekaligus efisiensi token.
- **[4]:** [ShellBench](https://arxiv.org/html/2611.32946v1) — Benchmark 100 tugas sehari-hari (53.100 rollout pada 12 model dan 5 harness) yang membandingkan pengaruh model versus harness terhadap keandalan dan keamanan.
- **[5]:** [Thoughtworks: AI Agent Harness](https://www.thoughtworks.com/en-au/insights/blog/machine-learning-and-ai/ai-agent-harness) — Ulasan praktis tentang peran harness menyediakan konteks, alat, state, dan umpan balik bagi agen di atas model dasar.
- **[6]:** [Effective harnesses for long-running agents (Anthropic)](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — Pola harness Anthropic yang memadukan agen penyiap dan agen pengkodean inkremental agar tugas bertahan lintas banyak jendela konteks.
- **[7]:** [Harness Tax for GUI Agents](https://arxiv.org/abs/2611.36377v1) — Pengukuran degradasi kinerja saat model GUI berpindah antar-harness melalui kerangka Harness² (126 konfigurasi) dan metrik Harness Index.
- **[8]:** [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793) — Studi fondasi antarmuka agen-komputer (ACI) yang membuktikan desain antarmuka khusus meningkatkan kinerja agen rekayasa perangkat lunak.
- **[9]:** [Everything Is a Commit: git-harness, a Git-Native Coding Agent Harness](https://arxiv.org/abs/2611.40368v1) — Harness coding agent berbasis objek Git tanpa dependensi yang menyatukan snapshot, riwayat percakapan, dan cabang subagen secara atomik.
- **[10]:** [Multi-Agent Harness Optimization Across Node, Edge, and Graph](https://arxiv.org/abs/2611.38998v1) — Kerangka optimasi harness untuk sistem multi-agen yang mencakup tingkat individu (node), kolaborasi (edge), dan koordinasi kelompok (graph).
- **[11]:** [Towards Hyper Agents for Long-Horizon Computer Use: Harness Mechanisms in openJiuwen](https://arxiv.org/abs/2611.36988v1) — Rancangan mekanisme harness openJiuwen untuk mengatasi drift konteks, kesenjangan pengetahuan, dan akumulasi galat pada tugas computer-use panjang.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
