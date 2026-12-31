# **Modul Procurement and Sourcing**

## **1\. Tujuan Modul**

Modul Procurement and Sourcing digunakan untuk mengelola proses pengadaan buku dari penerbit atau supplier, mulai dari perencanaan kebutuhan, pencatatan pesanan kepada penerbit, pencatatan invoice, pemantauan pembayaran, pengiriman, hingga penerimaan barang di gudang toko.

Modul ini mendukung dua tujuan pengadaan:

1. **Ready Stock:** Pengadaan buku untuk persediaan toko berdasarkan keputusan dan perencanaan manual Owner.  
2. **Preorder:** Pengadaan buku untuk memenuhi kebutuhan dari data Preorder pelanggan yang telah dikumpulkan melalui modul Preorder.

Modul juga menyediakan pencatatan biaya pengadaan untuk membantu pemantauan kewajiban pembayaran serta perhitungan estimasi HPP dan price\_reference.

## **2\. Ruang Lingkup**

### **2.1 Termasuk dalam Modul**

* Pengelolaan kebutuhan pengadaan Ready Stock dan Preorder.  
* Penggunaan data penerbit atau supplier yang sudah tersedia di database.  
* Pencatatan pesanan kepada penerbit atau supplier.  
* Pencatatan total jumlah pesanan yang diajukan kepada penerbit.  
* Pencatatan cutoff atau batas waktu pemesanan penerbit.  
* Pencatatan invoice pembelian dari penerbit atau supplier.  
* Pencatatan detail SKU, jumlah, harga, diskon, dan biaya tambahan.  
* Pencatatan pembayaran berdasarkan invoice.  
* Pemantauan total tagihan, total pembayaran, dan sisa kewajiban.  
* Pencatatan informasi pengiriman.  
* Pencatatan penerimaan dan pemeriksaan barang.  
* Pencatatan penyesuaian transaksi, termasuk refund sebagian.  
* Perhitungan alokasi biaya pengadaan untuk estimasi HPP dan price\_reference.  
* Pengaitan barang yang diterima dengan kebutuhan Preorder pelanggan.  
* Penambahan stok fisik setelah barang diterima dan diperiksa.

### **2.2 Tidak Termasuk dalam Modul**

* Rekomendasi otomatis pemilihan penerbit atau supplier.  
* Rekomendasi otomatis jumlah pembelian Ready Stock.  
* Pengelolaan minimum order quantity (MOQ) secara otomatis.  
* Pemantauan stok milik penerbit atau supplier.  
* Pengiriman pesanan kepada penerbit secara otomatis.  
* Integrasi pembayaran kepada penerbit.  
* Pengelolaan retur atau klaim kepada penerbit melalui workflow khusus.  
* Pengelolaan pembayaran pelanggan.  
* Pengelolaan pengiriman pesanan pelanggan.

Retur, klaim, atau permasalahan dengan penerbit ditangani secara manual di luar sistem. Jika diperlukan, Owner dapat menyimpan keterangan terkait pada catatan transaksi.

## **3\. Business Rules**

### **3.1 General Procurement Rules**

1. Pengadaan dilakukan secara manual oleh Owner.  
2. Pengadaan dilakukan langsung kepada penerbit atau supplier.  
3. Sistem menggunakan data penerbit atau supplier yang sudah tersedia di database.  
4. Sistem tidak menyediakan rekomendasi otomatis pemilihan penerbit atau supplier.  
5. Sistem tidak melakukan pemesanan otomatis kepada penerbit.  
6. Seluruh proses pemesanan, konfirmasi, dan komunikasi dengan penerbit dilakukan di luar sistem.  
7. Satu proses pengadaan dapat memiliki tujuan Ready Stock dan Preorder.  
8. Tujuan pengadaan dicatat pada setiap item invoice, bukan hanya pada tingkat invoice.  
9. Pengadaan Ready Stock dan Preorder menggunakan mekanisme pencatatan invoice, pembayaran, pengiriman, dan penerimaan yang sama.

### **3.2 Supplier Data**

1. Data penerbit atau supplier menggunakan data yang sudah tersedia di database.  
2. Informasi kontak dan rekening penerbit atau supplier tidak dianggap sebagai informasi permanen karena dapat berubah.  
3. Sistem tidak boleh mengandalkan nomor telepon atau rekening bank yang tersimpan sebagai data master tetap untuk seluruh transaksi.  
4. Informasi kontak atau pembayaran yang diperlukan dalam transaksi dapat dicatat sesuai kebutuhan transaksi tersebut.  
5. Perubahan informasi kontak atau rekening tidak boleh mengubah catatan transaksi historis.

### **3.3 Procurement Purpose**

Setiap item pengadaan memiliki tujuan:

* READY\_STOCK: pembelian untuk persediaan toko.  
* PREORDER: pembelian untuk memenuhi kebutuhan Preorder pelanggan.

Untuk pengadaan Preorder, item pengadaan harus dapat ditelusuri ke kebutuhan Preorder yang relevan.

Untuk pengadaan Ready Stock, tidak wajib terdapat referensi permintaan pelanggan.

Satu invoice dapat berisi campuran item Ready Stock dan Preorder. Setiap baris item invoice harus memiliki tujuan pengadaan masing-masing.

### **3.4 Procurement Order**

