<p align="center"><img src="assets/codingstudio-logo.png" alt="Coding Studio" width="220"></p>

<h1 align="center">🛒 Perancangan dan Analisis Database E-Commerce Toko Online ABC</h1>

<h3 align="center">Database Portfolio: MySQL × Query Analisis × View × Stored Procedure</h3>

<p align="center"><em>Mini Project | Kelas Fundamental Database MySQL | Coding Studio 2026</em></p>

<p align="center">
<img src="https://img.shields.io/badge/MySQL-Database-e6c229?logo=mysql&logoColor=white" alt="MySQL Database">
<img src="https://img.shields.io/badge/SQL-DDL%20%26%20DML-e67e22" alt="SQL DDL dan DML">
<img src="https://img.shields.io/badge/Stored%20Procedure-6-4285F4" alt="Stored Procedure 6">
<img src="https://img.shields.io/badge/Tabel-6-007ec6" alt="Tabel 6">
<img src="https://img.shields.io/badge/Periode-2026-e67e22" alt="Periode 2026">
<img src="https://img.shields.io/badge/Program-Coding%20Studio-e05d44" alt="Program Coding Studio">
</p>

---

## 📌 Tentang Proyek

<p align="justify">
Repositori ini berisi <strong>portofolio database</strong> dari kelas <strong>Fundamental Database MySQL</strong> bersama <strong>Coding Studio</strong>. Studi kasusnya adalah <strong>Toko Online ABC</strong>, platform e-commerce yang menjual berbagai produk dan membutuhkan sistem informasi sederhana untuk mengelola data toko, produk, pelanggan, transaksi, ulasan, serta keranjang belanja.
</p>
<p align="justify">
Proyek ini berfokus pada satu pertanyaan: <strong>bagaimana data e-commerce disimpan secara terstruktur dan diolah menjadi informasi yang berguna bagi pengelola toko?</strong> Untuk menjawabnya, saya membangun enam tabel yang saling berelasi, mengisinya dengan data contoh, lalu menyelesaikan 15 kebutuhan bisnis melalui query, view, dan stored procedure.
</p>
<p align="justify">
Data contoh mencakup 10 toko, 50 produk, 10 pelanggan, 20 transaksi, 100 ulasan, dan 100 entri keranjang. Cakupan analisisnya meliputi produk termahal, status toko official, metode pembayaran, rata-rata ulasan, ketersediaan stok, hingga poin pelanggan berdasarkan total belanja.
</p>

## 🗂️ Entity Relationship Diagram

```mermaid
erDiagram
    TrShop ||--o{ MsProduct : menjual
    MsProduct ||--o{ TrTransaction : dibeli
    TrCustomer ||--o{ TrTransaction : melakukan
    MsProduct ||--o{ TrReview : diulas
    MsProduct ||--o{ TrCart : disimpan
    TrCustomer ||--o{ TrCart : memiliki
    TrShop { varchar IDShop PK
        varchar Name
        varchar Owner
        int isOfficial
        varchar Address }
    MsProduct { int IDProduct PK
        varchar IDShop FK
        varchar Name
        int Stock
        int Price }
    TrCustomer { int IDCustomer PK
        varchar Name
        varchar PhoneNumber
        varchar Email }
    TrTransaction { varchar IDTransaction PK
        int IDProduct FK
        int IDCustomer FK
        datetime TransactionDate
        int Qty
        bigint TotalPrice
        bit Done
        varchar PaymentMethod }
    TrReview { int IDReview PK
        int IDProduct FK
        varchar Comment
        int Star }
    TrCart { int IDCart PK
        int IDProduct FK
        int IDCustomer FK }
```

## 🛠️ Langkah Pengerjaan dan Hasil

### 1. Memahami Kebutuhan

<p align="justify">
Tahap awal adalah membaca brief proyek untuk menentukan data yang harus disimpan dan informasi yang harus dihasilkan.
</p>

<p align="center"><img src="assets/project-brief.png" alt="Brief proyek" width="80%"></p>

### 2. Merancang dan Membangun Database

