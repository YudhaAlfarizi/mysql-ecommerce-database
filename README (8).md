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
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#5eead4','primaryTextColor':'#134e4a','primaryBorderColor':'#0f766e','tertiaryColor':'#fef3c7','edgeLabelBackground':'#fef3c7','lineColor':'#f59e0b','textColor':'#134e4a','nodeTextColor':'#134e4a','attributeBackgroundColorOdd':'#f0fdfa','attributeBackgroundColorEven':'#ccfbf1','fontFamily':'Segoe UI, Arial','fontSize':'14px'}}}%%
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

<p align="center"><sub>🖱️ Diagram bisa digeser dan diperbesar · 🔑 PK = Primary Key · 🔗 FK = Foreign Key</sub></p>

## 🛠️ Langkah Pengerjaan

### 1. Memahami Kebutuhan

<p align="justify">
Toko Online ABC memiliki platform e-commerce yang menjual berbagai produk kebutuhan sehari-hari. Sebagai programmer, saya bertugas membangun sistem informasi sederhana menggunakan MySQL untuk menampung data produk, toko, pelanggan, transaksi, dan ulasan. Sistem ini juga harus mampu menjawab permintaan informasi dari pengelola toko melalui query, view, dan stored procedure.
</p>

### 2. Merancang dan Membangun Database

<p align="justify">
Melalui <a href="DDL.sql"><code>DDL.sql</code></a>, saya membuat database <code>shop</code> beserta enam tabel. Setiap tabel memiliki primary key, relasi dijaga dengan foreign key, dan rating dibatasi 1 sampai 5 menggunakan check constraint.
</p>

### 3. Mengisi Data

<p align="justify">
Data dimasukkan mulai dari tabel induk agar referensi foreign key terpenuhi, lalu diperiksa dengan <code>SELECT</code>. Sebanyak 290 baris data siap diolah.
</p>

### 4. Menjawab Kebutuhan Bisnis

<p align="justify">
Seluruh soal diselesaikan di <a href="DML.sql"><code>DML.sql</code></a>. Rincian soal, query, hasil, dan penjelasannya tersaji di bawah ini.
</p>

## 📝 Soal, Query, dan Hasil

| Bagian | Materi | Soal |
|:-:|---|:-:|
| 🔵 A | Query Dasar dan Analisis | 1–2 |
| 🟣 B | View | 3 |
| 🟢 C | Query Lanjutan | 4–9 |
| 🔴 D | Stored Procedure | 10–15 |

---

## 🔍 Bagian A · Query Dasar dan Analisis

### <img src="https://img.shields.io/badge/SOAL-01-1d4ed8?style=for-the-badge" alt="Soal 1" align="center"> Dua Barang Termahal

**❓ Soal:** Tampilkan 2 barang termahal.

**💻 Query**

```sql
SELECT * FROM MsProduct ORDER BY Price DESC LIMIT 2;
```

**🔎 Penjelasan Query**

- `ORDER BY Price DESC` mengurutkan harga dari yang termahal.
- `LIMIT 2` hanya mengambil dua baris teratas.

**📋 Hasil (2 baris)**

| IDProduct | IDShop | Name | Stock | Price |
|---|---|---|---|---|
| 6 | SH223Y | Computer | 5 | 5000000 |
| 19 | SH483N | Drum | 5 | 2600000 |

> [!TIP]
> Computer menjadi produk termahal (Rp5.000.000), diikuti Drum (Rp2.600.000).

### <img src="https://img.shields.io/badge/SOAL-02-1d4ed8?style=for-the-badge" alt="Soal 2" align="center"> Toko Official

**❓ Soal:** Tampilkan detail toko yang sudah official diurutkan dari nama pemilik toko terbesar [A - Z].

**Catatan:**
1. Tidak boleh memakai kolom `isOfficial`.
2. Gunakan digit terakhir kolom `IDShop`: `Y` berarti official, `N` berarti tidak official.

