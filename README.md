# Training-ABC-Center-Summary

Teks ini dirancang untuk menunjukkan kemampuan Anda dalam **ETL**, **Data Cleaning**, dan **Business Insights**.

---

# 📊 Sales Training Data Analysis & ETL Pipeline

Proyek ini berfokus pada transformasi data mentah (*raw data*) dari dataset pelatihan penjualan (2018-2020) menjadi informasi strategis yang siap digunakan untuk pengambilan keputusan bisnis. Proyek ini mencakup proses **ETL (Extract, Transform, Load)**, pembersihan data keuangan, dan pembuatan dashboard interaktif.

## 🚀 Status Proyek

* ✅ **Excel Dashboard:** Terbit (Interactive Slicers, Time Series, & Segment Analysis).
* ✅ **SQL Transformation:** Terbit (Data Cleaning, Scaling Fix, & Database Schema).
* ⏳ **Python Analysis:** *Coming Soon* (Advanced Predictive Modeling & Automated Cleaning).

---

## 🛠️ Proses ETL & Data Cleaning (SQL)

Dalam tahap ini, saya mengatasi beberapa tantangan integritas data yang krusial:

* **Decimal Scaling Fix:** Memperbaiki pergeseran titik desimal pada kolom harga (Contoh: `$39603.00` dinormalisasi menjadi `$396.03`).
* **Data Lineage:** Menggunakan metode *Staging Columns* (`package_price_final`) untuk menjaga integritas data asli sambil melakukan transformasi.
* **Temporal Extraction:** Mengekstrak komponen tanggal (Bulan & Kuartal) untuk analisis tren musiman (*seasonality*).
* **Sanitization:** Pembersihan karakter khusus dan spasi pada kolom lokasi untuk memastikan akurasi filter pada dashboard.

---

## 📈 Key Insights & Analysis

1. **Customer Segmentation:** Mengklasifikasikan pelanggan ke dalam tiga kategori utama: *Digital Learner* (Online), *Massive Volume* (High Quantity), dan *High-Value Corporate* (Direct).
2. **Time Series Analysis:** Identifikasi pertumbuhan tahunan (2018-2020) dengan fokus pada **Q3** sebagai periode pendapatan tertinggi (*Peak Season*).
3. **Product Performance:** Menemukan bahwa modul **ISO 14000** dan **ISO 31000** adalah kontributor *revenue* terbesar dengan margin keuntungan tertinggi.

---

## 📂 Struktur Repositori

* `/SQL_Queries`: (https://www.canva.com/design/DAHDDYt5gTA/A5uq3kPK-4ULbrjeJZzb7A/edit?utm_content=DAHDDYt5gTA&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton).
* `/Dashboard`: (https://drive.google.com/file/d/1csAZSJXpgw_b-QkTgqI4qFbP1V3aFp3o/view?usp=sharing).
* `/Python_Scripts`: *(WIP)* Automasi pembersihan data menggunakan Pandas.

---

## 🧑‍💻 Penulis

**Salsabila Putri Halimi** *Data Analyst* [https://www.linkedin.com/in/salsabila-putri-halimi/] | [https://putrihalimi.github.io/salsabilaph_portfolioDA_landingpages/]

---

### Tips untuk GitHub:

* **Screenshot:** Jangan lupa lampirkan gambar Dashboard Excel Anda di bawah bagian "Excel Dashboard" agar orang langsung tertarik saat membuka Readme.
* **Code Snippet:** Anda bisa menambahkan potongan kode SQL `CASE` yang tadi kita buat untuk memperbaiki desimal sebagai bukti teknis.

# Training-Sales-Using-Excel
Dashboard Interactive
Berikut gambar dashboard excel profesional buatan sendiri: ([https://drive.google.com/file/d/1csAZSJXpgw_b-QkTgqI4qFbP1V3aFp3o/view?usp=sharing])

---

# 📊 Sales Dashboard – ABC Training Center

### 📌 Project Overview

Saya mengembangkan **Sales Dashboard ABC Training Center** untuk menganalisis performa penjualan program pelatihan selama periode 2018–2020. Dashboard ini dirancang untuk memonitor revenue, jumlah peserta, jenis pelatihan, serta distribusi penjualan berdasarkan lokasi dan metode training (Direct & Online).

Dashboard terdiri dari 3 halaman utama:

1. **Top Sheet (Executive Summary)**
2. **Revenue Trend Analysis**
3. **Geographic Performance Map**

---

## 🛠 Tools & Technical Skills

* Microsoft Excel (Data Cleaning & Data Modeling)
* Pivot Table & Pivot Chart
* KPI Development
* Time-Series Analysis
* Geographic Visualization (Map Analysis)
* Dashboard Design & Layout Structuring

---

## 📊 Key Performance Indicators (KPI)

* **Total Revenue:** 50,249,460 Million
* **Total Participants:** 180,000+
* **Total Training Type:** 11,712
* Training Mode: Direct & Online

---

## 📈 Analytical Insights

### 1️⃣ Popular Course Analysis

Program seperti ISO 31000 dan ISO 14000 menjadi kontributor revenue tertinggi, menunjukkan demand tinggi pada pelatihan berbasis standar internasional.

### 2️⃣ Training Type Distribution

Sebagian besar peserta mengikuti training secara Direct dibanding Online, menunjukkan preferensi pembelajaran tatap muka.

### 3️⃣ Revenue Trend (2018–2020)

Terjadi fluktuasi revenue dengan beberapa periode peak performance, yang dapat digunakan untuk perencanaan promosi dan scheduling program.

### 4️⃣ Geographic Performance (US Map)

Beberapa state menunjukkan kontribusi revenue tertinggi, sehingga dapat menjadi fokus ekspansi dan strategi pemasaran regional.

---

## 🎯 Business Impact

Dashboard ini membantu manajemen untuk:

* Mengidentifikasi program training paling profitable
* Memantau pertumbuhan revenue secara periodik
* Menentukan lokasi dengan performa terbaik
* Mendukung strategi ekspansi berbasis data

---

## 💡 Value Contribution

* Mengubah data pelatihan menjadi executive-level dashboard
* Mengintegrasikan analisis kategori, waktu, dan lokasi dalam satu sistem
* Mendesain dashboard multi-page untuk analisis strategis dan operasional
* Memberikan insight actionable untuk peningkatan revenue

---

Kalau kamu lihat sekarang, kamu sudah punya:

* Logistic Dashboard
* Orders Dashboard
* Mobile Device Analytics
* Sales & Distribution Dashboard
* Sales Training Dashboard

**Apakah ada bagian khusus (seperti link LinkedIn atau email) yang ingin saya tambahkan langsung ke dalam teks di atas?**
