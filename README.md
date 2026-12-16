# Benchmark Basis Data NoSQL untuk Kebutuhan Sistem AI: RavenDB vs. ArangoDB

[![Institut Teknologi Del](https://img.shields.io/badge/Institut%20Teknologi%20Del-FITE-1E3A5F)](https://www.del.ac.id/)
[![Course](https://img.shields.io/badge/Mata%20Kuliah-12S3102%20Basis%20Data%20Lanjut-2563EB)]()
[![Databases](https://img.shields.io/badge/NoSQL-RavenDB%20vs.%20ArangoDB-0F766E)]()
[![Dataset](https://img.shields.io/badge/Dataset-Cornell%20arXiv%20(100k)-B45309)](https://www.kaggle.com/datasets/Cornell-University/arxiv)

Repositori ini berisi seluruh konfigurasi kontainer Docker, skrip prapemrosesan dataset **Cornell University arXiv**, kode pengujian *benchmark*, data hasil mentah, visualisasi grafik, serta matriks literatur untuk Proyek Besar Mata Kuliah **12S3102 Basis Data Lanjut**, Program Studi S1 Sistem Informasi, Fakultas Informatika dan Teknik Elektro (FITE), Institut Teknologi Del.

---

## Anggota Kelompok 11 & Pembagian Peran

| No | Nama Lengkap | NIM | Peran & Tanggung Jawab Utama |
| :-: | :--- | :-: | :--- |
| 1 | **Petra** | `12S24002` | Ketua Proyek, Penanggung Jawab Utama **RavenDB** (Profil Dimensi 1–7 & Eksperimen RavenDB), Konfigurasi Docker |
| 2 | **Kezia Vania Pasaribu** | `12S24009` | Penanggung Jawab Utama **ArangoDB** (Profil Dimensi 1–7 & Eksperimen ArangoDB), Manajemen Referensi, Analisis Kebutuhan AI & Studi Kasus |
| 3 | **Rahel Juri Elisabet Silaban** | `12S24054` | Koordinator Dataset arXiv (100.000 rekaman + *embedding*), Skrip Metrik & Grafik, Sintesis Literatur & Finalisasi Paper JICSA |

---

## Gambaran Umum Proyek

Sistem kecerdasan buatan (AI) modern—khususnya *Retrieval-Augmented Generation* (RAG), *GraphRAG*, dan *agentic AI*—membutuhkan infrastruktur penyimpanan yang mampu mengelola dokumen ilmiah semi-terstruktur, relasi graf antarentitas, dan *dense vector embeddings* secara efisien. Proyek ini membandingkan secara sistematis dua basis data NoSQL dengan arsitektur yang kontras:

1. **RavenDB (`v6.2`):** Basis data berorientasi dokumen (*document-oriented*) dengan dukungan transaksi **ACID penuh lintas dokumen**, *storage engine* **Voron (B+Tree *memory-mapped*)**, bahasa kueri **RQL**, *auto-indexing*, serta pencarian vektor terintegrasi.
2. **ArangoDB (`v3.12`):** Basis data *native multi-model* yang menyatukan model **Document, Property Graph, dan Key-Value** dalam satu *engine* berbasis **RocksDB (LSM-Tree)** dengan bahasa kueri terpadu **AQL** serta indeks vektor **HNSW**.

---

## Karakteristik Dataset Pengujian

Pengujian menggunakan **100.000 rekaman pertama** yang diekstrak secara *streaming* dari **Cornell University arXiv Dataset** (`arxiv-metadata-oai-snapshot.json` via Kaggle) dan diperkaya dengan *vector embedding* berdimensi **384** menggunakan model `sentence-transformers/all-MiniLM-L6-v2` agar merepresentasikan beban kerja dokumen ilmiah dan RAG.

Setiap rekaman dokumen memiliki skema JSON identik pada kedua basis data:
```json
{
  "doc_id": "arxiv_000001",
  "arxiv_id": "0704.0001",
  "title": "Calculation of prompt diphoton production cross sections at Tevatron and LHC energies",
  "authors": "C. Balázs, E. L. Berger, P. M. Nadolsky, C.-P. Yuan",
  "primary_category": "hep-ph",
  "categories": ["hep-ph"],
  "year": 2008,
  "abstract": "A fully differential calculation in perturbative quantum chromodynamics...",
  "embedding": [0.0142, -0.0389, "... (384 dimensi float32)"]
}
```

### Mengunduh Dataset Penuh

Karena ukuran file mentah `arxiv-metadata-oai-snapshot.json` mencapai **5,40 GiB** (`5.799.438.572` byte), dataset penuh dikemas dalam format `.gz` melalui **GitHub Release (`dataset-v1`)** dan diabaikan dari pelacakan Git langsung. Untuk mengunduh dan mengekstraknya ke folder `data/` secara otomatis beserta verifikasi SHA-256, jalankan:

```bash
python scripts/download_dataset.py
```

Lihat [data/README.md](data/README.md) untuk opsi penyimpanan di drive alternatif (`--output-dir`), penggunaan arsip lokal (`--local-archive`), serta detail checksum.
