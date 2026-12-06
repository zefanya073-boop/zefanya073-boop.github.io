---
layout: post
title: "🤝 Decentralized Shared-Workspace Multi-Agent Harness"
date: 2026-12-06 15:38:00 +0700
---

**[Decentralized Shared-Workspace Multi-Agent Harness](https://github.com/zefanya073-boop/multi-agent-harness-showcase)** adalah kerangka kerja koordinasi multi-agen AI otonom berbasis *shared filesystem* lokal — tanpa broker eksternal, dan 100% menggunakan pustaka standar Python (Python 3.11+, 0 dependensi).

## Masalah yang Diselesaikan

Ketika dua atau lebih agen AI (misalnya Claude Code, Gemini, atau agen otonom lain) bekerja di **satu folder proyek yang sama**, mereka bisa saling menimpa file, mengerjakan tugas yang sama dua kali, atau meninggalkan pekerjaan setengah jadi.

Harness ini memberi agen **aturan main bersama** — klaim file, antrean tugas, penulisan aman, dan komunikasi antar-agen — cukup lewat file di disk, tanpa memerlukan server, database, atau *message broker*.

## Prinsip Kerja Utama

- **Antrean Tugas Bersama**: setiap agen mengambil tugas tanpa tumpang tindih.
- **Klaim File & Penulisan Aman**: mencegah konflik saat beberapa agen menyunting workspace yang sama.
- **Kontrol Operator & Serah-Terima**: operator dapat mem-pause atau memberi arahan, dan agen dapat melakukan serah-terima tugas secara terstruktur.

## Repository

Lihat detail arsitektur dan dokumentasi lengkapnya di GitHub:
[https://github.com/zefanya073-boop/multi-agent-harness-showcase](https://github.com/zefanya073-boop/multi-agent-harness-showcase).
