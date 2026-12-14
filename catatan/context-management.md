---
layout: note
title: "Context Management"
permalink: /catatan/context-management/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Keputusan [AI Agent](/catatan/ai-agent/) tentang informasi apa yang dipertahankan dalam jendela konteks berukuran tetap. Cara umumnya adalah [Context Compaction](/catatan/context-compaction/), yaitu mengganti riwayat dengan catatan buatan model, tetapi pemadatan ini tetap *lossy* dan dapat merusak aturan maupun otorisasi.

---

## Poin Utama {#poin-utama}

- **Compaction Terlatih:** MEMENTO melatih Qwen3-8B menulis catatan pemadatan lewat fine-tuning lalu RL, dan menaikkan akurasi tanya jawab buku (hingga 2,5 juta token) dari 36,9% ke 67,8% dengan konteks maksimal 20 ribu token. [1]
- **Kelola Mandiri:** CTXAgent memberi model dua alat dan satu paragraf panduan untuk memutuskan sendiri kapan memadatkan, apa yang disimpan, dan apa yang ditulis sebagai serah terima. [2]
- **Selalu Lossy:** CompAct-Bench menemukan pemadatan konteks kerja tetap sangat lossy bahkan pada model frontier, sering karena state tugas terdistorsi, misalnya masalah yang belum selesai berubah tampak selesai. [3]
- **Memori Minimal:** BRIDGE, memori RAG minimal, setara SOTA sebelumnya pada LongMemEval-S dan BEAM dengan sekitar 5–7 ribu token per kueri. [4]

| Pendekatan | Mekanisme | Sumber |
|---|---|---|
| **Konteks Virtual** | Memindahkan data antar tingkat memori ala sistem operasi | [5] |
| **Compaction Otomatis** | Meringkas riwayat saat ambang token terlampaui | [2][6] |
| **Compaction Terlatih** | Catatan pemadatan hasil fine-tuning dan RL | [1] |
| **Kelola Mandiri** | Model memanggil alat konteks sendiri | [2] |
| **Retrieval Minimal** | RAG dengan catatan observasi berantai dan BM25 + cosine | [4] |

> **⚠️ Batasan / Risiko**
>
> Ringkasan pemadatan yang ditempatkan sebagai pesan pengguna dapat terbaca sebagai ucapan pengguna, sehingga melemahkan otorisasi berbasis permintaan seperti Progent terhadap [Prompt Injection](/catatan/prompt-injection/). [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Kepatuhan Aturan:** ARCBench menemukan pemadatan jarang menghapus aturan; kebanyakan pelanggaran terjadi saat aturan masih ada di riwayat, dan serangan terarah pada pemadat dapat melipatgandakan pelanggaran. [8]
- **Posisi Informasi:** Kinerja turun saat informasi relevan berada di tengah konteks panjang, alasan pemadatan harus menempatkan fakta penting secara strategis. [9]
- **Praktik Industri:** Anthropic memakai compaction, catatan terstruktur, dan arsitektur multi-agen untuk agen jangka panjang. [6]
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/); baca juga [Context Engineering](/catatan/context-engineering/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Context Engineering](/catatan/context-engineering/), [Context Compaction](/catatan/context-compaction/), [Agentic Memory](/catatan/agentic-memory/), [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/)

---

## Sumber {#sumber}

- **[1]:** [MEMENTO](https://arxiv.org/abs/2611.00244v1) — MEMENTO melatih model menulis catatan pemadatan yang efektif untuk agen pemroses konteks panjang.
- **[2]:** [CTXAgent](https://arxiv.org/abs/2610.34425v1) — Menguji model yang mengelola konteksnya sendiri dengan dua alat untuk memutuskan kapan dan apa yang dipadatkan.
- **[3]:** [CompAct-Bench](https://arxiv.org/abs/2611.25673v1) — Benchmark kemampuan LLM memadatkan konteks kerja pada tugas agen jangka panjang.
- **[4]:** [RAG in a Trenchcoat](https://arxiv.org/abs/2611.22179v1) — Menunjukkan memori RAG minimal (BRIDGE) setara sistem memori agen yang lebih kompleks pada benchmark yang diuji.
- **[5]:** [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) — Mengusulkan manajemen konteks virtual terinspirasi hierarki memori sistem operasi untuk memberi konteks melampaui jendela LLM.
- **[6]:** [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — Artikel Anthropic tentang strategi mengkurasi dan mengelola konteks agen AI secara efektif.
- **[7]:** [LLM Agent Authorization Across Context Compaction](https://arxiv.org/abs/2611.32194v1) — Menunjukkan ringkasan pemadatan yang ditempatkan sebagai pesan pengguna merusak otorisasi berbasis permintaan seperti Progent.
- **[8]:** [Do Agents Still Follow the Rules?](https://arxiv.org/abs/2611.03223v1) — ARCBench mengukur kepatuhan aturan agen setelah pemadatan konteks dalam harness agen lengkap.
- **[9]:** [Lost in the Middle](https://arxiv.org/abs/2307.03172) — Menunjukkan kinerja model paling tinggi saat informasi relevan di awal atau akhir konteks dan turun saat berada di tengah.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