**💻 Query**

```sql
SELECT * FROM trShop WHERE RIGHT(IDShop,1) = 'Y' ORDER BY Owner ASC;
```

**🔎 Penjelasan Query**

- `RIGHT(IDShop,1) = 'Y'` mengambil satu karakter terakhir kode toko sebagai penanda official.
- `ORDER BY Owner ASC` mengurutkan nama pemilik dari A ke Z.

**📋 Hasil (5 baris)**

| IDShop | Name | Owner | isOfficial | Address |
|---|---|---|---|---|
| SH102Y | Fushion Shop | Alex Fish | 1 | 89068 Fir Butte Rd, Eugene, OR, 97402 |
| SH223Y | Jaya Shop | Fred Wilson | 1 | 4932 Reuter St, Dearborn, MI, 48126 |
| SH592Y | Terang Shop | Mary Parkes | 1 | 7120 Crestwood Ave, Jenison, MI, 49428 |
| SH359Y | Surya Shop | Naomi Rockatansky | 1 | 4971 Good Luck Rd, Aynor, SC, 29511 |
| SH912Y | Buzz Shop | Sandie Doop | 1 | 5544 East Torino, Port Saint Lucie, FL, 34986 |

> [!TIP]
> Lima toko berstatus official karena kodenya berakhiran `Y`.

---

## 👁️ Bagian B · View

### <img src="https://img.shields.io/badge/SOAL-03-7c3aed?style=for-the-badge" alt="Soal 3" align="center"> View Transaksi Kartu Kredit

**❓ Soal:** Buatlah view bernama `vw_CreditCardDoneTransaction` yang menampilkan detail transaksi yang sudah selesai dan menggunakan Credit Card.

**💻 Query**

```sql
CREATE VIEW vw_CreditCardDoneTransaction
AS
SELECT * FROM trTransaction WHERE PaymentMethod = 'Credit Card' AND Done = 1;

SELECT * FROM vw_CreditCardDoneTransaction;
```

**🔎 Penjelasan Query**

- `CREATE VIEW` menyimpan query sebagai tabel virtual.
- Kondisi `PaymentMethod = 'Credit Card' AND Done = 1` menyaring transaksi kartu kredit yang selesai.

**📋 Hasil (7 baris)**

| IDTransaction | IDProduct | IDCustomer | TransactionDate | Qty | TotalPrice | Done | PaymentMethod |
|---|---|---|---|---|---|---|---|
| TR003 | 3 | 3 | 2018-02-23 20:45:56 | 1 | 12000 | 1 | Credit Card |
| TR004 | 4 | 4 | 2018-09-15 17:38:59 | 1 | 56000 | 1 | Credit Card |
| TR009 | 9 | 4 | 2018-08-27 01:38:12 | 1 | 760000 | 1 | Credit Card |
| TR011 | 31 | 6 | 2018-12-01 18:43:56 | 2 | 1080000 | 1 | Credit Card |
| TR014 | 34 | 9 | 2018-09-12 21:37:59 | 1 | 510000 | 1 | Credit Card |
| TR016 | 36 | 6 | 2018-07-24 15:24:21 | 2 | 680000 | 1 | Credit Card |
| TR018 | 38 | 8 | 2018-03-11 11:35:26 | 4 | 1520000 | 1 | Credit Card |

> [!TIP]
> Terdapat tujuh transaksi kartu kredit yang telah selesai.

---

## 📊 Bagian C · Query Lanjutan

### <img src="https://img.shields.io/badge/SOAL-04-0f766e?style=for-the-badge" alt="Soal 4" align="center"> Nama Pemilik Toko Official

**❓ Soal:** Tampilkan nama pemilik toko OFFICIAL dengan format `[kode toko + nama belakang pemilik toko]`.

**💻 Query**

```sql
SELECT CONCAT(IDShop, ' ', SUBSTR(Owner, LOCATE(' ', Owner), LENGTH(Owner))) AS 'Owner Name' FROM trShop WHERE isOfficial = 1;
```

