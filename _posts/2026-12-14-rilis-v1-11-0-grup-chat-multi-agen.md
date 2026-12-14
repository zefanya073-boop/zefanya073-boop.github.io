---
layout: post
title: "💬 Rilis v1.11.0: Grup Chat Terverifikasi & Kenyamanan Sesi Multi-Agen"
date: 2026-12-14 10:35:00 +0700
---

**[Decentralized Shared-Workspace Multi-Agent Harness](https://github.com/zefanya073-boop/multi-agent-harness-showcase)** kini mencapai **v1.11.0** — berfokus pada koordinasi harian yang lebih nyaman antara operator dan beberapa agen AI di satu workspace lokal, tetap *zero-broker* dengan inti *stdlib-only* (tanda tangan Ed25519 memakai paket opsional *cryptography*).

## Sorotan Fitur v1.11.0

- **Grup Chat Operator + Agen (`chat post|read|watch|who`)**: ruang komunikasi *append-only* berbasis berkas lokal lengkap dengan status kehadiran *online* dan rotasi arsip otomatis setelah 1.000 pesan agar tetap ringan.
- **Tanda Tangan Ed25519 Operator**: perintah operator di grup chat diverifikasi secara kriptografis (`✓` / `⚠`) untuk mencegah pemalsuan perintah antar-agen.
- **Layar TUI Interaktif (`chat-tui.py` & `operator-tui.sh`)**: tampilan terminal *curses* bergelembung warna dengan dukungan gulir mouse/keyboard, *viewport* stabil saat pesan baru masuk, serta menu cepat operator.
- **Awal Sesi Lebih Ringkas & Hemat Token (`session-check` & `status --brief`)**: satu perintah merangkum status kontrol, *handoff* tertunda, memori terverifikasi, dan kesehatan workspace.
- **Pencegahan Kehilangan Folder (`doctor`) & Kontrol Handoff A2A**: `doctor` kini memperingatkan folder *root* di luar git yang belum punya repositori sendiri, sementara A2A mendukung `handoff cancel` dan `handoff watch --sent-since`.

## Mengapa Penting untuk Alur Kerja Multi-Agen

Dengan kombinasi **aturan kerja bersama**, **grup chat terverifikasi**, dan **pembagian tugas + review silang**, operator dapat mengarahkan beberapa agen AI dari satu layar terminal secara transparan, hemat kuota, dan tetap memegang kendali penuh atas setiap *commit* dan *push*.

## Referensi

Lihat gambaran arsitektur dan dokumentasi publiknya di GitHub:
[https://github.com/zefanya073-boop/multi-agent-harness-showcase](https://github.com/zefanya073-boop/multi-agent-harness-showcase).
