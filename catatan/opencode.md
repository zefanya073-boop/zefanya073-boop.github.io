---
layout: note
title: "OpenCode"
permalink: /catatan/opencode/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [Coding Agent](/catatan/coding-agent/) sumber terbuka lintas antarmuka (terminal, desktop, dan ekstensi IDE) yang agnostik penyedia dan mendukung berbagai [Large Language Model](/catatan/large-language-model/). Sering dipasangkan dengan [OpenRouter](/catatan/openrouter/) untuk akses banyak model melalui satu kunci API.

---

## Poin Utama {#poin-utama}

- **Agnostik Model:** Mendukung model dari berbagai penyedia termasuk Claude, GPT, Gemini, dan ratusan model lewat integrasi bawaan [OpenRouter](/catatan/openrouter/).
- **Konfigurasi Fleksibel:** Pengaturan penyedia, perutean, dan fallback dapat ditetapkan pada berkas proyek `opencode.json` tanpa terkunci pada satu vendor.
- **Ekosistem Terbuka:** Kode sumber tersedia secara terbuka di GitHub dengan dokumentasi resmi untuk integrasi alat, [Model Context Protocol](/catatan/model-context-protocol/), dan alur kerja pengembang.
- **Penggunaan Riset:** Dipakai sebagai agen penyerang otomatis dalam studi audit kebocoran rahasia [Nevan](/catatan/nevan/).

> **⚠️ Batasan / Risiko**
>
> Kebebasan menghubungkan banyak penyedia dan alat lokal memperluas permukaan serangan jika tidak diimbangi [Agent Sandboxing](/catatan/agent-sandboxing/) dan pembatasan [Boundary Contracts](/catatan/boundary-contracts/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Alur Coding Harian:** Pengembang menjalankan `opencode` di terminal proyek lalu memilih penyedia lewat `/connect` dan daftar model lewat `/models`.
- **Di Wiki Ini:** Dirujuk oleh [Nevan](/catatan/nevan/); pelengkap praktis bagi [Agent Harness](/catatan/agent-harness/) dan [OpenRouter](/catatan/openrouter/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Coding Agent](/catatan/coding-agent/)
- **Terkait:** [OpenRouter](/catatan/openrouter/), [Agent Harness](/catatan/agent-harness/), [Model Context Protocol](/catatan/model-context-protocol/)

---

## Sumber {#sumber}

- **Situs Resmi:** [OpenCode](https://opencode.ai/) — Situs resmi OpenCode, coding agent sumber terbuka yang terhubung dengan model dari lebih dari 200 penyedia.
- **Dokumentasi:** [OpenCode Documentation](https://opencode.ai/docs/) — Panduan instalasi OpenCode sebagai CLI, aplikasi desktop, web, atau Docker serta konfigurasi penyedia modelnya.
- **Repositori:** [anomalyco/opencode (GitHub)](https://github.com/anomalyco/opencode) — Repositori kode sumber resmi proyek coding agent terbuka OpenCode di GitHub.
- **Makalah:** [Nevan](https://arxiv.org/abs/2611.21956) — Studi Capture-the-Flag yang memakai OpenCode sebagai agen penyerang untuk menguji kebocoran rahasia system prompt pada 363 model OpenRouter.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