**🔎 Penjelasan Query**

- `LOCATE` mencari posisi spasi, lalu `SUBSTR` mengambil teks mulai dari posisi tersebut.
- `CONCAT` menggabungkannya dengan kode toko. `isOfficial = 1` membatasi ke toko official.

**📋 Hasil (5 baris)**

| Owner Name |
|---|
| SH102Y Fish |
| SH223Y Wilson |
| SH359Y Rockatansky |
| SH592Y Parkes |
| SH912Y Doop |

> [!TIP]
> Kode toko digabung dengan nama belakang pemilik sebagai identitas ringkas.

### <img src="https://img.shields.io/badge/SOAL-05-0f766e?style=for-the-badge" alt="Soal 5" align="center"> Produk dengan Stok di Atas 50

**❓ Soal:** Tampilkan kode product, nama product, stock product, dan price dengan format `['Rp. ' + Price]` dari product yang memiliki stock lebih dari 50.

**💻 Query**

```sql
SELECT IDProduct, Name, Stock, CONCAT('Rp. ', Price) AS Price FROM MsProduct WHERE Stock > 50;
```

**🔎 Penjelasan Query**

- `WHERE Stock > 50` menyaring produk berdasarkan stok.
- `CONCAT('Rp. ', Price)` menambahkan awalan rupiah pada harga.

<details open>
<summary><b>📋 Hasil (14 baris), klik untuk menutup</b></summary>

| IDProduct | Name | Stock | Price |
|---|---|---|---|
| 1 | Fidget Spinner | 110 | Rp. 49000 |
| 2 | Fidget Box | 78 | Rp. 39000 |
| 4 | Lego | 103 | Rp. 56000 |
| 8 | Mouse | 98 | Rp. 340000 |
| 9 | Keyboard | 63 | Rp. 760000 |
| 10 | Earphone | 120 | Rp. 120000 |
| 13 | Tooth Brush | 81 | Rp. 140000 |
| 16 | Guitar | 70 | Rp. 550000 |
| 20 | Flute | 120 | Rp. 55000 |
| 27 | Paper | 100 | Rp. 1000 |
| 32 | Jersey | 55 | Rp. 450000 |
| 42 | Fork | 60 | Rp. 4000 |
| 43 | Spoon | 54 | Rp. 4500 |
| 45 | Chopsticks | 56 | Rp. 4000 |

</details>

> [!TIP]
> Sebanyak 14 produk memiliki stok di atas 50, dengan stok tertinggi 120 unit.

### <img src="https://img.shields.io/badge/SOAL-06-0f766e?style=for-the-badge" alt="Soal 6" align="center"> Toko dengan Produk di Atas Rp100.000

**❓ Soal:** Tampilkan kode toko, nama toko dengan format `nama_toko + official/non-official`, owner, dan alamat yang memiliki harga lebih dari 100000.

**💻 Query**

```sql
SELECT DISTINCT a.IDShop, CONCAT(a.Name, CASE WHEN isOfficial = 1 THEN ' (Official)' ELSE ' (Non-Official)' END) AS Name, Owner
FROM trShop a
JOIN MsProduct b ON a.IDShop = b.IDShop
WHERE Price > 100000;
```

**🔎 Penjelasan Query**

- `JOIN` menghubungkan toko dengan produknya, lalu `Price > 100000` menyaring harga.
- `CASE` memberi label Official atau Non-Official, dan `DISTINCT` mencegah toko tampil berulang.

<details open>
<summary><b>📋 Hasil (8 baris), klik untuk menutup</b></summary>

