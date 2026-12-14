---
layout: note
title: "OpenRouter"
permalink: /catatan/openrouter/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Gerbang API terpadu dan katalog ratusan [Large Language Model](/catatan/large-language-model/) dari beragam penyedia melalui satu titik akhir. OpenRouter menyediakan perutean penyedia, fallback, router otomatis, dan kontrol privasi data.

---

## Poin Utama {#poin-utama}

- **Akses Terpadu:** Satu titik akhir API untuk mengakses ratusan model, dapat dipanggil lewat SDK OpenRouter maupun SDK OpenAI. [1]
- **Katalog:** Lebih dari 700 model, termasuk sekitar 470 model berkeluaran teks, lengkap dengan harga dan panjang konteks. [2]
- **Perutean Penyedia:** Objek `provider` mengatur urutan, fallback, pengecualian, batas harga, dan kuantisasi; perutean default menimbang harga, throughput, latensi, dan keandalan. [3]
- **Router Otomatis:** `openrouter/auto` memilih model berdasarkan tingkat biaya dan daftar model yang diizinkan tanpa biaya tambahan. [4]

| Aspek | Ketentuan | Sumber |
|---|---|---|
| **Privasi** | Kontrol pengumpulan data, ZDR, dan perutean dalam wilayah EU/US | [5] |
| **Batas Model Gratis** | 20 permintaan per menit; 50 atau 1.000 per hari bergantung kredit | [6] |
| **Biaya** | Pembelian kartu dikenai biaya 5,5%; BYOK gratis hingga batas bulanan | [7] |

> **⚠️ Batasan / Risiko**
>
> Lapisan perantara menambah pihak yang menangani data, sehingga kebijakan pencatatan dan retensi penyedia hilir perlu diatur. [5]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Audit Massal:** Studi [Nevan](/catatan/nevan/) menguji 363 model teks dari katalog OpenRouter; bendera rahasia bocor dari 296 model. [8]
- **Di Wiki Ini:** Dirujuk oleh [Nevan](/catatan/nevan/) dan [OpenCode](/catatan/opencode/); terkait keamanan [System Prompt](/catatan/system-prompt/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Large Language Model](/catatan/large-language-model/)
- **Terkait:** [OpenCode](/catatan/opencode/), [System Prompt](/catatan/system-prompt/), [Inference](/catatan/inference/)

---

## Sumber {#sumber}

- **[1]:** [OpenRouter Quickstart](https://openrouter.ai/docs/quickstart) — Panduan memanggil ratusan model lewat satu titik akhir API.
- **[2]:** [OpenRouter Models](https://openrouter.ai/models) — Katalog model dengan harga, panjang konteks, dan benchmark.
- **[3]:** [Provider Routing (OpenRouter)](https://openrouter.ai/docs/features/provider-routing) — Pengaturan urutan, fallback, dan pemilihan penyedia.
- **[4]:** [Auto Router (OpenRouter)](https://openrouter.ai/docs/features/model-routing) — Pemilihan model otomatis berdasarkan tingkat biaya.
- **[5]:** [Provider Logging (OpenRouter)](https://openrouter.ai/docs/features/privacy-and-logging) — Kontrol kebijakan pelatihan, retensi, dan ZDR.
- **[6]:** [Limits (OpenRouter)](https://openrouter.ai/docs/api-reference/limits) — Batas laju model gratis dan pemanggilan manajemen kunci.
- **[7]:** [OpenRouter FAQ](https://openrouter.ai/docs/faq) — Biaya pembelian kredit, BYOK, dan kebijakan pengembalian dana.
- **[8]:** [Nevan](https://arxiv.org/abs/2611.21956) — Audit 363 model OpenRouter yang menjaga bendera rahasia di system prompt.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
