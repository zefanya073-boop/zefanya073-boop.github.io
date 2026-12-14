---
layout: note
title: "Phasonaut"
permalink: /catatan/phasonaut/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Phasonaut adalah kerangka dua agen berbasis [Large Language Model](/catatan/large-language-model/) yang menyusun dan menafsirkan [Phase Diagram](/catatan/phase-diagram/) sistem fisika melalui [Active Learning](/catatan/active-learning/). Ia termasuk gelombang agen LLM yang menjalankan riset ilmiah secara otonom.

---

## Poin Utama {#poin-utama}

- **Masalah:** Metode ML untuk klasifikasi fase memberi sedikit wawasan kualitatif dan umumnya terbatas pada kelas sistem tertentu. [1]
- **Cara Kerja:** Mulai dari nol, agen berulang kali memilih dan menjalankan pengukuran, menganalisis data, lalu membagi ruang parameter menjadi fase. [1]
- **Hasil:** Diagram fase sistem [Spin System](/catatan/spin-system/) klasik dan kuantum dipulihkan dengan presisi substansial; abstrak tidak menyebut angka. [1]
- **Pendahulu ML:** Jaringan saraf sudah dapat mendeteksi fase dari konfigurasi spin [2], termasuk lewat metode tak terawasi dan "confusion". [3][4]

| Agen Sains Otonom | Bidang | Sumber |
|---|---|---|
| **Coscientist (Boiko dkk.)** | Merancang dan menjalankan eksperimen kimia, termasuk reaksi cross-coupling | [5] |
| **ChemCrow** | Agen kimia dengan 18 alat pakar | [6] |
| **Co-Scientist** | Hipotesis riset biomedis, divalidasi in vitro | [7] |
| **AI Scientist** | Siklus riset ML otomatis hingga ulasan simulasi | [8] |

> **⚠️ Batasan / Risiko**
>
> Abstrak Phasonaut belum melaporkan angka presisi atau model LLM yang dipakai, sehingga skalanya perlu dicek di isi makalah. [1]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Eksplorasi Sistem Baru:** Memetakan cepat sistem yang diagram fasenya belum diketahui, termasuk untuk [eksperimen otonom](/catatan/autonomous-experiment/). [1]
- **Di Wiki Ini:** Baca juga [Phase Diagram](/catatan/phase-diagram/) dan [Spin System](/catatan/spin-system/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [AI For Science](/catatan/ai-for-science/)
- **Terkait:** [AI Agent](/catatan/ai-agent/), [Active Learning](/catatan/active-learning/), [Phase Diagram](/catatan/phase-diagram/)

---

## Sumber {#sumber}

- **[1]:** [Fully Automated Discovery of Phase Diagrams Using Agentic Large Language Models](https://arxiv.org/abs/2611.26749) — Kerangka dua agen LLM dengan loop active learning yang memulihkan diagram fase sistem spin.
- **[2]:** [Machine learning phases of matter](https://arxiv.org/abs/1605.01735) — Jaringan saraf mendeteksi fase dari konfigurasi spin Monte Carlo.
- **[3]:** [Discovering Phase Transitions with Unsupervised Learning](https://arxiv.org/abs/1606.00318) — PCA menemukan fase model Ising tanpa label.
- **[4]:** [Learning phase transitions by confusion](https://arxiv.org/abs/1610.02048) — Menemukan transisi tanpa parameter keteraturan.
- **[5]:** [Emergent autonomous scientific research capabilities of large language models](https://arxiv.org/abs/2304.05332) — Agen multi-LLM yang merancang dan menjalankan eksperimen ilmiah.
- **[6]:** [ChemCrow](https://arxiv.org/abs/2304.05376) — Agen LLM dengan 18 alat kimia yang mensintesis senyawa secara otonom.
- **[7]:** [Accelerating scientific discovery with Co-Scientist](https://arxiv.org/abs/2502.18864) — Sistem multi-agen berbasis Gemini untuk hipotesis riset.
- **[8]:** [The AI Scientist](https://arxiv.org/abs/2408.06292) — Penemuan ilmiah otomatis dari ide hingga makalah.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
