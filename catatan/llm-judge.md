---
layout: note
title: "LLM Judge"
permalink: /catatan/llm-judge/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Penggunaan [Large Language Model](/catatan/large-language-model/) sebagai penilai tugas kompleks atau terbuka, alternatif skalabel untuk [Human Evaluation](/catatan/human-evaluation/).

---

## Poin Utama {#poin-utama}

- **Kesepakatan:** Pada [MT-Bench](/catatan/mt-bench/) dan [Chatbot Arena](/catatan/chatbot-arena/), LLM kuat seperti GPT-4 sepakat dengan preferensi manusia lebih dari 80%, setara antarmanusia.

> **⚠️ Batasan / Risiko**
>
> Rentan terhadap bias posisi, verbosity, dan [Self-Enhancement Bias](/catatan/self-enhancement-bias/), serta terbatas dalam penalaran.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Agen:** [ShellBench](/catatan/shellbench/) memakai LLM judge untuk 90 dari 100 tugas; [Nevan](/catatan/nevan/) menyarankan agar tidak menjadikannya penentu tunggal.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Benchmark](/catatan/benchmark/)
- **Terkait:** [Large Language Model](/catatan/large-language-model/), [Rubric](/catatan/rubric/), [AI Safety](/catatan/ai-safety/)

---

## Sumber {#sumber}

- **Makalah:** [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) — Studi pemakaian LLM kuat sebagai juri otomatis beserta analisis bias posisi, panjang jawaban, dan keberpihakan diri.
- **Makalah:** [A Survey on LLM-as-a-Judge](https://arxiv.org/abs/2411.15594) — Survei komprehensif mengenai paradigma, keandalan, bias, dan mitigasi penggunaan LLM sebagai penilai otomatis.
- **Makalah:** [ShellBench](https://arxiv.org/html/2611.32946v1) — Benchmark 100 tugas agen sehari-hari yang ikut mengukur kesesuaian penilaian LLM Judge terhadap konsensus manusia.
- **Makalah:** [Eight in Ten LLMs Leak System-Prompt Secrets](https://arxiv.org/abs/2611.21956) — Audit kepatuhan hierarki instruksi pada 363 model OpenRouter lewat skenario Capture-the-Flag oleh agen penyerang.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
