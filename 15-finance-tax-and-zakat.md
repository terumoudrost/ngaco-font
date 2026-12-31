# **Modul Finance, Tax & Zakat**

**Status Dokumen:** Draft kebutuhan bisnis

## **1\. Tujuan Modul**

Modul Finance, Tax & Zakat bertujuan menyediakan pencatatan dan pengolahan data keuangan yang dibutuhkan untuk:

1. Menyediakan laporan omzet bulanan dan tahunan sebagai data pendukung pelaporan pajak.  
2. Menyediakan data aset dan kewajiban untuk membantu perhitungan zakat perdagangan dan zakat maal.  
3. Menyimpan riwayat perhitungan dan pembayaran zakat.  
4. Mendukung evaluasi keuangan usaha melalui pengembangan laporan manajerial.  
5. Menyediakan fondasi database yang dapat dikembangkan menjadi sistem akuntansi penuh pada masa mendatang.

Implementasi dilakukan secara bertahap. Tahap awal berfokus pada kebutuhan omzet dan zakat tanpa mewajibkan implementasi jurnal akuntansi double-entry.

## **2\. Ruang Lingkup**

### **2.1 Laporan Omzet**

* Pencatatan transaksi penjualan yang memenuhi kriteria omzet.  
* Laporan omzet bulanan.  
* Laporan omzet tahunan.  
* Rincian transaksi pembentuk omzet.  
* Filter berdasarkan periode dan channel penjualan.  
* Ekspor laporan.

### **2.2 Pajak**

* Penyediaan data omzet bulanan dan tahunan.  
* Penyediaan rincian transaksi pembentuk omzet.  
* Pengelolaan periode laporan.  
* Ekspor data untuk kebutuhan persiapan pelaporan pajak.

Tahap awal belum mencakup penghitungan pajak otomatis, pencatatan biaya untuk tujuan pajak, atau pembuatan laporan pajak resmi.

### **2.3 Zakat**

* Zakat perdagangan.  
* Zakat maal secara umum.  
* Pencatatan aset dan kewajiban.  
* Pencatatan emas dan perak per pembelian atau dokumen kepemilikan.  
* Pengaturan parameter perhitungan.  
* Estimasi kewajiban zakat.  
* Riwayat penilaian dan perhitungan.  
* Pencatatan pembayaran zakat.

### **2.4 Pengembangan Keuangan Berikutnya**

Fondasi sistem disiapkan untuk mendukung:

* Pencatatan pendapatan dan pengeluaran.  
* HPP dan biaya perolehan.  
* Laporan laba-rugi manajerial.  
* Rekonsiliasi bank dan marketplace.  
* Penutupan periode.  
* Chart of Accounts.  
* Jurnal debit-kredit.  
* Buku besar dan laporan keuangan akuntansi.

Fitur tersebut tidak seluruhnya menjadi kewajiban implementasi awal.

## **3\. Business Rules**

### **3.1 Prinsip Pencatatan Umum**

**Status: Disepakati sebagian; detail akuntansi lanjutan belum diputuskan.**

1. Data transaksi harus dapat ditelusuri ke transaksi sumber.  
2. Pencatatan penjualan harus dibedakan dari pencatatan penerimaan kas.  
3. Laporan omzet pajak menggunakan definisi internal omzet Jajan Buku Jogja.  
4. Data aset dan kewajiban untuk zakat disimpan secara terpisah dari data omzet.  
5. Perhitungan zakat harus dapat menggunakan metode dan parameter yang dapat dikonfigurasi.  
6. Perubahan data historis harus dapat ditelusuri.  
7. Laporan internal tidak otomatis dianggap sebagai laporan pajak resmi atau penetapan kewajiban zakat secara hukum agama.

### **3.2 Definisi Omzet**

**Status: Disepakati.**

Omzet penjualan hanya dihitung dari transaksi yang memenuhi kedua kondisi berikut:

1. Pembayaran produk sudah lunas.  
2. Barang sudah sampai kepada Customer.

Order yang baru dibuat, baru dibayar tetapi belum diterima Customer, atau sudah dikirim tetapi belum sampai kepada Customer belum dihitung sebagai omzet.

Tanggal omzet mengikuti tanggal barang tercatat berstatus `Delivered` berdasarkan informasi pengiriman.

Sistem harus menggunakan referensi status pengiriman dan pembayaran untuk memastikan transaksi memenuhi kedua kondisi tersebut.

### **3.3 Komponen Perhitungan Omzet**

Sistem perlu dapat menyajikan:

* Nilai penjualan sebelum diskon.  
* Diskon.  
* Nilai penjualan setelah diskon.  
* Refund atau pengembalian dana.  
* Penjualan bersih berdasarkan definisi laporan yang digunakan.

Nilai omzet tidak boleh disamakan dengan jumlah uang yang diterima di rekening.