<p align="justify">
Melalui <a href="DDL.sql"><code>DDL.sql</code></a>, saya membuat database <code>shop</code> beserta enam tabelnya. Setiap tabel memiliki primary key, relasi antartabel dijaga dengan foreign key, dan nilai rating dibatasi 1 sampai 5 menggunakan check constraint.
</p>
<p align="justify">
<strong>Hasil:</strong> struktur database terbentuk sesuai diagram relasi di atas.
</p>

### 3. Mengisi Data

<p align="justify">
Pada file yang sama, data dimasukkan mulai dari tabel induk agar seluruh referensi foreign key terpenuhi, kemudian diperiksa kembali dengan <code>SELECT</code>.
</p>
<p align="justify">
<strong>Hasil:</strong> 290 baris data siap dianalisis.
</p>

### 4. Query Analisis

<p align="justify">
Seluruh kebutuhan diselesaikan di <a href="DML.sql"><code>DML.sql</code></a>. Query dasar dan analisis memanfaatkan pengurutan, penyaringan, penggabungan tabel, agregasi, serta fungsi teks dan tanggal.
</p>

| No | Kebutuhan | Teknik | Hasil |
|:-:|---|---|---|
| 1 | Dua barang termahal | `ORDER BY`, `LIMIT` | Computer dan Drum |
| 2 | Detail toko official | `RIGHT`, `ORDER BY` | 5 toko |
| 4 | Kode toko dan nama belakang pemilik | `CONCAT`, `SUBSTR`, `LOCATE` | 5 toko official |
| 5 | Produk dengan stok di atas 50 | `WHERE`, `CONCAT` | 14 produk |
| 6 | Toko dengan produk di atas Rp100.000 | `JOIN`, `CASE`, `DISTINCT` | 8 toko |
| 7 | Transaksi September dan November | `MONTH`, `DATE_FORMAT` | 4 transaksi |
| 8 | Pembayaran debit di toko official | `COUNT`, `GROUP BY` | 4 transaksi |
| 9 | Pelanggan dengan nama minimal tiga kata | `LIKE` | 5 pelanggan |

### 5. Membuat View

<p align="justify">
Untuk soal 3, saya membuat <code>vw_CreditCardDoneTransaction</code> agar transaksi kartu kredit yang sudah selesai dapat dipanggil tanpa menulis ulang kondisinya.
</p>
<p align="justify">
<strong>Hasil:</strong> 7 transaksi ditampilkan.
</p>

### 6. Membuat Stored Procedure

<p align="justify">
Kebutuhan yang bersifat berulang dikemas menjadi enam stored procedure, sehingga pengguna cukup memanggil nama procedure dan memberikan parameter bila diperlukan.
</p>

| No | Kebutuhan | Teknik | Hasil |
|:-:|---|---|---|
| 10 | `Search_Product` | Parameter, `JOIN` | Toko, stok, dan harga Tooth Brush |
| 11 | `GetAverageReviewByProductName` | `AVG` | Fidget Box: rata-rata 3,5 |
| 12 | `Search_Shop` | `LIKE` | Pencarian nama toko atau pemilik |
| 13 | `GetTotalStockAndSoldProduct` | Subquery, `SUM` | 20 produk yang memiliki transaksi |
| 14 | `CountProductInCustomerCart` | `COUNT`, `RIGHT JOIN` | Door: 6 pelanggan |
| 15 | `CalculateCustomerPoint` | Variabel, `CASE` | Christiana Willis Cockle: 100 poin |

## 🚀 Cara Menjalankan

1. Jalankan `DDL.sql` untuk membuat database, tabel, dan data.
2. Jalankan `DML.sql` untuk menjalankan query, view, dan stored procedure.

## 📁 Struktur Repositori

```
mysql-ecommerce-database/
├── assets/
├── DDL.sql
├── DML.sql
└── README.md
```

## 💡 Kesimpulan

<p align="justify">
Proyek ini melatih alur kerja database secara utuh, mulai dari memahami kebutuhan, merancang relasi, mengisi data, hingga mengolahnya menjadi informasi. Pengalaman ini menjadi fondasi saya untuk mendalami analisis data menggunakan SQL.
</p>

---

<p align="center"><strong>Yudha Alfarizi</strong><br>Mathematics Graduate (UNP) | Data Enthusiast<br><a href="https://github.com/YudhaAlfarizi">github.com/YudhaAlfarizi</a></p>
