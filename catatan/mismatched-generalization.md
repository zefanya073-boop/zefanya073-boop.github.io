---
layout: note
title: "Mismatched Generalization"
permalink: /catatan/mismatched-generalization/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kegagalan pelatihan keamanan menjangkau domain yang sudah dikuasai kemampuan model. Terkait dengan [Jailbreak](/catatan/jailbreak/) dan [AI Safety](/catatan/ai-safety/).

---

## Poin Utama {#poin-utama}

- **Pasangan:** Satu dari dua hipotesis penyebab [Jailbreak](/catatan/jailbreak/), bersama tujuan yang bersaing.
- **Temuan:** Kerentanan bertahan meskipun model telah dilatih keamanannya.
- **Kaitan:** Lihat [AI Safety](/catatan/ai-safety/).
- **Bahasa Langka:** Menerjemahkan prompt berbahaya ke bahasa bersumber daya rendah dapat menembus pengaman GPT-4, karena pelatihan keamanan tidak menjangkau bahasa tersebut.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](/catatan/jailbreak/); baca juga [AI Safety](/catatan/ai-safety/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Jailbreak](/catatan/jailbreak/)
- **Terkait:** [AI Safety](/catatan/ai-safety/), [Out-Of-Distribution](/catatan/out-of-distribution/)

---

## Sumber {#sumber}

- **Makalah:** [Jailbroken](https://arxiv.org/abs/2307.02483) — Menjelaskan keberhasilan jailbreak lewat dua mode kegagalan: tujuan yang bersaing dan generalisasi yang tidak sepadan.
- **Konteks:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Serangan akhiran adversarial otomatis yang universal dan dapat ditransfer untuk membobol model yang telah diselaraskan.
- **Makalah:** [Low-Resource Languages Jailbreak GPT-4](https://arxiv.org/abs/2310.02446) — Menunjukkan terjemahan prompt berbahaya ke bahasa bersumber daya rendah dapat membobol pengaman GPT-4.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
