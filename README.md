# SSB Technical Assessment – Data Engineer / Data Generalist

Analisis data penjualan F&B (6 tabel, periode 1 Januari – 31 Maret 2026): pemahaman data, transformasi SQL, data quality, pipeline, dataset analitik, analisis dan rekomendasi bisnis, serta dashboard.

## Isi repository

```
task/
├── README.md
├── Technical_Assessment_Candidate.ipynb   # notebook utama (Task 1–9)
├── dataset/                               # 6 CSV sumber
├── output/                                # analytical output
│   ├── trx_clean.csv                      # transaksi setelah cleaning (Task 4)
│   ├── price_check.csv                    # hasil validasi harga historis (Task 4)
│   ├── fact_sales_enriched.csv            # dataset analitik utama (Task 5)
│   ├── company_metrics.csv                # metrik perusahaan (Task 6)
│   ├── outlet_performance.csv             # performa per outlet (Task 6)
│   ├── menu_performance.csv               # performa per menu (Task 6)
│   └── daily_sales.csv                    # penjualan harian (Task 6)
├── Visualisasi/                           # dashboard Power BI (.pbix) dan gambar halaman 1–3
└── erd.png                                # relasi antartabel
```

## Teknologi

Python (Pandas) untuk pembersihan, DuckDB untuk transformasi SQL, Power BI untuk dashboard. Dijalankan di Google Colab.

## Cara menjalankan ulang

1. Buka `Technical_Assessment_Candidate.ipynb` di Google Colab.
2. Pilih **Runtime → Restart and run all**.
3. Data dibaca langsung dari GitHub (variabel `BASE`):
   `https://raw.githubusercontent.com/Arfi3/task/main/dataset`
4. Dependensi: `pandas` dan `duckdb`. Jika belum ada, jalankan `pip install duckdb pandas`.
5. Hasil ditulis ke folder `output/` (di Colab: panel file di sisi kiri, lalu unduh).
6. Dashboard: buka file `.pbix` di folder `Visualisasi/` dengan Power BI Desktop. Sumber datanya adalah `output/fact_sales_enriched.csv`. Jika lokasi file berubah, perbarui sumber data lewat *Transform data → Data source settings*.

Pipeline bersifat deterministik: agregat di-ROUND sehingga hasil berulang identik. Untuk data baru, letakkan CSV di lokasi sumber yang sama lalu jalankan ulang seluruh notebook; output lama akan ditimpa.

## Ringkasan pendekatan

| Task | Isi | Lokasi di notebook |
|---|---|---|
| 1 | Pemahaman data, grain, primary key, relasi | Bagian Task 1 |
| 2 | SQL dan transformasi (baseline) | Bagian Task 2 |
| 3 | Data quality: deteksi dan dampak | Bagian Task 3 |
| 4 | Pipeline: cleaning, validasi, COGS, metrik | Bagian Task 4 |
| 5 | Dataset analitik `fact_sales_enriched` | Bagian Task 5 |
| 6 | Analisis bisnis | Bagian Task 6 |
| 7 | Rekomendasi manajemen | Bagian Task 7 |
| 8 | Visualisasi (Power BI) | Bagian Task 8 |
| 9 | Dokumentasi, asumsi, keterbatasan | Bagian Task 9 |

## Definisi dan asumsi utama

- **Grain:** satu baris per baris penjualan (*sales line*). Primary key `sales_id`; alternate key `order_id + line_id`.
- **Revenue** = `total_amount`.
- **COGS per menu** = SUM(`quantity_needed` × `price_per_unit`) dari resep. **COGS baris** = qty × COGS per unit.
- **Gross profit** = revenue − COGS.
- **Gross margin** = SUM(gross_profit) / SUM(revenue pada baris yang punya COGS). Baris tanpa COGS (`menu_id` 999 dan menu 23) tidak ikut di penyebut agar margin tidak terlihat lebih tinggi. Margin tidak dihitung dari rata-rata margin per baris.
- **Jumlah order** = `COUNT(DISTINCT order_id)`.
- **Harga historis:** harga jual dipasangkan berdasarkan `menu_id` dan tanggal transaksi di antara `effective_from` dan `effective_to`. Tidak ada periode yang tumpang tindih.
- **Jam operasional 06.00–21.00** bersumber dari situs SSB (isi URL dan tanggal akses). Digunakan hanya sebagai flag informasi, data tidak dihapus.

## Perlakuan data quality

| Masalah | Perlakuan |
|---|---|
| 20 baris duplikat identik | Dihapus |
| 15 baris qty tidak valid (8 bernilai -1, 7 bernilai 0) | Dipulihkan dari (total_amount + discount) / unit_price; nilai asli di `qty_raw` |
| 10 baris outlet kosong | 4 dipulihkan dari baris lain di order yang sama; 6 menjadi `Unknown` |
| 10 baris `menu_id` 999 (tidak terdaftar, Rp537.588) | Dipertahankan, diberi flag, tanpa COGS |
| Menu 23 tanpa resep (Rp3.732.500) | Dipertahankan, diberi flag, tanpa COGS |
| 20 baris `total_amount` tidak cocok (Rp52.000) | Dipertahankan, diberi flag |
| 641 baris di luar jam operasional (Rp20,5 juta) | Dipertahankan, diberi flag informasi |

## Hasil utama (data bersih)

| Metrik | Nilai |
|---|---|
| Baris penjualan | 8.500 |
| Order | 7.063 |
| Revenue | Rp281.829.906 |
| Gross profit | Rp145.586.637,57 |
| Gross margin | 52,45% |
| Qty terjual | 16.304 |

Temuan penting: revenue per hari naik setiap bulan (penurunan Februari adalah efek 28 hari); kenaikan margin berasal dari kenaikan harga pada 10 menu dengan volume yang tetap naik. Rincian dan rekomendasi ada di Task 6 dan 7.

## Keterbatasan

- Harga bahan baku hanya punya satu nilai (tanpa riwayat), sehingga COGS statis dan tren margin bulanan bias.
- Menu 23 tidak punya resep; bahan id 3, 7, 16, 38 tidak dipakai resep mana pun (resep mungkin belum lengkap).
- Qty hasil pemulihan adalah inferensi dari `total_amount`, bukan data asli.
- Periode data hanya 3 bulan; pola musiman belum bisa dinilai.