1. Pemesanan kepada penerbit dilakukan secara manual oleh Owner.  
2. Sistem menyediakan pencatatan total jumlah pesanan yang diajukan kepada penerbit.  
3. Selama penerbit masih membuka periode pemesanan, Owner dapat memperbarui total jumlah pesanan yang diajukan.  
4. Sistem tidak perlu mencatat setiap pengajuan bertahap sebagai transaksi pemesanan terpisah.  
5. Informasi cutoff atau batas waktu pemesanan dicatat secara manual oleh Owner.  
6. Ketentuan MOQ dan persyaratan khusus penerbit ditangani secara manual.  
7. Pemesanan dapat dilakukan selama periode penerbit membuka pemesanan, termasuk periode Super Early Bird, Early Bird, dan Reguler apabila tersedia.

### **3.5 Supplier Invoice**

1. Invoice dari penerbit atau supplier dicatat setelah diterima.  
2. Setiap invoice memiliki ID internal sistem.  
3. Nomor invoice dari penerbit atau supplier bersifat opsional.  
4. Nomor invoice eksternal digunakan untuk pelacakan dan pencocokan dengan dokumen penerbit.  
5. Nomor invoice eksternal tidak menjadi identitas utama transaksi di sistem.  
6. Nomor invoice eksternal tidak harus unik secara global karena penerbit yang berbeda dapat menggunakan nomor yang sama.  
7. Satu invoice dapat berisi beberapa SKU.  
8. SKU yang sama boleh muncul pada beberapa baris invoice apabila memiliki harga atau kelompok harga pembelian yang berbeda.  
9. Detail invoice menyimpan jumlah, harga satuan, diskon, dan informasi biaya yang relevan.  
10. Invoice asli harus tetap tersimpan sebagai catatan historis dan tidak ditimpa oleh penyesuaian berikutnya.

### **3.6 Purchase Cost**

Komponen biaya pengadaan dapat meliputi:

**Potongan harga:**

* Diskon reseller.  
* Diskon total pembelian.  
* Diskon lain yang diberikan penerbit atau supplier.

**Biaya tambahan:**

* Ongkos kirim.  
* Biaya transfer antarbank.  
* Biaya administrasi atau biaya tambahan lain yang relevan.

Setiap komponen diskon dan biaya tambahan dicatat secara terpisah agar rincian transaksi asli tetap dapat ditelusuri.

Pembayaran bukan merupakan komponen biaya tambahan. Pembayaran digunakan untuk mencatat pelunasan kewajiban atas invoice.

Istilah atau mekanisme diskon kode unik masih perlu dikonfirmasi sebelum ditetapkan sebagai kategori diskon tersendiri.

### **3.7 Cost Allocation and Price Reference**

1. Sistem menyimpan rincian biaya asli sebagaimana tercantum pada invoice atau bukti transaksi.  
2. Biaya bersama yang tidak secara langsung melekat pada satu SKU dapat dialokasikan secara proporsional berdasarkan subtotal nilai masing-masing SKU.  
3. Biaya bersama dapat mencakup diskon total, ongkos kirim, biaya transfer, dan biaya tambahan lain yang relevan.  
4. Alokasi biaya digunakan untuk memperkirakan biaya perolehan per SKU dan membantu perhitungan price\_reference.  
5. Hasil alokasi tidak boleh menggantikan atau mengubah rincian biaya asli.  
6. Sistem harus tetap dapat menampilkan rincian biaya asli dan hasil alokasi secara terpisah.  
7. Perhitungan biaya per unit menggunakan jumlah unit yang relevan setelah memperhitungkan penyesuaian penerimaan atau refund.  
8. Metode alokasi dan pembulatan harus konsisten agar hasil perhitungan dapat ditelusuri.

### **3.8 Supplier Payment**

1. Pembayaran kepada penerbit atau supplier dicatat berdasarkan invoice.  
2. Satu invoice dapat memiliki beberapa catatan pembayaran.  
3. Pembayaran dapat berupa DP, pelunasan, pembayaran ongkos kirim, atau pembayaran lain yang berkaitan dengan invoice.  
4. Pembayaran melalui transfer dan COD tetap dicatat.  
5. Setiap pembayaran mencatat sekurang-kurangnya tanggal, nominal, metode pembayaran, dan keterangan.  
6. Sistem menghitung total pembayaran yang sudah dilakukan berdasarkan catatan pembayaran.  
7. Sistem menghitung sisa kewajiban berdasarkan nilai tagihan setelah penyesuaian dikurangi total pembayaran.  
8. Pembayaran kepada penerbit atau supplier merupakan pencatatan keuangan internal toko dan terpisah dari pembayaran pelanggan.  
9. Catatan pembayaran tidak boleh dihitung kembali sebagai komponen biaya pengadaan dalam perhitungan HPP.

### **3.9 Shipping and Receiving**

1. Informasi pengiriman dicatat berdasarkan invoice.  
2. Pada umumnya satu invoice memiliki satu pengiriman.  
3. Informasi pengiriman dapat mencakup tanggal pengiriman, jasa pengiriman atau metode pengiriman, nomor resi jika tersedia, dan keterangan.  
4. Penerimaan barang dicatat dalam satu proses penerimaan untuk setiap invoice.  
5. Sistem tidak menyediakan mekanisme penerimaan parsial sebagai beberapa transaksi penerimaan terpisah.  
6. Saat penerimaan, Owner memeriksa kesesuaian barang dengan invoice.  
7. Hasil pemeriksaan dapat berupa lengkap dan sesuai, terdapat kekurangan, terdapat barang rusak atau tidak sesuai, atau kondisi lain.  
8. Jika terdapat penyesuaian nilai, seperti refund sebagian, penyesuaian dicatat sebagai transaksi terpisah.  
9. Penerimaan barang tidak boleh otomatis dianggap sesuai hanya karena seluruh barang sudah ditandai diterima.  
10. Stok fisik hanya bertambah berdasarkan jumlah barang yang benar-benar diterima dan layak masuk stok.

