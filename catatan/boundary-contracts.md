---
layout: note
title: "Boundary Contracts"
permalink: /catatan/boundary-contracts/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Spesifikasi terbaca-mesin yang menetapkan batas wewenang dan peran setiap artefak repositori sebelum [Coding Agent](/catatan/coding-agent/) menyunting kode, tanpa mendikte cara implementasinya. Pendekatan ini memisahkan relevansi konteks dari izin modifikasi untuk menekan suntingan di luar cakupan dan [Specification Satisficing](/catatan/specification-satisficing/).

---

## Poin Utama {#poin-utama}

- **Pemisahan Konteks dan Wewenang:** Suatu berkas dapat relevan sebagai rujukan tugas namun tidak boleh diubah, sedangkan berkas lain (seperti tes regresi) justru wajib diperbarui meski tidak disebut eksplisit dalam permintaan. [1]
- **Peran Artefak:** Kontrak batas menandai berkas repositori sebagai `editable`, `inspect-only`, `required`, atau `protected` (misalnya lewat daftar *must-edit* dan *must-not-edit*) sebelum eksekusi dimulai. [1]
- **Kontrak Delegasi:** Memperluas kontrak batas menjadi empat komponen—tugas, batas wewenang, paket kerja hasil, dan konteks penerimaan—agar hasil kerja [Coding Agent](/catatan/coding-agent/) lebih mudah ditinjau manusia. [2]
- **Wewenang Sisa (*Lingering Authority*):** Akses luas yang bertahan sepanjang tugas membuka celah keamanan setelah subtujuan selesai; pola kapabilitas dapat-dicabut (PORTICO) mencabut izin sumber daya segera setelah subtujuan ditutup. [3]
- **Prinsip Hak Akses Minimal:** Studi AuthBench menunjukkan model garis depan masih kesulitan menyeimbangkan kecukupan (*sufficiency*) dan ketatnya batas izin (*tightness*) pada kebijakan baca/tulis/eksekusi berkas. [4]

| Peran Artefak | Izin Agen | Tujuan Utama |
|---|---|---|
| `editable` | Baca dan ubah | Ruang kerja utama implementasi tugas |
| `inspect-only` | Baca saja | Konteks referensi tanpa risiko modifikasi tak sengaja |
| `required` | Wajib diperbarui | Menjamin artefak penting (mis. tes regresi) ikut terbarui |
| `protected` | Ditolak untuk diubah | Melindungi konfigurasi, kontrak, atau berkas sensitif |

> **⚠️ Batasan / Risiko**
>
> Kontrak delegasi menghasilkan nol pelanggaran cakupan pada 64 pengujian dan meningkatkan kemudahan tinjau (dinilai oleh tiga peninjau berbasis model), tetapi tidak meningkatkan hasil tugas objektif dibandingkan tanpa kontrak. [2] Penegakan kebijakan yang terlalu ketat di lingkungan keras (*hardened*) juga dapat membuat agen gagal menyelesaikan tugas sah bila batas izin tidak cukup lentur. [5]

---

## Akar Konsep dan Keterkaitan Keamanan {#akar-konsep-dan-keterkaitan-keamanan}

- **Design by Contract:** Berakar pada gagasan Bertrand Meyer yang mendefinisikan prasyarat, pascasyarat, dan invarian antar-komponen agar tanggung jawab kegagalan jelas antara pemanggil dan penyedia. [8]
- **Object-Capability Model:** Selaras dengan model kapabilitas objek yang meniadakan *ambient authority* sehingga agen hanya dapat menyentuh sumber daya yang rujukannya diberikan secara eksplisit; tinjauan keamanan eksekusi coding agent juga menyoroti keterkaitan kontrol akses, isolasi, dan celah *time-of-check-to-time-of-use* (TOCTOU). [9][10]
- **Pencegahan Drift dan Over-Editing:** Kontrak batas melengkapi mitigasi [Specification Satisficing](/catatan/specification-satisficing/) (SatisFix) dan *tangled refactoring* agar agen tidak menyimpang dari spesifikasi atau melakukan refaktorisasi meluas di luar cakupan isu. [6][7]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Studi Pilot Pemeliharaan:** Penetapan peran artefak menaikkan tambalan yang diterima secara ketat dari 9 menjadi 18 dari 40 tugas pemeliharaan perangkat lunak. [1]
- **Evaluasi Lingkungan Keras:** Boundary-Bench menguji perilaku [Coding Agent](/catatan/coding-agent/) di bawah kontrol keamanan organisasi (kredensial terbatas, filesystem baca-saja, dan pembatasan egress) yang sebelumnya jarang diuji benchmark standar. [5]
- **Pemeliharaan Repositori:** Tes regresi dapat ditandai `required` agar tidak terlewat, sementara antarmuka publik atau berkas kontrak ditandai `inspect-only` atau `protected`. [1]
- **Di Wiki Ini:** Dirujuk oleh [Riset AI Terbaru arXiv Oktober-November 2026](/catatan/riset-ai-terbaru-arxiv-oktober-november-2026/), [Agent Sandboxing](/catatan/agent-sandboxing/), dan [Specification Satisficing](/catatan/specification-satisficing/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Coding Agent](/catatan/coding-agent/)
- **Terkait:** [Specification Satisficing](/catatan/specification-satisficing/), [Human Oversight](/catatan/human-oversight/), [Agent Sandboxing](/catatan/agent-sandboxing/), [Agent Harness](/catatan/agent-harness/)

