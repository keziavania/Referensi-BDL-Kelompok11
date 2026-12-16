# Dataset Penuh Cornell University arXiv

Direktori ini menyimpan dataset mentah **`arxiv-metadata-oai-snapshot.json`** yang diabaikan oleh Git (`.gitignore`) karena ukurannya jauh melampaui batas ukuran file GitHub (100 MB untuk Git biasa, 2 GB untuk Git LFS). Arsip terkompresi penuh didistribusikan melalui **GitHub Release** (`dataset-v1`).

## Spesifikasi Berkas

| Berkas | Ukuran | SHA-256 |
| :--- | :--- | :--- |
| `arxiv-metadata-oai-snapshot.json` (hasil ekstraksi) | `5.799.438.572` byte (5,40 GiB / 5,80 GB) | `b5086d3697578b80599fd6309f3e6f863aa71be44a3748a6c16a6f16f01aed8f` |
| `arxiv-metadata-oai-snapshot.json.gz` (aset Release `dataset-v1`) | `1.902.343.955` byte (1,77 GiB / 1,90 GB) | `4a6888214b31658bfa758196701396106b24d0e7b7f1858b1705c0d043e78846` |

## Cara Mengunduh & Mengekstrak Otomatis

Jalankan perintah berikut dari root repositori (hanya memakai pustaka standar Python 3):

```bash
python scripts/download_dataset.py
```

Skrip akan mengunduh `arxiv-metadata-oai-snapshot.json.gz` dari GitHub Release `dataset-v1`, memverifikasi SHA-256, mengekstraknya ke `data/arxiv-metadata-oai-snapshot.json`, memverifikasi ulang SHA-256 hasil ekstraksi, lalu menghapus arsip `.gz` sementara untuk menghemat ruang disk.

### Opsi Tambahan

- **Simpan ke drive lain** (disarankan jika ruang kosong drive `C:` terbatas, karena butuh ~7,2 GB ruang sementara selama ekstraksi):
  ```bash
  python scripts/download_dataset.py --output-dir D:\arxiv-data
  ```
- **Gunakan arsip `.gz` lokal** (misal dari salinan offline/USB tanpa mengunduh ulang):
  ```bash
  python scripts/download_dataset.py --local-archive D:\archive\arxiv-metadata-oai-snapshot.json.gz
  ```
- **Pertahankan file `.gz`** setelah ekstraksi:
  ```bash
  python scripts/download_dataset.py --keep-archive
  ```

## Referensi Maintainer (Publikasi Release)

Untuk mengunggah atau memperbarui aset pada GitHub Release `dataset-v1`:

```bash
gh release create dataset-v1 "d:\archive\arxiv-metadata-oai-snapshot.json.gz" \
  --repo keziavania/Referensi-BDL-Kelompok11 \
  --title "Dataset Cornell arXiv (Full Snapshot)" \
  --notes "Full Cornell University arXiv metadata snapshot (arxiv-metadata-oai-snapshot.json) compressed with gzip."
```