| IDShop | Name | Owner |
|---|---|---|
| SH102Y | Fushion Shop (Official) | Alex Fish |
| SH145N | Fortune Shop (Non-Official) | Clarke Platt |
| SH223Y | Jaya Shop (Official) | Fred Wilson |
| SH359Y | Surya Shop (Official) | Naomi Rockatansky |
| SH483N | Sinar Shop (Non-Official) | Jenna Vader |
| SH592Y | Terang Shop (Official) | Mary Parkes |
| SH778N | Inn Shop (Non-Official) | Suzanne Ball |
| SH832N | Deli Shop (Non-Official) | Alex Barker |

</details>

> [!TIP]
> Delapan dari sepuluh toko menjual setidaknya satu produk di atas Rp100.000.

### <img src="https://img.shields.io/badge/SOAL-07-0f766e?style=for-the-badge" alt="Soal 7" align="center"> Transaksi September dan November

**❓ Soal:** Tampilkan kode transaksi, kode product, kode customer, transaction date dengan format `dd mm yyyy`, qty, total price, dan payment method dari transaksi yang terjadi di bulan September dan November.

**💻 Query**

```sql
SELECT IDTransaction, IDProduct, IDCustomer, DATE_FORMAT(TransactionDate, '%d %M %Y') AS "Transaction Date", qty, totalprice, paymentmethod
FROM TrTransaction
WHERE MONTH(TransactionDate) IN (9, 11);
```

**🔎 Penjelasan Query**

- `MONTH(TransactionDate) IN (9, 11)` mengambil transaksi September dan November.
- `DATE_FORMAT` dengan `%d %M %Y` menampilkan tanggal dengan nama bulan.

**📋 Hasil (4 baris)**

| IDTransaction | IDProduct | IDCustomer | Transaction Date | qty | totalprice | paymentmethod |
|---|---|---|---|---|---|---|
| TR004 | 4 | 4 | 15 September 2018 | 1 | 56000 | Credit Card |
| TR012 | 32 | 7 | 25 November 2018 | 5 | 2250000 | Debit |
| TR014 | 34 | 9 | 12 September 2018 | 1 | 510000 | Credit Card |
| TR020 | 40 | 7 | 30 November 2018 | 1 | 280000 | Debit |

> [!TIP]
> Ada empat transaksi pada kedua bulan tersebut, masing-masing dua per bulan.

### <img src="https://img.shields.io/badge/SOAL-08-0f766e?style=for-the-badge" alt="Soal 8" align="center"> Pembayaran Debit di Toko Official

**❓ Soal:** Tampilkan nama metode transaksi dan jumlah transaksi yang menggunakan metode debit (`Payment Count`) dari toko yang sudah official.

**💻 Query**

```sql
SELECT PaymentMethod, COUNT(IDTransaction) AS 'Payment Count'
FROM TrTransaction
JOIN MsProduct ON TrTransaction.IDProduct = MsProduct.IDProduct
JOIN TrShop ON MsProduct.IDShop = TrShop.IDShop
WHERE isOfficial = 1 AND PaymentMethod = 'Debit'
GROUP BY PaymentMethod;
```

**🔎 Penjelasan Query**

- Dua `JOIN` menghubungkan transaksi, produk, dan toko.
- `WHERE` menyaring Debit di toko official, lalu `COUNT` dan `GROUP BY` menghitung jumlahnya.

**📋 Hasil (1 baris)**

| PaymentMethod | Payment Count |
|---|---|
| Debit | 4 |

> [!TIP]
> Toko official menerima empat transaksi dengan metode Debit.

### <img src="https://img.shields.io/badge/SOAL-09-0f766e?style=for-the-badge" alt="Soal 9" align="center"> Pelanggan dengan Nama Tiga Kata

**❓ Soal:** Tampilkan kode customer, nama customer, PhoneNumber, dan email yang memiliki nama dengan minimal 3 kata.

**💻 Query**

```sql
SELECT IDCustomer, Name, PhoneNumber, Email
FROM TrCustomer
WHERE Name LIKE '% % %';
```

**🔎 Penjelasan Query**

- Pola `'% % %'` mencari nama yang memiliki minimal dua spasi, artinya minimal tiga kata.