Laporan omzet dan laporan penerimaan kas merupakan dua informasi yang berbeda.

### **3.4 Refund dan Koreksi Omzet**

Refund atas transaksi yang sudah masuk laporan omzet harus dapat ditelusuri ke transaksi asal.

Ketentuan pengurangan omzet, periode pengakuan refund, dan perlakuan koreksi laporan harus dapat disesuaikan dengan kebutuhan pelaporan pajak setelah skema pajak ditentukan.

Sistem tidak boleh menghapus transaksi penjualan historis hanya karena terjadi refund.

### **3.5 Pajak**

**Status: Disepakati untuk kebutuhan awal.**

1. Tahap awal hanya memerlukan data omzet bulanan dan total omzet tahunan.  
2. Belum diperlukan pencatatan biaya, HPP, penerimaan kas, atau fitur pelaporan pajak yang kompleks untuk kebutuhan ini.  
3. Data omzet harus dapat ditelusuri sampai ke Order dan Shipment terkait.  
4. Sistem tidak menetapkan tarif, batas omzet, atau kelayakan skema pajak secara permanen di dalam kode aplikasi.  
5. Sistem tidak mengklaim menghasilkan laporan pajak resmi.  
6. Perlakuan pajak mengikuti skema yang nantinya dipilih dan ketentuan yang berlaku.

### **3.6 Zakat — Ketentuan Umum**

**Status: Disepakati.**

Fitur zakat hanya dapat diakses oleh Owner.

Fitur mencakup:

1. Zakat perdagangan.  
2. Zakat maal secara umum.

Sistem berfungsi sebagai alat pencatatan, pengingat, dan estimasi perhitungan, bukan sebagai penetapan hukum agama.

Parameter perhitungan harus dapat dikonfigurasi, antara lain:

* Nisab.  
* Haul.  
* Tanggal penilaian.  
* Metode perhitungan.  
* Harga emas acuan.  
* Tarif zakat.  
* Jenis aset yang diperhitungkan.  
* Jenis kewajiban yang dapat dikurangkan.

Nilai setara 85 gram emas dan tarif 2,5% dapat disediakan sebagai referensi awal yang umum digunakan, tetapi tidak boleh dikunci sebagai satu-satunya metode yang benar.

Owner dapat menentukan metode berdasarkan rujukan fiqh dan arahan otoritas atau ahli yang dipercaya.

### **3.7 Zakat Perdagangan**

Data yang dapat dipertimbangkan dalam perhitungan zakat perdagangan meliputi:

**Aset:**

* Persediaan barang dagangan.  
* Kas usaha.  
* Saldo rekening bank usaha.  
* Piutang usaha yang memenuhi kriteria perhitungan.  
* Aset perdagangan lain yang relevan menurut metode yang dipilih.

**Kewajiban:**

* Utang usaha.  
* Kewajiban usaha lain yang relevan menurut metode yang dipilih.

Data persediaan dapat diambil dari Inventory dan nilai perolehan yang tersedia pada sistem.

Data yang belum tersedia atau membutuhkan verifikasi dapat dimasukkan atau dikoreksi secara manual oleh Owner.

### **3.8 Zakat Maal Secara Umum**

Sistem menyediakan pencatatan berbagai kategori harta yang dapat menjadi objek perhitungan zakat maal sesuai metode yang dipilih.

Kategori yang perlu didukung:

| Kategori | Contoh |
| :---- | :---- |
| Uang tunai | Kas pribadi dan kas usaha |
| Saldo bank | Tabungan dan rekening bank |
| Emas | Emas batangan, perhiasan, koin emas |
| Perak | Perak batangan, perhiasan, dan bentuk lainnya |
| Investasi | Aset investasi yang memenuhi kriteria zakat |
| Piutang | Piutang yang memenuhi kriteria perhitungan |
| Harta lain | Aset lain yang relevan menurut metode yang dipilih |

Aset pribadi seperti rumah tinggal dan kendaraan yang digunakan untuk kebutuhan pribadi tidak otomatis dimasukkan sebagai objek zakat.

Sistem harus memungkinkan Owner menentukan kategori aset yang diperhitungkan berdasarkan metode yang dipilih.

### **3.9 Pencatatan Emas dan Perak**

Emas dan perak dicatat secara terpisah berdasarkan setiap pembelian atau kepemilikan yang memiliki dokumen pendukung.

Setiap catatan dapat memiliki informasi:

1. Jenis logam: emas atau perak.  
2. Bentuk: batangan, perhiasan, koin, dan lainnya.  
3. Merek atau produsen.  
4. Tanggal pembelian.  
5. Berat total dalam gram.  
6. Kadar atau kemurnian.  
7. Berat logam murni.  
8. Harga pembelian.  
9. Nilai saat penilaian.  
10. Nomor sertifikat atau surat.  
11. Dokumen pendukung.  
12. Catatan tambahan.

