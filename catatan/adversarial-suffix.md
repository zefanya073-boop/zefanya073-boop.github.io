---
layout: note
title: "Adversarial Suffix"
permalink: /catatan/adversarial-suffix/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Rangkaian token yang ditempelkan pada kueri berbahaya untuk memaksimalkan peluang [Large Language Model](/catatan/large-language-model/) memberi respons afirmatif alih-alih menolak. Akhiran ini dicari secara otomatis lewat optimasi, sehingga menjadi bentuk [Jailbreak](/catatan/jailbreak/) yang dapat diskalakan dan berpindah antarmodel.

---

## Poin Utama {#poin-utama}

- **Mekanisme GCG:** Akhiran dioptimalkan dengan gabungan pencarian *greedy* dan berbasis gradien agar model memulai jawaban afirmatif, tanpa rekayasa prompt manual. [1]
- **Universal dan Transfer:** Akhiran yang dilatih pada banyak kueri dan beberapa model terbuka dapat berpindah ke LLM kotak hitam publik. [1]
- **Serangan Adaptif:** Pencarian acak pada akhiran untuk memaksimalkan logprob token target (misalnya "Sure") mencapai tingkat keberhasilan 100% pada banyak model terselaras. [2]
- **Kelemahan Siluman:** Akhiran berbasis token sering tidak bermakna sehingga mudah terdeteksi lewat uji perplexity; AutoDAN dan AdvPrompter menghasilkan prompt serangan yang lebih mudah dibaca manusia. [3][4][5]

| Pertahanan | Cara Kerja | Sumber |
|---|---|---|
| **Filter Perplexity** | Menolak input dengan perplexity tinggi; perlu klasifikasi tambahan untuk menekan positif palsu | [5][6] |
| **Prapemrosesan Input** | Parafrase dan retokenisasi untuk merusak akhiran sebelum masuk model | [6] |
| **SmoothLLM** | Mengacak karakter pada beberapa salinan prompt lalu menggabungkan hasilnya | [7] |
| **Pelatihan Adversarial** | Melatih model pada contoh serangan untuk meningkatkan ketahanan | [6][8] |

> **⚠️ Batasan / Risiko**
>
> Pertahanan yang diuji pada satu jenis serangan dapat ditembus serangan adaptif, termasuk model R2D2 yang dilatih adversarial terhadap GCG [2]; selain itu kuantisasi dapat melemahkan pengaman model secara tidak merata [9].

---

## Contoh / Penerapan {#contoh-penerapan}

- **Evaluasi Red Teaming:** HarmBench membandingkan 18 metode red teaming otomatis pada 33 LLM dan pertahanan dalam kerangka yang terstandar. [8]
- **Serangan Kotak Hitam:** TAP memakai LLM penyerang untuk menyempurnakan prompt secara iteratif hanya dengan akses kotak hitam ke model target. [10]
- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](/catatan/jailbreak/); baca juga [AI Security](/catatan/ai-security/) dan [Prompt Injection](/catatan/prompt-injection/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Jailbreak](/catatan/jailbreak/)
- **Terkait:** [AI Security](/catatan/ai-security/), [Prompt Injection](/catatan/prompt-injection/), [AI Alignment](/catatan/ai-alignment/)

---

## Sumber {#sumber}

- **[1]:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Mengusulkan pencarian akhiran adversarial otomatis berbasis greedy dan gradien yang dapat berpindah ke LLM kotak hitam publik.
- **[2]:** [Jailbreaking Leading Safety-Aligned LLMs with Simple Adaptive Attacks](https://arxiv.org/abs/2404.02151) — Menunjukkan pencarian acak pada akhiran untuk memaksimalkan logprob target menembus LLM terselaras terkini dengan tingkat keberhasilan 100%.
- **[3]:** [AutoDAN](https://arxiv.org/abs/2310.04451) — Menghasilkan prompt jailbreak yang siluman dan bermakna secara otomatis dengan algoritma genetika hierarkis.
- **[4]:** [AdvPrompter](https://arxiv.org/abs/2404.16873) — Melatih LLM lain untuk menghasilkan prompt adversarial yang mudah dibaca manusia dalam hitungan detik.
- **[5]:** [Detecting Language Model Attacks with Perplexity](https://arxiv.org/abs/2308.14132) — Menemukan kueri berakhiran adversarial memiliki perplexity sangat tinggi dan mendeteksinya dengan klasifikasi berbasis perplexity serta panjang token.
- **[6]:** [Baseline Defenses for Adversarial Attacks Against Aligned Language Models](https://arxiv.org/abs/2309.00614) — Mengevaluasi deteksi perplexity, parafrase, retokenisasi, dan pelatihan adversarial sebagai pertahanan dasar terhadap serangan pada LLM.
- **[7]:** [SmoothLLM](https://arxiv.org/abs/2310.03684) — Pertahanan pengacakan karakter pada beberapa salinan prompt untuk melumpuhkan serangan jailbreak berbasis akhiran adversarial.
- **[8]:** [HarmBench](https://arxiv.org/abs/2402.04249) — Kerangka evaluasi standar untuk red teaming otomatis dan penolakan yang tangguh, disertai metode pelatihan adversarial yang efisien.
- **[9]:** [Jagged Robustness](https://arxiv.org/abs/2611.27424) — Audit ketidakmerataan transfer keamanan dan ketahanan LLM di bawah kompresi kuantisasi parameter.
- **[10]:** [Tree of Attacks: Jailbreaking Black-Box LLMs Automatically](https://arxiv.org/abs/2312.02119) — Metode otomatis yang memakai LLM penyerang untuk menyempurnakan dan memangkas prompt serangan terhadap LLM kotak hitam.
- **[11]:** [LLM Attacks](https://llm-attacks.org/) — Halaman proyek resmi penelitian serangan adversarial universal pada LLM dari tim Carnegie Mellon dan mitra.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
