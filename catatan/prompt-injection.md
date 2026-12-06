---
layout: note
title: "Prompt Injection"
permalink: /catatan/prompt-injection/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kerentanan keamanan pada [Large Language Model](/catatan/large-language-model/) ketika masukan teks yang tak tepercaya berhasil menimpa instruksi pengembang dan mengarahkan perilaku model sesuai kehendak penyerang. Tercatat sebagai risiko teratas **LLM01:2025** dalam OWASP GenAI Security Project dan menjadi ancaman utama bagi [AI Agent](/catatan/ai-agent/) yang memanggil alat eksternal.

---

## Poin Utama {#poin-utama}

- **Akar Masalah:** LLM memproses instruksi pengembang ([System Prompt](/catatan/system-prompt/)) dan data masukan dalam satu aliran token yang sama tanpa batas pemisah keras antara kontrol dan data.
- **Langsung vs Tidak Langsung:** *Direct prompt injection* terjadi saat pengguna mengetikkan instruksi berbahaya secara langsung (misalnya *goal hijacking* atau *prompt leaking*), sedangkan *indirect prompt injection* menyisipkan perintah tersembunyi di halaman web, dokumen, atau keluaran alat yang dibaca [AI Agent](/catatan/ai-agent/).
- **Pertahanan Tingkat Model:** [Instruction Hierarchy](/catatan/instruction-hierarchy/) melatih model memprioritaskan instruksi sistem di atas masukan pengguna/pihak ketiga, sementara *StruQ* memisahkan saluran prompt dan data lewat kueri terstruktur.
- **Pertahanan Tingkat Sistem:** Arsitektur seperti *CaMeL* memisahkan aliran kontrol dan aliran data di lapisan sistem di luar LLM, melengkapi isolasi eksekusi melalui [Agent Sandboxing](/catatan/agent-sandboxing/) dan prinsip hak istimewa minimal.

| Jenis / Lapisan | Mekanisme | Contoh / Pendekatan |
|---|---|---|
| Injeksi Langsung (*Direct*) | Pengguna memasukkan perintah penimpa instruksi | *Goal hijacking* dan *prompt leaking* (PromptInject) |
| Injeksi Tak Langsung (*Indirect*) | Instruksi berbahaya tersembunyi di data eksternal | Pembajakan aplikasi LLM lewat web/dokumen dan keluaran alat |
| Pertahanan Tingkat Model | Pelatihan prioritas & pemisahan saluran masukan | [Instruction Hierarchy](/catatan/instruction-hierarchy/), *StruQ* |
| Pertahanan Tingkat Sistem | Pemisahan aliran kontrol-data & isolasi eksekusi | *CaMeL*, segregasi konten eksternal, [Agent Sandboxing](/catatan/agent-sandboxing/) |

> **⚠️ Batasan / Risiko**
>
> Pertahanan di tingkat prompt dan model semata tetap rentan terhadap serangan adaptif karena sifat probabilistik LLM; keamanan produksi menuntut pembatasan wewenang alat, persetujuan manusia untuk aksi sensitif, dan isolasi sistem.

---

## Contoh / Penerapan {#contoh-penerapan}

- **Evaluasi Serangan & Pertahanan:** Kerangka *PromptInject* menguji pembajakan tujuan dan kebocoran prompt pada GPT-3, sedangkan *AgentDojo* menyediakan lingkungan dinamis untuk mengevaluasi serangan dan pertahanan *prompt injection* pada agen pengguna alat.
- **Keamanan Agen Produksi:** OWASP LLM01:2025 merekomendasikan segregasi konten eksternal, hak istimewa minimal (*least privilege*), validasi keluaran, serta [Agent Sandboxing](/catatan/agent-sandboxing/) untuk menahan dampak bila agen terbajak.
- **Di Wiki Ini:** Dirujuk oleh [AI Security](/catatan/ai-security/), [Agentic Memory dan Context Management](/catatan/agentic-memory-dan-context-management/), dan [Jailbreak](/catatan/jailbreak/); baca juga [Instruction Hierarchy](/catatan/instruction-hierarchy/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI Security](/catatan/ai-security/)
- **Terkait:** [Instruction Hierarchy](/catatan/instruction-hierarchy/), [System Prompt](/catatan/system-prompt/), [Agent Sandboxing](/catatan/agent-sandboxing/), [Keamanan Computer Use dan AI Agent](/catatan/keamanan-computer-use-dan-ai-agent/)

---

## Sumber {#sumber}

- **[1]:** [Prompt injection (Wikipedia)](https://en.wikipedia.org/wiki/Prompt_injection) — Artikel ensiklopedia mengenai eksploitasi prompt injection ketika LLM gagal memisahkan instruksi pengembang dari masukan pengguna.
- **[2]:** [LLM01:2025 Prompt Injection (OWASP)](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) — Panduan OWASP tentang kerentanan teratas LLM01 Prompt Injection beserta mekanisme serangan dan strategi mitigasinya.
- **[3]:** [Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) — Studi awal indirect prompt injection yang menunjukkan aplikasi terintegrasi LLM dapat dibajak lewat data eksternal tak tepercaya.
- **[4]:** [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) — Kerangka OpenAI yang melatih LLM memprioritaskan instruksi sistem berhak istimewa di atas masukan pengguna dan pihak ketiga.
- **[5]:** [Ignore Previous Prompt: Attack Techniques For Language Models](https://arxiv.org/abs/2211.09527) — Makalah yang memperkenalkan kerangka PromptInject untuk menguji kerentanan model bahasa terhadap masukan adversarial pengguna.
- **[6]:** [Formalizing and Benchmarking Prompt Injection Attacks and Defenses](https://arxiv.org/abs/2310.12815) — Kerangka formalisasi dan tolok ukur sistematis untuk membandingkan serangan serta pertahanan prompt injection pada aplikasi terintegrasi LLM.
- **[7]:** [StruQ: Defending Against Prompt Injection with Structured Queries](https://arxiv.org/abs/2402.06363) — Pendekatan pertahanan dengan kueri terstruktur untuk mencegah model menyimpang dari instruksi aplikasi akibat arahan dalam data masukan.
- **[8]:** [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) — Kerangka evaluasi dinamis untuk mengukur ketahanan agen LLM pengguna alat terhadap serangan prompt injection dari data eksternal.
- **[9]:** [Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) — Makalah yang mengusulkan CaMeL, lapisan sistem pelindung di sekitar LLM yang memisahkan aliran kontrol dan data secara eksplisit.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