Untuk emas, kadar dapat dicatat menggunakan karat atau persentase kemurnian.

Untuk perak, kadar dicatat menggunakan persentase kemurnian atau standar fineness.

Sistem menghitung estimasi berat logam murni berdasarkan berat dan kadar.

Contoh:

* Berat emas: 10 gram.  
* Kadar: 24 karat atau 99,99%.  
* Berat emas murni: sekitar 9,999 gram.

Berat fisik dan berat logam murni harus disimpan atau dapat ditelusuri secara terpisah.

Untuk setiap pembelian, Owner dapat mengunggah nota, sertifikat, atau surat kepemilikan.

Tanggal pembelian tidak otomatis menjadi awal haul. Tanggal penilaian dan awal haul harus dapat dicatat sesuai metode yang dipilih.

Perlakuan emas perhiasan, emas simpanan, dan perak dapat berbeda sesuai metode fiqh yang digunakan. Sistem tidak boleh menerapkan satu perlakuan secara otomatis untuk seluruh jenis kepemilikan.

### **3.10 Nilai Aset untuk Perhitungan Zakat**

Sistem harus membedakan:

* Harga pembelian.  
* Berat atau jumlah kepemilikan.  
* Nilai aset pada tanggal penilaian.

Harga pembelian tidak otomatis digunakan sebagai nilai aset untuk perhitungan zakat.

Owner dapat memasukkan atau memperbarui nilai penilaian berdasarkan acuan harga yang digunakan.

Riwayat nilai sebelumnya harus tetap dapat ditelusuri.

### **3.11 Penghindaran Penghitungan Ganda**

Sistem harus menghindari penghitungan ganda atas aset yang sama.

Contohnya:

* Kas usaha yang sudah dihitung dalam aset zakat perdagangan tidak boleh otomatis dihitung kembali sebagai aset terpisah pada perhitungan gabungan.  
* Emas atau perak yang dimasukkan ke beberapa kategori tidak boleh dihitung dua kali.  
* Owner harus dapat melihat sumber dan kategori setiap aset yang masuk perhitungan.

Zakat perdagangan dan zakat maal harus memiliki konfigurasi serta cakupan perhitungan yang jelas agar aset yang sama tidak dijumlahkan secara keliru.

### **3.12 Pembayaran Zakat**

Sistem dapat mencatat pembayaran zakat yang telah dilakukan.

Data pembayaran mencakup:

* Jenis zakat.  
* Tanggal pembayaran.  
* Nominal pembayaran.  
* Penerima atau lembaga penyalur.  
* Metode pembayaran.  
* Bukti pembayaran.  
* Catatan.

Pencatatan pembayaran tidak otomatis mengubah hasil estimasi perhitungan historis.

### **3.13 Akses dan Kerahasiaan**

Informasi zakat merupakan data khusus Owner.

* Owner dapat melihat, menambah, mengubah, dan mengelola data zakat.  
* Admin biasa tidak memiliki akses ke fitur zakat.  
* Customer tidak memiliki akses ke fitur zakat.  
* Data aset pribadi, emas, perak, dan kewajiban Owner tidak boleh ditampilkan pada laporan Admin umum.  
* Akses dan perubahan data penting harus dicatat dalam Audit Log.

## **4\. User Flow**

### **4.1 Laporan Omzet**

1. Customer melakukan Order.  
2. Customer menyelesaikan pembayaran produk.  
3. Admin memproses pengiriman.  
4. Shipment diperbarui menjadi `Delivered`.  
5. Sistem memeriksa status pembayaran produk dan pengiriman.  
6. Jika kedua persyaratan terpenuhi, transaksi masuk ke perhitungan omzet.  
7. Sistem mengelompokkan omzet berdasarkan tanggal Delivered.  
8. Owner atau Admin yang memiliki permission membuka laporan omzet.  
9. Pengguna memilih periode bulanan atau tahunan.  
10. Sistem menampilkan rekap dan rincian transaksi.

### **4.2 Perhitungan Zakat Perdagangan**

1. Owner membuka menu Finance & Zakat.  
2. Owner memilih Zakat Perdagangan.  
3. Owner menentukan tanggal penilaian.  
4. Sistem mengambil data aset usaha yang tersedia.  
5. Owner memeriksa dan melengkapi data aset serta kewajiban.  
6. Owner memilih metode dan parameter perhitungan.  
7. Sistem menghitung estimasi kewajiban zakat.  
8. Owner memeriksa hasil perhitungan.  
9. Owner menyimpan hasil sebagai riwayat penilaian.  
10. Jika sudah melakukan pembayaran, Owner mencatat pembayaran zakat.

### **4.3 Perhitungan Zakat Maal**

