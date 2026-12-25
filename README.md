# Superstore Dashboard

### Executive Sales, Profit & Logistics BI Dashboard

[License](https://www.google.com/search?q=LICENSE)

Dashboard *Business Intelligence* interaktif berbasis **Microsoft Power BI** untuk mengeksplorasi performa penjualan, profitabilitas, segmentasi pelanggan, kinerja produk, dan efisiensi pengiriman di Amerika Serikat menggunakan dataset **Sample - Superstore** yang diperkaya data geokode wilayah.

---

**Daftar isi:** [Pratinjau](#pratinjau-dashboard) · [Latar Belakang](#latar-belakang) · [KPI per Halaman](#kpi-per-halaman) · [Fitur Dashboard](#fitur-dashboard) · [Alur Kerja](#alur-kerja) · [Dataset](#dataset) · [Teknologi](#teknologi) · [Instalasi](#menjalankan-secara-lokal)

## Pratinjau Dashboard

<p align="center"> <img src="assets/PowerBiDashboard1.gif" alt="Pratinjau Superstore Power BI Dashboard" width="100%"> </p>

*Animasi singkat interaksi filter dan tampilan halaman **Executive Sales & Profit Overview** pada Microsoft Power BI Desktop.*

## Latar Belakang

Data transaksi ritel yang tersebar dalam format mentah menyulitkan pemantauan performa lintas waktu, wilayah, dan kategori produk secara cepat. Proyek ini mengintegrasikan data transaksi dengan referensi geografis Amerika Serikat menjadi dashboard eksekutif empat halaman yang dinamis untuk mendukung evaluasi bisnis berbasis data.

## KPI per Halaman

| Halaman | KPI Utama |
| --- | --- |
| **1. Executive Sales & Profit Overview** | `YTD Total Sales`, `YTD Total Profit`, `YTD Total Order`, `Profit Margin (%)` |
| **2. Customer & Segment Analysis** | `YTD Total Customer`, `YTD Avg Order/Customer`, `YTD Avg Purchase/Customer`, `YTD Avg Order Value` |
| **3. Product Performance** | `YTD Quantity Sold`, `YTD Avg Sales per Product`, `YTD Avg Total Profit per Product`, `YTD Avg Quantity Sold per Product` |
| **4. Logistics & Shipping Efficiency** | `YTD Avg. Shipping Days`, `YTD Orders On Time`, `YTD Orders Delayed`, `YTD On Time Shipping Rate` |

## Fitur Dashboard

| Halaman | Visualisasi Utama | Filter (*Slicer*) |
| --- | --- | --- |
| **Executive Sales & Profit Overview** | *Monthly Total Sales & Profit*, *Top 10 Sub-Category by Sales*, peta *Sales by State*, *Total Sales by Category* (Technology, Furniture, Office Supplies), dan *gauge* *Total Sales and PYTD Total Sales* | `Year`, `Month`, `Region`, `Segment`, `Ship Mode` |
| **Customer & Segment Analysis** | *Sales & Profit by Segment*, *Discount vs Sales Scatter Plot*, tabel *Top 10 Customer by Sales*, *Monthly Order Volume by Segment*, dan *Monthly Sales Composition by Segment* | `Year`, `Month Name`, `Region`, `Segment` |
| **Product Performance** | *Sub-Category Product Margin Matrix*, *Sum of Quantity and Sum of Profit by Order ID and Category*, *Sum of Profit and Sum of Sales by Sub-Category*, *Sum of Quantity by Month Short and Category*, dan *Sum of Sales by Month Short and Category* | `Year`, `Month Name`, `Region`, `Category` |
| **Logistics & Shipping Efficiency** | *Total Order by Shipping Mode* (donut chart & tren bulanan), *Average Shipping Days by State*, dan *Total Order by Shipping Days and Ship Mode* | `Year`, `Month Name`, `Region`, `Ship Mode` |

Seluruh visualisasi diperbarui secara dinamis sesuai kombinasi *slicer* yang dipilih pada masing-masing halaman.

## Alur Kerja

```mermaid
flowchart LR
    A[Data CSV] --> B[Power Query & Geocoding] --> C[Data Model & DAX] --> D[4-Page Dashboard]
```

## Dataset

Seluruh file sumber dikemas dalam `data/Data.zip` (`1,83 MB`) yang berisi tiga file CSV berikut:

| File | Deskripsi | Ukuran Terkompresi | Ukuran Asli |
| --- | --- | ---: | ---: |
| `Sample - Superstore.csv` | Data transaksi utama (pesanan, penjualan, profit, diskon, kuantitas, segmen, produk, dan pengiriman) | 544 KB | 2.235 KB |
| `US_GeoCode.csv` | Referensi geokode tingkat negara bagian di Amerika Serikat | 2 KB | 3 KB |
| `uscities.csv` | Metadata geografis kota-kota di Amerika Serikat untuk visualisasi peta | 1.338 KB | 5.066 KB |

**Atribut utama yang digunakan pada dashboard:**

| Kelompok | Kolom / Dimensi |
| --- | --- |
| Pesanan & waktu | `Order ID`, `Year`, `Month`, `Month Name`, `Month Short` |
| Pelanggan & wilayah | `Customer Name`, `Segment`, `Region`, `State` |
| Produk | `Category`, `Sub-Category` |
| Transaksi & metrik | `Sales`, `Profit`, `Quantity`, `Discount` |
| Pengiriman | `Ship Mode`, `Shipping Days` |

## Teknologi

| Kebutuhan | Alat |
| --- | --- |
| Visualisasi & pemodelan data | **Microsoft Power BI Desktop** |
| Sumber data | CSV / Flat Files (`Sample - Superstore.csv`, `US_GeoCode.csv`, `uscities.csv`) |

## Menjalankan Secara Lokal

Prasyarat: **Microsoft Power BI Desktop**.

```bash
git clone https://github.com/rahmadazmy/superstore-powerbi-dashboard.git
cd superstore-powerbi-dashboard
```

1. Ekstrak `data/Data.zip` ke folder lokal Anda sehingga muncul ketiga file CSV (`Sample - Superstore.csv`, `US_GeoCode.csv`, dan `uscities.csv`).
2. Buka `dashboard/Superstore Dashboard.pbix` menggunakan **Power BI Desktop**.
3. Jika path sumber data berbeda, masuk ke **Transform data → Data source settings → Change Source**, arahkan ketiga file CSV ke folder lokal Anda, lalu klik **Refresh**.

## Struktur Repositori

```text
├── assets/
│   └── PowerBiDashboard1.gif        # Pratinjau GIF dashboard interaktif
├── dashboard/
│   └── Superstore Dashboard.pbix    # File Power BI Desktop
├── data/
│   └── Data.zip                     # Arsip dataset CSV:
│       ├── Sample - Superstore.csv  # Data transaksi utama (544 KB / 2.235 KB)
│       ├── US_GeoCode.csv           # Referensi geokode negara bagian AS (2 KB / 3 KB)
│       └── uscities.csv             # Metadata geografis kota AS (1.338 KB / 5.066 KB)
├── .gitignore
├── LICENSE
└── README.md
```

> **Catatan:** Pastikan file lokal `Data.zip` dan `Superstore Dashboard.pbix` sudah diletakkan di folder `data/` dan `dashboard/` sebelum melakukan *commit* dan *push* ke GitHub.

## Penulis

**Rahmad Azmy Rizkiyansyah D.**\
Program Studi Statistika, FMIPA, Universitas Negeri Jakarta\
[LinkedIn](https://www.google.com/search?q=https%3A%2F%2Fwww.linkedin.com%2Fin%2Frahmad-azmy-rizkyansyah-dalimunthe) · [Portofolio](https://rahmadazmy.github.io/)