### **3.10 Adjustment and Refund**

1. Penyesuaian terhadap invoice asli dicatat sebagai transaksi terpisah.  
2. Invoice asli tidak boleh diubah atau ditimpa untuk menyesuaikan nilai akhir transaksi.  
3. Penyesuaian dapat berupa refund sebagian, pengurangan tagihan, atau koreksi nilai akibat kekurangan atau ketidaksesuaian barang.  
4. Setiap penyesuaian harus memiliki tanggal, nominal, alasan, dan keterangan.  
5. Jika refund diterima dalam bentuk uang, penerimaan refund dicatat secara terpisah dan diperhitungkan dalam pemantauan keuangan.  
6. Nilai kewajiban akhir dihitung berdasarkan invoice dan penyesuaian yang tercatat.  
7. Penyesuaian yang memengaruhi biaya perolehan harus diperhitungkan dalam estimasi HPP dan price\_reference.

### **3.11 Ready Stock Procurement**

1. Perencanaan pembelian Ready Stock dilakukan secara manual oleh Owner.  
2. Sistem tidak memberikan rekomendasi otomatis berdasarkan minimum stock atau reorder point.  
3. Pembelian Ready Stock tidak memerlukan referensi Preorder pelanggan.  
4. Barang Ready Stock baru masuk stok toko setelah diterima secara fisik dan dicatat melalui proses penerimaan.  
5. Stok milik penerbit atau supplier tidak boleh dianggap sebagai stok fisik toko.

### **3.12 Preorder Procurement**

1. Kebutuhan pengadaan Preorder berasal dari data Preorder pelanggan.  
2. Sistem harus menyediakan informasi kebutuhan pengadaan berdasarkan SKU dan jumlah yang perlu dipenuhi.  
3. Pengadaan Preorder dapat dilakukan dalam periode pemesanan penerbit yang memiliki beberapa tahap harga.  
4. Total jumlah pesanan yang diajukan kepada penerbit dapat diperbarui selama periode pemesanan masih berlangsung.  
5. Rincian harga pembelian aktual dicatat berdasarkan invoice yang diterima.  
6. Satu SKU dapat tercatat dalam beberapa baris invoice dengan harga pembelian berbeda.  
7. Barang yang diterima harus dapat ditelusuri ke kebutuhan Preorder yang dipenuhi.  
8. Alokasi barang kepada pelanggan mengikuti aturan pada modul Preorder.  
9. Barang yang belum diterima secara fisik tidak boleh dianggap sebagai stok toko.

## **4\. User Flow**

### **4.1 Pengadaan Ready Stock**

1. Owner mengidentifikasi kebutuhan persediaan secara manual.  
2. Owner memilih penerbit atau supplier dari data yang tersedia.  
3. Owner melakukan pemesanan langsung kepada penerbit atau supplier.  
4. Owner mencatat informasi pengadaan dan total jumlah pesanan yang diajukan.  
5. Owner mencatat cutoff atau batas waktu pemesanan jika ada.  
6. Setelah invoice diterima, Owner memasukkan data invoice dan detail item.  
7. Owner mencatat informasi pengiriman.  
8. Jika ada pembayaran, Owner mencatat pembayaran berdasarkan invoice.  
9. Setelah barang sampai, Owner melakukan pemeriksaan dan mencatat penerimaan.  
10. Sistem memperbarui stok fisik berdasarkan hasil penerimaan.  
11. Sistem memperbarui informasi biaya pengadaan dan estimasi price\_reference.

### **4.2 Pengadaan Preorder**

1. Sistem mengumpulkan kebutuhan pengadaan dari data Preorder pelanggan.  
2. Owner meninjau kebutuhan berdasarkan SKU dan jumlah.  
3. Owner memilih penerbit atau supplier yang akan dihubungi.  
4. Owner melakukan pemesanan langsung kepada penerbit atau supplier.  
5. Owner mencatat total jumlah pesanan yang diajukan dan cutoff jika tersedia.  
6. Selama periode pemesanan masih berlangsung, Owner dapat memperbarui total jumlah pesanan.  
7. Setelah invoice diterima, Owner mencatat detail SKU, jumlah, harga, dan tujuan pengadaan.  
8. Owner mencatat pembayaran dan informasi pengiriman.  
9. Setelah barang tiba, Owner melakukan pemeriksaan dan mencatat penerimaan.  
10. Sistem memperbarui stok fisik.  
11. Sistem membantu mengaitkan barang yang diterima dengan kebutuhan Preorder pelanggan.  
12. Modul Preorder melanjutkan proses alokasi dan pemberitahuan kepada pelanggan.

### **4.3 Pencatatan Invoice dan Pembayaran**

1. Owner membuat catatan invoice pembelian.  
2. Owner mengisi data penerbit atau supplier, tanggal invoice, dan nomor invoice eksternal jika tersedia.  
3. Owner memasukkan detail item invoice.  
4. Owner memasukkan harga, diskon, dan biaya tambahan.  
5. Sistem menghitung nilai invoice.  
6. Owner mencatat pembayaran yang telah dilakukan.  
7. Sistem menghitung total pembayaran dan sisa kewajiban.  
8. Jika ada pembayaran berikutnya, Owner menambah catatan pembayaran pada invoice yang sama.  
9. Jika ada refund atau penyesuaian, Owner mencatatnya sebagai transaksi terpisah.

### **4.4 Penerimaan Barang**