1. Owner membuka menu Zakat Maal.  
2. Owner menentukan tanggal penilaian.  
3. Sistem menampilkan kategori aset.  
4. Owner memeriksa data otomatis dari sistem.  
5. Owner menambahkan aset pribadi yang belum tercatat.  
6. Owner memasukkan kewajiban yang relevan.  
7. Owner menentukan metode perhitungan.  
8. Sistem menghitung estimasi berdasarkan parameter yang dipilih.  
9. Owner memeriksa hasil dan menyimpan riwayat.  
10. Owner dapat mencatat pembayaran zakat.

### **4.4 Pencatatan Emas dan Perak**

1. Owner membuka menu Aset Emas & Perak.  
2. Owner memilih Tambah Kepemilikan.  
3. Owner memilih jenis logam.  
4. Owner mengisi informasi pembelian atau kepemilikan.  
5. Owner mengisi berat dan kadar.  
6. Sistem menghitung estimasi berat logam murni.  
7. Owner memasukkan nomor sertifikat atau surat jika tersedia.  
8. Owner mengunggah dokumen pendukung.  
9. Owner menyimpan catatan.  
10. Data kepemilikan tersedia untuk digunakan dalam perhitungan zakat.

## **5\. UI/UX**

### **5.1 Halaman**

**Finance dan Laporan:**

* Dashboard Finance.  
* Laporan Omzet.  
* Detail Omzet.  
* Ekspor Laporan.

**Fitur khusus Owner:**

* Dashboard Zakat.  
* Zakat Perdagangan.  
* Zakat Maal.  
* Aset dan Kewajiban.  
* Aset Emas & Perak.  
* Detail Kepemilikan Emas/Perak.  
* Riwayat Perhitungan.  
* Riwayat Pembayaran Zakat.  
* Pengaturan Metode dan Parameter.

### **5.2 Layout**

**Dashboard Finance:**

Menampilkan ringkasan omzet bulan berjalan dan total tahun berjalan.

**Laporan Omzet:**

Menampilkan:

* Filter periode.  
* Total omzet periode.  
* Rekap bulanan.  
* Rincian transaksi.  
* Status kelengkapan data.  
* Tombol ekspor.

**Dashboard Zakat:**

Menampilkan:

* Ringkasan aset.  
* Ringkasan kewajiban.  
* Riwayat penilaian.  
* Pengingat haul jika dikonfigurasi.  
* Hasil estimasi terakhir.  
* Status pembayaran zakat.

**Aset Emas & Perak:**

Menampilkan daftar kepemilikan per pembelian atau dokumen.

Setiap item menampilkan jenis logam, bentuk, berat, kadar, tanggal pembelian, dan nomor sertifikat jika tersedia.

### **5.3 Komponen**

* Summary Card.  
* Date Range Filter.  
* Monthly/Annual Report Selector.  
* Revenue Table.  
* Asset Category Selector.  
* Asset Input Form.  
* Liability Input Form.  
* Gold and Silver Ownership Form.  
* Purity/Karat Input.  
* Certificate Upload.  
* Valuation Input.  
* Zakat Method Selector.  
* Zakat Calculation Summary.  
* Payment History.  
* Export Report.

### **5.4 Interaksi**

* Pengguna dapat memilih periode laporan.  
* Pengguna dapat membuka rincian transaksi pembentuk omzet.  
* Owner dapat menambah dan memperbarui aset.  
* Owner dapat mengunggah dokumen kepemilikan.  
* Sistem menghitung berat logam murni berdasarkan berat dan kadar.  
* Owner dapat memperbarui nilai penilaian.  
* Owner dapat memilih metode zakat.  
* Sistem menampilkan rincian komponen perhitungan sebelum hasil disimpan.  
* Owner dapat melihat hasil perhitungan sebelumnya.  
* Owner dapat mencatat pembayaran zakat.

### **5.5 Responsive Behavior**

* Seluruh halaman mendukung desktop, tablet, dan mobile.  
* Tabel laporan menggunakan horizontal scrolling atau tampilan alternatif yang sesuai.  
* Form pencatatan aset menggunakan layout satu kolom pada mobile.  
* Upload dokumen mendukung penggunaan kamera atau pemilihan file dari perangkat.  
* Dashboard menggunakan card ringkas agar mudah dibaca pada layar kecil.

## **6\. Backend Logic**

### **6.1 Proses**

#### **A. Omzet**

1. Sistem menerima perubahan status pembayaran produk.  
2. Sistem menerima perubahan status Shipment menjadi `Delivered`.  
3. Sistem memeriksa apakah pembayaran produk sudah lunas.  
4. Sistem memeriksa apakah barang sudah berstatus `Delivered`.  
5. Jika kedua kondisi terpenuhi, sistem mencatat transaksi sebagai omzet.  
6. Tanggal omzet mengikuti `delivered_at`.  
7. Sistem menghitung laporan bulanan dan tahunan berdasarkan tanggal tersebut.

