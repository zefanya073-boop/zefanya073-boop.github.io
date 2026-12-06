---
layout: note
title: "Instruction Hierarchy"
permalink: /catatan/instruction-hierarchy/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Aturan perilaku model ketika instruksi dengan prioritas berbeda saling bertentangan. Terkait dengan [AI Security](/catatan/ai-security/) dan [System Prompt](/catatan/system-prompt/).

---

## Poin Utama {#poin-utama}

- **Masalah:** LLM kerap menyamakan prioritas [System Prompt](/catatan/system-prompt/) dengan teks tak tepercaya.
- **Hasil:** Pelatihan pada GPT-3.5 meningkatkan ketangguhan secara drastis.
- **Spesifikasi Model:** Model Spec menerapkan hierarki instruksi berurutan (platform, pengembang, pengguna, lalu alat/data) untuk membatasi [Jailbreak](/catatan/jailbreak/) dan konflik arahan.
- **Kaitan:** Lihat [Prompt Injection](/catatan/prompt-injection/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](/catatan/jailbreak/) dan [Nevan](/catatan/nevan/); baca juga [System Prompt](/catatan/system-prompt/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Security](/catatan/ai-security/)
- **Terkait:** [System Prompt](/catatan/system-prompt/), [Prompt Injection](/catatan/prompt-injection/)

---

## Sumber {#sumber}

- **Makalah:** [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) — Melatih LLM memprioritaskan instruksi berprivilese agar tahan terhadap prompt injection dan jailbreak.
- **Konteks:** [Can LLMs Follow Simple Rules?](https://arxiv.org/abs/2311.04235) — RuLES menguji apakah LLM dapat mengikuti aturan sederhana dari pengembang dalam skenario terprogram.
- **Spesifikasi:** [OpenAI Model Spec (2025/04/11)](https://model-spec.openai.com/2025-04-11.html) — Spesifikasi perilaku model OpenAI yang menetapkan rantai komando dan tingkat otoritas instruksi.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
