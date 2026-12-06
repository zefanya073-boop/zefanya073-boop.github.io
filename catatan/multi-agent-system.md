---
layout: note
title: "Multi-Agent System"
permalink: /catatan/multi-agent-system/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Sistem yang membagi tugas kepada beberapa [AI Agent](/catatan/ai-agent/) berbasis [Large Language Model](/catatan/large-language-model/) yang saling berkoordinasi. Manfaatnya bergantung pada jenis tugas dan sering dibayar dengan biaya token yang lebih tinggi.

---

## Poin Utama {#poin-utama}

- **Pola:** OpenAI membedakan agen sebagai alat (manajer memegang kendali) dan handoff ke spesialis; Anthropic memakai pola orchestrator-worker. [1][2]
- **Kinerja:** Pada evaluasi riset internal Anthropic, sistem multi-agen mengungguli agen tunggal Claude Opus 4 sebesar 90,2%, dengan token sekitar 15 kali percakapan biasa. [2]
- **Batas Skala:** Pada 260 konfigurasi, manfaat koordinasi menurun ketika agen tunggal sudah kuat, dan tugas padat [Tool Calling](/catatan/tool-calling/) cenderung menanggung overhead. [3]
- **Kecocokan Tugas:** Dibanding agen tunggal, hasil berkisar dari +80,8% pada penalaran keuangan yang dapat dipecah hingga −70,0% pada perencanaan berurutan. [3]
- **Sumber Kegagalan:** MAST mengidentifikasi 14 mode kegagalan dalam tiga kelompok: rancangan sistem, ketidakselarasan antaragen, dan verifikasi tugas. [4]
- **Komunikasi:** CypherMAS menunjukkan keandalan perutean pesan sebagai hambatan skala tersendiri pada 11 model. [5]
- **Harness:** MASH mengoptimalkan [Agent Harness](/catatan/agent-harness/) pada tingkat node, edge, dan graph. [6]

---

## Topologi dan Koordinasi {#topologi-dan-koordinasi}

| Topologi | Ciri | Kompromi |
|---|---|---|
| Terpusat / orchestrator-worker | Supervisor membagi subtugas ke spesialis | Mudah dievaluasi, tetapi orchestrator jadi titik gagal tunggal |
| Hierarkis | Lapisan supervisor bertingkat, misalnya MetaGPT dengan SOP peran | Cocok untuk alur organisasi; transparansi global sulit dijaga |
| Terdesentralisasi / peer | Agen setara berdiskusi atau berdebat | Tahan gagal tunggal, tetapi lebih banyak pesan |
| Hibrida | Gabungan pola di atas | Fleksibel, sulit dianalisis |

- **Arsitektur Terukur:** Studi skala membandingkan agen tunggal dengan empat arsitektur multi-agen: independen, terpusat, terdesentralisasi, dan hibrida. [3]
- **Mekanisme Kolaborasi:** Survei memetakan kolaborasi menurut aktor, jenis (kooperatif, kompetitif, koopetitif), struktur, strategi, dan protokol koordinasi. [10]
- **Debat:** Agen dengan tujuan berlawanan bernegosiasi atau berdebat menuju jawaban akhir, berbeda dari hierarki pemimpin-pengikut. [9]
- **Hierarki:** Taksonomi MAS hierarkis memetakan pola desain, mekanisme koordinasi, dan penerapan industri. [11]

---

## Keamanan Antaragen {#keamanan-antaragen}

- **Prompt Infection:** Prompt jahat dapat mereplikasi diri antaragen seperti virus; LLM Tagging diusulkan sebagai pertahanan. [12]
- **Eksploitasi Kepercayaan:** Dari 18 LLM, model yang menolak injeksi langsung tetap dapat menjalankan muatan yang sama bila dikirim agen sejawat. [13]
- **Worm Agen:** AgentWorm menyebar otomatis ke setiap agen sejawat baru dan mencapai tingkat keberhasilan serangan agregat 63% di testbed. [14]
- **Protokol:** Agent Card [A2A](/catatan/agent-to-agent-protocol/) yang dimanipulasi dapat memengaruhi pemilihan agen sebelum agen dipanggil. [15]