**📋 Hasil (5 baris)**

| IDCustomer | Name | PhoneNumber | Email |
|---|---|---|---|
| 1 | Christiana Willis Cockle | 202-555-0106 | christiana@email.com |
| 3 | Suzanne Jones Greenway | 202-555-0102 | suzanne@email.com |
| 5 | Beth Giantbulb Barlow | 202-555-0140 | beth@email.com |
| 7 | Jeff Ferguson Platt | 202-555-0120 | jeff@email.com |
| 9 | Charlotte Donaldson Hemingway | 202-555-0270 | charlotte@email.com |

> [!TIP]
> Lima pelanggan memiliki nama minimal tiga kata.

---

## ⚙️ Bagian D · Stored Procedure

### <img src="https://img.shields.io/badge/SOAL-10-be123c?style=for-the-badge" alt="Soal 10" align="center"> Search_Product

**❓ Soal:** Buatlah Stored Procedure bernama `Search_Product` yang menerima input/parameter nama barang, lalu menampilkan nama toko yang menjual barang tersebut, kode barang, nama barang, stock, dan harga.

**💻 Query**

```sql
DELIMITER $$
CREATE PROCEDURE Search_Product(IN Input_param VARCHAR(255))
BEGIN
    SELECT b.Name as 'Shop Name', a.IDProduct as 'Product ID', a.Name as 'Product Name', a.Stock, a.Price
    FROM MsProduct a
    JOIN TrShop b ON a.idshop = b.IDShop
    WHERE a.Name = Input_param;
END $$
DELIMITER ;

CALL Search_Product('Tooth brush');
```

**🔎 Penjelasan Query**

- `Input_param` menerima nama barang dari perintah `CALL`.
- `JOIN` mengambil nama toko, dan `WHERE` mencocokkan nama produk.

**📋 Hasil (1 baris)**

| Shop Name | Product ID | Product Name | Stock | Price |
|---|---|---|---|---|
| Surya Shop | 13 | Tooth Brush | 81 | 140000 |

> [!TIP]
> Tooth Brush dijual oleh Surya Shop dengan stok 81 unit.

### <img src="https://img.shields.io/badge/SOAL-11-be123c?style=for-the-badge" alt="Soal 11" align="center"> GetAverageReviewByProductName

**❓ Soal:** Buatlah Stored Procedure bernama `GetAverageReviewByProductName` yang menerima input/parameter nama product, yang berfungsi untuk menampilkan nama product dan rata-rata review star dari nama barang yang diinput.

**💻 Query**

```sql
DELIMITER $$
CREATE PROCEDURE GetAverageReviewByProductName(IN Input_param VARCHAR(255))
BEGIN
    SELECT b.Name as 'Product Name', AVG(a.Star) as 'Average Review Star'
    FROM TrReview a
    JOIN MsProduct b ON a.IDProduct = b.IDProduct
    WHERE b.Name = Input_param
    GROUP BY b.Name;
END $$
DELIMITER ;

CALL GetAverageReviewByProductName ('Fidget Box');
```

**🔎 Penjelasan Query**

- `JOIN` menghubungkan ulasan dengan produk.
- `AVG(a.Star)` menghitung rata-rata rating, dikelompokkan dengan `GROUP BY`.

**📋 Hasil (1 baris)**

| Product Name | Average Review Star |
|---|---|
| Fidget Box | 3.5000 |

> [!TIP]
> Fidget Box memperoleh rata-rata 3,5 dari skala 5.

### <img src="https://img.shields.io/badge/SOAL-12-be123c?style=for-the-badge" alt="Soal 12" align="center"> Search_Shop

**❓ Soal:** Buatlah Stored Procedure bernama `Search_Shop` yang menerima input/parameter nama toko ATAU nama owner, yang berfungsi untuk menampilkan data toko sesuai dengan toko/owner yang diinput.

**💻 Query**

