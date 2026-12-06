---
layout: note
title: "Context Compaction"
permalink: /catatan/context-compaction/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Pemadatan riwayat interaksi menjadi ringkasan agar [AI Agent](/catatan/ai-agent/) tetap bekerja dalam batas konteks. Terkait dengan [Context Management](/catatan/context-management/).

---

## Poin Utama {#poin-utama}

- **Lossy:** CompAct-Bench menemukan penurunan akurasi substansial bahkan pada model frontier.
- **Kepatuhan:** ARCBench menemukan aturan jarang terhapus, tetapi tetap dilanggar setelah pemadatan.
- **Terlatih:** MEMENTO (Qwen3-8B) menaikkan akurasi tanya jawab buku dari 36,9% ke 67,8% dengan maksimal 20 ribu token konteks.
- **Otorisasi:** Ringkasan buatan model dapat terbaca sebagai ucapan pengguna sehingga melemahkan pertahanan [Prompt Injection](/catatan/prompt-injection/).
- **Kaitan:** Lihat [Summarization](/catatan/summarization/) dan [Agentic Memory](/catatan/agentic-memory/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/) dan [Context Management](/catatan/context-management/); baca juga [Summarization](/catatan/summarization/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Context Management](/catatan/context-management/)
- **Terkait:** [Summarization](/catatan/summarization/), [Agentic Memory](/catatan/agentic-memory/)

---

## Sumber {#sumber}

- **Makalah:** [CompAct-Bench](https://arxiv.org/abs/2611.25673v1) — Benchmark untuk mengukur dampak pemadatan konteks kerja agen terhadap kinerja tugas berjangka panjang.
- **Makalah:** [Do Agents Still Follow the Rules?](https://arxiv.org/abs/2611.03223v1) — Pengenalan ARCBench di atas harness pi untuk mengevaluasi kepatuhan aturan agen setelah riwayat konteks dipadatkan.
- **Makalah:** [MEMENTO: Learning Context Management](https://arxiv.org/abs/2611.00244v1) — Pelatihan agen MEMENTO berbasis Qwen3-8B agar mampu merangkum dan mengelola konteks panjang secara efektif.
- **Makalah:** [LLM Agent Authorization Across Context Compaction](https://arxiv.org/abs/2611.32194v1) — Temuan bahwa pemadatan konteks otomatis menyisipkan ringkasan model sebagai pesan pengguna sehingga memecah atribusi otorisasi agen.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
