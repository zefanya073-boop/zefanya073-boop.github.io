---
layout: note
title: "AI Security"
permalink: /catatan/ai-security/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Disiplin keamanan komputer dan *adversarial machine learning* yang melindungi sistem AI—data latih, bobot model, antarmuka prompt, hingga alat eksternal—dari serangan disengaja sepanjang siklus hidupnya. Berbeda dari [AI Safety](/catatan/ai-safety/) yang juga mencakup kegagalan tak disengaja, AI Security berfokus pada pelaku ancaman aktif seperti [Prompt Injection](/catatan/prompt-injection/), [Jailbreak](/catatan/jailbreak/), dan peracunan data.

---

## Poin Utama {#poin-utama}

- **Taksonomi Serangan (NIST AI 100-2):** Mengelompokkan serangan *adversarial machine learning* dalam hierarki konseptual berdasarkan jenis metode ML, tahap siklus hidup serangan, serta tujuan, sasaran, kemampuan, dan pengetahuan penyerang.
- **Permukaan Serangan LLM (OWASP):** Aplikasi berbasis [Large Language Model](/catatan/large-language-model/) menghadapi risiko spesifik seperti [Prompt Injection](/catatan/prompt-injection/) langsung maupun tidak langsung, kebocoran data sensitif, keluaran tak aman, serta wewenang agen berlebih.
- **Injeksi Tak Langsung & Sufiks Adversarial:** Masukan eksternal yang dibaca aplikasi dapat membajak alur kontrol LLM (*indirect prompt injection*), sementara sufiks [Adversarial Suffix](/catatan/adversarial-suffix/) otomatis terbukti universal dan dapat ditransfer lintas model terselaraskan.
- **Peracunan Data & Memori:** Penyerang dapat menyisipkan sampel berbahaya pada dataset pelatihan berskala web secara praktis (*split-view poisoning*) atau meracuni basis memori agen melalui [Memory Poisoning](/catatan/memory-poisoning/).

| Kategori Ancaman | Tahap / Vektor | Pertahanan Utama |
|---|---|---|
| [Prompt Injection](/catatan/prompt-injection/) & [Jailbreak](/catatan/jailbreak/) | Inferensi (masukan pengguna / konten eksternal) | [Instruction Hierarchy](/catatan/instruction-hierarchy/), segregasi konten eksternal, validasi keluaran |
| Peracunan Data & [Memory Poisoning](/catatan/memory-poisoning/) | Pelatihan dataset web / penyimpanan memori | Kurasi dataset dan pemantauan integritas data pelatihan |
| Penyalahgunaan Alat & Agen | Eksekusi aksi eksternal | [Agent Sandboxing](/catatan/agent-sandboxing/), hak istimewa minimal (*least privilege*), persetujuan manusia |

> **⚠️ Batasan / Risiko**
>
> Pertahanan di tingkat model semata seperti penyelarasan atau [Instruction Hierarchy](/catatan/instruction-hierarchy/) tidak menjamin kekebalan penuh terhadap serangan adaptif; keamanan produksi menuntut pertahanan berlapis di tingkat infrastruktur dan sistem.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Kerangka Ancaman Industri:** MITRE ATLAS menyediakan basis pengetahuan taktik dan teknik serangan AI dunia nyata, sedangkan OWASP Top 10 for LLM Applications memandu audit keamanan aplikasi generatif.
- **Pertahanan Berlapis Agen:** Pada [AI Agent](/catatan/ai-agent/) dan [Computer Use](/catatan/computer-use/), isolasi lingkungan melalui [Agent Sandboxing](/catatan/agent-sandboxing/) serta kebijakan egress jaringan menahan dampak meski model berhasil dibajak oleh masukan tak tepercaya.
- **Prioritas Instruksi:** Pelatihan [Instruction Hierarchy](/catatan/instruction-hierarchy/) mengajarkan model memprioritaskan [System Prompt](/catatan/system-prompt/) pengembang di atas instruksi pengguna dan data pihak ketiga yang tidak tepercaya.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Safety](/catatan/ai-safety/)
- **Terkait:** [Prompt Injection](/catatan/prompt-injection/), [Jailbreak](/catatan/jailbreak/), [Memory Poisoning](/catatan/memory-poisoning/), [Agent Sandboxing](/catatan/agent-sandboxing/), [Instruction Hierarchy](/catatan/instruction-hierarchy/)

---

## Sumber {#sumber}

- **[1]:** [AI 100-2 E2025: Adversarial Machine Learning — A Taxonomy and Terminology of Attacks and Mitigations (NIST)](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) — Publikasi resmi NIST yang membakukan taksonomi serangan adversarial machine learning dan strategi mitigasinya.
- **[2]:** [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) — Daftar risiko keamanan utama aplikasi berbasis Large Language Model beserta panduan mitigasi dari OWASP GenAI Security Project.
- **[3]:** [LLM01:2025 Prompt Injection (OWASP)](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) — Dokumentasi OWASP LLM01:2025 tentang cara penyerang memanipulasi perilaku model lewat masukan dan strategi pertahanannya.
- **[4]:** [mitre-atlas/atlas-data (GitHub)](https://github.com/mitre-atlas/atlas-data) — Repositori resmi data taktik, teknik, dan studi kasus MITRE ATLAS untuk ancaman terhadap sistem AI.
- **[5]:** [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) — Makalah yang memaparkan serangan indirect prompt injection untuk membajak aplikasi terintegrasi LLM lewat konten eksternal.
- **[6]:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Makalah yang menunjukkan sufiks adversarial otomatis dapat menembus penyelarasan dan ditransfer antar-LLM.
- **[7]:** [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) — Usulan pelatihan hierarki instruksi agar LLM memprioritaskan system prompt pengembang di atas masukan tak tepercaya.
- **[8]:** [Poisoning Web-Scale Training Datasets is Practical](https://arxiv.org/abs/2302.10149) — Studi yang membuktikan serangan peracunan dataset pelatihan berskala web seperti split-view poisoning praktis dilakukan pada 10 dataset populer.
- **[9]:** [Adversarial machine learning (Wikipedia)](https://en.wikipedia.org/wiki/Adversarial_machine_learning) — Ensiklopedia tentang serangan terhadap algoritma machine learning dan pertahanannya.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