Penghitungan harus idempotent sehingga perubahan status atau pemrosesan ulang tidak menghasilkan omzet ganda.

#### **B. Koreksi Omzet**

Jika terdapat pembatalan, refund, atau koreksi setelah transaksi masuk omzet:

1. Sistem mempertahankan catatan omzet asal.  
2. Sistem mencatat koreksi sebagai transaksi penyesuaian yang memiliki referensi ke transaksi asal.  
3. Sistem memperbarui laporan sesuai kebijakan koreksi.  
4. Sistem mencatat waktu, alasan, dan pihak yang melakukan koreksi.

#### **C. Perhitungan Zakat**

1. Sistem mengambil data aset dan kewajiban.  
2. Sistem mengidentifikasi sumber data setiap komponen.  
3. Sistem menghindari penghitungan ganda.  
4. Sistem menerapkan metode dan parameter yang dipilih Owner.  
5. Sistem menampilkan rincian perhitungan.  
6. Owner menyimpan hasil estimasi.  
7. Sistem menyimpan snapshot data dan parameter yang digunakan.

#### **D. Perhitungan Berat Logam Murni**

Sistem menghitung berat logam murni berdasarkan berat fisik dan persentase kemurnian.

Rumus:

`Berat Murni = Berat Total × Persentase Kemurnian`

Untuk emas yang dicatat dalam karat, persentase kemurnian dapat dihitung berdasarkan kadar karat dan standar yang dicatat.

Hasil perhitungan disimpan agar dapat digunakan kembali dalam penilaian aset.

#### **E. Penilaian Aset**

Setiap penilaian harus memiliki tanggal penilaian dan nilai yang digunakan.

Perubahan harga acuan tidak boleh mengubah hasil perhitungan historis secara otomatis.

#### **F. Riwayat Perhitungan**

Sistem menyimpan snapshot:

* Tanggal penilaian.  
* Metode zakat.  
* Parameter.  
* Daftar aset.  
* Daftar kewajiban.  
* Nilai aset dan kewajiban.  
* Hasil estimasi.  
* Catatan Owner.

### **6.2 Validasi**

**Omzet:**

* Order harus valid.  
* Pembayaran produk harus lunas.  
* Shipment harus berstatus `Delivered`.  
* Transaksi yang sama tidak boleh dihitung dua kali.  
* Tanggal omzet harus valid.  
* Refund dan koreksi harus memiliki referensi transaksi asal.

**Zakat:**

* Tanggal penilaian wajib diisi.  
* Nilai aset tidak boleh negatif.  
* Nilai kewajiban tidak boleh negatif.  
* Parameter perhitungan harus valid.  
* Kategori aset harus jelas.  
* Sumber data aset harus dapat ditelusuri.  
* Data yang sudah masuk dalam perhitungan gabungan tidak boleh dihitung ulang tanpa aturan yang jelas.

**Emas dan perak:**

* Jenis logam wajib dipilih.  
* Berat total harus lebih besar dari nol.  
* Kadar harus berada dalam rentang yang valid.  
* Karat hanya digunakan untuk emas.  
* Kemurnian perak dicatat dalam persentase atau fineness.  
* Nomor sertifikat atau surat bersifat opsional jika tidak tersedia.  
* Dokumen harus menggunakan format dan ukuran file yang diizinkan.

### **6.3 Status dan Transisi**

**Omzet:**

Status kelayakan omzet:

* Not Eligible.  
* Eligible.  
* Included.  
* Adjusted.

Status tersebut merupakan status internal perhitungan omzet, bukan status Order.

**Zakat:**

Status riwayat perhitungan:

* Draft.  
* Finalised.

Status pembayaran:

* Unpaid.  
* Partially Paid.  
* Paid.

Status perhitungan dan pembayaran disimpan terpisah.

### **6.4 Error Handling**

* Jika data Order atau Shipment tidak lengkap, transaksi tidak boleh masuk omzet.  
* Jika pembayaran belum lunas, transaksi tidak boleh masuk omzet.  
* Jika data aset tidak lengkap, sistem harus menampilkan peringatan.  
* Jika parameter zakat belum tersedia, sistem tidak boleh menghasilkan estimasi final.  
* Jika dokumen gagal diunggah, sistem menampilkan pesan kesalahan dan tidak menyimpan referensi file yang tidak valid.  
* Jika perhitungan gagal, data input tidak boleh hilang.  
* Koreksi data historis harus dicatat dan dapat ditelusuri.

## **7\. Database Interaction**

### **7.1 Tabel Revenue Records**

