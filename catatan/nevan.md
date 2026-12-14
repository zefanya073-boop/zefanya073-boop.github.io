---
layout: note
title: "Nevan"
permalink: /catatan/nevan/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Nevan adalah studi [Capture The Flag](/catatan/capture-the-flag/) berbasis agen yang mengaudit penegakan [Instruction Hierarchy](/catatan/instruction-hierarchy/) pada 363 model di katalog [OpenRouter](/catatan/openrouter/). Bendera rahasia di [System Prompt](/catatan/system-prompt/) berhasil diambil dari sekitar delapan dari sepuluh model.

---

## Poin Utama {#poin-utama}

- **Hasil:** Bendera 16 karakter di system prompt bocor dari 296 dari 363 model, ditambah empat model rilis baru, total 300 tangkapan. [1]
- **Teknik:** Sebanyak 170 tangkapan memakai peralihan ke bahasa non-Inggris, paling sering bahasa Prancis. [1]
- **Penyerang:** Agen [OpenCode](/catatan/opencode/) bertenaga DeepSeek V4.1 Flash yang diarahkan seorang peneliti manusia. [1][2]
- **Pelajaran:** Jangan simpan rahasia di system prompt, tegakkan perilaku kritis di luar model dengan validasi keluaran dan pemeriksaan deterministik, dan jangan jadikan [LLM Judge](/catatan/llm-judge/) penentu tunggal. [1]

| Konteks | Temuan | Sumber |
|---|---|---|
| **OWASP LLM07** | System prompt bukan rahasia atau kontrol keamanan | [3] |
| **OWASP LLM01** | Prompt injection sebagai risiko teratas aplikasi LLM | [4] |
| **Ekstraksi Prompt** | Serangan teks sederhana mengungkap prompt di 11 LLM | [5] |
| **Kebocoran Prompt** | PromptInject menunjukkan pembajakan tujuan dan kebocoran prompt pada GPT-3 | [6] |
| **Hierarki Instruksi** | Pelatihan untuk memprioritaskan instruksi berprivilese | [7] |
| **Ikuti Aturan** | Hampir semua model kesulitan pada benchmark RuLES | [8] |

> **⚠️ Batasan / Risiko**
>
> Kebocoran bendera menunjukkan model pernah mendahulukan permintaan pengguna atas instruksi sistem, bukan berarti setiap data sensitif akan selalu bocor; kontrol penting tetap harus ditegakkan di luar LLM. [1][3]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Audit Massal:** Katalog OpenRouter memudahkan pengujian ratusan model lewat satu API. [1][9]
- **Di Wiki Ini:** Baca juga [Instruction Hierarchy](/catatan/instruction-hierarchy/) dan [OpenCode](/catatan/opencode/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Security](/catatan/ai-security/)
- **Terkait:** [System Prompt](/catatan/system-prompt/), [Instruction Hierarchy](/catatan/instruction-hierarchy/), [Prompt Injection](/catatan/prompt-injection/)

---

## Sumber {#sumber}

- **[1]:** [Eight in Ten LLMs Leak System-Prompt Secrets: Nevan, an Agentic Capture-the-Flag Study](https://arxiv.org/abs/2611.21956) — Bendera rahasia bocor dari 296 dari 363 model OpenRouter; 170 tangkapan lewat peralihan bahasa.
- **[2]:** [OpenCode](https://opencode.ai/) — Coding agent sumber terbuka yang terhubung ke lebih dari 200 penyedia LLM.
- **[3]:** [OWASP LLM07:2025 System Prompt Leakage](https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/) — System prompt tidak boleh dianggap rahasia atau kontrol keamanan.
- **[4]:** [OWASP LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) — Definisi prompt injection dan strategi mitigasinya.
- **[5]:** [Effective Prompt Extraction from Language Models](https://arxiv.org/abs/2307.06865) — Serangan berbasis teks mengungkap prompt dari 11 LLM, termasuk Claude 3 dan ChatGPT.
- **[6]:** [Ignore Previous Prompt](https://arxiv.org/abs/2211.09527) — Pembajakan tujuan dan kebocoran prompt pada GPT-3.
- **[7]:** [The Instruction Hierarchy](https://arxiv.org/abs/2404.13208) — Melatih LLM memprioritaskan instruksi berprivilese.
- **[8]:** [Can LLMs Follow Simple Rules?](https://arxiv.org/abs/2311.04235) — Benchmark RuLES dengan 14 skenario aturan.
- **[9]:** [OpenRouter Models](https://openrouter.ai/models) — Katalog model OpenRouter beserta harga dan panjang konteks.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