1. Owner membuka invoice terkait.  
2. Owner melakukan pemeriksaan barang yang datang.  
3. Owner mencatat jumlah aktual yang diterima dan kondisi barang.  
4. Owner memilih hasil pemeriksaan, misalnya lengkap, terdapat kekurangan, atau terdapat ketidaksesuaian.  
5. Owner menambahkan catatan jika ada penyesuaian, refund, atau permasalahan lain.  
6. Sistem mencatat penerimaan barang.  
7. Sistem memperbarui stok fisik berdasarkan jumlah aktual yang diterima dan layak disimpan.  
8. Sistem memperbarui status pengadaan dan informasi biaya jika terdapat penyesuaian.

## **5\. UI/UX**

### **5.1 Halaman**

Halaman utama modul Procurement and Sourcing mencakup:

1. **Procurement Dashboard**  
   1. Ringkasan pengadaan aktif.  
   2. Pengadaan Ready Stock.  
   3. Pengadaan Preorder.  
   4. Invoice belum lunas.  
   5. Total kewajiban pembayaran.  
   6. Pengiriman yang belum diterima.  
   7. Pengadaan yang memerlukan tindak lanjut.  
2. **Procurement Requirements**  
   1. Daftar kebutuhan pengadaan Ready Stock yang dicatat manual.  
   2. Daftar kebutuhan pengadaan Preorder dari sistem.  
   3. Ringkasan kebutuhan berdasarkan SKU dan jumlah.  
   4. Status pemenuhan kebutuhan.  
3. **Supplier List**  
   1. Daftar penerbit atau supplier yang sudah tersedia di database.  
   2. Informasi dasar penerbit atau supplier.  
   3. Tidak menyediakan rekomendasi otomatis.  
4. **Procurement Orders**  
   1. Daftar pengadaan yang sedang atau sudah dilakukan.  
   2. Informasi penerbit atau supplier.  
   3. Tujuan pengadaan.  
   4. Total jumlah pesanan yang diajukan.  
   5. Cutoff atau batas waktu pemesanan.  
   6. Status pengadaan.  
5. **Purchase Invoices**  
   1. Daftar invoice pembelian.  
   2. Nomor invoice eksternal jika tersedia.  
   3. Tanggal invoice.  
   4. Penerbit atau supplier.  
   5. Total nilai invoice.  
   6. Total pembayaran.  
   7. Sisa kewajiban.  
   8. Status penerimaan.  
6. **Invoice Detail**  
   1. Informasi invoice.  
   2. Detail SKU dan jumlah.  
   3. Harga satuan dan rincian diskon.  
   4. Biaya tambahan.  
   5. Tujuan pengadaan per item.  
   6. Rincian total biaya.  
   7. Hasil alokasi biaya untuk estimasi HPP dan price\_reference.  
   8. Riwayat pembayaran.  
   9. Riwayat penyesuaian.  
7. **Receiving**  
   1. Informasi pengiriman.  
   2. Nomor resi jika tersedia.  
   3. Tanggal penerimaan.  
   4. Daftar item yang diperiksa.  
   5. Jumlah aktual diterima.  
   6. Hasil pemeriksaan.  
   7. Catatan kekurangan atau ketidaksesuaian.

### **5.2 Layout**

* Mengikuti Global UI/UX.  
* Mengutamakan tampilan tabel untuk daftar pengadaan, invoice, dan pembayaran.  
* Detail invoice menggunakan tampilan terstruktur agar rincian harga dan biaya mudah diperiksa.  
* Form invoice mendukung beberapa baris SKU.  
* SKU yang sama dapat dimasukkan lebih dari satu kali dengan harga berbeda.  
* Tujuan pengadaan ditentukan per baris item invoice.  
* Rincian biaya asli dan hasil alokasi biaya ditampilkan secara terpisah.  
* Riwayat pembayaran dan penyesuaian ditampilkan dalam bagian tersendiri.  
* Informasi kewajiban pembayaran ditampilkan secara jelas.

### **5.3 Komponen**

* Supplier selector.  
* SKU selector.  
* Procurement purpose selector.  
* Quantity input.  
* Unit price input.  
* Discount input.  
* Additional cost input.  
* Invoice number input (opsional).  
* Invoice date picker.  
* Cutoff date picker (opsional).  
* Shipping information.  
* Payment history table.  
* Adjustment history table.  
* Receiving checklist.  
* Receiving condition selector.  
* Notes field.  
* Cost allocation summary.

### **5.4 Interaksi**

* Owner dapat menambahkan beberapa SKU dalam satu invoice.  
* Owner dapat menambahkan SKU yang sama dengan harga berbeda pada baris terpisah.  
* Owner dapat menentukan tujuan pengadaan setiap baris item.  
* Owner dapat memperbarui total jumlah pesanan yang diajukan kepada penerbit.  
* Owner dapat menambahkan beberapa catatan pembayaran pada satu invoice.  
* Owner dapat menambahkan penyesuaian atau refund tanpa mengubah invoice asli.  
* Owner dapat mencatat hasil pemeriksaan barang.  
* Sistem menghitung subtotal, diskon, biaya tambahan, total invoice, total pembayaran, dan sisa kewajiban secara otomatis.  
* Sistem menghitung alokasi biaya bersama berdasarkan proporsi subtotal SKU.  
* Sistem menampilkan rincian biaya asli dan hasil alokasi secara terpisah.

### **5.5 Responsive Behavior**

* Dashboard dan formulir harus responsif.  
* Tabel detail invoice dapat menggunakan horizontal scrolling pada layar kecil.  
* Formulir pengadaan dan invoice harus tetap mudah digunakan melalui perangkat mobile.  
* Komponen pemeriksaan penerimaan harus mudah diakses saat Owner memeriksa barang secara langsung.