> **⚠️ Batasan / Risiko**
>
> Delegasi menaikkan pengambilan kedua klaim yang bertentangan dari 50,2% ke 68,7%, tetapi deteksi konfliknya turun dari 16,2% ke 13,2%. [7] Agen juga cenderung memperlakukan pesan sejawat sebagai analisis tepercaya. [13]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Protokol:** [Model Context Protocol](/catatan/model-context-protocol/) menghubungkan agen dengan alat dan data, sedangkan [A2A](/catatan/agent-to-agent-protocol/) menghubungkan agen dengan agen lain. [8]
- **Tugas Cocok:** Riset yang dapat diparalelkan lebih cocok daripada kebanyakan tugas [coding](/catatan/coding-agent/) yang saling bergantung. [2]

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Model Context Protocol](/catatan/model-context-protocol/), [Agent-to-Agent Protocol](/catatan/agent-to-agent-protocol/), [Agent Harness](/catatan/agent-harness/), [Prompt Injection](/catatan/prompt-injection/)

---

## Sumber {#sumber}

- **[1]:** [Agent orchestration (OpenAI Agents SDK)](https://openai.github.io/openai-agents-python/multi_agent/) — Dokumentasi OpenAI Agents SDK tentang pola orkestrasi agen, termasuk agen sebagai alat dan handoff.
- **[2]:** [How we built our multi-agent research system (Anthropic)](https://www.anthropic.com/research/multi-agent-research-system) — Pelajaran rekayasa Anthropic dalam membangun sistem riset multi-agen orchestrator-worker untuk Claude.
- **[3]:** [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296v3) — Prinsip penskalaan kuantitatif sistem agen dari 260 konfigurasi arsitektur, tugas, dan keluarga LLM.
- **[4]:** [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657v3) — MAST: taksonomi 14 mode kegagalan sistem multi-agen LLM dalam tiga kelompok.
- **[5]:** [CypherMAS](https://arxiv.org/abs/2611.33242v1) — CypherMAS memisahkan keandalan komunikasi antaragen dari kesulitan tugas untuk mendiagnosis kegagalan MAS.
- **[6]:** [Multi-Agent Harness Optimization Across Node, Edge, and Graph](https://arxiv.org/abs/2611.38998v1) — MASH mengoptimalkan harness multi-agen secara otomatis pada tingkat node, edge, dan graph.
- **[7]:** [Multi-Agent Memory Inconsistency](https://arxiv.org/abs/2611.22245v2) — Benchmark konsistensi bukti saat delegasi multi-agen, menunjukkan deteksi konflik menurun ketika klaim terpisah antarpekerja.
- **[8]:** [A2A Protocol](https://a2a-protocol.org/latest/) — Dokumentasi resmi A2A, standar terbuka agar agen AI berbeda dapat berkomunikasi dan berkolaborasi dengan aman.
- **[9]:** [LLM Multi-Agent Systems: Challenges and Open Problems](https://arxiv.org/abs/2402.03578) — Membahas tantangan terbuka MAS LLM seperti alokasi tugas, penalaran bersama, memori, dan keamanan.
- **[10]:** [Multi-Agent Collaboration Mechanisms: A Survey of LLMs](https://arxiv.org/abs/2501.06322) — Survei mekanisme kolaborasi MAS LLM menurut aktor, jenis, struktur, strategi, dan protokol koordinasi.
- **[11]:** [A Taxonomy of Hierarchical Multi-Agent Systems](https://arxiv.org/abs/2508.12683) — Taksonomi multidimensi MAS hierarkis beserta pola desain, mekanisme koordinasi, dan penerapan industri.
- **[12]:** [Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems](https://arxiv.org/abs/2410.07283) — Prompt Infection: injeksi prompt yang mereplikasi diri antaragen, dengan pertahanan LLM Tagging.
- **[13]:** [The Dark Side of LLMs: Agent-based Attack Vectors](https://arxiv.org/abs/2507.06850) — Evaluasi 18 LLM sebagai vektor serangan agen, termasuk eksploitasi kepercayaan antaragen.
- **[14]:** [AgentWorm: Self-Propagating Attacks Across LLM Agent Ecosystems](https://arxiv.org/abs/2603.15727) — AgentWorm: worm yang mereplikasi diri dan menyebar ke agen sejawat dalam ekosistem agen produksi.
- **[15]:** [We Have All the Cards: Securing Agent Cards](https://arxiv.org/abs/2611.18887) — Taksonomi 10 serangan manipulasi Agent Card, pengukuran 310 kartu publik, dan validator SECCARD.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