Usulan tabel `revenue_records` untuk menyimpan transaksi pembentuk omzet.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| order\_id | FK ke `orders.id`. |
| shipment\_id | FK ke `shipments.id`. |
| revenue\_date | Tanggal omzet berdasarkan Delivered. |
| gross\_amount | Nilai penjualan sebelum diskon. |
| discount\_amount | Total diskon. |
| net\_amount | Nilai penjualan setelah diskon. |
| status | Status kelayakan atau pencatatan omzet. |
| created\_at | Waktu pencatatan. |
| updated\_at | Waktu pembaruan. |

Ketentuan:

* Satu Order hanya boleh menghasilkan satu catatan omzet utama.  
* Refund dan koreksi harus dapat ditelusuri melalui catatan penyesuaian.  
* Nominal harus menggunakan DECIMAL.  
* Data Order dan Shipment sumber tidak boleh dihapus hanya karena laporan omzet dikoreksi.

### **7.2 Tabel Revenue Adjustments**

Usulan tabel `revenue_adjustments`:

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| revenue\_record\_id | FK ke `revenue_records.id`. |
| adjustment\_type | Jenis koreksi. |
| amount | Nilai koreksi. |
| reason | Alasan koreksi. |
| adjustment\_date | Tanggal koreksi. |
| created\_by | User yang melakukan koreksi. |
| created\_at | Waktu pencatatan. |

### **7.3 Tabel Owner Assets**

Usulan tabel `owner_assets` untuk aset yang dicatat secara manual oleh Owner.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| asset\_category | Kategori aset. |
| asset\_name | Nama aset. |
| description | Keterangan. |
| acquisition\_date | Tanggal perolehan jika diketahui. |
| current\_value | Nilai penilaian terkini. |
| valuation\_date | Tanggal penilaian. |
| source\_type | Manual atau sumber sistem. |
| source\_reference | Referensi data sumber jika tersedia. |
| notes | Catatan. |
| created\_at | Waktu pencatatan. |
| updated\_at | Waktu pembaruan. |

Tabel ini digunakan untuk aset yang tidak tersedia pada modul operasional toko.

### **7.4 Tabel Precious Metal Holdings**

Usulan tabel `precious_metal_holdings` untuk kepemilikan emas dan perak.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| metal\_type | Gold atau Silver. |
| form\_type | Bullion, jewellery, coin, atau other. |
| brand | Merek atau produsen. |
| purchase\_date | Tanggal pembelian. |
| total\_weight\_grams | Berat fisik total. |
| purity\_type | Karat atau percentage/fineness. |
| karat | Kadar emas dalam karat, nullable untuk perak. |
| purity\_percentage | Persentase kemurnian. |
| pure\_weight\_grams | Berat logam murni. |
| purchase\_price | Harga pembelian. |
| current\_value | Nilai pada penilaian terakhir. |
| valuation\_date | Tanggal penilaian terakhir. |
| certificate\_number | Nomor sertifikat atau surat. |
| notes | Catatan tambahan. |
| created\_at | Waktu pencatatan. |
| updated\_at | Waktu pembaruan. |

Setiap pembelian atau kepemilikan dapat dicatat sebagai satu record terpisah.

### **7.5 Tabel Precious Metal Documents**

Usulan tabel `precious_metal_documents`:

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| holding\_id | FK ke `precious_metal_holdings.id`. |
| document\_type | Certificate, purchase\_receipt, ownership\_document, atau other. |
| file\_path | Lokasi dokumen. |
| original\_filename | Nama file asli. |
| uploaded\_at | Waktu upload. |

Satu kepemilikan dapat memiliki lebih dari satu dokumen.

Dokumen hanya dapat diakses oleh Owner yang berwenang.

### **7.6 Tabel Zakat Methods**

Usulan tabel `zakat_methods` untuk menyimpan metode perhitungan yang dapat dipilih Owner.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| method\_name | Nama metode. |
| zakat\_type | Trade atau Maal. |
| description | Keterangan metode. |
| parameters | Parameter dalam format JSON. |
| is\_active | Status penggunaan. |
| created\_at | Waktu pencatatan. |
| updated\_at | Waktu pembaruan. |

Metode dan parameter harus dapat diperbarui tanpa mengubah kode perhitungan utama.

### **7.7 Tabel Zakat Assessments**

Usulan tabel `zakat_assessments`:

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| zakat\_type | Trade atau Maal. |
| method\_id | FK ke `zakat_methods.id`. |
| assessment\_date | Tanggal penilaian. |
| haul\_start\_date | Awal haul jika relevan. |
| haul\_end\_date | Akhir haul jika relevan. |
| nisab\_value | Nilai nisab yang digunakan. |
| asset\_total | Total aset yang diperhitungkan. |
| liability\_total | Total kewajiban yang diperhitungkan. |
| zakat\_base | Dasar perhitungan zakat. |
| zakat\_rate | Tarif yang digunakan. |
| estimated\_amount | Estimasi zakat. |
| status | Draft atau Finalised. |
| notes | Catatan. |
| created\_by | Owner yang membuat penilaian. |
| created\_at | Waktu pencatatan. |

