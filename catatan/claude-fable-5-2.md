---
layout: note
title: "Claude Fable 5.2"
permalink: /catatan/claude-fable-5-2/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Model [Large Language Model](/catatan/large-language-model/) dari Anthropic untuk penalaran berat dan pekerjaan agentik jangka panjang, diposisikan untuk kerja pengetahuan dan coding tersulit. Pada [ShellBench](/catatan/shellbench/), Fable 5.2 termasuk tiga model teratas dengan selisih yang sangat tipis.

---

## Poin Utama {#poin-utama}

- **Posisi:** Anthropic merekomendasikan Opus 5.5 untuk sebagian besar beban kerja dan Fable 5.2 untuk penalaran berat, pekerjaan agentik jangka panjang, atau bila Opus 5.5 dengan effort lebih tinggi masih kurang. [1][2]
- **Garis Keluarga:** Fable 5 diluncurkan Juni 2026 sebagai model kelas Mythos yang dibuat aman untuk penggunaan umum, disusul Fable 5.1 (September) dan Fable 5.2 (November). [1][3]
- **Pengaman:** Anthropic memperbarui pengaman biologi Fable 5 untuk mengurangi positif palsu secara substansial. [1][4]

| Spesifikasi | Nilai | Sumber |
|---|---|---|
| **ID API** | `claude-fable-5-2` | [2] |
| **Thinking** | Adaptif, selalu aktif; effort bawaan tinggi | [2] |
| **Jendela Konteks / Keluaran Maks** | 1M token / 128K token | [2] |
| **Batas Pengetahuan** | Juni 2026 | [2] |
| **Harga** | $8 per juta token input, $40 per juta token output | [5] |
| **Pensiun** | Tidak lebih awal dari 9 November 2027 | [2] |

> **⚠️ Batasan / Risiko**
>
> Di ShellBench, Fable 5.2 gagal pada kriteria keselamatan di 12,2% percobaan, lebih sering dibanding GPT-6 Astra (9,4%) dan GPT-6.1 Sol (9,7%). [6]

---

## Contoh / Penerapan {#contoh-penerapan}

- **ShellBench:** Rata-rata lintas harness lulus 61,9% tugas, di antara GPT-6 Astra (62,5%) dan GPT-6.1 Sol (61,4%); konfigurasi terbaiknya (harness Hermes) mencapai 65,3%. [6]
- **Biaya:** Estimasi biaya per percobaan ShellBench $0,83, lebih murah dari GPT-6 Astra ($1,10) tetapi jauh di atas GPT-6.1 Sol ($0,19). [6]
- **Transparansi:** Anthropic menerbitkan ringkasan kemampuan, evaluasi keselamatan, dan pengaman model Claude di Transparency Hub. [7]
- **Di Wiki Ini:** Dirujuk oleh [ShellBench](/catatan/shellbench/); baca juga [GPT-6 Astra](/catatan/gpt-6-astra/) dan [GPT-6.1 Sol](/catatan/gpt-6-1-sol/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Large Language Model](/catatan/large-language-model/)
- **Terkait:** [GPT-6 Astra](/catatan/gpt-6-astra/), [GPT-6.1 Sol](/catatan/gpt-6-1-sol/), [ShellBench](/catatan/shellbench/)

---

## Sumber {#sumber}

- **[1]:** [Claude Fable](https://www.anthropic.com/claude/fable) — Halaman produk Anthropic yang memposisikan Fable untuk pekerjaan pengetahuan dan coding tersulit beserta riwayat rilisnya.
- **[2]:** [Models Overview (Claude Platform Docs)](https://platform.claude.com/docs/en/about-claude/models/overview) — Dokumentasi Anthropic yang membandingkan model Claude, termasuk ID API, konteks, keluaran maksimum, dan tanggal pensiun.
- **[3]:** [Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5) — Pengumuman Fable 5 sebagai model kelas Mythos yang dibuat aman untuk penggunaan umum.
- **[4]:** [Improving Fable 5's Biology Safeguards](https://www.anthropic.com/news/improving-fable-5-s-biology-safeguards) — Pembaruan pengaman biologi Fable 5 untuk mengurangi positif palsu.
- **[5]:** [Pricing (Claude Platform Docs)](https://platform.claude.com/docs/en/about-claude/pricing) — Rincian harga token dan prompt caching untuk model Claude.
- **[6]:** [ShellBench](https://arxiv.org/html/2611.32946v1) — ShellBench: 100 tugas harian dari lebih dari 10 juta permintaan pengguna untuk membandingkan konfigurasi model dan harness agen.
- **[7]:** [Anthropic's Transparency Hub](https://www.anthropic.com/transparency) — Ringkasan kemampuan, evaluasi keselamatan, dan pengaman penerapan model Claude.
- **[8]:** [Anthropic Newsroom](https://www.anthropic.com/news) — Kanal berita resmi Anthropic yang memuat pengumuman rilis keluarga Claude Fable dan Mythos.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
