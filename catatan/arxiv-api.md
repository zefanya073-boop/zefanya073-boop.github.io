---
layout: note
title: "arXiv API"
permalink: /catatan/arxiv-api/
---
*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Antarmuka publik untuk mengakses metadata dan mesin pencari [arXiv](/catatan/arxiv/) secara terprogram, dengan hasil dalam format Atom XML. API ini bagian dari keluarga akses mesin arXiv bersama OAI-PMH, RSS, dan unduhan massal.

---

## Poin Utama {#poin-utama}

- **Kueri:** `search_query` mendukung awalan bidang seperti judul, penulis, abstrak, dan kategori, sedangkan `id_list` mengambil artikel berdasarkan ID. [1]
- **Pengurutan:** `sortBy` dapat berupa `relevance`, `lastUpdatedDate`, atau `submittedDate`, dengan `sortOrder` naik atau turun. [1]
- **Paginasi:** Maksimal 30.000 hasil per kueri, diambil dalam irisan paling banyak 2.000 lewat parameter `start` dan `max_results`. [1]
- **Respons:** Umpan Atom berisi metadata kueri, elemen OpenSearch, dan entri berisi judul, ringkasan, penulis, kategori, serta tautan. [1]

| Saluran Akses | Kegunaan | Sumber |
|---|---|---|
| **arXiv API** | Pencarian dan metadata waktu nyata dalam Atom XML | [1][5] |
| **OAI-PMH** | Cara utama memanen seluruh metadata, diperbarui setiap malam | [4][5] |
| **RSS** | Pembaruan harian, terutama untuk pembaca manusia | [5] |
| **Bulk Full-Text** | Unduhan teks lengkap dalam jumlah besar | [5] |

> **⚠️ Batasan / Risiko**
>
> Ketentuan penggunaan meminta tidak lebih dari satu permintaan setiap tiga detik dan satu koneksi pada satu waktu; hak cipta e-print tetap pada pemiliknya, sehingga redistribusi teks lengkap perlu izin. [2]

---

## Contoh / Penerapan {#contoh-penerapan}

- **Atribusi:** Proyek yang memakai API diminta mencantumkan "Thank you to arXiv for use of its open access interoperability." dan tidak memakai merek arXiv. [3]
- **Ambil Abstrak:** `export.arxiv.org/api/query?id_list=...` mengembalikan judul dan abstrak beberapa makalah sekaligus, cara yang dipakai untuk memverifikasi sumber wiki ini. [1]
- **Klasifikasi:** Nilai kategori pada entri merujuk taksonomi resmi arXiv, misalnya `cs.AI`. [6]
- **Di Wiki Ini:** Dirujuk oleh [arXiv](/catatan/arxiv/); baca juga [Preprint](/catatan/preprint/).

---

## Keterkaitan Konsep {#keterkaitan-konsep}

- **Induk:** [arXiv](/catatan/arxiv/)
- **Terkait:** [Preprint](/catatan/preprint/), [Open Access](/catatan/open-access/)

---

## Sumber {#sumber}

- **[1]:** [arXiv API User's Manual](https://info.arxiv.org/help/api/user-manual.html) — Manual pengguna API arXiv tentang format kueri, pengurutan, paginasi, dan respons Atom.
- **[2]:** [Terms of Use for arXiv APIs](https://info.arxiv.org/help/api/tou.html) — Ketentuan penggunaan API arXiv, termasuk batas laju satu permintaan per tiga detik dan status hak cipta e-print.
- **[3]:** [arXiv API Access](https://info.arxiv.org/help/api/index.html) — Halaman akses API arXiv yang menjelaskan syarat atribusi dan larangan memakai merek arXiv.
- **[4]:** [Open Archives Initiative (OAI)](https://info.arxiv.org/help/oa/index.html) — Menjelaskan antarmuka OAI-PMH arXiv dan format metadatanya untuk pemanen.
- **[5]:** [arXiv Bulk Data Access](https://info.arxiv.org/help/bulk_data.html) — Merangkum saluran akses metadata dan teks lengkap arXiv: OAI-PMH, API, RSS, dan unduhan massal.
- **[6]:** [arXiv Category Taxonomy](https://arxiv.org/category_taxonomy) — Panduan klasifikasi resmi yang mendaftar kategori arXiv beserta deskripsi cakupannya.
- **[7]:** [arXiv API Basics](https://info.arxiv.org/help/api/basics.html) — Halaman dasar API arXiv yang menautkan dokumentasi pengembang, quickstart, dan komunitas pengguna.
- **[8]:** [arXiv License Information](https://info.arxiv.org/help/license/index.html) — Menjelaskan lisensi yang dipilih pengirim, yang menentukan hak penggunaan ulang e-print yang diambil lewat API.

---

[← Kembali ke Beranda](/catatan/) · [📖 Daftar Sumber](/catatan/daftar-sumber/)
