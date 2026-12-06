---
layout: note
title: "Boundary Contracts"
permalink: /catatan/boundary-contracts/
---
*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Abstraksi yang terbaca mesin untuk menetapkan peran artefak sebelum [Coding Agent](/catatan/coding-agent/) mengubah repositori. Terkait dengan [Specification Satisficing](/catatan/specification-satisficing/).

---

## Poin Utama {#poin-utama}

- **Definisi:** Deskripsi batas kerja per tugas pemeliharaan yang menyatakan bagaimana artefak repositori boleh terlibat, tanpa menetapkan cara implementasi.
- **Peran:** Artefak ditandai editable, inspect-only, required, atau protected, misalnya lewat daftar must-edit dan must-not-edit.
- **Hasil:** Tambalan yang diterima secara ketat naik dari 9 menjadi 18 dari 40 tugas pada studi pilot.
- **Kontrak Delegasi:** Pada 64 run, kontrak serupa menghasilkan nol pelanggaran cakupan, tetapi lebih mengubah persepsi peninjau daripada kebenaran patch.
- **Wewenang Sisa:** PORTICO mengusulkan pencabutan kapabilitas agen begitu langkah tugas yang membenarkannya selesai.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Pemeliharaan:** Tes regresi dapat ditandai required walau tidak disebut permintaan, sedangkan controller API cukup inspect-only.
- **Di Wiki Ini:** Dirujuk oleh [Riset AI Terbaru arXiv Oktober-November 2026](/catatan/riset-ai-terbaru-arxiv-oktober-november-2026/); baca juga [Specification Satisficing](/catatan/specification-satisficing/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Coding Agent](/catatan/coding-agent/)
- **Terkait:** [Specification Satisficing](/catatan/specification-satisficing/), [Human Oversight](/catatan/human-oversight/), [Agent Sandboxing](/catatan/agent-sandboxing/)

---

## Sumber {#sumber}

- **Makalah:** [Toward Bounding Coding-Agent Autonomy](https://arxiv.org/abs/2611.01265) — Studi pilot kontrak batas yang menetapkan peran artefak repositori untuk membatasi wewenang coding agent.
- **Makalah:** [Software Delegation Contracts](https://arxiv.org/abs/2606.17099) — Mengukur kemudahan tinjau pekerjaan coding agent yang didelegasikan melalui kontrak delegasi perangkat lunak.
- **Makalah:** [Lingering Authority: Revocable Capabilities for Coding Agents](https://arxiv.org/abs/2606.22504) — PORTICO, monitor referensi yang mencabut kapabilitas sementara coding agent setelah subtujuan selesai.
- **Konteks:** [AI-assisted software development (Wikipedia)](https://en.wikipedia.org/wiki/AI-assisted_software_development) — Ensiklopedia tentang penggunaan LLM dan agen AI untuk menulis, men-debug, menguji, dan mendokumentasikan perangkat lunak.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
