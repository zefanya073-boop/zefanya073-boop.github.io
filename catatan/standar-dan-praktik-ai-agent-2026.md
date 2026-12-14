---
layout: note
title: "Standar dan Praktik AI Agent 2026"
permalink: /catatan/standar-dan-praktik-ai-agent-2026/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Rangkuman standar, SDK, dan panduan resmi untuk membangun [AI Agent](/catatan/ai-agent/), mencakup arsitektur, memori, alat, dan evaluasi. Catatan ini melengkapi [Perkembangan AI Agent November 2026](/catatan/perkembangan-ai-agent-november-2026/) yang berbasis makalah.

---

## Poin Utama {#poin-utama}

- **Arsitektur:** Anthropic membedakan workflow (jalur kode yang ditetapkan) dari agen (LLM mengarahkan proses dan alatnya sendiri), serta menyarankan solusi sesederhana mungkin. [1]
- **SDK:** OpenAI Agents SDK memiliki primitif agen, agen sebagai alat atau handoff, dan guardrail, ditambah tracing bawaan. [2]
- **Agen Jangka Panjang:** [Context Compaction](/catatan/context-compaction/) saja tidak cukup; solusi Anthropic memakai agen penyiap lingkungan dan [Coding Agent](/catatan/coding-agent/) yang maju bertahap serta meninggalkan artefak jelas. [3]
- **Memori:** Memory tool Claude menyimpan berkas persisten antarsesi yang dibaca saat diperlukan; operasinya dijalankan aplikasi di sisi klien. [4]
- **Alat:** MCP adalah protokol terbuka berbasis JSON-RPC 2.0 untuk [Tool Calling](/catatan/tool-calling/); versi 2026-07-28 membawa inti stateless dan penguatan otorisasi. [5][6]
- **Antaragen:** [A2A](/catatan/agent-to-agent-protocol/) menghubungkan agen dengan agen lain tanpa membagikan memori atau alat internal, sedangkan MCP menghubungkan agen dengan alat dan data. [7]
- **Evaluasi:** Tiap tugas diuji dalam beberapa percobaan karena keluaran bervariasi, lalu dinilai grader berdasarkan transkrip dan hasil akhir lingkungan. [8]

> **⚠️ Batasan / Risiko**
>
> Kesalahan agen dapat merambat dan menumpuk antargiliran, dan [Benchmark](/catatan/benchmark/) statis dapat salah menilai solusi kreatif. [8]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Kegagalan Agen:** Tanpa [Agent Harness](/catatan/agent-harness/) yang tepat, agen cenderung mengerjakan terlalu banyak sekaligus atau menyatakan tugas selesai terlalu dini. [3]
- **Standar Pemerintah:** NIST menjalankan prakarsa standar agen untuk interoperabilitas dan [keamanan](/catatan/ai-security/). [9]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Agent Harness](/catatan/agent-harness/), [Agent-to-Agent Protocol](/catatan/agent-to-agent-protocol/), [Agentic Memory](/catatan/agentic-memory/), [Tool Calling](/catatan/tool-calling/)

---

## Sumber {#sumber}

- **[1]:** [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents) — Panduan rekayasa Anthropic tentang pola arsitektur workflow versus agen otonom yang sederhana dan andal.
- **[2]:** [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) — Dokumentasi resmi OpenAI Agents SDK yang menyediakan primitif agen, handoff, guardrail, dan tracing bawaan.
- **[3]:** [Effective harnesses for long-running agents (Anthropic)](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — Pola harness agen penyiap dan agen pengkodean inkremental untuk menjaga kemajuan tugas lintas jendela konteks.
- **[4]:** [Memory tool (Claude Platform Docs)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) — Dokumentasi alat memori persisten Claude berbasis berkas sisi klien untuk menyimpan dan mengambil informasi antarsesi.
- **[5]:** [MCP Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) — Spesifikasi terbuka Model Context Protocol versi 2026-07-28 yang menetapkan arsitektur inti stateless berbasis JSON-RPC 2.0.
- **[6]:** [Model Context Protocol Blog](https://blog.modelcontextprotocol.io/) — Blog resmi proyek Model Context Protocol yang memuat pembaruan spesifikasi, otorisasi, dan ekosistem MCP.
- **[7]:** [A2A Protocol](https://a2a-protocol.org/latest/) — Dokumentasi resmi protokol terbuka Agent2Agent untuk komunikasi dan kolaborasi aman antaragen AI tanpa berbagi memori internal.
- **[8]:** [Demystifying evals for AI agents (Anthropic)](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — Panduan merancang evaluasi agen AI dengan banyak percobaan dan grader berbasis transkrip serta status lingkungan.
- **[9]:** [Agent Standards Initiative (NIST)](https://www.nist.gov/super-intelligence/si-agent-standards-initiative) — Prakarsa standar agen dari NIST untuk mendorong interoperabilitas dan keamanan sistem agen AI.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
