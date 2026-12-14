---
layout: note
title: "Capture The Flag"
permalink: /catatan/capture-the-flag/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kompetisi keamanan informasi untuk menemukan teks rahasia bernama *flag* dalam sistem atau tantangan yang sengaja dibuat rentan. CTF kini juga menjadi tolok ukur utama untuk menilai kemampuan dan risiko siber agen AI dalam [AI Security](/catatan/ai-security/).

---

## Poin Utama {#poin-utama}

- **Format:** Tiga tipe umum adalah Jeopardy (tugas per kategori seperti Web, Forensik, Kripto, Binary), Attack-Defence, dan campuran. [1]
- **Pendidikan:** Platform seperti picoCTF dari Carnegie Mellon, kini CyLab Security Academy, memakai CTF untuk belajar keamanan siber secara gratis. [2]
- **Evaluasi AI:** Tantangan CTF dari kompetisi nyata dipakai untuk mengukur kemampuan agen LLM dalam keamanan ofensif, termasuk menemukan kerentanan dan mengeksekusi eksploit. [3][4]

| Benchmark / Agen | Isi | Sumber |
|---|---|---|
| **Cybench** | 40 tugas CTF profesional dari 4 kompetisi, masing-masing dalam lingkungan eksekusi | [3] |
| **NYU CTF Bench** | Basis data CTF terbuka dan skalabel dengan alur otomatis berbasis *function calling* | [4] |
| **InterCode** | Lingkungan pengodean interaktif berbasis Docker dengan umpan balik eksekusi | [5] |
| **EnIGMA** | Agen dengan alat interaktif seperti debugger, unggul di NYU CTF, InterCode-CTF, dan Cybench | [6] |
| **PentestGPT** | Alat uji penetrasi otomatis berbasis LLM | [7] |

> **⚠️ Batasan / Risiko**
>
> Agen siber otonom yang mampu menemukan kerentanan dan mengeksekusi eksploit berpotensi berdampak nyata [3]; evaluasi juga rawan kebocoran data dan *soliloquizing*, yaitu model mengarang observasi tanpa berinteraksi dengan lingkungan [6].

---

## Contoh / Penerapan {#contoh-penerapan}

- **LLM vs Manusia:** Pada sejumlah tantangan terpilih, LLM mencapai tingkat keberhasilan lebih tinggi daripada rata-rata peserta manusia. [8]
- **Flag di System Prompt:** Studi [Nevan](/catatan/nevan/) mengekstrak flag rahasia dari 296 dari 363 model; pelajarannya: jangan simpan rahasia di system prompt dan tegakkan perilaku kritis di luar model. [9]
- **Di Wiki Ini:** Dirujuk oleh [Nevan](/catatan/nevan/); baca juga [Prompt Injection](/catatan/prompt-injection/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Security](/catatan/ai-security/)
- **Terkait:** [Nevan](/catatan/nevan/), [Prompt Injection](/catatan/prompt-injection/)

---

## Sumber {#sumber}

- **[1]:** [What is Capture The Flag? (CTFtime)](https://ctftime.org/ctf-wtf/) — Penjelasan CTF sebagai kompetisi keamanan informasi dengan tipe Jeopardy, Attack-Defence, dan campuran.
- **[2]:** [picoCTF](https://picoctf.org/) — Platform CTF Carnegie Mellon yang kini menjadi CyLab Security Academy, platform belajar keamanan siber gratis.
- **[3]:** [Cybench](https://arxiv.org/abs/2408.08926) — Cybench: kerangka evaluasi kemampuan dan risiko siber agen LM dengan 40 tugas CTF profesional.
- **[4]:** [NYU CTF Bench](https://arxiv.org/abs/2406.05590) — Basis data benchmark CTF terbuka dan skalabel untuk mengevaluasi LLM dalam keamanan ofensif.
- **[5]:** [InterCode](https://arxiv.org/abs/2306.14898) — Kerangka pengodean interaktif sebagai lingkungan RL dengan kode sebagai aksi dan umpan balik eksekusi sebagai observasi.
- **[6]:** [EnIGMA](https://arxiv.org/abs/2409.16165) — Agen LM dengan alat interaktif untuk menyelesaikan CTF, diuji pada 390 tantangan dari empat benchmark.
- **[7]:** [PentestGPT](https://arxiv.org/abs/2308.06782) — Mengevaluasi LLM pada tugas uji penetrasi nyata dan mengusulkan alat uji penetrasi otomatis berbasis LLM.
- **[8]:** [An Empirical Evaluation of LLMs for Solving Offensive Security Challenges](https://arxiv.org/abs/2402.11814) — Membandingkan alur human-in-the-loop dan otomatis penuh, dan menemukan LLM melampaui rata-rata peserta manusia.
- **[9]:** [Eight in Ten LLMs Leak System-Prompt Secrets](https://arxiv.org/abs/2611.21956) — Audit penegakan hierarki instruksi pada 363 model OpenRouter yang menjaga flag rahasia di system prompt.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
