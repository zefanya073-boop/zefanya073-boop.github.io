---
layout: note
title: "Agentic Memory dan Context Management"
permalink: /catatan/agentic-memory-dan-context-management/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [Agentic Memory](/catatan/agentic-memory/) menyimpan dan memakai ulang pengalaman [AI Agent](/catatan/ai-agent/) lintas interaksi, sedangkan [Context Management](/catatan/context-management/) menentukan isi jendela konteks yang terbatas. Catatan ini merangkum riset terbaru (Oktober–November 2026) beserta karya fondasional tentang konteks panjang dan memori jangka panjang.

---

## Poin Utama {#poin-utama}

- **Fondasi Konteks Virtual:** MemGPT meminjam hierarki memori sistem operasi untuk memindahkan data antar tingkat memori, sehingga konteks efektif melampaui jendela konteks LLM. [10]
- **Masalah Posisi:** Kinerja model turun signifikan saat informasi relevan berada di tengah konteks panjang, bahkan pada model konteks panjang. [12]
- **Ukuran Memori Jangka Panjang:** LongMemEval menguji lima kemampuan memori asisten (ekstraksi, penalaran multi-sesi, temporal, pembaruan pengetahuan, abstain) dan mencatat penurunan akurasi 30% pada sistem komersial. [11]
- **Kelola Mandiri:** CTXAgent memberi model dua alat untuk memutuskan kapan dan apa yang dipadatkan. Sebagian besar model terkuat mampu melakukannya, dan skor umumnya tidak turun signifikan. [1]
- **Compaction Terlatih:** MEMENTO (Qwen3-8B) menaikkan akurasi tanya jawab buku dari 36,9% ke 67,8% dengan maksimal 20 ribu token konteks melalui [Context Compaction](/catatan/context-compaction/). [2]
- **Compaction Masih Lossy:** CompAct-Bench menemukan akurasi tugas lanjutan tetap turun substansial, bahkan pada model frontier. [3]
- **Memori Minimal:** BRIDGE, [Retrieval-Augmented Generation](/catatan/retrieval-augmented-generation/) sederhana, setara SOTA sebelumnya pada LongMemEval-S dan BEAM. Pada lima uji adversarial, tidak ada arsitektur yang unggul di semuanya. [4]
- **Memori Laten:** TIMA memperbarui [Latent Memory](/catatan/latent-memory/) saat interaksi dan melampaui A-Mem hingga 50,8%. [5]
- **Ingat atau Periksa:** Pada tugas seluler, menggabungkan memori dan pencarian perangkat menaikkan keberhasilan Qwen3.8-Max menjadi 56,3%, dari 29,2% tanpa memori dan 18,1% tanpa pencarian. [6]

> **⚠️ Batasan / Risiko**
>
> Tanpa pertahanan, [Memory Poisoning](/catatan/memory-poisoning/) memicu tindakan salah pada 2–93% kasus, bergantung model; penegakan asal-usul menekannya tetapi menurunkan penyelesaian tanpa melibatkan pengguna menjadi 86%. [7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Kepatuhan Aturan:** ARCBench mendapati [Context Compaction](/catatan/context-compaction/) jarang menghapus aturan; kebanyakan pelanggaran terjadi saat aturan masih ada di riwayat. [8]
- **Otorisasi:** Ringkasan buatan model dapat terbaca sebagai ucapan pengguna, sehingga melemahkan pertahanan [Prompt Injection](/catatan/prompt-injection/) yang menurunkan izin dari permintaan pengguna. [9]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Agentic Memory](/catatan/agentic-memory/), [Self-Evolving Memory](/catatan/self-evolving-memory/), [Context Engineering](/catatan/context-engineering/), [Context Management](/catatan/context-management/)

---

## Sumber {#sumber}

- **[1]:** [CTXAgent - Self-Controlled Context Management of LLM Agents](https://arxiv.org/abs/2610.34425v1) — Menguji model yang mengelola konteksnya sendiri dengan dua alat untuk memutuskan kapan dan apa yang dipadatkan.
- **[2]:** [MEMENTO: Learning Context Management for Long Context Processing Agents](https://arxiv.org/abs/2611.00244v1) — MEMENTO melatih model menulis catatan pemadatan yang efektif untuk agen pemroses konteks panjang.
- **[3]:** [CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks](https://arxiv.org/abs/2611.25673v1) — Benchmark kemampuan LLM memadatkan konteks kerja pada tugas agen jangka panjang.
- **[4]:** [RAG in a Trenchcoat: When Minimal Memory Is Enough for Agentic Systems, and When It Isn't](https://arxiv.org/abs/2611.22179v1) — Menunjukkan memori RAG minimal (BRIDGE) setara sistem memori agen yang lebih kompleks pada benchmark yang diuji.
- **[5]:** [TIMA: Test-Time Internalization for Agentic Memory](https://arxiv.org/abs/2611.35707v1) — TIMA menginternalisasi pengalaman agen ke memori laten yang diperbarui saat uji.
- **[6]:** [Recall or Recheck? Evaluating Memory-Augmented Agents in Evolving Mobile Environments](https://arxiv.org/abs/2611.37136v1) — Benchmark 513 tugas seluler yang menguji kapan agen harus mengandalkan memori atau memeriksa ulang state aplikasi.
- **[7]:** [Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models](https://arxiv.org/abs/2611.36401v1) — Mengukur biaya pertahanan memori berbasis asal-usul terhadap peracunan memori pada enam model bahasa.
- **[8]:** [Do Agents Still Follow the Rules? Benchmarking Rule Compliance under Agent Context Compaction](https://arxiv.org/abs/2611.03223v1) — ARCBench mengukur kepatuhan aturan agen setelah pemadatan konteks dalam harness lengkap.
- **[9]:** [LLM Agent Authorization Across Context Compaction](https://arxiv.org/abs/2611.32194v1) — Menunjukkan ringkasan pemadatan yang ditempatkan sebagai pesan pengguna merusak otorisasi berbasis permintaan seperti Progent.
- **[10]:** [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) — Mengusulkan manajemen konteks virtual terinspirasi hierarki memori sistem operasi untuk memberi konteks melampaui jendela LLM.
- **[11]:** [LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813) — Benchmark 500 pertanyaan untuk lima kemampuan memori jangka panjang asisten obrolan, disertai kerangka indexing, retrieval, dan reading.
- **[12]:** [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) — Menunjukkan kinerja model paling tinggi saat informasi relevan di awal atau akhir konteks dan turun saat berada di tengah.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