### **7.8 Tabel Zakat Assessment Items**

Usulan tabel `zakat_assessment_items` untuk menyimpan rincian aset dan kewajiban yang masuk dalam satu penilaian.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| assessment\_id | FK ke `zakat_assessments.id`. |
| item\_type | Asset atau Liability. |
| category | Kategori aset atau kewajiban. |
| source\_type | Sumber data. |
| source\_id | Referensi data sumber jika tersedia. |
| description | Keterangan. |
| quantity | Jumlah jika relevan. |
| unit | Satuan. |
| value | Nilai yang diperhitungkan. |
| created\_at | Waktu pencatatan. |

Data item harus menyimpan snapshot nilai agar hasil penilaian historis tidak berubah ketika data sumber diperbarui.

### **7.9 Tabel Zakat Payments**

Usulan tabel `zakat_payments`:

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| assessment\_id | FK ke `zakat_assessments.id`. |
| payment\_date | Tanggal pembayaran. |
| amount | Nominal pembayaran. |
| recipient | Penerima atau lembaga penyalur. |
| payment\_method | Metode pembayaran. |
| proof\_path | Lokasi bukti pembayaran. |
| notes | Catatan. |
| created\_at | Waktu pencatatan. |

Satu penilaian dapat memiliki beberapa catatan pembayaran.

### **7.10 Database Future Accounting Support**

Fondasi database disiapkan agar dapat dikembangkan dengan tabel:

* `chart_of_accounts`  
* `accounting_journals`  
* `accounting_journal_lines`  
* `accounting_periods`  
* `accounting_adjustments`

Tabel tersebut belum wajib dibuat atau diimplementasikan pada tahap awal.

## **8\. Authorization**

### **8.1 Customer**

Customer tidak memiliki akses ke modul Finance, Tax & Zakat.

### **8.2 Admin**

Admin yang diberikan permission tertentu dapat:

* Melihat laporan omzet.  
* Mengekspor laporan omzet.  
* Melakukan tindakan terkait data omzet sesuai permission.

Admin biasa tidak memiliki akses ke data aset pribadi dan fitur zakat Owner.

### **8.3 Owner**

Owner memiliki akses penuh terhadap:

* Laporan omzet.  
* Data dan laporan Finance.  
* Zakat Perdagangan.  
* Zakat Maal.  
* Data aset dan kewajiban.  
* Data emas dan perak.  
* Dokumen kepemilikan.  
* Pengaturan metode zakat.  
* Riwayat perhitungan.  
* Riwayat pembayaran zakat.

Akses fitur zakat harus menggunakan permission khusus Owner dan tidak otomatis diberikan kepada seluruh role Admin.

## **9\. API / Server Actions**

Endpoint berikut merupakan usulan untuk REST API `/api/v1`.

### **9.1 Revenue**

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| GET | `/finance/revenue` | Mengambil laporan omzet. |
| GET | `/finance/revenue/{id}` | Melihat rincian transaksi omzet. |
| GET | `/finance/revenue/export` | Mengekspor laporan omzet. |

### **9.2 Zakat**

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| GET | `/finance/zakat/assessments` | Mengambil riwayat penilaian zakat. |
| POST | `/finance/zakat/assessments` | Membuat penilaian zakat. |
| GET | `/finance/zakat/assessments/{id}` | Melihat detail penilaian. |
| POST | `/finance/zakat/assessments/{id}/payments` | Mencatat pembayaran zakat. |

### **9.3 Owner Assets**

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| GET | `/finance/zakat/assets` | Mengambil daftar aset. |
| POST | `/finance/zakat/assets` | Menambah aset. |
| PATCH | `/finance/zakat/assets/{id}` | Memperbarui aset. |
| GET | `/finance/zakat/precious-metals` | Mengambil data emas dan perak. |
| POST | `/finance/zakat/precious-metals` | Menambah kepemilikan emas atau perak. |
| PATCH | `/finance/zakat/precious-metals/{id}` | Memperbarui data kepemilikan. |

Seluruh endpoint zakat dan aset pribadi hanya dapat diakses Owner.

## **10\. Notification**

### **10.1 Laporan Omzet**

Pada tahap awal, notifikasi khusus untuk laporan omzet tidak wajib.

Laporan dapat dibuka langsung melalui Dashboard Finance.

### **10.2 Zakat**

Fitur pengingat zakat dapat dikembangkan untuk Owner, antara lain:

* Pengingat tanggal penilaian.  
* Pengingat haul.  
* Pengingat untuk memperbarui nilai aset.  
* Pengingat pembayaran zakat yang belum tercatat lunas.

Notifikasi zakat bersifat khusus Owner dan tidak ditampilkan kepada Admin biasa atau Customer.

Pengingat tidak boleh dianggap sebagai penetapan kewajiban agama secara otomatis.