## **6\. Backend Logic**

### **6.1 Proses**

#### **A. Collect Procurement Requirements**

Untuk Preorder:

* Mengumpulkan kebutuhan berdasarkan data preorder\_items yang belum terpenuhi.  
* Mengelompokkan kebutuhan berdasarkan SKU.  
* Menampilkan jumlah kebutuhan yang perlu diadakan.  
* Mempertahankan hubungan dengan sumber kebutuhan Preorder.

Untuk Ready Stock:

* Owner memasukkan kebutuhan secara manual.  
* Sistem tidak menghitung rekomendasi pembelian otomatis.

#### **B. Create Procurement Order**

* Owner memilih penerbit atau supplier.  
* Owner menentukan tujuan pengadaan dan mencatat kebutuhan.  
* Owner mencatat total jumlah pesanan yang diajukan kepada penerbit.  
* Owner mencatat cutoff jika tersedia.  
* Sistem menyimpan informasi pengadaan sebagai referensi sebelum invoice diterima.

#### **C. Update Procurement Order**

* Owner dapat memperbarui total jumlah pesanan yang diajukan selama proses pemesanan masih berlangsung.  
* Sistem menyimpan nilai total terbaru.  
* Sistem tidak diwajibkan menyimpan setiap pengajuan bertahap sebagai transaksi terpisah.

#### **D. Record Supplier Invoice**

* Owner membuat invoice pembelian.  
* Sistem menyimpan informasi invoice dan nomor invoice eksternal jika tersedia.  
* Owner memasukkan detail SKU, jumlah, harga, diskon, dan tujuan pengadaan.  
* Sistem menghitung subtotal dan total biaya.  
* Sistem memungkinkan SKU yang sama muncul pada beberapa baris dengan harga berbeda.

#### **E. Calculate Purchase Cost**

Sistem menghitung:

1. Subtotal setiap baris item.  
2. Total subtotal seluruh item.  
3. Total diskon.  
4. Total biaya tambahan.  
5. Total biaya perolehan invoice.  
6. Alokasi biaya bersama ke setiap SKU secara proporsional berdasarkan subtotal SKU.  
7. Estimasi biaya per unit untuk keperluan HPP dan price\_reference.

Rincian biaya asli harus tetap tersimpan dan tidak digantikan oleh hasil alokasi.

#### **F. Record Supplier Payment**

* Owner mencatat pembayaran berdasarkan invoice.  
* Sistem mendukung beberapa pembayaran untuk satu invoice.  
* Sistem menghitung total pembayaran.  
* Sistem menghitung sisa kewajiban setelah memperhitungkan penyesuaian.  
* Pembayaran COD tetap dapat dicatat.

#### **G. Record Shipping**

* Owner mencatat informasi pengiriman berdasarkan invoice.  
* Nomor resi bersifat opsional apabila tidak tersedia.  
* Sistem tidak mengelola pengiriman bertahap sebagai beberapa pengiriman untuk satu invoice.

#### **H. Record Receiving**

* Owner mencatat satu proses penerimaan untuk satu invoice.  
* Owner mencatat jumlah aktual yang diterima dan hasil pemeriksaan.  
* Sistem memperbarui stok fisik berdasarkan jumlah aktual yang layak disimpan.  
* Sistem memperbarui status pengadaan.  
* Jika ada kekurangan atau ketidaksesuaian, Owner dapat menambahkan keterangan dan mencatat penyesuaian secara terpisah.

#### **I. Record Adjustment**

* Owner mencatat penyesuaian atau refund sebagai transaksi terpisah.  
* Invoice asli tetap tidak berubah.  
* Sistem memperhitungkan penyesuaian dalam nilai kewajiban dan perhitungan biaya perolehan.  
* Jika refund diterima sebagai uang, sistem mencatat penerimaan refund secara terpisah.

#### **J. Fulfil Preorder Requirements**

* Sistem menghubungkan barang yang diterima dengan kebutuhan Preorder.  
* Sistem memperbarui jumlah kebutuhan yang telah dipenuhi.  
* Barang yang sudah diterima dapat diteruskan ke proses alokasi dalam modul Preorder.  
* Barang yang belum diterima tidak boleh dianggap sebagai stok toko.

### **6.2 Validasi**

* Penerbit atau supplier harus dipilih dari data yang tersedia.  
* SKU harus valid dan tersedia di katalog.  
* Jumlah item harus lebih dari nol.  
* Harga satuan tidak boleh negatif.  
* Nominal diskon dan biaya tambahan harus valid.  
* Nomor invoice eksternal tidak wajib diisi.  
* Nomor invoice eksternal tidak harus unik secara global.  
* Setiap baris invoice harus memiliki tujuan pengadaan.  
* Item dengan tujuan Preorder harus dapat ditelusuri ke kebutuhan Preorder yang relevan.  
* Catatan pembayaran harus memiliki nominal positif.  
* Total pembayaran dan penyesuaian harus divalidasi agar perhitungan kewajiban tidak keliru.  
* Penerimaan tidak boleh menambah stok melebihi jumlah aktual yang dinyatakan layak diterima tanpa pencatatan penyesuaian yang sesuai.  
* Penyesuaian harus memiliki alasan dan nominal yang valid.  
* Invoice yang sudah memiliki riwayat pembayaran atau penerimaan tidak boleh dihapus sembarangan.

### **6.3 Status dan Transisi**

Status pengadaan dapat mencakup:

* DRAFT  
* ORDERED  
* INVOICED  
* SHIPPED  
* RECEIVED  
* COMPLETED  
* CANCELLED

Status pembayaran dapat dihitung dari catatan pembayaran dan nilai kewajiban:

* UNPAID  
* PARTIALLY\_PAID  
* PAID  
* OVERPAID (jika pembayaran melebihi kewajiban dan belum diselesaikan)

Status penerimaan dapat mencakup:

* NOT\_RECEIVED  
* RECEIVED\_COMPLETE  
* RECEIVED\_WITH\_ISSUES

Status dan transisi akhir perlu diterapkan secara konsisten berdasarkan proses pengadaan, invoice, pembayaran, dan penerimaan.

### **6.4 Error Handling**

* Jika data penerbit atau supplier tidak ditemukan, Owner tidak dapat melanjutkan pemilihan sebelum data master tersedia atau diperbaiki.  
* Jika SKU tidak valid, sistem menolak penyimpanan baris invoice.  
* Jika perhitungan total tidak sesuai, sistem harus menampilkan rincian perhitungan untuk diperiksa.  
* Jika pembayaran melebihi kewajiban, sistem harus memberikan peringatan.  
* Jika terjadi penyesuaian, sistem harus mempertahankan invoice asli.  
* Jika stok tidak dapat diperbarui, sistem tidak boleh menandai penerimaan sebagai berhasil tanpa penyelesaian proses pencatatan stok.  
* Semua perubahan penting pada invoice, pembayaran, penyesuaian, dan penerimaan harus tercatat dalam audit log.

## **7\. Database Interaction**

Rancangan tabel berikut merupakan usulan struktur awal yang perlu diselaraskan dengan dokumen database utama.

### **7.1 Supplier Data**

Menggunakan tabel master penerbit atau supplier yang sudah tersedia dalam database.

Modul Procurement tidak membuat duplikasi data penerbit atau supplier.

Informasi kontak dan rekening yang dapat berubah tidak boleh diperlakukan sebagai data master yang selalu berlaku untuk transaksi historis.

### **7.2 purchase\_orders**

Menyimpan informasi pengadaan kepada penerbit atau supplier.

Kolom yang dapat mencakup:

* id  
* supplier\_id  
* order\_reference  
* procurement\_purpose atau informasi tujuan pengadaan jika diperlukan pada tingkat pengadaan  
* order\_date  
* cutoff\_at  
* total\_ordered\_quantity  
* status  
* notes  
* created\_by  
* created\_at  
* updated\_at

total\_ordered\_quantity menyimpan total jumlah pesanan yang diajukan kepada penerbit. Sistem tidak diwajibkan menyimpan setiap pengajuan bertahap sebagai transaksi terpisah.

### **7.3 purchase\_order\_items**

Menyimpan kebutuhan atau rincian SKU dalam pengadaan jika diperlukan.

Kolom yang dapat mencakup:

* id  
* purchase\_order\_id  
* sku\_id  
* quantity  
* procurement\_purpose  
* notes

Untuk tujuan Preorder, hubungan ke sumber kebutuhan Preorder harus dapat ditelusuri. Detail relasi dapat menggunakan tabel penghubung jika satu item pengadaan memenuhi beberapa kebutuhan Preorder.

### **7.4 purchase\_invoices**

Menyimpan informasi invoice dari penerbit atau supplier.

Kolom yang dapat mencakup:

* id  
* purchase\_order\_id  
* supplier\_id  
* supplier\_invoice\_number (nullable)  
* invoice\_date  
* subtotal  
* total\_discount  
* total\_additional\_cost  
* total\_amount  
* notes  
* created\_by  
* created\_at  
* updated\_at

Nomor invoice penerbit bersifat opsional dan bukan primary key.

### **7.5 purchase\_invoice\_items**

Menyimpan detail item invoice.

Kolom yang dapat mencakup:

* id  
* purchase\_invoice\_id  
* sku\_id  
* procurement\_purpose  
* quantity  
* unit\_price  
* subtotal  
* discount\_amount  
* additional\_cost\_amount jika terdapat biaya yang secara langsung melekat pada item  
* allocated\_shared\_cost  
* estimated\_unit\_cost  
* notes

SKU yang sama boleh muncul pada beberapa baris dengan harga satuan atau kelompok harga yang berbeda.

Untuk item Preorder, sistem harus menyediakan hubungan dengan kebutuhan Preorder yang dipenuhi. Jika satu baris invoice memenuhi beberapa kebutuhan, gunakan tabel penghubung yang sesuai.

### **7.6 purchase\_invoice\_costs**

Menyimpan rincian diskon dan biaya tambahan secara terpisah.

Kolom yang dapat mencakup:

* id  
* purchase\_invoice\_id  
* cost\_type  
* cost\_category  
* amount  
* description

Kategori dapat mencakup diskon reseller, diskon total, ongkir, biaya transfer antarbank, biaya administrasi, dan biaya lain yang relevan.

Nilai asli tetap disimpan meskipun sistem menghitung alokasi biaya ke SKU.

### **7.7 purchase\_invoice\_payments**

Menyimpan catatan pembayaran kepada penerbit atau supplier.

Kolom yang dapat mencakup:

* id  
* purchase\_invoice\_id  
* payment\_date  
* payment\_method  
* payment\_type  
* amount  
* reference\_number  
* notes  
* created\_by  
* created\_at

Satu invoice dapat memiliki beberapa catatan pembayaran.

Pembayaran COD untuk ongkir tetap dapat dicatat sebagai pembayaran tersendiri.

### **7.8 purchase\_invoice\_adjustments**

