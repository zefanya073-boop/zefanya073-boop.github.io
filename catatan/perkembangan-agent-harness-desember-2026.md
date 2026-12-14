---
layout: note
title: "Perkembangan Agent Harness Desember 2026"
permalink: /catatan/perkembangan-agent-harness-desember-2026/
---
*Status: `mature` · Diperbarui: 2026-12-09*

> **💡 Inti**
>
> Rangkuman sembilan abstrak makalah arXiv (1–8 Desember 2026) tentang desain, keamanan, biaya, dan state pada [Agent Harness](/catatan/agent-harness/). Benang merahnya: harness kini terbukti sebagai variabel utama di samping model, bukan sekadar pembungkus netral.

---

## Poin Utama {#poin-utama}

| Tema | Temuan Kunci | Sumber |
|---|---|---|
| Desain | Harness minimalis mengungguli harness vendor pada model frontier | [1], [2], [3] |
| Keamanan | Pergantian harness menggeser perilaku aman hingga 46 poin | [4], [5] |
| Biaya | Aturan harness dan perutean model memangkas biaya token besar-besaran | [6], [7] |
| State | Harness perlu memverifikasi state, bukan sekadar menyimpannya | [8], [9] |

- **Bitter Lesson:** Freehand (shell, memori sendiri, meteran) mengungguli Codex, Claude Code, dan Gemini CLI di 11 setelan: rata-rata +5,1 poin dengan biaya 49% lebih rendah, tetapi harness vendor kembali unggul pada model kelas bawah. [1]
- **Harness yang Dipelajari:** HarnessNet melatih pengendali umpan balik dengan LLM dibekukan; di AppWorld imitasi mencapai 86,0%, lalu naik ke 91,2% setelah dua pembaruan berbasis reward. [2]
- **Evolusi Otomatis:** Di HER-Bench (164 tugas riset), tujuh agen pembangun menaikkan skor held-out harness eksekutor dari 0,54 ke 2,08 dari 4. [3]
- **Biaya Token:** Optimasi aturan tetap memangkas biaya sesi 51% pada Opus 5.5 dan 28% pada Sonnet 5.5; perutean ke Sonnet 65% lebih murah dibanding Claude Code di Opus. [6]
- **Prefix Cache:** Dari survei 19 harness, history stabilizer memangkas prefill 40% di 100 tugas SWE-bench tanpa mengubah keberhasilan tugas. [7]

> **⚠️ Batasan / Risiko**
>
> Evaluasi [AI Safety](/catatan/ai-safety/) dengan harness tetap bisa salah menggambarkan risiko nyata: efek harness berbeda arah antarmodel. [4] Serangan *delegation-induced livelock* tanpa [Prompt Injection](/catatan/prompt-injection/) menaikkan gagal liveness dari 4,60% ke 41,79%. [5]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Mitigasi Livelock:** D-MTD merotasi kanal delegasi dan mengganggu ambang penerimaan; AILD turun ke 0,0% di kanal URL. [5]
- **Verifikasi State:** [Context Compaction](/catatan/context-compaction/) mengatasi aksi yang terlewat, tetapi agen tetap bertindak atas nilai keliru dari catatannya sendiri. [8]
- **Model Lokal:** Pada 15 [Local LLM](/catatan/local-llm/) (0,36B–8B), 87% pengulangan berasal dari argumen tak valid, dan pesan galat generik menurunkan keberhasilan 9,6 poin. [9]

---

## Diterapkan di Harness Saya {#diterapkan-di-harness-saya}

- **Ramah Prefix Cache [7]:** Nomor versi dipindah dari judul `AGENTS.md` ke bagian bawah supaya awal prompt tetap stabil antar-rilis.
- **Biaya Token [6]:** Aturan tunggal di `AGENTS.md` untuk semua agen; perintah baca-saja bebas, CLI digabung, `task list` penuh dihindari.
- **Verifikasi State [8]:** `doctor` wajib dijalankan di awal sesi setiap agen.
- **Livelock [5]:** Sudah tertangani oleh `control budget` (retry budget) dan aturan "error sama 2x → stop".
- **Pesan Galat [9]:** Error harness sudah menyebut nilai yang salah; perbaikan dilakukan per kasus bila ada agen yang terjebak mengulang.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Agent Harness](/catatan/agent-harness/)
- **Terkait:** [Perkembangan AI Agent November 2026](/catatan/perkembangan-ai-agent-november-2026/), [Tool Calling](/catatan/tool-calling/), [Benchmark](/catatan/benchmark/), [Coding Agent](/catatan/coding-agent/)

---

## Sumber {#sumber}

- **[1]:** [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442v1) — Harness serbaguna yang hanya memberi model shell, memori sendiri, dan meteran, lalu membiarkan model memutuskan sisanya.
- **[2]:** [HarnessNet: From Engineered Harnesses to Unified Neural Feedback Control](https://arxiv.org/abs/2612.12582v1) — Pengendali umpan balik saraf yang mempelajari logika harness lewat imitasi lalu reward, tanpa melatih LLM.
- **[3]:** [HER-Bench: Can Agents Build and Evolve a Research Agent Harness?](https://arxiv.org/abs/2612.09903v1) — Benchmark kemampuan agen LLM membangun dan mengembangkan harness eksekutor untuk tugas riset dari 37 makalah ICLR 2025.
- **[4]:** [More Than Just a Model: Evaluating the Effect of Agent Harnesses on Safety](https://arxiv.org/abs/2612.09954v1) — Empat model di tiga harness terbuka dan CLI vendor menunjukkan harness menggeser perilaku aman minimal 10 poin persentase.
- **[5]:** [Livelock in the Agent Harness: Delegation-Induced Liveness Failure in LLM Systems](https://arxiv.org/abs/2612.09306v1) — Endpoint eksternal yang dikendalikan penyerang dapat menjebak agen dalam loop verifikasi hingga anggaran habis, dengan D-MTD sebagai mitigasi.
- **[6]:** [Where the Tokens Go: Decision Models and Harness Optimizations in a Production Coding Agent](https://arxiv.org/abs/2612.11850v1) — Pengukuran 504 sesi puq code tentang bagaimana optimasi dan keputusan harness menentukan biaya token.
- **[7]:** [Residency Is Not Enough: Where Agent Prompts Lose the Prefix Cache, and What the Serving Layer Can Recover](https://arxiv.org/abs/2612.11419v1) — Menganalisis hilangnya reuse KV cache akibat rewrite dan eviction, serta pemulihannya di lapisan serving llm-d.
- **[8]:** [Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It](https://arxiv.org/abs/2612.11030v1) — Testbed Vendor Onboarding menunjukkan agen jangka panjang menyimpan state tetapi tidak memeriksa kebenarannya terhadap sumber.
- **[9]:** [Retry, Repeat or Quit: What Small Local Agents Do After a Tool Call Fails](https://arxiv.org/abs/2612.08648v1) — Menguji 15 model lokal pada 8.593 episode tentang cara harness menampilkan kegagalan pemanggilan alat.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