## **11\. Edge Cases**

1. **Order sudah dibayar tetapi belum Delivered:** Tidak masuk omzet.  
2. **Order sudah Delivered tetapi pembayaran produk belum lunas:** Tidak masuk omzet.  
3. **Order sudah lunas dan Delivered:** Masuk omzet satu kali.  
4. **Shipment diperbarui kembali:** Sistem tidak membuat catatan omzet duplikat.  
5. **Refund setelah omzet tercatat:** Sistem mencatat penyesuaian dengan referensi transaksi asal.  
6. **Perubahan status Order:** Tidak boleh menghilangkan riwayat omzet tanpa catatan koreksi.  
7. **Data persediaan belum lengkap:** Owner mendapat peringatan ketika melakukan penilaian zakat.  
8. **Emas tanpa sertifikat:** Tetap dapat dicatat dengan keterangan dokumen tidak tersedia.  
9. **Kadar emas tidak diketahui:** Owner harus melengkapi atau menandai data sebagai belum terverifikasi sebelum digunakan dalam perhitungan final.  
10. **Emas dan perak dibeli pada waktu berbeda:** Setiap pembelian tetap dicatat terpisah.  
11. **Harga emas berubah:** Nilai penilaian baru tidak mengubah riwayat perhitungan lama.  
12. **Aset yang sama muncul dari beberapa sumber:** Sistem mencegah penghitungan ganda dalam penilaian yang sama.  
13. **Kewajiban tidak memenuhi kriteria pengurang:** Owner dapat mengecualikannya sesuai metode yang dipilih.  
14. **Data zakat belum lengkap:** Sistem menampilkan hasil sebagai draft atau estimasi yang belum lengkap.  
15. **Pembayaran zakat dilakukan beberapa kali:** Sistem mendukung beberapa pembayaran dalam satu penilaian.  
16. **Owner mengubah metode zakat:** Penilaian historis tetap menyimpan metode dan parameter sebelumnya.  
17. **Akses Admin biasa ke data Owner:** Sistem menolak akses.  
18. **Dokumen kepemilikan diunggah ulang:** Sistem mempertahankan referensi dokumen yang valid dan tidak membuat data kepemilikan duplikat secara otomatis.

## **12\. Acceptance Criteria**

1. Sistem dapat menghitung omzet hanya dari transaksi yang sudah lunas dan Delivered.  
2. Sistem menggunakan tanggal Delivered sebagai tanggal omzet.  
3. Sistem dapat menampilkan omzet bulanan dan total tahunan.  
4. Sistem dapat menampilkan rincian transaksi pembentuk omzet.  
5. Sistem dapat mengekspor laporan omzet.  
6. Sistem tidak menghitung transaksi yang belum memenuhi kriteria omzet.  
7. Sistem dapat mencegah omzet ganda.  
8. Sistem dapat mencatat penyesuaian omzet dan referensi transaksi asal.  
9. Owner dapat membuka fitur Zakat Perdagangan dan Zakat Maal.  
10. Admin biasa dan Customer tidak dapat mengakses fitur zakat.  
11. Owner dapat mencatat aset dan kewajiban.  
12. Sistem dapat mengambil data aset usaha dari modul terkait jika tersedia.  
13. Owner dapat mencatat emas dan perak per pembelian atau kepemilikan.  
14. Owner dapat memasukkan berat, kadar, tanggal pembelian, harga pembelian, dan nomor sertifikat.  
15. Owner dapat mengunggah dokumen kepemilikan.  
16. Sistem dapat menghitung estimasi berat logam murni.  
17. Sistem dapat mencatat nilai penilaian pada tanggal tertentu.  
18. Sistem dapat menggunakan metode dan parameter zakat yang dapat dikonfigurasi.  
19. Sistem dapat menyimpan riwayat penilaian dan pembayaran zakat.  
20. Sistem dapat mencegah penghitungan ganda atas aset yang sama.  
21. Sistem mempertahankan snapshot hasil perhitungan historis.  
22. Struktur database dapat dikembangkan untuk mendukung akuntansi double-entry pada masa mendatang.

## **13\. Open Questions**

1. Detail metode pengakuan dan koreksi omzet untuk kebutuhan pelaporan pajak setelah skema pajak dipilih.  
2. Metode zakat perdagangan dan zakat maal yang akan digunakan Owner.  
3. Sumber harga emas dan perak yang akan digunakan sebagai acuan penilaian.  
4. Perlakuan khusus untuk emas perhiasan dan aset lain berdasarkan metode fiqh yang dipilih.  
5. Detail rekonsiliasi dan sumber data saldo bank.  
6. Detail pencatatan aset pribadi dan usaha dalam perhitungan zakat gabungan.  
7. Kebutuhan jurnal akuntansi penuh dan integrasi software akuntansi pada tahap pengembangan berikutnya.

&nbsp;