Menyimpan penyesuaian atau refund terhadap invoice.

Kolom yang dapat mencakup:

* id  
* purchase\_invoice\_id  
* adjustment\_type  
* adjustment\_date  
* amount  
* reason  
* notes  
* created\_by  
* created\_at

Invoice asli tidak diubah oleh catatan penyesuaian.

### **7.9 purchase\_shipments**

Menyimpan informasi pengiriman invoice.

Kolom yang dapat mencakup:

* id  
* purchase\_invoice\_id  
* shipping\_date  
* shipping\_method  
* courier\_name  
* tracking\_number  
* shipping\_cost  
* notes

Satu invoice umumnya memiliki satu pengiriman.

### **7.10 purchase\_receipts**

Menyimpan satu proses penerimaan untuk setiap invoice.

Kolom yang dapat mencakup:

* id  
* purchase\_invoice\_id  
* received\_at  
* receiving\_status  
* condition\_notes  
* received\_by  
* created\_at

### **7.11 purchase\_receipt\_items**

Menyimpan hasil pemeriksaan item pada proses penerimaan.

Kolom yang dapat mencakup:

* id  
* purchase\_receipt\_id  
* purchase\_invoice\_item\_id  
* quantity\_received  
* quantity\_accepted  
* quantity\_rejected  
* condition\_status  
* notes

Data penerimaan digunakan untuk menentukan jumlah barang yang benar-benar masuk ke stok fisik.

### **7.12 Inventory Interaction**

Setelah penerimaan disimpan dan divalidasi:

* Sistem membuat atau memperbarui inventory movement.  
* Stok fisik bertambah berdasarkan jumlah yang layak diterima.  
* Barang untuk Preorder dapat dihubungkan dengan proses alokasi pada modul Preorder.  
* Barang Ready Stock masuk ke persediaan toko.  
* Barang yang belum diterima secara fisik tidak boleh menambah stok.

Seluruh tabel menggunakan standar database utama, termasuk BIGINT UNSIGNED untuk PK/FK, timestamp UTC, dan tipe data uang yang konsisten.

## **8\. Authorization**

### **8.1 Owner**

Owner memiliki akses penuh terhadap modul Procurement and Sourcing, termasuk:

* Melihat kebutuhan pengadaan.  
* Memilih penerbit atau supplier.  
* Membuat dan memperbarui catatan pengadaan.  
* Mencatat cutoff.  
* Membuat dan memperbarui invoice.  
* Mencatat pembayaran.  
* Mencatat pengiriman.  
* Mencatat penerimaan.  
* Mencatat penyesuaian dan refund.  
* Melihat rincian biaya dan hasil alokasi.  
* Mengelola pemenuhan kebutuhan Preorder.

### **8.2 Admin**

Pada tahap awal, Admin tidak memiliki akses untuk melakukan pemesanan kepada penerbit atau supplier melalui modul ini.

Jika pada tahap berikutnya diperlukan, akses Admin dapat ditambahkan melalui RBAC dengan permission khusus.

### **8.3 Audit Log**

Aktivitas penting harus tercatat, terutama:

* Pembuatan dan perubahan pengadaan.  
* Perubahan total jumlah pesanan.  
* Pembuatan dan perubahan invoice.  
* Pencatatan pembayaran.  
* Pencatatan penyesuaian atau refund.  
* Pencatatan penerimaan barang.  
* Perubahan yang memengaruhi stok dan biaya perolehan.

## **9\. API / Server Actions**

Endpoint berikut merupakan rancangan awal. Implementasi final mengikuti arsitektur API dan pola routing CodeIgniter 4\.

### **Procurement Requirements**

* GET /api/v1/admin/procurement/requirements  
* GET /api/v1/admin/procurement/requirements/preorder  
* POST /api/v1/admin/procurement/requirements/ready-stock

### **Purchase Orders**

* GET /api/v1/admin/purchase-orders  
* POST /api/v1/admin/purchase-orders  
* GET /api/v1/admin/purchase-orders/{id}  
* PUT /api/v1/admin/purchase-orders/{id}

### **Purchase Invoices**

* GET /api/v1/admin/purchase-invoices  
* POST /api/v1/admin/purchase-invoices  
* GET /api/v1/admin/purchase-invoices/{id}  
* PUT /api/v1/admin/purchase-invoices/{id}

### **Payments**

* GET /api/v1/admin/purchase-invoices/{id}/payments  
* POST /api/v1/admin/purchase-invoices/{id}/payments

### **Adjustments**

* GET /api/v1/admin/purchase-invoices/{id}/adjustments  
* POST /api/v1/admin/purchase-invoices/{id}/adjustments

### **Shipping and Receiving**

* POST /api/v1/admin/purchase-invoices/{id}/shipment  
* POST /api/v1/admin/purchase-invoices/{id}/receiving  
* GET /api/v1/admin/purchase-invoices/{id}/receiving

### **Cost Calculation**

* GET /api/v1/admin/purchase-invoices/{id}/cost-summary  
* GET /api/v1/admin/purchase-invoices/{id}/cost-allocation

Seluruh endpoint harus dilindungi autentikasi dan authorization sesuai permission yang berlaku.

## **10\. Notification**

Pada tahap awal, notifikasi internal dapat digunakan untuk membantu Owner memantau:

* Invoice yang belum lunas.  
* Invoice yang memiliki sisa kewajiban.  
* Pengiriman yang belum diterima.  
* Pengadaan yang mendekati cutoff jika tanggal cutoff dicatat.  
* Pengadaan Preorder yang belum terpenuhi.  
* Penyesuaian atau refund yang perlu ditindaklanjuti.

