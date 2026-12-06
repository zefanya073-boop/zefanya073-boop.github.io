---
layout: note
title: "AI Agent"
permalink: /catatan/ai-agent/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [Sistem AI](/catatan/artificial-intelligence/) yang mengejar tujuan, mengambil keputusan, dan bertindak secara otonom dalam banyak langkah, biasanya dengan [Large Language Model](/catatan/large-language-model/) yang mengendalikan alur kerja dan memanggil alat. Belum ada definisi baku yang disepakati, tetapi orientasi tujuan, penggunaan alat, dan interaksi dengan lingkungan menjadi ciri umumnya.

---

## Poin Utama {#poin-utama}

- **Definisi Survei:** Agen dipandang sebagai entitas buatan yang mengindra lingkungan, mengambil keputusan, dan bertindak; survei 2026 menyebutnya gabungan model fondasi dengan penalaran, perencanaan, memori, dan penggunaan alat.
- **Agen vs Workflow:** *Workflow* mengorkestrasi LLM dan alat lewat jalur kode yang sudah ditentukan, sedangkan agen mengarahkan proses dan pemakaian alatnya sendiri secara dinamis dalam loop umpan balik lingkungan.
- **Komponen:** Kerangka umum memetakan agen menjadi otak, persepsi, dan aksi; taksonomi 2026 merinci inti kebijakan (LLM), memori, model dunia, perencana, router alat, dan kritik.
- **Rumus Praktis:** Agen = model + [Agent Harness](/catatan/agent-harness/) yang menyediakan loop, [Tool Calling](/catatan/tool-calling/), konteks, memori, izin, dan sandbox.

| Pola | Mekanisme | Temuan |
|---|---|---|
| [ReAct](/catatan/react/) | Menyelingi jejak penalaran dan tindakan | Unggul 34 dan 10 poin absolut di ALFWorld dan WebShop |
| Toolformer | LLM belajar sendiri kapan dan bagaimana memanggil API | Kemampuan zero-shot naik tanpa mengorbankan pemodelan bahasa |
| Reflexion | Umpan balik verbal disimpan di memori episodik | 91% pass@1 HumanEval, dibanding 80% GPT-4 |
| Generative Agents | Observasi, perencanaan, dan refleksi atas memori | 25 agen menunjukkan perilaku sosial yang meyakinkan |

> **⚠️ Batasan / Risiko**
>
> Istilah "agen" belum memiliki definisi baku sehingga klaim kemampuan sulit dibandingkan; solusi paling sederhana yang berhasil sebaiknya didahulukan, dan sifat agentik ditambah hanya bila terbukti memperbaiki hasil.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Evaluasi Harian:** [ShellBench](/catatan/shellbench/) (53.100 rollout, 12 model, 5 harness) menemukan pilihan model menjelaskan 95,7% variansi tingkat lulus, sedangkan harness hanya 0,36%.
- **Coding:** [Coding Agent](/catatan/coding-agent/) memakai loop agen untuk membaca, mengubah, dan menguji kode dalam [sandbox](/catatan/agent-sandboxing/).
- **Kolaborasi:** Beberapa agen dapat dikoordinasikan sebagai [Multi-Agent System](/catatan/multi-agent-system/) dengan memori bersama seperti [Agentic Memory](/catatan/agentic-memory/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [Artificial Intelligence](/catatan/artificial-intelligence/)
- **Terkait:** [Large Language Model](/catatan/large-language-model/), [Agent Harness](/catatan/agent-harness/), [Goal-Directed Behavior](/catatan/goal-directed-behavior/), [Human Oversight](/catatan/human-oversight/)

---

## Sumber {#sumber}

- **[1]:** [AI agent (Wikipedia)](https://en.wikipedia.org/wiki/AI_agent) — Ensiklopedia yang mendefinisikan agen AI sebagai sistem otonom pengejar tujuan dan membedakan agen, harness, serta workflow.
- **[2]:** [Building effective AI agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents) — Panduan Anthropic yang membedakan workflow berjalur tetap dari agen yang mengarahkan prosesnya sendiri dan menganjurkan solusi paling sederhana.
- **[3]:** [The Rise and Potential of Large Language Model Based Agents: A Survey](https://arxiv.org/abs/2309.07864) — Survei yang menelusuri konsep agen dari filsafat hingga AI dan mengusulkan kerangka agen LLM berkomponen otak, persepsi, dan aksi.
- **[4]:** [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) — Survei agen otonom berbasis LLM dengan kerangka konstruksi terpadu, ragam penerapan, dan strategi evaluasinya.
- **[5]:** [AI Agent Systems: Architectures, Applications, and Evaluation](https://arxiv.org/abs/2601.01743) — Survei 2026 yang memetakan komponen agen, pola orkestrasi, lingkungan penerapan, dan tantangan evaluasi.
- **[6]:** [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) — Memperkenalkan ReAct yang menyelingi penalaran dan tindakan serta mengungguli metode imitasi dan RL sebesar 34 dan 10 poin di ALFWorld dan WebShop.
- **[7]:** [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761) — Model bahasa yang dilatih swa-supervisi untuk memutuskan API mana yang dipanggil, kapan, dan dengan argumen apa.
- **[8]:** [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) — Agen bahasa yang belajar dari umpan balik verbal di memori episodik dan mencapai 91% pass@1 HumanEval.
- **[9]:** [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442) — Arsitektur agen dengan memori, refleksi, dan perencanaan yang menghasilkan perilaku sosial meyakinkan pada 25 agen di dunia sandbox.
- **[10]:** [ShellBench](https://arxiv.org/html/2611.32946v1) — Benchmark 100 tugas harian (53.100 rollout) yang menunjukkan pilihan model jauh lebih menentukan daripada harness.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
