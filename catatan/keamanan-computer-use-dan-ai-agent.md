---
layout: note
title: "Keamanan Computer Use dan AI Agent"
permalink: /catatan/keamanan-computer-use-dan-ai-agent/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Risiko utama [Computer Use](/catatan/computer-use/) adalah konten tak tepercaya di web atau gambar yang membajak tindakan [AI Agent](/catatan/ai-agent/). Mitigasinya berlapis: isolasi lingkungan, pembatasan jaringan, hak minimal, dan konfirmasi manusia.

---

## Poin Utama {#poin-utama}

- **Injeksi Lintas Halaman:** [Prompt Injection](/catatan/prompt-injection/) tak langsung menanam instruksi dalam data yang diambil agen; pada WASP, serangan berhasil sebagian hingga 86% kasus. [1][2]
- **Injeksi Visual:** Serangan adaptif AdaptiveVPI rata-rata berhasil 91,87% pada 10 konfigurasi pertahanan agen komputer dan 91,99% pada 11 konfigurasi agen peramban. [3]
- **Perlindungan Gambar Bersyarat:** Merender dokumen sebagai gambar menurunkan sebagian serangan, tetapi Qwen3-VL-8B tetap menjalankan 77,96% injeksi penggantian jawaban. [4]
- **Isolasi:** Anthropic membatasi akses lewat sandbox, VM, dan kontrol egress; kredensial yang tidak masuk sandbox tidak dapat dicuri darinya. [5]
- **Jaringan Terizin:** Sandbox memerlukan isolasi berkas dan jaringan sekaligus; pada pemakaian internal Anthropic, permintaan izin turun 84%. [6]
- **Hak Minimal:** OWASP menganjurkan akses minimum, pemisahan konten eksternal, dan persetujuan manusia untuk tindakan berisiko tinggi ([Human In The Loop](/catatan/human-in-the-loop/)). [7]

> **⚠️ Batasan / Risiko**
>
> Pengguna menyetujui sekitar 93% permintaan izin sehingga [Human Oversight](/catatan/human-oversight/) melemah akibat kelelahan persetujuan. [5] Anthropic juga terus melatih ketahanan agen peramban terhadap prompt injection. [8]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Bahaya Lintas Layar:** Pada SEAM, agen menjalankan bahaya gabungan hingga 92% run meski tiap layar tampak aman, tetapi menolak jika disebut dalam satu kalimat; relevan bagi [AI Safety](/catatan/ai-safety/). [9]
- **Praktik Pengguna:** OpenAI menyarankan mode tanpa login, meninjau konfirmasi, dan memberi instruksi spesifik; lihat [Computer Use](/catatan/computer-use/). [10]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Security](/catatan/ai-security/)
- **Terkait:** [Computer Use](/catatan/computer-use/), [Prompt Injection](/catatan/prompt-injection/), [Model Context Protocol](/catatan/model-context-protocol/)

---

## Sumber {#sumber}

- **[1]:** [Not what you've signed up for: Indirect Prompt Injection](https://arxiv.org/abs/2302.12173v2) — Demonstrasi serangan indirect prompt injection yang membajak aplikasi berbasis LLM melalui konten eksternal tak tepercaya.
- **[2]:** [WASP](https://arxiv.org/abs/2504.18575v3) — Benchmark keamanan agen UI web terhadap serangan prompt injection dalam skenario interaksi yang realistis.
- **[3]:** [Benchmarking Web Agent Defenses Against Adaptive Visual Prompt Injection](https://arxiv.org/abs/2611.29268v1) — Evaluasi pertahanan agen web multimodal terhadap serangan visual prompt injection adaptif pada halaman web.
- **[4]:** [What Survives the Shift from Text to Pixels?](https://arxiv.org/abs/2611.24231v1) — Studi perlindungan bersyarat terhadap indirect prompt injection saat dokumen eksternal dirender sebagai gambar alih-alih teks.
- **[5]:** [How we contain Claude (Anthropic)](https://www.anthropic.com/research/how-we-contain-claude) — Ulasan Anthropic mengenai strategi pembatasan dampak risiko agen di produk claude.ai, Claude Code, dan Cowork.
- **[6]:** [Claude Code sandboxing (Anthropic)](https://www.anthropic.com/research/claude-code-sandboxing) — Penjelasan isolasi sistem berkas dan jaringan di Claude Code untuk melindungi pengembang sambil meningkatkan otonomi agen.
- **[7]:** [LLM01:2025 Prompt Injection (OWASP)](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) — Klasifikasi risiko teratas OWASP bagi aplikasi LLM yang merinci vektor eksploitasi prompt injection serta strategi mitigasinya.
- **[8]:** [Mitigating prompt injections in browser use (Anthropic)](https://www.anthropic.com/research/prompt-injection-defenses) — Laporan pertahanan Anthropic yang menekan tingkat keberhasilan serangan prompt injection pada agen peramban.
- **[9]:** [SEAM](https://arxiv.org/abs/2611.22971v1) — Benchmark yang menunjukkan agen computer-use gagal mencegah bahaya ketika informasi sensitif tersebar lintas layar terpisah.
- **[10]:** [Hardening ChatGPT Atlas against prompt injection (OpenAI)](https://openai.com/index/hardening-atlas-against-prompt-injection/) — Pendekatan OpenAI mengeraskan agen peramban ChatGPT Atlas terhadap prompt injection melalui red teaming otomatis berbasis RL.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