Notifikasi kepada pelanggan terkait kesiapan barang Preorder dikelola oleh modul Preorder, bukan modul Procurement and Sourcing.

## **11\. Edge Cases**

1. Penerbit tidak memiliki nomor invoice eksternal.  
2. Nomor invoice eksternal sama dengan invoice dari penerbit lain.  
3. Satu invoice memuat SKU yang sama dengan harga berbeda.  
4. Satu invoice mencampur tujuan Ready Stock dan Preorder.  
5. Harga invoice berbeda dari perkiraan saat pemesanan.  
6. Penerbit memberikan diskon total yang tidak melekat pada SKU tertentu.  
7. Ongkir atau biaya transfer ditagihkan terpisah.  
8. Pembayaran dilakukan beberapa kali.  
9. Pembayaran ongkir dilakukan melalui COD.  
10. Pembayaran melebihi kewajiban invoice.  
11. Barang yang datang kurang dari jumlah invoice.  
12. Barang rusak atau tidak sesuai.  
13. Penerbit memberikan refund sebagian.  
14. Terdapat perubahan informasi rekening atau kontak penerbit.  
15. Cutoff pemesanan berubah atau tidak tersedia.  
16. Pengadaan Preorder tidak dapat dipenuhi sepenuhnya.  
17. Terdapat selisih antara jumlah barang diterima dan jumlah yang dapat dialokasikan untuk Preorder.  
18. Biaya tambahan baru diketahui setelah invoice atau barang diterima.  
19. Penyesuaian biaya terjadi setelah hasil alokasi biaya dibuat.  
20. Transaksi invoice atau penerimaan sudah memiliki riwayat sehingga tidak boleh dihapus tanpa mekanisme koreksi yang dapat diaudit.

## **12\. Acceptance Criteria**

Modul dianggap memenuhi kebutuhan awal apabila:

1. Owner dapat melihat kebutuhan pengadaan Preorder dari data Preorder pelanggan.  
2. Owner dapat mencatat kebutuhan Ready Stock secara manual.  
3. Owner dapat memilih penerbit atau supplier dari data yang sudah tersedia.  
4. Owner dapat membuat dan memperbarui catatan pengadaan.  
5. Owner dapat mencatat total jumlah pesanan yang diajukan kepada penerbit.  
6. Owner dapat mencatat cutoff pemesanan secara manual.  
7. Owner dapat membuat invoice dengan nomor invoice eksternal yang bersifat opsional.  
8. Owner dapat memasukkan beberapa SKU dalam satu invoice.  
9. SKU yang sama dapat dimasukkan dalam beberapa baris dengan harga berbeda.  
10. Satu invoice dapat mencampur tujuan Ready Stock dan Preorder.  
11. Owner dapat mencatat diskon dan biaya tambahan secara terpisah.  
12. Sistem dapat menghitung total invoice.  
13. Sistem dapat mengalokasikan biaya bersama secara proporsional berdasarkan subtotal SKU.  
14. Sistem tetap menyimpan rincian biaya asli secara terpisah dari hasil alokasi.  
15. Owner dapat mencatat beberapa pembayaran untuk satu invoice.  
16. Sistem dapat menghitung total pembayaran dan sisa kewajiban.  
17. Pembayaran COD dapat dicatat.  
18. Owner dapat mencatat informasi pengiriman.  
19. Owner dapat mencatat satu proses penerimaan untuk setiap invoice.  
20. Owner dapat mencatat kondisi barang, kekurangan, dan ketidaksesuaian.  
21. Sistem memperbarui stok fisik berdasarkan jumlah barang yang benar-benar diterima dan layak disimpan.  
22. Owner dapat mencatat refund atau penyesuaian tanpa mengubah invoice asli.  
23. Sistem dapat memperhitungkan penyesuaian dalam pemantauan kewajiban dan estimasi biaya perolehan.  
24. Barang yang diterima untuk Preorder dapat ditelusuri ke kebutuhan Preorder yang dipenuhi.  
25. Seluruh aktivitas penting dapat ditelusuri melalui audit log.

## **13\. Open Questions**

Hal-hal berikut belum ditetapkan dan tidak boleh diasumsikan sebagai keputusan final:

1. **Diskon kode unik:** Apakah istilah ini merujuk pada tambahan nominal transfer untuk identifikasi pembayaran, atau diskon khusus dari penerbit? Jika merupakan tambahan nominal transfer, perlakuannya berbeda dari diskon pembelian.  
2. **Informasi kontak dan rekening per transaksi:** Perlu ditentukan apakah informasi yang berubah cukup dicatat sebagai catatan transaksi atau perlu disimpan sebagai snapshot khusus saat pemesanan dan pembayaran.  
3. **Koreksi invoice:** Perlu ditentukan mekanisme koreksi jika terdapat kesalahan input pada invoice yang sudah memiliki pembayaran atau penerimaan.  
4. **Pembulatan alokasi biaya:** Perlu ditentukan aturan pembulatan agar total alokasi selalu sama dengan total biaya bersama yang dialokasikan.  
5. **Biaya yang baru diketahui setelah penerimaan:** Perlu ditentukan bagaimana sistem memperbarui estimasi HPP dan price\_reference jika biaya tambahan atau refund baru diketahui setelah penerimaan dan perhitungan sebelumnya dilakukan.  
6. **Pengadaan Preorder yang tidak terpenuhi:** Perlu ditetapkan alur bisnis jika penerbit membatalkan atau tidak dapat memenuhi pesanan, termasuk dampaknya terhadap kebutuhan Preorder pelanggan.

&nbsp;