---
layout: note
title: "Adversarial Suffix"
permalink: /catatan/adversarial-suffix/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Akhiran yang ditempelkan pada kueri untuk memaksimalkan peluang [Large Language Model](/catatan/large-language-model/) memberi respons afirmatif alih-alih menolak. Terkait dengan [Jailbreak](/catatan/jailbreak/).

---

## Poin Utama {#poin-utama}

- **Otomatis:** Akhiran dibuat otomatis, bukan rekayasa manual seperti kebanyakan [Jailbreak](/catatan/jailbreak/) sebelumnya.
- **Kuantisasi:** Ada akhiran yang tidak berbahaya bagi model penuh tetapi menembus model terkuantisasi.
- **Kaitan:** Lihat [AI Security](/catatan/ai-security/).
- **Pertahanan:** SmoothLLM mengacak karakter pada beberapa salinan prompt lalu menggabungkan hasilnya, karena akhiran adversarial rapuh terhadap perubahan kecil.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](/catatan/jailbreak/); baca juga [AI Security](/catatan/ai-security/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Jailbreak](/catatan/jailbreak/)
- **Terkait:** [AI Security](/catatan/ai-security/), [Prompt Injection](/catatan/prompt-injection/)

---

## Sumber {#sumber}

- **Makalah:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Usulan metode optimasi otomatis akhiran adversarial yang dapat menembus dan berpindah lintas LLM terselaras.
- **Makalah:** [Jagged Robustness](https://arxiv.org/abs/2611.27424) — Audit ketidakmerataan transfer keamanan dan ketahanan LLM di bawah kompresi kuantisasi parameter.
- **Pertahanan:** [SmoothLLM](https://arxiv.org/abs/2310.03684) — Pertahanan pengacakan karakter pada beberapa salinan prompt untuk melumpuhkan serangan jailbreak berbasis akhiran adversarial.
- **Situs Proyek:** [LLM Attacks](https://llm-attacks.org/) — Halaman proyek resmi penelitian serangan adversarial universal pada LLM dari tim Carnegie Mellon dan mitra.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
