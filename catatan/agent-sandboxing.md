---
layout: note
title: "Agent Sandboxing"
permalink: /catatan/agent-sandboxing/
---
*Status: `mature` · Diperbarui: 2026-12-03*

> **💡 Inti**
>
> Isolasi lingkungan eksekusi agen AI agar kode dan tindakan tak tepercaya tidak dapat merusak host, membocorkan data, atau menjangkau jaringan bebas. Sandbox efektif harus membatasi filesystem **dan** jaringan sekaligus, menjadi lapisan pertahanan utama bagi [Coding Agent](/catatan/coding-agent/) dan [Computer Use](/catatan/computer-use/).

---

## Poin Utama {#poin-utama}

- **Model Ancaman:** Model diperlakukan tak tepercaya karena [Prompt Injection](/catatan/prompt-injection/) dapat membajak agen sepenuhnya; desain aman memutus gabungan masukan tak tepercaya, akses sensitif, dan egress eksternal.
- **Dua Batas Wajib:** Tanpa isolasi jaringan agen dapat mengeksfiltrasi kunci SSH, dan tanpa isolasi filesystem agen dapat lolos dari sandbox lalu meraih akses jaringan.
- **Kelas Mesin:** Kelas container, kernel ruang pengguna, dan microVM berbeda tegas dalam permukaan serangan, sedangkan produk dalam satu kelas sulit dibedakan.

| Pendekatan | Mekanisme | Kompromi |
|---|---|---|
| Container (runc) | Namespace dan cgroup, kernel host bersama | Cepat; satu celah kernel dapat berujung escape |
| gVisor | Kernel aplikasi Go (Sentry) di ruang pengguna mencegat syscall | Tanpa virtualisasi bersarang; overhead per syscall dan kompatibilitas terbatas |
| MicroVM (Firecracker, Kata) | Kernel tamu terpisah per beban kerja di atas KVM | Isolasi terkuat; Firecracker boot <125 ms dan overhead <5 MiB per VM |
| Sandbox OS (bubblewrap, Seatbelt) | Primitif OS membatasi proses dan subprosesnya | Ringan untuk agen lokal; hanya mencakup perintah shell |

- **Kontrol Produksi:** Egress default-tolak dengan allowlist per tugas, kredensial disuntik proxy di host (sandbox hanya melihat token palsu), dan log audit disimpan di host agar tak bisa diubah tamu.

> **⚠️ Batasan / Risiko**
>
> Denylist kebijakan nyata gagal 69–98% dalam studi penegakan kebijakan, dan proxy domain tanpa inspeksi TLS dapat dilewati lewat domain fronting. Sandbox juga tidak menangkal tindakan merugikan yang masih berada dalam izin sah.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Claude Code:** Bash tool terisolasi bubblewrap (Linux) dan Seatbelt (macOS) dengan tulis terbatas pada direktori kerja dan jaringan lewat proxy allowlist; pemakaian internal memangkas permintaan izin 84%.
- **Kubernetes:** Proyek Agent Sandbox (kubernetes-sigs) mengaktifkan gVisor lewat `runtimeClassName`, dengan Kata Containers sebagai opsi isolasi tingkat perangkat keras.
- **Serverless:** Firecracker menjalankan AWS Lambda dan Fargate dengan hanya 5 perangkat teremulasi dan proses *jailer* sebagai pertahanan lapis kedua.
- **Arsitektur Berlapis:** Kerangka tujuh lapis untuk agen di Kubernetes memadukan sandbox gVisor/Kata, kebijakan egress berbasis FQDN, dan penegakan runtime eBPF.

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Security](/catatan/ai-security/), [AI Agent](/catatan/ai-agent/)
- **Terkait:** [Agent Harness](/catatan/agent-harness/), [Boundary Contracts](/catatan/boundary-contracts/), [Prompt Injection](/catatan/prompt-injection/), [Human Oversight](/catatan/human-oversight/)

---

## Sumber {#sumber}

- **[1]:** [Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/engineering/claude-code-sandboxing) — Tulisan teknik Anthropic tentang sandbox Claude Code berbasis bubblewrap/Seatbelt dengan batas filesystem dan proxy jaringan yang memangkas permintaan izin 84%.
- **[2]:** [Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing) — Dokumentasi resmi aturan filesystem, allowlist domain via proxy, perlindungan kredensial, serta batasan sandbox Bash Claude Code.
- **[3]:** [Containing the Autonomous Operator](https://arxiv.org/abs/2610.02861) — Kerangka pertahanan tujuh lapis dengan taksonomi ancaman sepuluh kelas untuk mengamankan agen AI di Kubernetes, termasuk sandbox gVisor/Kata.
- **[4]:** [AI Code Sandboxes: A Comparative Security Study, Part 1](https://arxiv.org/abs/2606.08433) — Perbandingan lima produk sandbox AI pada enam sumbu tingkat mesin, menemukan kelas mesin terpisah tegas tetapi produk sekelas tidak.
- **[5]:** [The Balkanization of Execution-Security Research for AI Coding Agents](https://arxiv.org/abs/2607.05743) — Tinjauan sistematis 39 makalah tentang isolasi, kontrol akses, dan TOCTOU pada coding agent, mencatat kegagalan denylist 69–98%.
- **[6]:** [Firecracker: Lightweight Virtualization for Serverless Applications](https://www.usenix.org/conference/nsdi20/presentation/agache) — Makalah NSDI '20 tentang VMM Rust untuk isolasi kuat beroverhead minimal yang menjalankan AWS Lambda dan Fargate.
- **[7]:** [Firecracker](https://firecracker-microvm.github.io/) — Halaman proyek microVM berbasis KVM dengan lima perangkat teremulasi, jailer, boot <125 ms, dan overhead <5 MiB per VM.
- **[8]:** [What is gVisor?](https://gvisor.dev/docs/) — Dokumentasi resmi kernel aplikasi berbahasa Go di ruang pengguna (Sentry dan Gofer) yang memisahkan aplikasi dari kernel host.
- **[9]:** [Agent Sandbox: gVisor Isolation](https://agent-sandbox.sigs.k8s.io/docs/use-cases/gvisor-isolation/) — Dokumentasi mengaktifkan gVisor untuk sumber daya Sandbox Kubernetes lewat `runtimeClassName`, dengan Kata sebagai opsi isolasi perangkat keras.
- **[10]:** [Sandboxing AI Agents: 3 Essential Production Controls](https://mlflow.org/articles/sandboxing-ai-agents/) — Artikel MLflow tentang filter egress lapisan aplikasi, kredensial yang disuntik proxy, dan log audit tahan-ubah untuk sandbox agen.
- **[11]:** [How to Sandbox AI Agents](https://northflank.com/blog/how-to-sandbox-ai-agents) — Panduan vendor yang membandingkan container, gVisor, Firecracker, dan Kata serta menyarankan microVM untuk kode tak tepercaya.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
