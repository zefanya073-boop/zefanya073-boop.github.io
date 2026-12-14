---
layout: note
title: "Context Engineering"
permalink: /catatan/context-engineering/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Disiplin mengoptimalkan seluruh muatan informasi yang diberikan ke model saat inferensi, yaitu instruksi sistem, alat, data eksternal, dan riwayat, melampaui sekadar desain prompt. Konteks diperlakukan sebagai sumber daya terbatas yang harus dikurasi untuk [AI Agent](/catatan/ai-agent/).

---

## Poin Utama {#poin-utama}

- **Definisi:** Survei atas lebih dari 1.400 makalah memecah context engineering menjadi pengambilan dan pembuatan konteks, pemrosesan konteks, dan manajemen konteks. [1]
- **Sumber Daya Terbatas:** Makin banyak token di jendela konteks, makin turun kemampuan model mengingat informasi (*context rot*), sehingga konteks punya imbal hasil yang menurun. [2][3]
- **Masalah Posisi:** Kinerja turun saat informasi relevan berada di tengah konteks panjang. [4]
- **Batas Konsep:** Survei memori agen membedakan [Agentic Memory](/catatan/agentic-memory/) dari memori LLM, RAG, dan context engineering. [5]

| Teknik | Ide Inti | Sumber |
|---|---|---|
| **Playbook Berkembang (ACE)** | Konteks diperbarui bertahap lewat pembuatan, refleksi, dan kurasi | [6] |
| **Compaction** | Meringkas percakapan yang mendekati batas jendela konteks | [2] |
| **Kelola Mandiri (CTXAgent)** | Model memutuskan sendiri kapan memadatkan dan apa yang disimpan | [7] |
| **Kompresi Prompt (LLMLingua)** | Kompresi kasar-ke-halus dengan pengendali anggaran | [8] |
| **Konteks Virtual (MemGPT)** | Hierarki memori ala sistem operasi untuk melampaui jendela konteks | [9] |

> **⚠️ Batasan / Risiko**
>
> Pendekatan adaptasi konteks lama rawan *brevity bias* (wawasan domain hilang demi ringkasan) dan *context collapse* (detail terkikis oleh penulisan ulang berulang). [6]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Agen Jangka Panjang:** Anthropic memakai compaction, catatan terstruktur, dan arsitektur multi-agen agar agen tetap efektif dalam horizon panjang. [2]
- **Kesenjangan Riset:** Model yang diperkuat context engineering mahir memahami konteks kompleks, tetapi masih terbatas dalam menghasilkan keluaran panjang yang sama canggihnya. [1]
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/); baca juga [Context Compaction](/catatan/context-compaction/) dan [Prompt Optimization](/catatan/prompt-optimization/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Prompt Optimization](/catatan/prompt-optimization/), [Context Management](/catatan/context-management/), [Context Compaction](/catatan/context-compaction/), [Retrieval-Augmented Generation](/catatan/retrieval-augmented-generation/)

---

## Sumber {#sumber}

- **[1]:** [A Survey of Context Engineering for Large Language Models](https://arxiv.org/abs/2507.13334) — Survei lebih dari 1.400 makalah yang merumuskan context engineering sebagai disiplin formal beserta taksonominya.
- **[2]:** [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — Artikel Anthropic tentang konteks sebagai sumber daya terbatas serta teknik compaction, catatan terstruktur, dan multi-agen.
- **[3]:** [Context Rot (Chroma)](https://research.trychroma.com/context-rot) — Riset yang menunjukkan kinerja LLM tidak seragam saat jumlah token input meningkat, melampaui uji needle-in-a-haystack.
- **[4]:** [Lost in the Middle](https://arxiv.org/abs/2307.03172) — Menunjukkan kinerja model paling tinggi saat informasi relevan di awal atau akhir konteks dan turun saat berada di tengah.
- **[5]:** [Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564) — Survei yang merapikan bentuk, fungsi, dan dinamika memori agen serta membedakannya dari RAG dan context engineering.
- **[6]:** [Agentic Context Engineering](https://arxiv.org/abs/2510.04618v3) — ACE memperlakukan konteks sebagai playbook yang berkembang untuk menghindari brevity bias dan context collapse.
- **[7]:** [CTXAgent](https://arxiv.org/abs/2610.34425v1) — Menguji model yang mengelola konteksnya sendiri dengan dua alat untuk memutuskan kapan dan apa yang dipadatkan.
- **[8]:** [LLMLingua](https://arxiv.org/abs/2310.05736) — Metode kompresi prompt kasar-ke-halus untuk mempercepat inferensi dan menekan biaya LLM.
- **[9]:** [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) — Mengusulkan manajemen konteks virtual terinspirasi hierarki memori sistem operasi untuk memberi konteks melampaui jendela LLM.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