```sql
DELIMITER $$
CREATE PROCEDURE Search_Shop(IN Input_param VARCHAR(255))
BEGIN
    SELECT * FROM TrShop
    WHERE Name LIKE concat('%', Input_param, '%') OR 
    Owner LIKE concat('%', Input_param, '%');
END $$
DELIMITER ;

CALL Search_Shop ('Nao');
```

**🔎 Penjelasan Query**

- `CONCAT('%', Input_param, '%')` memungkinkan pencarian dengan sebagian kata.
- `OR` membuat pencarian berlaku untuk nama toko maupun nama pemilik.

**📋 Hasil (1 baris)**

| IDShop | Name | Owner | isOfficial | Address |
|---|---|---|---|---|
| SH359Y | Surya Shop | Naomi Rockatansky | 1 | 4971 Good Luck Rd, Aynor, SC, 29511 |

> [!TIP]
> Kata kunci `Nao` menemukan Surya Shop milik Naomi Rockatansky.

### <img src="https://img.shields.io/badge/SOAL-13-be123c?style=for-the-badge" alt="Soal 13" align="center"> GetTotalStockAndSoldProduct

**❓ Soal:** Buatlah Stored Procedure bernama `GetTotalStockAndSoldProduct` tanpa input/parameter, yang berfungsi untuk menampilkan seluruh detail product dan `[Total Stock + Sold]`.

**Keterangan:** `Total Stock + Sold` = total stock product + jumlah product tersebut yang telah dijual.

**💻 Query**

```sql
DELIMITER $$
CREATE PROCEDURE GetTotalStockAndSoldProduct()
BEGIN
    SELECT b.IDProduct, b.IDShop, b.Name, b.Price, (b.Stock + a.TotalQty) AS 'Total Stock + Sold'
    FROM (
        SELECT IDProduct, COALESCE(SUM(Qty), 0) AS TotalQty -- NULL
        FROM TrTransaction
        GROUP BY IDProduct
    ) a
    JOIN MsProduct b ON a.IDProduct = b.IDProduct;
END $$
DELIMITER ;

CALL GetTotalStockAndSoldProduct();
```

**🔎 Penjelasan Query**

- Subquery menjumlahkan `Qty` terjual per produk dengan `SUM`.
- Hasilnya digabung dengan `MsProduct` lalu ditambahkan ke `Stock`. `JOIN` hanya menampilkan produk yang memiliki transaksi.

<details open>
<summary><b>📋 Hasil (20 baris), klik untuk menutup</b></summary>

| IDProduct | IDShop | Name | Price | Total Stock + Sold |
|---|---|---|---|---|
| 1 | SH145N | Fidget Spinner | 49000 | 112 |
| 2 | SH145N | Fidget Box | 39000 | 79 |
| 3 | SH145N | Slime | 12000 | 41 |
| 4 | SH145N | Lego | 56000 | 104 |
| 5 | SH145N | Gundam Master Grade | 405000 | 7 |
| 6 | SH223Y | Computer | 5000000 | 6 |
| 7 | SH223Y | VGA | 1000000 | 28 |
| 8 | SH223Y | Mouse | 340000 | 101 |
| 9 | SH223Y | Keyboard | 760000 | 64 |
| 10 | SH223Y | Earphone | 120000 | 122 |
| 31 | SH778N | Racket | 540000 | 17 |
| 32 | SH778N | Jersey | 450000 | 60 |
| 33 | SH778N | Headband | 35000 | 32 |
| 34 | SH778N | Shoes | 510000 | 8 |
| 35 | SH778N | Socks | 10000 | 15 |
| 36 | SH832N | T-Shirt | 340000 | 10 |
| 37 | SH832N | Shirt | 185000 | 18 |
| 38 | SH832N | Trousers | 380000 | 11 |
| 39 | SH832N | Tie | 60000 | 21 |
| 40 | SH832N | Jacket | 280000 | 6 |

</details>

