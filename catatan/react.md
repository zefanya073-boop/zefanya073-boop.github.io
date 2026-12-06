---
layout: note
title: "ReAct"
permalink: /catatan/react/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Paradigma *Reasoning and Acting* yang menyelingi jejak penalaran eksplisit (*Thought*) dengan tindakan ke lingkungan (*Action*) dan pengamatan hasil (*Observation*) pada [Large Language Model](/catatan/large-language-model/). Pola ini menjadi fondasi loop eksekusi banyak [AI Agent](/catatan/ai-agent/) modern.

---

## Poin Utama {#poin-utama}

- **Sinergi Penalaran-Tindakan:** Jejak penalaran membantu menyusun rencana, melacak kemajuan, dan menangani pengecualian, sementara tindakan mengambil fakta eksternal yang nyata.
- **Pengurangan Halusinasi:** Interaksi dengan lingkungan atau basis pengetahuan menekan [Hallucination](/catatan/hallucination/) dan perambatan kesalahan yang sering muncul pada [Chain-of-Thought](/catatan/chain-of-thought/) murni.
- **Keterbacaan & Kendali:** Langkah berpikir dan panggilan alat yang eksplisit mempermudah evaluasi, audit, serta koreksi manusia (*human-in-the-loop*).
- **Perluasan Reflektif:** Pola ReAct sering dipadukan dengan refleksi verbal seperti Reflexion untuk memperbaiki strategi antarcobaan lewat umpan balik lingkungan.

> **⚠️ Batasan / Risiko**
>
> Loop berulang memperpanjang jendela konteks dan biaya token, serta dapat terjebak pengulangan tindakan tanpa henti jika tidak dibatasi [Agent Harness](/catatan/agent-harness/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Pencarian & Pengambilan Keputusan:** Pada evaluasi asli, ReAct melampaui metode penalaran saja pada tanya jawab multi-langkah (HotpotQA) dan tugas interaktif (ALFWorld, WebShop).
- **Di Wiki Ini:** Menjadi pola inti [AI Agent](/catatan/ai-agent/) dan [Tool Calling](/catatan/tool-calling/); lihat juga [Chain-of-Thought](/catatan/chain-of-thought/) dan [Self-Correction](/catatan/self-correction/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Tool Calling](/catatan/tool-calling/), [Chain-of-Thought](/catatan/chain-of-thought/), [Agent Harness](/catatan/agent-harness/)

---

## Sumber {#sumber}

- **Makalah Utama:** [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) — Memperkenalkan ReAct yang menyelingi jejak penalaran dan tindakan agar LLM dapat merencanakan sekaligus mengambil informasi dari lingkungan.
- **Halaman Proyek:** [ReAct Project Page](https://react-lm.github.io/) — Halaman proyek ReAct berisi ringkasan metode, contoh, dan tautan kode.
- **Makalah Terkait:** [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) — Reflexion: agen bahasa belajar dari kesalahan lewat refleksi verbal yang disimpan di memori.
- **Survei:** [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) — Survei agen otonom berbasis LLM yang membahas konstruksi, penerapan, dan evaluasinya.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
