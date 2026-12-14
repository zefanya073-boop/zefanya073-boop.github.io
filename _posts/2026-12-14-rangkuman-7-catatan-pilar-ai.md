---
layout: post
title: "📚 Rangkuman: 7 Catatan Pilar untuk Belajar AI Bertahap"
date: 2026-12-14 14:30:00 +0700
---

Wiki publik ini kini berisi lebih dari 130 catatan. Agar tidak tersesat, berikut tujuh catatan pilar — urutan yang disarankan untuk dibaca, masing-masing dengan intinya dalam satu-dua kalimat. Semua ringkasan diambil dari catatan itu sendiri; buka tautannya untuk poin lengkap dan sumber.

## 1. [Jalur Belajar AI](/catatan/jalur-belajar-ai/) — mulai di sini

Peta urutan membaca wiki ini, dari dasar Machine Learning hingga AI Agent dan AI Safety. Tiap tahap dibangun di atas tahap sebelumnya dan disertai satu makalah kunci.

## 2. [Transformer](/catatan/transformer/)

Arsitektur jaringan saraf berbasis *multi-head attention* tanpa rekurensi. Karena mudah diparalelkan, Transformer menjadi dasar LLM, model visi, dan banyak varian efisien.

## 3. [Large Language Model](/catatan/large-language-model/)

Model berbasis Transformer yang dilatih pada korpus teks sangat besar, terutama untuk pembuatan bahasa. Kemampuannya tumbuh seiring skala model, data, dan komputasi — dan menurut Chinchilla, model dan jumlah token perlu diskalakan setara.

## 4. [AI Agent](/catatan/ai-agent/)

Sistem AI yang mengejar tujuan dan bertindak otonom dalam banyak langkah, biasanya dengan LLM yang mengendalikan alur kerja dan memanggil alat. Bedanya dengan *workflow*: agen mengarahkan proses dan pemakaian alatnya sendiri secara dinamis.

## 5. [Agent Harness](/catatan/agent-harness/)

Perangkat lunak runtime yang membungkus LLM dengan loop eksekusi, alat, pengelolaan konteks, kontrol keamanan, orkestrasi, dan state — ringkasnya *Agent = Model + Harness*. Harness pengguna menambahkan aturan proyek (`AGENTS.md`), linter, tes, dan CI.

## 6. [AI Safety](/catatan/ai-safety/)

Bidang interdisipliner untuk mencegah kecelakaan, penyalahgunaan, dan dampak merugikan sistem AI — mencakup alignment, ketangguhan, pemantauan, dan interpretabilitas.

## 7. [AI Alignment](/catatan/ai-alignment/)

Inti dari AI Safety: membuat sistem AI berperilaku sesuai maksud dan nilai manusia. Survei alignment merumuskan prinsip RICE — *robustness*, *interpretability*, *controllability*, dan *ethicality*.

---

Urutan 2 → 3 → 4 → 5 membangun pemahaman teknis (dari arsitektur sampai agen yang bekerja), sedangkan 6 → 7 menjawab pertanyaan penting berikutnya: bagaimana memastikan semua itu aman. Daftar lengkap ada di [katalog catatan](/catatan/).