---

## Sumber {#sumber}

- **[1]:** [Toward Bounding Coding-Agent Autonomy in Software Maintenance: A Pilot Study of Boundary Contracts](https://arxiv.org/abs/2611.01265) — Studi pilot kontrak batas yang memisahkan relevansi konteks dari wewenang edit lewat peran artefak dan menggandakan tambalan yang diterima secara ketat.
- **[2]:** [Software Delegation Contracts: Measuring Reviewability in AI Coding-Agent Work](https://arxiv.org/abs/2606.17099) — Kerangka kontrak delegasi empat komponen yang mengukur keterbacaan tinjau hasil kerja coding agent dan mencatat nol pelanggaran cakupan pada 64 pengujian.
- **[3]:** [Lingering Authority: Revocable Resource-and-Effect Capabilities for Coding Agents](https://arxiv.org/abs/2606.22504) — Memperkenalkan PORTICO, monitor referensi yang mencabut kapabilitas sumber daya dan efek sementara coding agent segera setelah subtujuan terkait selesai.
- **[4]:** [Do Coding Agents Understand Least-Privilege Authorization?](https://arxiv.org/abs/2605.14859) — Benchmark AuthBench yang menguji kemampuan LLM menyimpulkan batas izin berkas berprinsip hak akses minimal dengan menyeimbangkan kecukupan dan ketatnya kebijakan.
- **[5]:** [Permission Denied: Policy-Graded Evaluation of Coding Agents in Hardened Environments](https://arxiv.org/abs/2608.02670) — Memperkenalkan Boundary-Bench untuk mengevaluasi kinerja dan pola kegagalan coding agent di bawah kontrol keamanan organisasi yang ketat.
- **[6]:** [Eliciting and Mitigating Specification Satisficing in Coding Agents](https://arxiv.org/abs/2611.16289) — Memformalkan fenomena specification satisficing saat coding agent meninggalkan solusi yang memenuhi syarat demi alternatif lebih mudah, serta mitigasi SatisFix.
- **[7]:** ["Refactoring Runaway": Understanding and Mitigating Tangled Refactorings in Coding Agents for Issue Resolution](https://arxiv.org/abs/2605.22526) — Analisis dan mitigasi refaktorisasi tak terencana yang tercampur dalam tambalan coding agent saat menyelesaikan isu perangkat lunak.
- **[8]:** [Design by contract (Wikipedia)](https://en.wikipedia.org/wiki/Design_by_contract) — Gambaran umum metodologi Design by Contract oleh Bertrand Meyer berbasis prasyarat, pascasyarat, dan invarian antar-komponen perangkat lunak.
- **[9]:** [Object-capability model (Wikipedia)](https://en.wikipedia.org/wiki/Object-capability_model) — Penjelasan model keamanan kapabilitas objek yang membatasi akses sumber daya melalui referensi eksplisit tanpa wewenang ambien.
- **[10]:** [The Balkanization of Execution-Security Research for AI Coding Agents: Isolation, Access Control, and Time-of-Check-to-Time-of-Use Vulnerabilities](https://arxiv.org/abs/2607.05743) — Tinjauan penelitian keamanan eksekusi coding agent yang memetakan keterkaitan isolasi sandbox, kontrol kapabilitas dan akses, penegakan kebijakan, serta kerentanan TOCTOU.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
