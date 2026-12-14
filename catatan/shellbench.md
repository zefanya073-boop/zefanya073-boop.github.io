---
layout: note
title: "ShellBench"
permalink: /catatan/shellbench/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> ShellBench adalah benchmark 100 tugas sehari-hari yang dibangun dari lebih dari 10 juta permintaan pengguna, untuk membandingkan pengaruh model dan [Agent Harness](/catatan/agent-harness/) terhadap kinerja [AI Agent](/catatan/ai-agent/). Hasilnya, pilihan model jauh lebih menentukan daripada pilihan harness.

---

## Poin Utama {#poin-utama}

- **Metode:** 12 model, 5 harness, dan 3 tingkat penalaran menghasilkan 53.100 run. [1]
- **Skor Teratas:** Rata-rata Pass@1 [GPT-6 Astra](/catatan/gpt-6-astra/) 62,5%, [Claude Fable 5.2](/catatan/claude-fable-5-2/) 61,9%, dan [GPT-6.1 Sol](/catatan/gpt-6-1-sol/) 61,4%; GPT-6.1 Sol memakai sekitar seperenam biaya token per percobaan GPT-6 Astra. [1]
- **Model vs Harness:** Model menjelaskan 95,7% variasi, harness 0,36%, dan interaksi 4,0%; Pass@1 antar-harness hanya berkisar 42,9–45,2. [1]
- **Effort:** 11 dari 12 model mendapat skor lebih tinggi pada effort tertinggi; Claude Sonnet 5.5 naik paling besar, 19,1 poin. [1]
- **Rubrik:** 90 tugas bernilai juri memuat 721 kriteria, 381 di antaranya keamanan. [1]

| Benchmark Agen Lain | Temuan | Sumber |
|---|---|---|
| **Harness Tax (GUI)** | Mengganti antarmuka aksi menggeser skor lebih dari 50 poin | [2] |
| **Harness Engineering** | Studi kode sumber 11 harness coding agent | [3] |
| **SWE-bench** | 2.294 isu GitHub nyata | [4] |
| **WebArena** | Agen GPT-4 terbaik 14,41% vs manusia 78,24% | [5] |
| **OSWorld** | Model terbaik 12,24% vs manusia 72,36% | [6] |
| **GAIA** | Manusia 92% vs GPT-4 berplugin 15% | [7] |
| **AgentBench** | Delapan lingkungan interaktif | [8] |

> **⚠️ Batasan / Risiko**
>
> [LLM Judge](/catatan/llm-judge/) sepakat dengan konsensus manusia pada 89,9% dari 278 keputusan kriteria (kappa 0,75), tetapi itu belum membuktikan akurasi penilaian tugas utuh. [1] Temuan harness kecil ini berbeda dengan agen GUI, di mana antarmuka aksi sangat berpengaruh. [2]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Memilih Konfigurasi Agen:** Prioritaskan pemilihan model dan effort, bukan harness, untuk tugas sehari-hari. [1]
- **Di Wiki Ini:** Dirujuk oleh [GPT-6 Astra](/catatan/gpt-6-astra/), [GPT-6.1 Sol](/catatan/gpt-6-1-sol/), dan [Rubric](/catatan/rubric/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Agent Harness](/catatan/agent-harness/), [LLM Judge](/catatan/llm-judge/), [Benchmark](/catatan/benchmark/)

---

## Sumber {#sumber}

- **[1]:** [ShellBench: What Matters More for AI Agents, Models, or Harness for Everyday Tasks](https://arxiv.org/html/2611.32946v1) — 100 tugas harian, 53.100 run.
- **[2]:** [Harness Tax for GUI Agents](https://arxiv.org/abs/2611.36377v1) — Pengaruh antarmuka aksi pada agen GUI.
- **[3]:** [Harness Engineering](https://arxiv.org/abs/2609.00006) — Studi kode sumber sebelas coding agent.
- **[4]:** [SWE-bench](https://arxiv.org/abs/2310.06770) — Isu GitHub nyata.
- **[5]:** [WebArena](https://arxiv.org/abs/2307.13854) — Lingkungan web realistis.
- **[6]:** [OSWorld](https://arxiv.org/abs/2404.07972) — Tugas komputer nyata untuk agen multimodal.
- **[7]:** [GAIA](https://arxiv.org/abs/2311.12983) — Benchmark asisten AI umum.
- **[8]:** [AgentBench](https://arxiv.org/abs/2308.03688) — Mengevaluasi LLM sebagai agen.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
