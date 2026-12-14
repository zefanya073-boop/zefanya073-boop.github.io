---
layout: note
title: "OpenCode"
permalink: /catatan/opencode/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [Coding Agent](/catatan/coding-agent/) sumber terbuka berlisensi MIT yang berjalan di terminal, desktop, dan web, serta agnostik penyedia model. OpenCode terhubung ke lebih dari 200 penyedia [Large Language Model](/catatan/large-language-model/) dan mendukung [Model Context Protocol](/catatan/model-context-protocol/).

---

## Poin Utama {#poin-utama}

- **Agnostik Model:** Terhubung ke lebih dari 200 penyedia LLM lewat Models.dev, termasuk model lokal. [1][2]
- **Antarmuka:** Tersedia sebagai CLI, aplikasi desktop, dan web; penyedia dihubungkan di TUI dengan `/connect`. [3]
- **Pemilihan Model:** Setelah `/connect`, model dipilih lewat `/models`. [2]
- **Konfigurasi:** Pengaturan disimpan di `opencode.json` atau `opencode.jsonc`, berlapis dari direktori global, proyek, dan sistem. [4]

| Fitur | Isi | Sumber |
|---|---|---|
| **MCP** | Server lokal stdio dan remote Streamable HTTP | [5] |
| **Izin** | Aturan allow, deny, atau ask per aksi dan sumber daya | [6] |
| **Repositori** | Kode sumber berlisensi MIT di GitHub | [7] |
| **Riset Keamanan** | Dipakai sebagai agen penyerang dalam studi Nevan | [8] |

> **⚠️ Batasan / Risiko**
>
> Tanpa aturan izin yang ketat, agen dapat menjalankan aksi berisiko; default untuk aksi tanpa aturan adalah `ask`, tetapi kebijakan dasar bawaan juga berlaku [6]. Lihat [Agent Sandboxing](/catatan/agent-sandboxing/).

---

## Contoh / Penerapan {#contoh-penerapan}

- **Uji Banyak Model:** Dikombinasikan dengan katalog [OpenRouter](/catatan/openrouter/) untuk mengakses ratusan model. [8][9]
- **Di Wiki Ini:** Dirujuk oleh [Nevan](/catatan/nevan/); pelengkap praktis bagi [Agent Harness](/catatan/agent-harness/) dan [OpenRouter](/catatan/openrouter/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Coding Agent](/catatan/coding-agent/)
- **Terkait:** [OpenRouter](/catatan/openrouter/), [Agent Harness](/catatan/agent-harness/), [Model Context Protocol](/catatan/model-context-protocol/)

---

## Sumber {#sumber}

- **[1]:** [OpenCode](https://opencode.ai/) — Coding agent sumber terbuka untuk lebih dari 200 penyedia LLM, berlisensi MIT.
- **[2]:** [Providers (OpenCode Docs)](https://opencode.ai/docs/providers/) — Katalog penyedia dari models.dev serta perintah `/connect` dan `/models`.
- **[3]:** [OpenCode Documentation](https://opencode.ai/docs/) — Pengantar antarmuka CLI, desktop, dan web.
- **[4]:** [Config (OpenCode Docs)](https://opencode.ai/docs/config/) — Konfigurasi `opencode.json(c)` berlapis global, proyek, dan sistem.
- **[5]:** [MCP servers (OpenCode Docs)](https://opencode.ai/docs/mcp-servers/) — Dukungan server MCP lokal dan remote.
- **[6]:** [Permissions (OpenCode Docs)](https://opencode.ai/docs/permissions/) — Aturan izin allow, deny, dan ask.
- **[7]:** [anomalyco/opencode (GitHub)](https://github.com/anomalyco/opencode) — Repositori kode sumber resmi OpenCode.
- **[8]:** [Nevan](https://arxiv.org/abs/2611.21956) — Studi Capture-the-Flag yang memakai OpenCode bertenaga DeepSeek V4.1 Flash sebagai penyerang.
- **[9]:** [OpenRouter Models](https://openrouter.ai/models) — Katalog ratusan model dengan harga dan panjang konteks.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
