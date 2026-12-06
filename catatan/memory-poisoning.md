---
layout: note
title: "Memory Poisoning"
permalink: /catatan/memory-poisoning/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Serangan yang menanam informasi berbahaya dalam memori [AI Agent](/catatan/ai-agent/) untuk dieksploitasi kemudian. Terkait dengan [AI Security](/catatan/ai-security/).

---

## Poin Utama {#poin-utama}

- **AgentPoison:** Serangan backdoor terhadap memori atau basis pengetahuan [Retrieval-Augmented Generation](/catatan/retrieval-augmented-generation/).
- **Pertahanan:** Penegakan label asal-usul menghentikan serangan kecuali konfirmasi buruk disetujui pengguna simulasi.
- **Vektor Injeksi:** Serangan *PoisonedRAG* meracuni korpus eksternal dan *MINJA* menyuntikkan memori palsu cukup lewat interaksi kueri tanpa akses langsung ke basis data.
- **Kaitan:** Lihat [Agentic Memory](/catatan/agentic-memory/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/); baca juga [Agentic Memory](/catatan/agentic-memory/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Security](/catatan/ai-security/)
- **Terkait:** [Agentic Memory](/catatan/agentic-memory/), [Prompt Injection](/catatan/prompt-injection/)

---

## Sumber {#sumber}

- **Makalah:** [AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://arxiv.org/abs/2407.12784v1) — AgentPoison: serangan red-team yang meracuni memori atau basis pengetahuan agen LLM dengan pemicu tersembunyi.
- **Makalah:** [Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models](https://arxiv.org/abs/2611.36401v1) — Mengukur biaya pertahanan memori berbasis asal-usul terhadap peracunan memori pada enam model bahasa.
- **Makalah:** [PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation](https://arxiv.org/abs/2402.07867) — PoisonedRAG menyisipkan teks jahat ke basis pengetahuan agar RAG menghasilkan jawaban pilihan penyerang.
- **Makalah:** [Memory Injection Attacks on LLM Agents via Query-Only Interaction (MINJA)](https://arxiv.org/abs/2503.03704) — MINJA menyuntikkan rekaman jahat ke bank memori agen hanya melalui interaksi kueri biasa.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