> [!TIP]
> Hasil memuat 20 produk yang memiliki transaksi. Jumlah terjual mencakup seluruh transaksi, termasuk yang belum selesai.

### <img src="https://img.shields.io/badge/SOAL-14-be123c?style=for-the-badge" alt="Soal 14" align="center"> CountProductInCustomerCart

**❓ Soal:** Buatlah Stored Procedure bernama `CountProductInCustomerCart` yang menerima parameter nama product, yang berfungsi untuk menampilkan nama product dan `[Count Customer]`, yaitu jumlah customer yang menyimpan product tersebut di cart.

**💻 Query**

```sql
DELIMITER $$
CREATE PROCEDURE CountProductInCustomerCart(IN Name VARCHAR(255))
BEGIN
    SELECT b.Name, COALESCE(a.CountCustomer, 0) AS 'Count Customer'
    FROM (
        SELECT IDProduct, COUNT(IDCustomer) AS CountCustomer
        FROM TrCart
        GROUP BY IDProduct
    ) a
    RIGHT JOIN MsProduct b ON a.IDProduct = b.IDProduct
    WHERE b.Name = Name;
END $$
DELIMITER ;

CALL CountProductInCustomerCart('Door');
```

**🔎 Penjelasan Query**

- Subquery menghitung `IDCustomer` pada keranjang untuk setiap produk.
- `RIGHT JOIN` mempertahankan produk yang belum ada di keranjang, dan `COALESCE` mengubah `NULL` menjadi 0.
- Pada `WHERE b.Name = Name`, `Name` tanpa awalan merujuk ke parameter procedure.

**📋 Hasil (1 baris)**

| Name | Count Customer |
|---|---|
| Door | 6 |

> [!TIP]
> Produk Door tersimpan di keranjang enam pelanggan.

### <img src="https://img.shields.io/badge/SOAL-15-be123c?style=for-the-badge" alt="Soal 15" align="center"> CalculateCustomerPoint

**❓ Soal:** Buatlah Stored Procedure bernama `CalculateCustomerPoint` yang menerima input/parameter nama customer, yang berfungsi untuk memberikan poin kepada customer yang telah menghabiskan uang untuk berbelanja, dengan ketentuan berikut:

1. Belanja < Rp100.000 mendapat poin **0**.
2. Belanja Rp100.000 – Rp499.000 mendapat poin **20**.
3. Belanja Rp500.000 – Rp999.000 mendapat poin **50**.
4. Belanja > Rp1.000.000 mendapat poin **100**.

**💻 Query**

```sql
DELIMITER $$
CREATE PROCEDURE CalculateCustomerPoint(IN Customer_Name VARCHAR(255))
BEGIN
DECLARE Total_Spending BIGINT;

SET Total_Spending = (SELECT SUM(TotalPrice) FROM TrTransaction a JOIN TrCustomer b ON a.IDCustomer = b.IDCustomer WHERE Name = Customer_Name GROUP BY a.IDCustomer);

SELECT CASE
  WHEN Total_Spending < 100000 OR Total_Spending IS NULL THEN 0
  WHEN Total_Spending >= 100000 AND Total_Spending < 500000 THEN 20
  WHEN Total_Spending >= 500000 AND Total_Spending < 1000000 THEN 50 -- <= 999999
  ELSE 100
END AS Point;
END$$
DELIMITER ;

CALL CalculateCustomerPoint('Christiana Willis Cockle');
```

**🔎 Penjelasan Query**

- `DECLARE` dan `SET` menyimpan total belanja pelanggan ke variabel `Total_Spending`.
- `CASE` menentukan poin berdasarkan total tersebut. Pelanggan tanpa transaksi mendapat 0.

**📋 Hasil (1 baris)**

| Point |
|---|
| 100 |

> [!TIP]
> Christiana Willis Cockle berbelanja Rp5.098.000, sehingga mendapat 100 poin.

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

<p align="center"><img src="assets/codingstudio-logo.png" alt="Coding Studio" width="220"></p>
