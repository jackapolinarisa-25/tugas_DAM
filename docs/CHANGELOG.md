# CHANGELOG Dataset Event Budaya Bali

Format mengikuti Keep a Changelog; versi mengikuti Semantic Versioning (MAJOR.MINOR.PATCH).

## [1.0.0] - 2026-12-18
### Ditambahkan
- Rilis awal dataset: 150 record, 10 kolom.
- Dokumentasi lengkap: `docs/data_dictionary.csv`, `docs/metadata.json`, dan `docs/peta_nama_kolom.json`.

### Skenario Kenaikan Versi (Semantic Versioning)
- **PATCH (1.0.0 → 1.0.1):** Koreksi nilai tanpa mengubah struktur kolom, misalnya menyeragamkan ejaan `asal_pengunjung` (`WNA`/`Turis Asing` → `Mancanegara`) dan `jenis_tiket` (`vip ` → `VIP`).
- **MINOR (1.0.0 → 1.1.0):** Penambahan kolom atau record baru yang kompatibel ke belakang, misalnya menambahkan kolom turunan `total_pendapatan` (`jumlah_tiket * harga_satuan`) atau menambahkan data event bulan berikutnya.
- **MAJOR (1.0.0 → 2.0.0):** Perubahan skema yang tidak kompatibel, misalnya menghapus kolom `komentar` atau mengganti nama kolom `harga_satuan` menjadi `tarif_tiket_idr`.
