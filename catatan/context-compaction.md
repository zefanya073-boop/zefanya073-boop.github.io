---
layout: note
title: "Context Compaction"
permalink: /catatan/context-compaction/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Teknik pemadatan riwayat interaksi, keluaran alat, dan keputusan antara menjadi ringkasan terstruktur agar [AI Agent](/catatan/ai-agent/) tetap bekerja dalam batas jendela konteks pada tugas berjangka panjang. Pemadatan efektif menjaga sinyal tugas inti, tetapi bersifat *lossy* dan berisiko melemahkan kepatuhan aturan maupun atribusi otorisasi.

---

## Poin Utama {#poin-utama}

- **Degradasi Konteks Panjang:** Studi *Lost in the Middle* membuktikan kinerja [Large Language Model](/catatan/large-language-model/) menurun ketika informasi relevan berada di tengah konteks yang membengkak, sehingga sekadar memperbesar jendela konteks tidak cukup. [8]
- **Sifat *Lossy*:** CompAct-Bench mengukur pemadatan konteks kerja pada tugas berjangka panjang dan menemukan penurunan akurasi yang substansial bahkan pada model garis depan. [1]
- **Kepatuhan Aturan:** Evaluasi ARCBench di dalam harness agen menunjukkan aturan operasi jarang terhapus secara eksplisit saat pemadatan, tetapi tingkat pelanggarannya tetap meningkat setelah riwayat dipadatkan. [2]
- **Pemadatan Terlatih:** Agen MEMENTO (berbasis Qwen3-8B) yang dilatih khusus mengelola konteks dan menyusun catatan ringkas menaikkan akurasi tanya jawab buku dari 36,9% ke 67,8% dengan batas maksimal 20 ribu token. [3]
- **Celah Otorisasi:** Pemadatan otomatis sering menyisipkan ringkasan buatan model sebagai pesan pengguna, sehingga memutus atribusi perintah asli dan melemahkan mekanisme otorisasi terhadap [Prompt Injection](/catatan/prompt-injection/). [4]

| Pendekatan | Mekanisme Utama | Kelebihan & Kompromi |
|---|---|---|
| Pemadatan Ringkasan (*Summarization*) | Mengganti riwayat lama dengan ringkasan terstruktur | Hemat token; berisiko kehilangan detail halus dan aturan [1][2] |
| Pembersihan Keluaran Alat | Menghapus keluaran alat besar yang dapat diambil ulang | Tanpa kehilangan instruksi; perlu penanda referensi berkas [5] |
| Manajemen Konteks Virtual (MemGPT) | Memindahkan memori antar-tingkat seperti sistem operasi | Mendukung sesi sangat panjang; menambah kompleksitas state [7] |
| Kompresi Prompt (LLMLingua) | Memangkas token berinformasi rendah secara terukur | Mempercepat inferensi; kurang fleksibel untuk state agen [9] |

> **⚠️ Batasan / Risiko**
>
> Pemadatan konteks bukan sekadar kompresi teks: kesalahan atribusi peran antara pesan pengguna dan ringkasan model dapat membobol otorisasi agen, sedangkan ringkasan yang terlalu agresif memicu *drift* tujuan pada sesi panjang. [2][4][6]

---

## Strategi Praktis di Sistem Agen {#strategi-praktis-di-sistem-agen}

- **Rekayasa Konteks Berlapis:** Panduan Anthropic memadukan pemadatan berkala, pembersihan keluaran alat lama, catatan eksternal terstruktur, serta isolasi subagen agar jendela konteks utama tetap berisi token ber-sinyal tinggi. [5]
- **Kontinuitas Lintas Jendela:** Pemisahan agen penyiap lingkungan dari agen kerja inkremental memungkinkan kemajuan tugas bertahan stabil melintasi banyak siklus pemadatan konteks. [6]
- **Hierarki Memori:** Arsitektur seperti MemGPT memperlakukan jendela konteks layaknya RAM dan penyimpanan eksternal layaknya disk, sehingga informasi penting dapat dipanggil kembali tanpa membebani konteks aktif. [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Benchmark Evaluasi:** CompAct-Bench menguji retensi state kerja lintas langkah panjang, sementara ARCBench menguji kepatuhan aturan operasi pasca-pemadatan. [1][2]
- **Agen Pengkodean Jangka Panjang:** Harness produksi menggabungkan pemadatan otomatis dengan berkas progres persisten untuk menjaga konsistensi lintas sesi. [5][6]
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/), [Context Management](/catatan/context-management/), dan [Agent Harness](/catatan/agent-harness/); baca juga [Summarization](/catatan/summarization/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Context Management](/catatan/context-management/)
- **Terkait:** [Summarization](/catatan/summarization/), [Agentic Memory](/catatan/agentic-memory/), [Prompt Injection](/catatan/prompt-injection/), [Agent Harness](/catatan/agent-harness/)

---

## Sumber {#sumber}

- **[1]:** [CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks](https://arxiv.org/abs/2611.25673v1) — Benchmark untuk mengukur dampak pemadatan konteks kerja agen terhadap kinerja tugas berjangka panjang.
- **[2]:** [Do Agents Still Follow the Rules? Benchmarking Rule Compliance under Agent Context Compaction](https://arxiv.org/abs/2611.03223v1) — Pengenalan ARCBench di dalam harness agen untuk mengevaluasi kepatuhan aturan operasi setelah riwayat konteks dipadatkan.
- **[3]:** [MEMENTO: Learning Context Management for Long Context Processing Agents](https://arxiv.org/abs/2611.00244v1) — Pelatihan agen MEMENTO berbasis Qwen3-8B agar mampu merangkum dan mengelola konteks panjang secara efektif dalam batas 20 ribu token.
- **[4]:** [LLM Agent Authorization Across Context Compaction](https://arxiv.org/abs/2611.32194v1) — Temuan bahwa pemadatan konteks otomatis menyisipkan ringkasan model sebagai pesan pengguna sehingga memecah atribusi otorisasi agen.
- **[5]:** [Effective context engineering for AI agents (Anthropic)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — Panduan rekayasa konteks Anthropic yang menguraikan pemadatan konteks, pembersihan keluaran alat, catatan persisten, dan isolasi subagen.
- **[6]:** [Effective harnesses for long-running agents (Anthropic)](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — Pola harness Anthropic yang memadukan agen penyiap dan agen inkremental agar kemajuan tugas terjaga lintas banyak jendela konteks.
- **[7]:** [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) — Arsitektur manajemen konteks virtual terinspirasi sistem operasi yang memindahkan memori antar-tingkat untuk melampaui batas jendela konteks LLM.
- **[8]:** [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) — Studi empiris yang menunjukkan penurunan akurasi LLM saat informasi relevan berada di bagian tengah konteks yang panjang.
- **[9]:** [LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models](https://arxiv.org/abs/2310.05736) — Metode kompresi prompt berdasar perkiraan informasi token untuk mengurangi panjang konteks dan mempercepat inferensi LLM.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
