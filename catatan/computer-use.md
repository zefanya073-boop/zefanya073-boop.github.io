---
layout: note
title: "Computer Use"
permalink: /catatan/computer-use/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kemampuan [AI Agent](/catatan/ai-agent/) mengoperasikan komputer seperti manusia: melihat layar, menggerakkan kursor, mengeklik, dan mengetik. Berbeda dari [Model Context Protocol](/catatan/model-context-protocol/) yang menghubungkan model dengan alat lewat protokol, computer use bekerja melalui antarmuka grafis.

---

## Poin Utama {#poin-utama}

- **Awal:** Anthropic merilis computer use sebagai beta publik bersama Claude 3.5 Sonnet yang diperbarui; OpenAI menyusul dengan Computer-Using Agent (CUA) pada 23 Januari 2025. [1][2]
- **Cara Kerja:** Pada Claude, aplikasi menjalankan setiap panggilan dari 17 alat anggota, seperti screenshot dan klik, melalui [Tool Calling](/catatan/tool-calling/). [3]
- **OSWorld:** [Benchmark](/catatan/benchmark/) 369 tugas komputer nyata dengan evaluasi berbasis eksekusi; CUA mencapai 38,1% saat rilis. [2][4]
- **Lintas Platform:** Pada OS-Omni v1, agen terkuat mencapai 68,5%, masih di bawah rujukan manusia 77,3%. [5]
- **Harness Tax:** Dalam perbandingan eksploratif, mengganti antarmuka aksi pada 55 tugas menggeser skor lebih dari 50 poin ke arah berlawanan bagi dua model; lihat [Agent Harness](/catatan/agent-harness/). [6]

> **⚠️ Batasan / Risiko**
>
> Instruksi pada halaman web atau gambar dapat menimpa perintah pengguna ([Prompt Injection](/catatan/prompt-injection/)); Anthropic menyarankan mesin virtual berhak minimal, daftar domain terizin, dan konfirmasi manusia. [3]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Kegagalan Senyap:** CommitJIT memindahkan verifikasi ke batas perubahan state dan kebijakan serta menurunkan galat senyap di HealthAdminBench dari 61,5% ke 1,9% (N=52), relevan bagi [Human Oversight](/catatan/human-oversight/). [7]
- **Tugas Panjang:** Harness openJiuwen memakai pengelolaan state dan konteks, pemeriksaan sebelum aksi, serta verifikasi sesudah aksi; lihat [Context Management](/catatan/context-management/). [8]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Model Context Protocol](/catatan/model-context-protocol/), [Vision-Language Model](/catatan/vision-language-model/), [Keamanan Computer Use dan AI Agent](/catatan/keamanan-computer-use-dan-ai-agent/)

---

## Sumber {#sumber}

- **[1]:** [Introducing computer use (Anthropic)](https://www.anthropic.com/news/3-5-models-and-computer-use) — Pengumuman rilis Claude 3.5 Sonnet yang diperbarui dan kapabilitas eksperimental computer use dari Anthropic.
- **[2]:** [Computer-Using Agent (OpenAI)](https://openai.com/index/computer-using-agent/) — Pengumuman OpenAI mengenai agen Computer-Using Agent (CUA) yang mengoperasikan antarmuka grafis layaknya pengguna manusia.
- **[3]:** [Computer use tool (Claude Platform Docs)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) — Dokumentasi resmi alat computer use Claude untuk mengendalikan tangkapan layar, tetikus, dan papan ketik pada lingkungan desktop.
- **[4]:** [OSWorld](https://arxiv.org/abs/2404.07972v2) — Benchmark interaktif pada lingkungan komputer nyata untuk mengevaluasi agen multimodal pada tugas ujung-ke-ujung.
- **[5]:** [OS-Omni](https://arxiv.org/abs/2611.34232v1) — Benchmark dan lingkungan eksekusi lintas sistem operasi untuk menguji agen GUI generalis pada alur kerja berjangka panjang.
- **[6]:** [Harness Tax for GUI Agents](https://arxiv.org/abs/2611.36377v1) — Studi sistematis yang menunjukkan penurunan skor signifikan ketika model agen GUI yang sama dipindahkan antar-harness berbeda.
- **[7]:** [Screenshots Are Not State](https://arxiv.org/abs/2611.39728v1) — Analisis kegagalan senyap pada agen GUI dan usulan verifikasi transaksional CommitJIT pada batas perubahan state.
- **[8]:** [Towards Hyper Agents for Long-Horizon Computer Use](https://arxiv.org/abs/2611.36988v1) — Rancangan mekanisme harness openJiuwen untuk mencegah drift state, kesenjangan pengetahuan, dan akumulasi galat pada tugas GUI panjang.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
