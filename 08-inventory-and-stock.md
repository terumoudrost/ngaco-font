# **Modul Inventory and Stock**

## **1\. Tujuan Modul**

Modul Inventory and Stock mengelola stok fisik buku yang dimiliki dan berada dalam penguasaan Jajan Buku Jogja.

Modul ini bertanggung jawab untuk:

* Mencatat saldo stok fisik per SKU.  
* Membedakan stok Good Condition dan Defect.  
* Mengelola alokasi stok untuk Preorder dan Checkout.  
* Menghitung stok tersedia untuk penjualan.  
* Mencatat seluruh perubahan stok melalui Inventory Movement.  
* Mengelola Stock Opname dan Stock Adjustment.  
* Mendukung pencatatan stok masuk dan keluar secara manual, termasuk transaksi historis.  
* Mendukung Assembly dan Breakdown SKU paket.  
* Menyediakan informasi stok untuk kebutuhan katalog, Preorder, Cart, Checkout, Procurement, dan Admin.  
* Menjaga konsistensi saldo stok serta jejak audit setiap perubahan.

Modul ini hanya mengelola stok fisik milik toko. Stok supplier, publisher, reseller, dan kapasitas virtual Preorder tidak dianggap sebagai stok fisik toko.

## **2\. Ruang Lingkup**

### **2.1 Pengelolaan Stok Fisik**

* Pencatatan stok masuk dan keluar.  
* Saldo stok per SKU.  
* Pemisahan kondisi Good Condition dan Defect.  
* Perhitungan On Hand, Reserved, dan Available.  
* Riwayat pergerakan stok.

### **2.2 Alokasi Stok**

* Alokasi stok fisik untuk Preorder yang barangnya sudah diterima.  
* Alokasi stok untuk Order Checkout.  
* Pelepasan alokasi karena pembatalan, kedaluwarsa, atau tindakan Admin sesuai kewenangan.  
* Pemantauan jumlah stok yang sudah dan belum dialokasikan.

### **2.3 Stock Opname**

* Penghitungan seluruh gudang atau SKU tertentu.  
* Pencatatan hasil penghitungan fisik.  
* Penghitungan ulang apabila terdapat selisih.  
* Stock Adjustment berdasarkan hasil pemeriksaan.  
* Stock Opname Mode untuk membekukan aktivitas yang mengubah stok atau kuota.  
* Penyelesaian Order yang masih berjalan sebelum penghitungan fisik dimulai.

### **2.4 Manual Stock Movement**

* Pencatatan stok masuk dan keluar secara manual.  
* Input tanggal transaksi aktual.  
* Input data pergerakan stok historis untuk migrasi saldo awal.  
* Pencatatan alasan, referensi, dan pengguna yang melakukan input.

### **2.5 Assembly dan Breakdown**

* Mengubah stok beberapa SKU komponen menjadi SKU paket.  
* Membongkar stok SKU paket menjadi SKU komponen.  
* Memeriksa kondisi barang hasil Breakdown.  
* Mencatat seluruh perubahan stok secara atomik.

### **2.6 Laporan Inventori**

* Saldo stok fisik.  
* Stok Good Condition dan Defect.  
* Stok Reserved dan Available.  
* Riwayat Stock Movement.  
* Riwayat Stock Opname dan Adjustment.  
* Riwayat Assembly dan Breakdown.  
* Laporan selisih stok.

### **2.7 Di Luar Ruang Lingkup**

* Pengelolaan banyak gudang.  
* Pengelolaan stok supplier sebagai stok toko.  
* Otomatisasi retur dan klaim kepada supplier.  
* Otomatisasi penilaian kerugian atau penurunan nilai stok rusak.  
* Rekomendasi otomatis pembelian ulang.  
* Pemenuhan pesanan langsung dari supplier kepada pelanggan.  
* Pelacakan stok berdasarkan batch atau receipt untuk kebutuhan FIFO.

## **3\. Business Rules**

### **3.1 Prinsip Dasar Stok**

1. Toko hanya menggunakan satu gudang milik sendiri.  
2. Tidak diperlukan tabel `warehouses` maupun kolom `warehouse_id`.  
3. Stok fisik hanya bertambah setelah barang diterima secara fisik dan berada dalam penguasaan toko.  
4. Stok publisher, supplier, dan reseller tidak boleh dimasukkan ke saldo stok fisik.  
5. Stok virtual Preorder dicatat secara terpisah dari stok fisik.  
6. Setiap SKU memiliki satu baris saldo inventori dengan saldo Good Condition dan Defect yang dipisahkan dalam kolom.  
7. Setiap perubahan saldo stok harus memiliki Inventory Movement sebagai ledger.  
8. Perubahan saldo dan pencatatan movement harus dilakukan dalam satu database transaction.  
9. Saldo stok tidak boleh diubah langsung tanpa proses yang menghasilkan catatan movement.  
10. Movement yang sudah tercatat tidak boleh dihapus atau diedit sembarangan. Koreksi dilakukan melalui movement baru.  
11. Sistem menerapkan FIFO secara operasional: stok yang lebih lama dikeluarkan terlebih dahulu. Sistem tidak perlu mencatat identitas batch atau receipt yang dikeluarkan untuk setiap penjualan Ready Stock.

### **3.2 Kondisi Stok**

Stok fisik dibedakan menjadi dua kondisi:

* **Good Condition:** barang dalam kondisi baik dan dapat dijual melalui penawaran reguler.  
* **Defect:** barang memiliki cacat atau kondisi tertentu dan hanya dapat dijual melalui penawaran khusus, misalnya Defect Sale.

Ketentuan:

1. SKU tetap sama meskipun memiliki stok Good Condition dan Defect.  
2. Tidak dibuat SKU khusus hanya untuk membedakan kondisi barang.  
3. Stok Good Condition dan Defect memiliki saldo On Hand, Reserved, dan Available yang terpisah.  
4. Barang Defect tidak boleh otomatis dianggap sebagai Good Condition.  
5. Pelanggan harus diberi informasi bahwa kondisi cacat dapat bervariasi.  
6. Foto dan deskripsi penawaran Defect Sale menjelaskan kemungkinan kondisi barang. Pelanggan tidak dapat memilih cacat tertentu apabila toko memang tidak menyediakan pilihan tersebut.  
7. Barang yang rusak berat atau tidak layak dijual dikeluarkan dari stok melalui Stock Movement dengan alasan Damaged.  
8. Stok Damaged tidak dipertahankan sebagai kategori saldo stok jual.

### **3.3 On Hand, Reserved, dan Available**

Saldo stok menggunakan tiga konsep:

* **On Hand:** jumlah stok fisik yang dimiliki dan berada dalam penguasaan toko.  
* **Reserved:** bagian stok fisik yang sudah dialokasikan untuk kebutuhan tertentu.  
* **Available:** stok fisik yang masih dapat digunakan untuk penjualan atau kebutuhan operasional yang diizinkan.

Setiap SKU memiliki saldo terpisah untuk Good Condition dan Defect.

Rumus untuk masing-masing kondisi:

`Available = On Hand - Reserved`

Reserved terdiri atas:

1. Reserved Preorder: stok fisik yang sudah diterima dan dialokasikan untuk pelanggan Preorder.  
2. Reserved Checkout: stok fisik yang sudah terikat pada Order hasil Checkout.

Contoh:

| Kondisi | On Hand | Reserved Preorder | Reserved Checkout | Total Reserved | Available |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Good Condition | 80 | 10 | 5 | 15 | 65 |
| Defect | 10 | 2 | 1 | 3 | 7 |

Ketentuan:

1. Reserved tidak boleh lebih besar daripada On Hand.  
2. Available tidak boleh negatif.  
3. Alokasi Good Condition hanya mengurangi Available Good Condition.  
4. Alokasi Defect hanya mengurangi Available Defect.  
5. Penambahan barang ke Cart belum mengurangi Available.  
6. Reserved Checkout dibuat ketika Order berhasil dibuat, bukan ketika barang ditambahkan ke Cart.  
7. Reserved Preorder hanya berlaku setelah barang diterima secara fisik dan dialokasikan.  
8. Preorder pelanggan yang belum dipenuhi secara fisik hanya mengurangi kapasitas virtual Preorder.  
9. Barang yang sudah dialokasikan untuk Preorder tidak boleh dijual sebagai Ready Stock reguler.  
10. Barang yang sudah dialokasikan untuk Checkout tidak boleh digunakan untuk Order lain, Assembly, atau Breakdown.  
11. Total Reserved harus dapat direkonsiliasi dengan seluruh alokasi aktif.  
12. Saldo Available tidak perlu disimpan sebagai kolom karena dapat dihitung dari saldo On Hand dan Reserved.

### **3.4 Stok Virtual Preorder**

1. Stok virtual adalah kapasitas atau komitmen pengadaan, bukan stok fisik.  
2. Kapasitas virtual ditentukan oleh Owner untuk setiap SKU dalam Preorder event.  
3. Kapasitas yang ditetapkan Owner tidak boleh melebihi kuota publisher apabila informasi kuota publisher tersedia.  
4. Jika kuota publisher tidak tersedia, Owner menetapkan batas kapasitas sendiri.  
5. Kuota publisher hanya menjadi referensi batas pengadaan, bukan stok toko.  
6. Pengajuan Preorder pelanggan mengurangi kapasitas virtual yang tersedia.  
7. Pembatalan Preorder dapat mengembalikan kapasitas virtual apabila diperbolehkan oleh kebijakan pembatalan.  
8. Kuota tidak otomatis bertambah ketika toko mengirimkan Purchase Order kepada publisher atau supplier.  
9. Penambahan kapasitas hanya dilakukan oleh Owner atau melalui pengembalian kapasitas akibat pembatalan yang memenuhi syarat.  
10. Kapasitas virtual dicatat per SKU per Preorder event.  
11. Diskon kuantitas Preorder dapat menghitung gabungan kuantitas beberapa SKU dalam satu event, sesuai aturan harga Preorder.  
12. Kuantitas yang sudah diterima dan dialokasikan secara fisik tidak lagi dihitung sebagai kebutuhan virtual yang belum dipenuhi.  
13. Kuantitas yang sudah diterima tetapi belum dialokasikan tetap harus dapat dibedakan dari kebutuhan yang belum diterima.

### **3.5 Alokasi Stok Preorder**

1. Preorder pelanggan bukan transaksi penjualan final.  
2. Preorder tidak otomatis menghasilkan Order atau Invoice.  
3. Tidak ada kewajiban pembayaran DP atau cicilan dalam proses Preorder pada rancangan awal.  
4. Alokasi fisik hanya dapat dilakukan setelah barang diterima melalui proses penerimaan barang.  
5. Satu `preorder_item` dapat dipenuhi dari beberapa penerimaan barang.  
6. Satu penerimaan barang dapat dialokasikan kepada beberapa `preorder_item`.  
7. Jumlah alokasi aktif tidak boleh melebihi jumlah barang yang diterima.  
8. Alokasi aktif tidak boleh membuat Available menjadi negatif.  
9. Alokasi Preorder mempertahankan hubungan dengan `preorder_item_id` dan `goods_receipt_item_id` agar asal penerimaan dapat ditelusuri.  
10. Harga Preorder tetap menggunakan snapshot harga ketika Preorder dikonfirmasi.  
11. Barang yang telah dialokasikan tidak boleh dijual sebagai stok reguler.  
12. Pelanggan memasukkan item Preorder yang sudah siap ke Cart Reguler secara manual.  
13. Menambahkan barang Preorder ke Cart tidak melepaskan alokasi fisik.  
14. Jika Checkout tidak diselesaikan, alokasi tetap berlaku selama masa kesiapan dan kebijakan alokasi masih valid.  
15. Pembatalan atau kedaluwarsa Preorder harus melepaskan alokasi sesuai kebijakan.  
16. Penerimaan sebagian hanya mengubah pemenuhan untuk kuantitas yang benar-benar diterima dan dialokasikan.

### **3.6 Alokasi Stok Checkout**

1. Stok Ready Stock dialokasikan ketika Order berhasil dibuat.  
2. Cart tidak menjadi bukti penjualan final dan tidak mengikat stok.  
3. Validasi ulang stok dilakukan saat Checkout.  
4. Order dapat berisi item Ready Stock dan item Preorder yang sudah siap dibeli.  
5. Sumber pemenuhan ditentukan pada masing-masing `order_items`, bukan berdasarkan satu jenis Order.  
6. Item dengan SKU sama tetapi sumber pemenuhan berbeda harus menjadi baris Order terpisah.  
7. Item Preorder tetap mempertahankan referensi `preorder_item_id`.  
8. Item Preorder yang sudah dialokasikan secara fisik tidak boleh dihitung sebagai stok Ready Stock reguler.  
9. Pembatalan Order harus melepaskan alokasi Checkout untuk item Ready Stock.  
10. Pembatalan Order tidak otomatis menghapus atau melepaskan hak alokasi Preorder yang masih berlaku.  
11. Alokasi Checkout tidak perlu menyimpan referensi `goods_receipt_item_id`.  
12. Pengeluaran stok menerapkan FIFO secara operasional tanpa pencatatan batch pada alokasi Checkout.

### **3.7 Pembatalan Order dan Pelepasan Alokasi**

1. Order yang belum dibayar dalam 24 jam pada umumnya dibatalkan otomatis.  
2. Jika Order dibatalkan karena belum dibayar, Reserved Checkout untuk Ready Stock dikembalikan ke Available.  
3. Jika pelanggan sudah mengunggah bukti transfer sebelum batas 24 jam dan bukti masih menunggu verifikasi Admin, Order tidak otomatis dibatalkan.  
4. Jika bukti transfer ditolak setelah batas waktu, Admin menentukan apakah Order dibatalkan atau tetap pending sambil menunggu bukti transfer baru.  
5. Sistem tidak otomatis membatalkan Order pada saat bukti transfer ditolak.  
6. Jika Order berisi item Preorder yang telah dialokasikan secara fisik, pembatalan Order karena belum dibayar tidak otomatis melepaskan alokasi Preorder.  
7. Masa alokasi Preorder mengikuti tenggat alokasi Preorder tersendiri.  
8. Jika sebagian kuantitas sudah dibeli, sisa alokasi tetap mengikuti tenggat yang berlaku.  
9. Pelepasan alokasi harus dicatat melalui perubahan status alokasi dan Inventory Movement yang sesuai apabila memengaruhi saldo atau jenis alokasi.

### **3.8 Stock Movement**

Jenis movement dapat mencakup:

**Incoming**

* `receipt`: penerimaan barang.  
* `return`: barang kembali dan dinyatakan layak masuk stok.  
* `adjustment_in`: koreksi penambahan stok.  
* `assembly_in`: penambahan stok SKU paket hasil Assembly.  
* `breakdown_in`: penambahan stok SKU komponen hasil Breakdown.

**Outgoing**

* `sale`: barang keluar karena penjualan.  
* `damage`: barang dikeluarkan karena rusak dan tidak layak dijual.  
* `adjustment_out`: koreksi pengurangan stok.  
* `lost`: barang hilang.  
* `internal_use`: penggunaan untuk kebutuhan internal toko.  
* `owner_use`: penggunaan oleh Owner.  
* `gift_promotion`: barang keluar untuk hadiah atau promosi.  
* `assembly_out`: pengurangan stok komponen untuk Assembly.  
* `breakdown_out`: pengurangan stok paket untuk Breakdown.

**Allocation**

* `allocation`: pencatatan alokasi stok fisik.  
* `release_allocation`: pelepasan alokasi stok fisik.

Ketentuan:

1. Setiap movement harus memiliki SKU, kuantitas, jenis movement, tanggal transaksi, dan informasi pencatatan yang diperlukan.  
2. Movement harus mencatat kondisi stok yang terkena perubahan.  
3. Perubahan kondisi dari Good Condition menjadi Defect atau sebaliknya harus tercatat dengan jelas. Implementasi dapat menggunakan dua movement yang saling berpasangan dalam satu transaksi.  
4. Kuantitas movement harus lebih besar dari nol.  
5. Movement harus memiliki alasan atau referensi sesuai jenis transaksinya.  
6. Perubahan saldo dan movement dilakukan secara atomik.  
7. Movement yang berkaitan dengan satu transaksi multi-SKU harus dapat dikelompokkan menggunakan identitas transaksi yang sama.  
8. Movement yang dihasilkan dari Order, Procurement, Stock Adjustment, Assembly, dan Breakdown harus dapat ditelusuri ke sumber transaksinya.  
9. FIFO tidak mengharuskan sistem menyimpan batch atau receipt yang dikeluarkan untuk setiap penjualan Ready Stock.

### **3.9 Manual Stock Movement dan Data Historis**

1. Admin yang berwenang dapat mencatat stok masuk atau keluar secara manual.  
2. Form menyediakan input tanggal transaksi aktual (`transaction_date`).  
3. Tanggal transaksi boleh hari ini atau tanggal sebelumnya, tidak boleh tanggal mendatang.  
4. `created_at` tetap menggunakan waktu sistem ketika data benar-benar dimasukkan.  
5. Tanggal transaksi tidak boleh mengubah atau memundurkan waktu pencatatan sistem.  
6. Sistem harus dapat membedakan input historis dari transaksi yang dicatat pada waktu kejadian.  
7. Data historis wajib memiliki jenis movement, SKU, kuantitas, kondisi, alasan, dan referensi atau catatan yang memadai.  
8. Pencatatan penerimaan barang melalui Procurement tidak boleh diinput ulang sebagai Manual Stock Movement untuk transaksi yang sama.  
9. Untuk penerimaan pembelian, tanggal movement mengikuti tanggal barang diterima secara fisik, bukan tanggal invoice atau pembayaran.  
10. Input historis tidak boleh menghapus atau mengganti riwayat movement yang sudah ada.

Rencana migrasi stok awal:

1. Masukkan invoice pembelian historis melalui Procurement.  
2. Catat penjualan historis yang menyebabkan stok keluar melalui movement manual.  
3. Lakukan Stock Opname untuk mengetahui kondisi fisik stok saat ini.  
4. Catat selisih melalui Stock Adjustment.  
5. Gunakan saldo setelah penyesuaian sebagai saldo operasional berjalan.

### **3.10 Stock Opname**

1. Stock Opname dapat dilakukan kapan saja atas inisiatif Owner.  
2. Tidak ada jadwal otomatis atau frekuensi wajib pada tahap awal.  
3. Penghitungan dapat mencakup seluruh stok atau SKU tertentu.  
4. Stock Opname tetap menghitung barang yang sedang dialokasikan karena alokasi merupakan status pemenuhan, bukan kondisi fisik barang.  
5. Owner memulai Stock Opname dengan mengaktifkan Stock Opname Mode melalui saklar pada Admin Platform.  
6. Tidak diperlukan pembuatan Draft Session sebelum Stock Opname dimulai.  
7. Setelah mode diaktifkan, sistem memblokir aktivitas baru yang dapat mengubah stok atau kuota.  
8. Order yang sudah berjalan harus diselesaikan atau dibatalkan sesuai statusnya sebelum penghitungan fisik dimulai.  
9. Selama penyelesaian Order yang sudah berjalan, sistem tetap mencatat seluruh Stock Movement yang terjadi.  
10. Setelah seluruh Order yang masih berjalan diselesaikan, Owner memulai penghitungan fisik.  
11. Pada saat penghitungan fisik dimulai, sistem mengambil snapshot saldo stok sebagai titik pembanding.  
12. Penghitungan dapat dilakukan secara bertahap dan disimpan sebagai progres penghitungan.  
13. Setiap SKU dan kondisi stok memiliki status penghitungan:  
    1. Not Counted.  
    2. Counted.  
    3. Recount Required.  
14. Hasil yang berbeda dari saldo sistem harus diperiksa dan dapat diminta penghitungan ulang.  
15. Stock Adjustment tidak boleh dilakukan dengan menimpa saldo secara langsung.  
16. Penyesuaian harus melalui Inventory Movement.  
17. Hasil penghitungan yang sudah disubmit dikunci.  
18. Owner dapat membuka kembali bagian yang perlu dihitung ulang dengan alasan yang tercatat di Audit Log.  
19. Hasil harus disubmit kembali setelah penghitungan ulang.  
20. Stock Opname Mode tetap aktif selama proses penghitungan dan Stock Adjustment.  
21. Owner menutup sesi secara manual setelah proses penghitungan dan penyesuaian selesai.  
22. Setelah sesi ditutup, Owner menonaktifkan Stock Opname Mode secara manual.  
23. Tidak ada timeout otomatis untuk Stock Opname Mode.  
24. Jika sesi dibatalkan oleh Owner, mode yang diaktifkan untuk sesi tersebut dinonaktifkan sebagai bagian dari proses pembatalan.

### **3.11 Stock Opname Mode**

Stock Opname Mode merupakan fitur global sistem, bukan hanya pengaturan pada halaman Inventori.

Ketika aktif, sistem membekukan aktivitas baru yang dapat mengubah stok fisik, alokasi, atau kapasitas virtual. Mode ini juga memberikan waktu untuk menyelesaikan Order yang sudah berjalan sebelum penghitungan fisik dimulai.

Aktivitas yang tetap diperbolehkan:

* Pelanggan melihat katalog dan detail produk.  
* Pencarian produk.  
* Wishlist.  
* Menambahkan barang ke Cart.  
* Aktivitas yang tidak mengubah stok atau kuota.  
* Penyelesaian atau pembatalan Order yang sudah ada selama tahap penyelesaian sebelum penghitungan fisik.

Aktivitas yang diblokir:

* Checkout baru dan pembuatan Order baru.  
* Pengajuan Preorder baru.  
* Perubahan atau penambahan kapasitas virtual Preorder.  
* Procurement baru yang menghasilkan perubahan penerimaan stok.  
* Goods Receipt baru.  
* Manual Stock Movement baru.  
* Stock Adjustment di luar proses Stock Opname yang sedang berjalan.  
* Assembly dan Breakdown.  
* Perubahan kondisi stok di luar proses Stock Opname.  
* Alokasi stok baru yang bukan bagian dari penyelesaian Order yang sudah berjalan.  
* Aktivitas lain yang mengubah saldo stok atau kuota.

Ketentuan tambahan:

1. Backend wajib memeriksa status Stock Opname Mode. Menyembunyikan atau menonaktifkan tombol di frontend saja tidak cukup.  
2. Aktivasi dan deaktivasi hanya dapat dilakukan Owner.  
3. Aktivasi dan deaktivasi dicatat dalam Audit Log.  
4. Aktivasi mode langsung memblokir aktivitas baru yang mengubah stok atau kuota.  
5. Order yang sudah berjalan harus diselesaikan atau dibatalkan sebelum penghitungan fisik dimulai.  
6. Setelah tahap penyelesaian Order selesai, sistem mengambil snapshot stok untuk penghitungan fisik.  
7. Selama penghitungan fisik, tidak boleh ada aktivitas operasional lain yang mengubah saldo stok atau kuota, kecuali proses Stock Adjustment yang menjadi bagian dari sesi tersebut.  
8. Jika sesi dibatalkan oleh Owner, mode dinonaktifkan sebagai bagian dari pembatalan.  
9. Jika sesi berhasil diselesaikan dan ditutup, mode tidak otomatis dinonaktifkan. Owner menonaktifkannya secara manual.

### **3.12 Stock Adjustment**

1. Stock Adjustment hanya boleh dilakukan berdasarkan hasil pemeriksaan atau alasan koreksi yang jelas.  
2. Adjustment harus menghasilkan Inventory Movement.  
3. Adjustment tidak boleh mengubah saldo secara langsung.  
4. Setiap Adjustment harus memiliki alasan dan referensi sesi atau transaksi terkait.  
5. Pada tahap awal, Owner membuat dan langsung menyetujui Adjustment dalam satu tindakan.  
6. Tidak diperlukan proses persetujuan kedua untuk Owner.  
7. Sistem harus tetap menyimpan identitas pembuat, waktu, alasan, saldo sebelum dan sesudah, serta movement yang dihasilkan.  
8. Struktur sistem dapat dikembangkan untuk maker-checker pada masa mendatang:  
   1. Admin mengajukan Adjustment.  
   2. Owner menyetujui atau menolak.  
   3. Movement baru dibuat setelah persetujuan Owner.  
9. Pengajuan, persetujuan, penolakan, dan pelaksanaan Adjustment dicatat dalam Audit Log.

### **3.13 Assembly dan Breakdown**

Sistem mendukung dua jenis SKU paket:

**A. Paket dengan komponen yang diketahui**

* Komposisi disimpan pada `sku_components`.  
* Paket tidak memiliki stok independen yang terpisah dari komponen.  
* Penjualan paket mengurangi saldo komponen sesuai komposisi.  
* Komponen tidak boleh dihitung ganda sebagai stok paket dan stok komponen.

**B. Paket tertutup dengan komponen tidak diketahui**

* Memiliki SKU dan saldo stok sendiri.  
* Tidak memiliki baris `sku_components` apabila isi paket tidak diketahui atau diperlakukan sebagai satu unit tertutup.  
* Dapat dibongkar apabila kemudian isi paket diketahui dan dapat dijual terpisah.

**Assembly**

1. Mengurangi stok komponen.  
2. Menambah stok SKU paket.  
3. Jumlah komponen yang digunakan mengikuti `sku_components.quantity`.  
4. Seluruh komponen harus tersedia dan tidak sedang dialokasikan.  
5. Semua movement dilakukan dalam satu database transaction.  
6. Jika salah satu movement gagal, seluruh proses dibatalkan.  
7. Kondisi stok komponen yang digunakan harus diperhatikan. Stok Defect tidak boleh otomatis berubah menjadi Good Condition.

**Breakdown**

1. Mengurangi stok SKU paket.  
2. Menambah stok SKU komponen.  
3. Jumlah komponen mengikuti komposisi paket yang berlaku.  
4. Paket tidak boleh sedang dialokasikan.  
5. Setelah paket dibongkar, kondisi setiap buku harus diperiksa.  
6. Hasil pemeriksaan menentukan apakah buku masuk ke Good Condition atau Defect.  
7. Barang yang rusak berat tidak dimasukkan kembali ke stok jual dan dicatat sebagai movement Damaged.  
8. Semua movement dilakukan secara atomik.

Ketentuan umum:

* Tidak ada bundle di dalam bundle.  
* Komposisi tidak boleh membentuk circular dependency.  
* Assembly dan Breakdown hanya dapat dilakukan dalam satu gudang toko.  
* Tidak ada tambahan biaya Assembly.  
* Nilai inventori dialihkan dari komponen ke paket atau sebaliknya tanpa menambahkan biaya Assembly.  
* Admin dapat melakukan Assembly dan Breakdown secara langsung tanpa persetujuan Owner.  
* Setiap pelaksanaan harus memiliki catatan transaksi dan Audit Log.  
* Movement untuk seluruh SKU yang terlibat harus dapat dikelompokkan dalam satu transaksi Assembly atau Breakdown.

### **3.14 Barang Retur**

1. Pengelolaan retur dan klaim belum menjadi workflow otomatis pada tahap awal.  
2. Barang yang kembali harus diperiksa kondisinya oleh Admin.  
3. Barang yang layak dijual dapat dimasukkan kembali sebagai Good Condition atau Defect.  
4. Barang yang rusak berat tidak boleh dimasukkan kembali sebagai stok jual.  
5. Setiap barang yang dimasukkan kembali harus memiliki Stock Movement.  
6. Refund atau pengembalian dana ditangani melalui modul Payment dan Refund.  
7. Pencatatan retur sederhana pada pengembangan berikutnya dapat digunakan untuk merekam barang yang dikembalikan, jumlah, kondisi hasil pemeriksaan, dan hubungan dengan Order Item.  
8. Pencatatan retur tidak otomatis berarti barang kembali menjadi Good Condition.  
9. Penyebab kerusakan, pihak yang bertanggung jawab, dan penurunan nilai jual dapat dicatat untuk kebutuhan pengembangan berikutnya.

### **3.15 Nilai Persediaan dan Kerugian**

1. Nilai persediaan Good Condition dan Defect menggunakan HPP yang sama.  
2. Perubahan kondisi dari Good Condition menjadi Defect tidak otomatis mengurangi nilai persediaan.  
3. Barang Defect tetap dihitung sebagai persediaan sampai dijual atau dikeluarkan dari inventori.  
4. Harga jual Defect dapat ditetapkan secara terpisah melalui penawaran khusus seperti Defect Sale.  
5. Barang rusak berat atau tidak layak jual dikeluarkan dari inventori melalui Stock Movement dengan alasan Damaged.  
6. Kerugian atas barang rusak atau kehilangan dicatat ketika barang dikeluarkan dari inventori, bukan melalui penurunan nilai otomatis ketika kondisi berubah.  
7. Pencatatan nilai kerugian secara akuntansi dapat diselaraskan dengan modul keuangan dan kebijakan akuntansi toko.

## **4\. User Flow**

### **4.1 Penerimaan Stok dari Procurement**

1. Owner melakukan pengadaan kepada publisher atau supplier.  
2. Admin menerima barang secara fisik.  
3. Admin memeriksa barang dan mencocokkannya dengan dokumen pengadaan.  
4. Admin mencatat Goods Receipt melalui modul Procurement.  
5. Sistem memvalidasi jumlah barang yang diterima.  
6. Sistem menambah saldo On Hand sesuai kondisi barang melalui Inventory Movement `receipt`.  
7. Barang yang diterima dapat dialokasikan untuk Preorder atau menjadi stok tersedia sesuai kebutuhan.  
8. Jika terdapat barang Defect, kondisi barang dicatat secara terpisah.  
9. Seluruh perubahan saldo dan movement disimpan secara atomik.

Penerimaan satu invoice hanya dilakukan melalui satu proses penerimaan sesuai rancangan Procurement. Jika terdapat kekurangan, kelebihan, atau penyesuaian, pencatatannya mengikuti mekanisme adjustment Procurement.

### **4.2 Alokasi Stok untuk Preorder**

1. Barang Preorder diterima secara fisik.  
2. Sistem menampilkan kebutuhan Preorder yang belum terpenuhi.  
3. Admin melakukan alokasi terhadap `preorder_item` yang memenuhi syarat.  
4. Sistem memvalidasi jumlah barang yang diterima dan jumlah yang masih dibutuhkan.  
5. Sistem membuat `stock_allocations`.  
6. Sistem menambah Reserved Preorder pada kondisi stok yang dialokasikan.  
7. Sistem memperbarui status pemenuhan Preorder.  
8. Sistem mengurangi kebutuhan virtual yang belum dipenuhi.  
9. Jika kuantitas yang dialokasikan telah memenuhi kebutuhan pelanggan, sistem memperbarui status kesiapan Preorder.  
10. Sistem mengirim notifikasi kepada pelanggan melalui modul Notification.

### **4.3 Pelepasan Alokasi Preorder**

1. Sistem atau Admin mendeteksi Preorder yang dibatalkan atau alokasinya sudah kedaluwarsa.  
2. Sistem memvalidasi status alokasi.  
3. Alokasi diubah menjadi status nonaktif atau dilepaskan.  
4. Reserved Preorder berkurang.  
5. Stok kembali menjadi Available sesuai kondisi barang.  
6. Hak alokasi dan harga Preorder berakhir sesuai kebijakan.  
7. Sistem mencatat aktivitas dan perubahan stok yang relevan.

### **4.4 Checkout dan Alokasi Ready Stock**

1. Pelanggan memasukkan barang ke Cart.  
2. Sistem belum mengurangi Available Stock.  
3. Pelanggan melakukan Checkout.  
4. Backend memvalidasi stok, kondisi barang, harga, sumber pemenuhan, dan status Stock Opname Mode.  
5. Jika valid, sistem membuat Order dan Order Items.  
6. Sistem membuat alokasi Checkout untuk item Ready Stock.  
7. Sistem memperbarui Reserved Checkout.  
8. Item Preorder yang sudah siap tetap mempertahankan hubungan dengan `preorder_item_id` dan alokasi Preorder yang sudah ada.  
9. Sistem membuat Invoice sesuai proses Checkout.  
10. Jika validasi gagal, Order tidak dibuat dan pelanggan mendapat informasi yang sesuai.

Produk dengan SKU sama dapat muncul sebagai item Ready Stock dan item Preorder yang sudah siap secara terpisah. Harga dan ketersediaan masing-masing mengikuti sumber pemenuhannya.

### **4.5 Penyelesaian Order**

1. Order diproses oleh Admin.  
2. Pembayaran diverifikasi melalui modul Payment.  
3. Barang disiapkan dan dikemas.  
4. Ketika barang keluar untuk pengiriman, sistem mencatat Inventory Movement `sale`.  
5. Stok fisik berkurang pada kondisi yang sesuai.  
6. Alokasi Checkout diselesaikan.  
7. Untuk item Preorder, alokasi Preorder diselesaikan sesuai kuantitas yang dipenuhi.  
8. Perubahan saldo dan movement disimpan secara atomik.  
9. Data pengiriman dilanjutkan melalui modul Shipping.

### **4.6 Pembatalan Order**

1. Order dibatalkan melalui proses yang sah.  
2. Sistem memeriksa sumber pemenuhan setiap Order Item.  
3. Reserved Checkout untuk Ready Stock dilepaskan.  
4. Alokasi Preorder tetap dipertahankan apabila masa alokasinya masih berlaku.  
5. Jika alokasi Preorder memang harus dilepaskan, sistem mengikuti kebijakan pembatalan atau kedaluwarsa Preorder.  
6. Sistem memperbarui saldo dan status alokasi.  
7. Perubahan dicatat dalam Inventory Movement dan Audit Log sesuai kebutuhan.

### **4.7 Manual Stock Movement**

1. Admin membuka halaman Manual Stock Movement.  
2. Admin memilih jenis movement.  
3. Admin memilih SKU dan kondisi stok.  
4. Admin mengisi kuantitas.  
5. Admin memasukkan tanggal transaksi aktual.  
6. Admin mengisi alasan, referensi, dan catatan.  
7. Sistem memvalidasi data.  
8. Sistem menampilkan ringkasan sebelum penyimpanan.  
9. Setelah dikonfirmasi, sistem menyimpan movement dan memperbarui saldo dalam satu database transaction.  
10. Sistem mencatat aktivitas dalam Audit Log.

### **4.8 Stock Opname**

1. Owner memastikan pesanan yang masih berjalan dapat diselesaikan atau dibatalkan terlebih dahulu.  
2. Owner mengaktifkan Stock Opname Mode melalui saklar pada Admin Platform.  
3. Sistem langsung memblokir aktivitas baru yang dapat mengubah stok atau kuota.  
4. Order yang sudah berjalan diselesaikan atau dibatalkan sesuai statusnya.  
5. Setelah tidak ada lagi Order berjalan yang memerlukan perubahan stok, Owner memulai penghitungan fisik.  
6. Sistem mengambil snapshot saldo stok pada saat penghitungan fisik dimulai.  
7. Owner atau Admin melakukan penghitungan fisik secara bertahap.  
8. Hasil penghitungan dicatat berdasarkan SKU dan kondisi stok.  
9. Sistem membandingkan hasil penghitungan dengan saldo snapshot.  
10. SKU dengan selisih ditandai untuk pemeriksaan atau penghitungan ulang.  
11. Owner melakukan atau meminta penghitungan ulang jika diperlukan.  
12. Hasil akhir disubmit dan dikunci.  
13. Owner membuat dan langsung menyetujui Stock Adjustment berdasarkan hasil.  
14. Sistem membuat Inventory Movement untuk Adjustment.  
15. Owner menutup sesi Stock Opname secara manual.  
16. Owner menonaktifkan Stock Opname Mode secara manual.  
17. Sistem mencatat seluruh aktivitas penting dalam Audit Log.

### **4.9 Assembly**

1. Admin membuka fitur Assembly.  
2. Admin memilih SKU paket.  
3. Sistem menampilkan komposisi dari `sku_components`.  
4. Admin memasukkan jumlah paket yang akan dibuat.  
5. Sistem menghitung kebutuhan masing-masing komponen.  
6. Sistem memvalidasi Available Stock komponen.  
7. Sistem memeriksa bahwa komponen tidak sedang dialokasikan.  
8. Sistem menampilkan ringkasan pengurangan komponen dan penambahan paket.  
9. Admin mengonfirmasi Assembly.  
10. Sistem memproses seluruh movement dalam satu database transaction.  
11. Sistem mencatat transaksi Assembly dan Audit Log.

### **4.10 Breakdown**

1. Admin membuka fitur Breakdown.  
2. Admin memilih SKU paket dan jumlah yang akan dibongkar.  
3. Sistem menampilkan komposisi apabila tersedia.  
4. Admin mengonfirmasi Breakdown.  
5. Sistem memvalidasi Available Stock paket.  
6. Sistem mengurangi stok paket dan mencatat movement.  
7. Admin memeriksa kondisi setiap komponen yang dihasilkan.  
8. Admin menentukan kuantitas Good Condition, Defect, dan Damaged.  
9. Sistem menambahkan stok Good Condition dan Defect sesuai hasil pemeriksaan.  
10. Barang Damaged dicatat sebagai barang keluar dari stok jual.  
11. Seluruh movement disimpan secara atomik.  
12. Sistem mencatat transaksi Breakdown dan Audit Log.

## **5\. UI/UX**

### **5.1 Halaman**

Halaman utama modul Inventori:

1. Inventory Dashboard.  
2. Stock List.  
3. Stock Detail.  
4. Inventory Movement.  
5. Manual Stock Movement.  
6. Stock Allocation.  
7. Stock Opname.  
8. Stock Opname Detail.  
9. Stock Adjustment.  
10. Assembly.  
11. Breakdown.  
12. Inventory Reports.

Stock Opname Mode tidak perlu menjadi halaman tersendiri. Saklarnya ditempatkan pada Admin Platform → Settings → Store Operations, dengan informasi status dan konfirmasi tindakan.

### **5.2 Layout**

**Inventory Dashboard**

* Ringkasan jumlah SKU yang memiliki stok.  
* Total stok Good Condition.  
* Total stok Defect.  
* Total Reserved.  
* Total Available.  
* Ringkasan aktivitas stok terbaru.  
* Informasi Stock Opname Mode apabila sedang aktif.

**Stock List**

* Tabel seluruh SKU.  
* Kode SKU dan judul produk.  
* Saldo Good Condition.  
* Reserved Good Condition.  
* Available Good Condition.  
* Saldo Defect.  
* Reserved Defect.  
* Available Defect.  
* Filter berdasarkan kondisi dan status stok.  
* Pencarian berdasarkan judul atau kode SKU.

**Stock Detail**

* Identitas SKU.  
* Saldo stok per kondisi.  
* Rincian Reserved Preorder dan Reserved Checkout.  
* Riwayat Inventory Movement.  
* Riwayat alokasi.  
* Referensi transaksi terkait.

**Inventory Movement**

* Tabel riwayat movement.  
* Tanggal transaksi.  
* Tanggal pencatatan.  
* SKU.  
* Jenis movement.  
* Kondisi stok.  
* Kuantitas.  
* Referensi transaksi.  
* Alasan.  
* Pengguna yang mencatat.

**Stock Opname**

* Status Stock Opname Mode.  
* Cakupan SKU yang dihitung.  
* Waktu mulai penghitungan.  
* Pengguna yang memulai.  
* Status dan progres penghitungan.  
* Ringkasan SKU yang belum dihitung, sudah dihitung, dan perlu dihitung ulang.  
* Ringkasan selisih.

**Stock Opname Detail**

* Tabel SKU yang dihitung.  
* Saldo snapshot sistem.  
* Input jumlah fisik.  
* Selisih.  
* Kondisi stok.  
* Status penghitungan.  
* Catatan pemeriksaan.  
* Riwayat penghitungan ulang.

**Assembly dan Breakdown**

* Form pemilihan SKU paket.  
* Komposisi paket.  
* Jumlah yang akan dibuat atau dibongkar.  
* Kebutuhan komponen.  
* Validasi Available Stock.  
* Hasil pemeriksaan kondisi untuk Breakdown.  
* Ringkasan movement sebelum konfirmasi.

### **5.3 Komponen**

* Stock Summary Card.  
* Stock Condition Badge.  
* Stock Status Badge.  
* Inventory Movement Table.  
* Stock Allocation Table.  
* Stock Opname Progress Table.  
* Stock Adjustment Summary.  
* Assembly Component Table.  
* Breakdown Inspection Table.  
* Transaction Reference Link.  
* Stock Opname Mode Switch.  
* Stock Opname Mode Alert.  
* Confirmation Modal.  
* Historical Transaction Label.

Status stok pada halaman Admin harus membedakan Good Condition dan Defect. Status publik tetap hanya menggunakan Tersedia dan Habis, tanpa menampilkan jumlah stok.

### **5.4 Interaksi**

* Pencarian dan filter stok.  
* Sorting tabel.  
* Input jumlah stok.  
* Input tanggal transaksi.  
* Pemilihan kondisi stok.  
* Melihat detail movement.  
* Melihat sumber alokasi.  
* Mengisi dan menyimpan progres penghitungan Stock Opname.  
* Melakukan penghitungan ulang.  
* Membuat dan menyetujui Adjustment sesuai kewenangan.  
* Mengaktifkan dan menonaktifkan Stock Opname Mode melalui saklar.  
* Mengonfirmasi Assembly dan Breakdown.  
* Melihat ringkasan perubahan stok sebelum transaksi dijalankan.

Aktivasi Stock Opname Mode harus menampilkan konfirmasi bahwa Checkout baru, Preorder baru, dan aktivitas lain yang mengubah stok atau kuota akan diblokir.

Semua tindakan yang mengubah saldo harus memiliki konfirmasi dan validasi backend.

### **5.5 Responsive Behavior**

**Desktop**

* Tabel lengkap dengan kolom saldo dan alokasi.  
* Filter dan pencarian berada di bagian atas.  
* Detail SKU dapat menampilkan ringkasan stok dan riwayat secara berdampingan.  
* Assembly dan Breakdown menggunakan tabel komponen.

**Tablet**

* Tabel dapat digeser horizontal.  
* Form menggunakan layout dua kolom jika ruang mencukupi.

**Mobile**

* Informasi saldo ditampilkan dalam kelompok Good Condition dan Defect.  
* Form menggunakan satu kolom.  
* Tabel dapat digeser horizontal atau disajikan dalam bentuk daftar ringkas.  
* Tombol tindakan utama mudah dijangkau.  
* Konfirmasi transaksi tetap menampilkan ringkasan kuantitas dan kondisi stok.

## **6\. Backend Logic**

### **6.1 Proses**

**A. Perhitungan Saldo**

Sistem menghitung secara terpisah untuk Good Condition dan Defect:

`Available = On Hand - Reserved`

Reserved merupakan total alokasi aktif yang terdiri atas:

* Reserved Preorder.  
* Reserved Checkout.

Sistem harus menjaga konsistensi antara saldo `inventory_stocks` dan rincian alokasi aktif.

**B. Penerimaan Barang**

* Goods Receipt dari Procurement menjadi sumber utama stok masuk.  
* Stok bertambah setelah penerimaan fisik dikonfirmasi.  
* Movement menggunakan tanggal penerimaan aktual.  
* Barang yang diterima dicatat berdasarkan kondisi.  
* Barang Preorder dapat langsung dialokasikan setelah penerimaan.

**C. Alokasi Preorder**

* Sistem memeriksa jumlah Preorder yang belum terpenuhi.  
* Sistem memeriksa kuantitas barang yang diterima.  
* Sistem memeriksa stok yang belum dialokasikan.  
* Sistem membuat alokasi berdasarkan `preorder_item_id` dan `goods_receipt_item_id`.  
* Sistem memperbarui Reserved Preorder.  
* Sistem memperbarui status pemenuhan Preorder.  
* Sistem mengurangi kebutuhan virtual yang belum dipenuhi.

**D. Alokasi Checkout**

* Sistem membaca `order_items`.  
* Item Ready Stock menggunakan alokasi Checkout.  
* Item Preorder mempertahankan referensi `preorder_item_id`.  
* Sistem memvalidasi ketersediaan stok berdasarkan kondisi dan sumber pemenuhan.  
* Sistem membuat alokasi ketika Order berhasil dibuat.  
* Jika proses pembuatan Order gagal, alokasi tidak boleh tertinggal.  
* Alokasi Checkout tidak membutuhkan referensi batch atau receipt.

**E. Penyelesaian Penjualan**

* Ketika barang keluar untuk pengiriman, sistem mengurangi On Hand.  
* Sistem mencatat movement `sale`.  
* Sistem menyelesaikan alokasi yang terkait.  
* Untuk item Preorder, sistem menyelesaikan alokasi Preorder sesuai jumlah yang dipenuhi.  
* Semua perubahan dilakukan secara atomik.  
* Pengeluaran Ready Stock mengikuti FIFO tanpa mewajibkan pencatatan batch pada Order Item atau Stock Allocation.

**F. Stock Movement**

Setiap movement memproses:

1. Validasi SKU.  
2. Validasi kondisi stok.  
3. Validasi kuantitas.  
4. Validasi referensi dan alasan.  
5. Perhitungan saldo sebelum dan sesudah.  
6. Pembuatan Inventory Movement.  
7. Pembaruan kolom saldo yang sesuai pada `inventory_stocks`.  
8. Pencatatan Audit Log apabila aktivitas termasuk aktivitas yang wajib diaudit.

**G. Stock Opname**

* Owner mengaktifkan Stock Opname Mode melalui saklar.  
* Sistem memblokir aktivitas baru yang mengubah stok atau kuota.  
* Order yang sudah berjalan diselesaikan atau dibatalkan sebelum penghitungan fisik dimulai.  
* Sistem mengambil snapshot ketika penghitungan fisik dimulai, setelah penyelesaian Order.  
* Penghitungan dapat disimpan secara bertahap.  
* Sistem membandingkan hasil hitung fisik dengan snapshot.  
* Hasil yang sudah disubmit dikunci.  
* Penghitungan ulang membutuhkan alasan.  
* Owner membuat dan langsung menyetujui Adjustment.  
* Adjustment menghasilkan Inventory Movement.  
* Sesi ditutup secara manual oleh Owner.  
* Stock Opname Mode dinonaktifkan secara manual oleh Owner setelah sesi ditutup.

**H. Assembly**

* Sistem membaca komposisi `sku_components`.  
* Sistem menghitung kebutuhan komponen berdasarkan jumlah paket.  
* Sistem memvalidasi Available Stock setiap komponen.  
* Sistem mengurangi stok komponen.  
* Sistem menambah stok paket.  
* Nilai inventori dialihkan dari komponen ke paket tanpa tambahan biaya Assembly.  
* Semua perubahan dilakukan dalam satu database transaction.  
* Movement komponen dan paket dihubungkan dengan satu identitas transaksi Assembly.

**I. Breakdown**

* Sistem memvalidasi stok paket yang tersedia.  
* Sistem mengurangi stok paket.  
* Admin memeriksa kondisi komponen hasil Breakdown.  
* Sistem menambahkan saldo Good Condition dan Defect sesuai hasil pemeriksaan.  
* Barang Damaged dicatat sebagai movement keluar.  
* Semua perubahan dilakukan dalam satu database transaction.  
* Movement paket dan seluruh komponen dihubungkan dengan satu identitas transaksi Breakdown.

### **6.2 Validasi**

**Validasi Umum**

* SKU harus tersedia dan aktif.  
* Kuantitas harus lebih besar dari nol.  
* Kondisi stok harus valid.  
* Saldo Reserved tidak boleh melebihi On Hand.  
* Available tidak boleh negatif.  
* Perubahan stok harus memiliki movement.  
* Movement tidak boleh diubah atau dihapus sembarangan.  
* Seluruh operasi harus menggunakan database transaction.

**Validasi Alokasi**

* Preorder Item harus memenuhi syarat untuk dialokasikan.  
* Goods Receipt Item harus sudah diterima secara fisik.  
* Kuantitas alokasi Preorder tidak boleh melebihi jumlah yang diterima.  
* Jumlah alokasi tidak boleh melebihi kebutuhan Preorder yang masih harus dipenuhi.  
* Stok yang dialokasikan tidak boleh digunakan untuk kebutuhan lain.  
* Alokasi Checkout harus mengacu pada Order Item yang sah.  
* Alokasi tidak boleh dibuat ketika stok tidak mencukupi.  
* Kondisi stok pada alokasi harus sesuai dengan kondisi saldo yang digunakan.  
* Setiap alokasi harus memiliki tepat satu sumber pemenuhan yang valid.

**Validasi Manual Movement**

* Tanggal transaksi tidak boleh di masa mendatang.  
* Tanggal transaksi boleh hari ini atau masa lalu.  
* Tanggal pencatatan menggunakan waktu sistem.  
* Alasan atau referensi wajib diisi sesuai jenis movement.  
* Movement pengurangan tidak boleh membuat Available negatif.  
* Movement historis harus memiliki penanda atau informasi yang membedakannya dari transaksi yang dicatat tepat waktu.

**Validasi Stock Opname**

* Stock Opname Mode harus aktif sebelum penghitungan dimulai.  
* Order yang masih berjalan harus diselesaikan atau dibatalkan sebelum snapshot penghitungan dibuat.  
* Sesi harus memiliki cakupan yang jelas.  
* SKU yang dihitung harus termasuk dalam cakupan sesi.  
* Hasil hitung tidak boleh negatif.  
* Hasil hitung harus mencatat kondisi stok.  
* Hasil yang sudah disubmit tidak dapat diedit langsung.  
* Recount membutuhkan alasan.  
* Adjustment harus memiliki dasar pemeriksaan.  
* Stock Opname Mode harus diperiksa oleh backend pada setiap aktivitas yang dibatasi.

**Validasi Assembly dan Breakdown**

* SKU paket tidak boleh menjadi komponen dari dirinya sendiri.  
* Komposisi tidak boleh membentuk circular dependency.  
* Paket tidak boleh memiliki komponen berupa paket lain.  
* Quantity komponen harus lebih besar dari nol.  
* Available Stock komponen atau paket harus mencukupi.  
* Stok yang dialokasikan tidak boleh digunakan.  
* Breakdown harus mencatat hasil pemeriksaan kondisi.  
* Perubahan seluruh SKU harus atomik.  
* Kondisi stok tidak boleh berubah secara otomatis tanpa pencatatan movement yang sesuai.

### **6.3 Status dan Transisi**

**Stock Allocation**

Status konseptual:

* Active.  
* Fulfilled.  
* Released.  
* Expired.  
* Cancelled.

Alokasi yang sudah selesai atau dilepaskan tidak lagi dihitung dalam Reserved.

**Stock Opname Session**

Status konseptual:

* In Progress: penghitungan sedang berlangsung.  
* Recount Required: terdapat SKU yang perlu dihitung ulang.  
* Submitted: hasil penghitungan disubmit dan dikunci.  
* Adjustment Applied: Stock Adjustment telah dilaksanakan.  
* Closed: sesi ditutup oleh Owner.  
* Cancelled: sesi dibatalkan oleh Owner dengan alasan.

Tidak ada status Draft karena sesi langsung dimulai ketika Owner mengaktifkan Stock Opname Mode dan memulai penghitungan.

**Stock Adjustment**

Pada tahap awal, Owner membuat dan langsung menyetujui Adjustment dalam satu tindakan. Status konseptual:

* Approved.  
* Applied.

Struktur dapat dikembangkan untuk mendukung:

* Pending Approval.  
* Rejected.

**Stock Opname Mode**

Status:

* Inactive.  
* Active.

Aktivasi dan deaktivasi dilakukan manual oleh Owner. Pembatalan sesi yang masih berjalan menonaktifkan mode sebagai bagian dari proses pembatalan.

### **6.4 Error Handling**

* Jika saldo tidak mencukupi, transaksi ditolak dan saldo tidak berubah.  
* Jika alokasi melebihi stok yang diterima, transaksi ditolak.  
* Jika terdapat konflik pembaruan saldo, sistem harus mencegah double allocation atau overselling.  
* Jika salah satu movement dalam Assembly atau Breakdown gagal, seluruh transaksi dibatalkan.  
* Jika pembaruan saldo gagal disimpan, Inventory Movement juga tidak boleh tersimpan sebagai transaksi berhasil.  
* Jika Audit Log gagal disimpan pada aktivitas yang wajib diaudit, sistem harus menangani kegagalan secara konsisten agar aktivitas tidak dianggap berhasil tanpa jejak audit.  
* Jika Stock Opname Mode aktif, seluruh operasi baru yang diblokir harus ditolak di backend.  
* Jika masih terdapat Order yang berjalan, penghitungan fisik belum dapat dimulai.  
* Jika terjadi kegagalan ketika menyelesaikan Order yang sudah ada, sistem harus menjaga konsistensi antara stok, alokasi, dan status Order.  
* Pesan error kepada pengguna harus menjelaskan masalah tanpa membocorkan detail teknis internal.

## **7\. Database Interaction**

### **7.1 Tabel Inventori**

**`inventory_stocks`**

Menyimpan saldo stok fisik per SKU. Satu SKU memiliki satu baris saldo.

Kolom konseptual:

* `id`  
* `sku_id`  
* `good_on_hand`  
* `good_reserved_preorder`  
* `good_reserved_checkout`  
* `defect_on_hand`  
* `defect_reserved_preorder`  
* `defect_reserved_checkout`  
* `updated_at`

Ketentuan:

* `sku_id` memiliki unique constraint.  
* Tidak menggunakan `warehouse_id`.  
* Available Good Condition dihitung dari `good_on_hand` dikurangi seluruh Reserved Good Condition.  
* Available Defect dihitung dari `defect_on_hand` dikurangi seluruh Reserved Defect.  
* Total Reserved setiap kondisi harus dapat direkonsiliasi dengan alokasi aktif.  
* Nilai saldo tidak boleh negatif.  
* Reserved tidak boleh melebihi On Hand.  
* Kolom Available tidak perlu disimpan karena dapat dihitung.

**`inventory_movements`**

Mencatat ledger perubahan stok.

Kolom konseptual:

* `id`  
* `sku_id`  
* `movement_type`  
* `stock_condition`  
* `quantity`  
* `transaction_date`  
* `reference_type`  
* `reference_id`  
* `movement_group_id` (nullable, untuk mengelompokkan movement multi-SKU)  
* `reason`  
* `created_by`  
* `created_at`

Ketentuan:

* `stock_condition` membedakan Good Condition dan Defect.  
* `transaction_date` menyimpan tanggal kejadian transaksi.  
* `created_at` menyimpan waktu data benar-benar dicatat ke sistem.  
* Movement multi-SKU dapat menggunakan `movement_group_id` yang sama.  
* Movement tidak boleh diedit atau dihapus sembarangan.  
* Koreksi dilakukan melalui movement baru.  
* Perubahan kondisi stok dapat dicatat menggunakan dua movement yang saling berpasangan dalam satu transaksi, misalnya pengurangan Good Condition dan penambahan Defect.  
* Referensi movement harus dapat ditelusuri ke transaksi sumber.

**`stock_allocations`**

Mencatat alokasi stok fisik untuk Preorder dan Checkout.

Kolom konseptual:

* `id`  
* `sku_id`  
* `stock_condition`  
* `preorder_item_id` (nullable)  
* `order_item_id` (nullable)  
* `goods_receipt_item_id` (nullable)  
* `quantity`  
* `status`  
* `allocated_at`  
* `released_at`  
* `created_at`  
* `updated_at`

Ketentuan:

* Setiap alokasi harus memiliki tepat satu sumber: `preorder_item_id` atau `order_item_id`.  
* Alokasi Preorder wajib memiliki `goods_receipt_item_id` untuk menelusuri penerimaan fisik.  
* Alokasi Checkout tidak perlu memiliki `goods_receipt_item_id`.  
* `stock_condition` menunjukkan kondisi stok yang dialokasikan.  
* Reserved dihitung dari alokasi aktif dan dibedakan berdasarkan sumber serta kondisi.  
* Alokasi aktif tidak boleh melebihi stok yang tersedia.  
* Alokasi yang sudah selesai atau dilepaskan tidak lagi dihitung sebagai Reserved.

### **7.2 Tabel Terkait dari Modul Lain**

* `skus`: identitas SKU.  
* `sku_components`: komposisi SKU paket.  
* `goods_receipts` dan `goods_receipt_items`: sumber penerimaan fisik dari Procurement.  
* `preorder_events`: program Preorder.  
* `preorder_event_items`: SKU yang mengikuti Preorder event dan kapasitas virtual.  
* `preorders`: pengajuan Preorder pelanggan.  
* `preorder_items`: rincian dan snapshot harga Preorder.  
* `preorder_batches` dan `preorder_batch_items`: pengelompokan kebutuhan pengadaan.  
* `cart_items`: item Cart, bukan sumber alokasi stok.  
* `orders`: transaksi final.  
* `order_items`: sumber alokasi Checkout dan referensi item Preorder.  
* `audit_logs`: jejak audit aktivitas penting.

### **7.3 Struktur Tambahan yang Diperlukan**

**A. Stok Virtual Preorder**

Struktur stok virtual harus terpisah dari `inventory_stocks`.

Kebutuhan data:

* Kapasitas kuota per SKU per Preorder event.  
* Jumlah kuantitas yang sudah dipesan pelanggan.  
* Jumlah kapasitas yang masih tersedia untuk Preorder baru.  
* Jumlah kebutuhan yang sudah diterima secara fisik.  
* Jumlah yang sudah dialokasikan.  
* Jumlah yang masih belum terpenuhi.

Struktur harus membedakan kapasitas yang masih dapat dipesan dari kebutuhan Preorder yang belum dipenuhi secara fisik. Kuantitas yang sudah dialokasikan secara fisik tidak boleh dihitung lagi sebagai kebutuhan virtual yang belum terpenuhi.

**B. Stock Opname**

Diperlukan struktur untuk:

* Sesi Stock Opname.  
* Cakupan SKU yang dihitung.  
* Snapshot saldo sistem per SKU dan kondisi.  
* Hasil penghitungan fisik per SKU dan kondisi.  
* Status penghitungan.  
* Riwayat penghitungan ulang.  
* Hubungan dengan Stock Adjustment.  
* Waktu mulai penghitungan dan waktu penutupan sesi.

Snapshot dibuat ketika penghitungan fisik dimulai, setelah Order yang masih berjalan diselesaikan atau dibatalkan.

**C. Stock Adjustment**

Diperlukan struktur untuk:

* Referensi sesi Stock Opname atau transaksi terkait.  
* Alasan dan catatan penyesuaian.  
* Saldo sebelum dan sesudah.  
* Pengguna yang membuat dan menyetujui.  
* Waktu persetujuan.  
* Inventory Movement yang dihasilkan.

Pada tahap awal, Owner membuat dan menyetujui Adjustment dalam satu tindakan. Struktur tetap dapat mendukung maker-checker pada pengembangan berikutnya.

**D. Stock Opname Mode**

Diperlukan penyimpanan konfigurasi global yang menunjukkan:

* Status aktif atau tidak aktif.  
* Pengguna yang mengaktifkan.  
* Waktu aktivasi.  
* Pengguna yang menonaktifkan.  
* Waktu deaktivasi.  
* Referensi sesi Stock Opname.

Bentuk penyimpanan final mengikuti rancangan konfigurasi sistem. Backend wajib menggunakan konfigurasi ini untuk memblokir operasi yang tidak diperbolehkan.

**E. Assembly dan Breakdown**

Diperlukan pencatatan transaksi Assembly dan Breakdown untuk mengelompokkan beberapa Inventory Movement yang merupakan satu aktivitas.

Data minimal:

* Jenis operasi.  
* SKU paket.  
* Jumlah paket.  
* Pengguna pelaksana.  
* Waktu transaksi.  
* Catatan.  
* Hasil pemeriksaan kondisi komponen untuk Breakdown.

Setiap movement terkait menggunakan identitas transaksi yang sama. Semua perubahan saldo dan movement harus atomik.

### **7.4 Audit Log**

Aktivitas penting dicatat dalam `audit_logs`, termasuk:

* Perubahan stok.  
* Manual Stock Movement.  
* Stock Opname Mode.  
* Stock Opname dan penghitungan ulang.  
* Stock Adjustment.  
* Assembly dan Breakdown.  
* Perubahan kondisi stok.  
* Pelepasan alokasi.  
* Perubahan konfigurasi inventori.

Inventory Movement dan Audit Log memiliki fungsi berbeda:

* Inventory Movement mencatat perubahan kuantitas dan kondisi stok.  
* Audit Log mencatat siapa yang melakukan tindakan, kapan, terhadap entitas apa, serta perubahan sebelum dan sesudahnya.

Log transaksi dan stok mengikuti kebijakan retensi permanen. Log tidak dihapus secara cascade. Koreksi dicatat sebagai entri baru.

Akses Audit Log dibatasi sesuai role. Owner memiliki akses sesuai kewenangannya, sedangkan Admin operasional tidak otomatis memiliki akses ke seluruh Audit Log.

## **8\. Authorization**

| Aktivitas | Owner | Admin |
| :---- | :---- | :---- |
| Melihat saldo stok | Ya | Ya, sesuai permission |
| Melihat detail movement | Ya | Ya, sesuai permission |
| Mencatat Manual Stock Movement | Ya | Ya, sesuai permission |
| Mengelola alokasi stok | Ya | Ya, sesuai permission |
| Melakukan Assembly | Ya | Ya |
| Melakukan Breakdown | Ya | Ya |
| Mengisi hasil penghitungan Stock Opname | Ya | Sesuai permission |
| Meminta penghitungan ulang | Ya | Sesuai permission |
| Membuat dan menyetujui Stock Adjustment | Ya | Tidak pada tahap awal |
| Mengajukan Stock Adjustment | Ya | Dapat dikembangkan melalui maker-checker |
| Mengaktifkan Stock Opname Mode | Ya | Tidak |
| Menonaktifkan Stock Opname Mode | Ya | Tidak |
| Menutup sesi Stock Opname | Ya | Tidak |
| Melihat seluruh Audit Log | Ya, sesuai kewenangan | Tidak otomatis |

Ketentuan:

1. Owner memiliki kewenangan penuh terhadap pengelolaan inventori.  
2. Pada tahap awal, Owner menjalankan dan menyetujui Stock Adjustment sendiri.  
3. Admin dapat melakukan Assembly dan Breakdown tanpa persetujuan Owner.  
4. Admin hanya dapat melakukan tindakan inventori sesuai permission yang diberikan.  
5. Backend wajib memvalidasi authorization untuk setiap tindakan.  
6. Perubahan permission dan role mengikuti modul Security and Permissions.  
7. Aktivitas penting harus dicatat dalam Audit Log.

## **9\. API / Server Actions**

Endpoint berikut merupakan rancangan konseptual. Nama dan metode final mengikuti implementasi API.

### **9.1 Stock**

* GET `/api/v1/inventory/stocks`  
* GET `/api/v1/inventory/stocks/{sku_id}`  
* GET `/api/v1/inventory/stocks/{sku_id}/movements`

### **9.2 Stock Movement**

* GET `/api/v1/inventory/movements`  
* POST `/api/v1/inventory/movements`  
* GET `/api/v1/inventory/movements/{id}`

Movement yang sudah tercatat tidak menyediakan endpoint edit atau delete biasa.

### **9.3 Stock Allocation**

* GET `/api/v1/inventory/allocations`  
* GET `/api/v1/inventory/allocations/{id}`  
* POST `/api/v1/inventory/allocations`  
* POST `/api/v1/inventory/allocations/{id}/release`

Alokasi Preorder dan Checkout harus memvalidasi sumber pemenuhan masing-masing.

### **9.4 Stock Opname**

* GET `/api/v1/inventory/stocktakes`  
* GET `/api/v1/inventory/stocktakes/{id}`  
* POST `/api/v1/inventory/stocktakes/start`  
* PUT `/api/v1/inventory/stocktakes/{id}/items`  
* POST `/api/v1/inventory/stocktakes/{id}/submit`  
* POST `/api/v1/inventory/stocktakes/{id}/recount`  
* POST `/api/v1/inventory/stocktakes/{id}/cancel`  
* POST `/api/v1/inventory/stocktakes/{id}/close`

Tidak ada endpoint pembuatan Draft Session. Penghitungan dimulai setelah Stock Opname Mode aktif dan Order yang masih berjalan sudah diselesaikan atau dibatalkan.

### **9.5 Stock Adjustment**

* POST `/api/v1/inventory/adjustments`  
* GET `/api/v1/inventory/adjustments`  
* GET `/api/v1/inventory/adjustments/{id}`

Pada tahap awal, pembuatan Adjustment oleh Owner langsung menyetujui dan menerapkannya dalam satu proses. Endpoint approval/reject dapat ditambahkan ketika maker-checker diterapkan.

### **9.6 Assembly dan Breakdown**

* POST `/api/v1/inventory/assembly`  
* POST `/api/v1/inventory/breakdown`  
* GET `/api/v1/inventory/assembly`  
* GET `/api/v1/inventory/breakdown`

### **9.7 Stock Opname Mode**

* GET `/api/v1/inventory/stocktake-mode`  
* POST `/api/v1/inventory/stocktake-mode/activate`  
* POST `/api/v1/inventory/stocktake-mode/deactivate`

Seluruh endpoint harus menerapkan autentikasi, authorization, validasi backend, dan pencatatan audit sesuai kebutuhan.

## **10\. Notification**

Notifikasi inventori terutama ditujukan kepada Admin dan Owner.

Notifikasi yang diperlukan:

* Stock Opname Mode berhasil diaktifkan.  
* Stock Opname Mode dinonaktifkan.  
* Penghitungan Stock Opname membutuhkan penghitungan ulang.  
* Stock Adjustment berhasil diterapkan.  
* Stock Opname selesai.  
* Terdapat kegagalan transaksi stok yang memerlukan pemeriksaan.

Notifikasi pelanggan terkait ketersediaan Preorder atau kesiapan barang ditangani melalui modul Notification dan Preorder, bukan dibuat sebagai mekanisme notifikasi terpisah dalam modul Inventori.

## **11\. Edge Cases**

### **11.1 Stok Tidak Mencukupi**

Transaksi ditolak apabila kuantitas yang diminta melebihi Available Stock pada kondisi yang sesuai.

### **11.2 Alokasi Ganda**

Sistem harus mencegah dua proses mengalokasikan kuantitas fisik yang sama. Validasi dilakukan di backend dengan mekanisme transaksi dan penguncian data yang sesuai.

### **11.3 Penerimaan Sebagian**

Hanya barang yang benar-benar diterima yang dapat menambah On Hand dan dialokasikan untuk Preorder. Sisa kebutuhan tetap berstatus belum terpenuhi.

### **11.4 Satu Preorder dari Beberapa Penerimaan**

Satu `preorder_item` dapat memiliki beberapa alokasi dari penerimaan berbeda. Setiap alokasi harus dapat ditelusuri ke sumber penerimaannya.

### **11.5 Satu Penerimaan untuk Beberapa Preorder**

Satu `goods_receipt_item` dapat dialokasikan kepada beberapa `preorder_item`, tetapi total alokasi tidak boleh melebihi jumlah barang yang diterima.

### **11.6 Order Berisi Ready Stock dan Preorder**

Satu Order dapat memiliki beberapa sumber pemenuhan. Sistem harus memproses setiap `order_item` berdasarkan sumbernya dan tidak menggabungkan alokasi yang berbeda.

### **11.7 Order Kedaluwarsa**

Reserved Checkout Ready Stock dilepaskan ketika Order dibatalkan. Alokasi Preorder tetap mengikuti masa alokasi tersendiri.

### **11.8 Bukti Transfer Menunggu Verifikasi**

Order tidak dibatalkan otomatis apabila bukti transfer sudah diunggah sebelum batas 24 jam dan masih menunggu verifikasi.

### **11.9 Bukti Transfer Ditolak**

Jika bukti ditolak setelah batas waktu, Admin memutuskan apakah Order dibatalkan atau tetap pending sambil menunggu bukti baru. Sistem tidak langsung menghapus alokasi atau membatalkan Order tanpa keputusan Admin.

### **11.10 Stock Opname dan Order yang Masih Berjalan**

Stock Opname Mode dapat diaktifkan untuk memblokir aktivitas baru, tetapi penghitungan fisik belum dimulai sampai Order yang masih berjalan diselesaikan atau dibatalkan. Snapshot penghitungan dibuat setelah tahap tersebut selesai.

### **11.11 Stock Opname Dibatalkan**

Sesi yang sudah dimulai hanya dapat dibatalkan oleh Owner dengan alasan. Pembatalan juga menonaktifkan Stock Opname Mode. Pembatalan tidak boleh menghasilkan Stock Adjustment otomatis.

### **11.12 Selisih Stock Opname**

Selisih tidak boleh langsung mengubah saldo. Sistem harus melalui pemeriksaan dan Stock Adjustment.

### **11.13 Breakdown Paket**

Komponen hasil Breakdown dapat memiliki kondisi berbeda. Sistem harus mendukung pemisahan Good Condition, Defect, dan Damaged dalam satu transaksi Breakdown.

### **11.14 Barang Hilang atau Rusak**

Barang yang hilang atau rusak berat harus dicatat sebagai movement keluar dengan alasan yang sesuai. Barang tersebut tidak boleh tetap dihitung sebagai stok tersedia.

### **11.15 Barang Retur**

Barang yang kembali tidak otomatis masuk stok Good Condition. Admin harus memeriksa kondisi dan mencatat movement yang sesuai.

### **11.16 Data Historis**

Tanggal transaksi dapat lebih lama daripada tanggal input. Sistem tetap menyimpan `created_at` aktual untuk menjaga jejak pencatatan.

### **11.17 Duplikasi Penerimaan**

Penerimaan yang sudah dicatat melalui Procurement tidak boleh dicatat ulang sebagai Manual Stock Movement untuk transaksi yang sama.

### **11.18 Kegagalan Transaksi Multi-SKU**

Jika satu bagian Assembly atau Breakdown gagal, seluruh perubahan harus dibatalkan agar saldo komponen dan paket tidak berbeda dari keadaan yang seharusnya.

### **11.19 Penghapusan SKU**

SKU hanya dapat dihapus jika saldo stoknya kosong dan SKU tidak pernah atau tidak lagi digunakan oleh referensi transaksi maupun data lain yang melarang penghapusan. Riwayat inventori dan transaksi tidak boleh hilang akibat penghapusan master data.

## **12\. Acceptance Criteria**

### **12.1 Saldo Stok**

* \[ \] Sistem mencatat satu baris saldo inventori per SKU.  
* \[ \] Stok Good Condition dan Defect dapat dibedakan.  
* \[ \] On Hand, Reserved Preorder, Reserved Checkout, dan Available dihitung dengan benar untuk masing-masing kondisi.  
* \[ \] Available tidak pernah negatif.  
* \[ \] Stok supplier dan virtual Preorder tidak masuk ke stok fisik.  
* \[ \] FIFO diterapkan tanpa mewajibkan pencatatan batch pada alokasi Checkout.

### **12.2 Inventory Movement**

* \[ \] Setiap perubahan saldo memiliki Inventory Movement.  
* \[ \] Movement mencatat SKU, jenis, kuantitas, kondisi, tanggal transaksi, dan referensi yang sesuai.  
* \[ \] Tanggal transaksi dapat dibedakan dari tanggal pencatatan.  
* \[ \] Movement tidak dapat diedit atau dihapus sembarangan.  
* \[ \] Koreksi menghasilkan movement baru.  
* \[ \] Perubahan saldo dan movement berlangsung secara atomik.  
* \[ \] Movement multi-SKU dapat dikelompokkan dalam satu transaksi.

### **12.3 Alokasi**

* \[ \] Stok Preorder hanya dialokasikan setelah penerimaan fisik.  
* \[ \] Stok Checkout dialokasikan ketika Order berhasil dibuat.  
* \[ \] Cart tidak mengurangi Available Stock.  
* \[ \] Alokasi Preorder dan Checkout dapat ditelusuri ke sumbernya.  
* \[ \] Alokasi Preorder dapat ditelusuri ke Goods Receipt Item.  
* \[ \] Alokasi Checkout tidak mewajibkan referensi Goods Receipt Item.  
* \[ \] Barang yang dialokasikan tidak dapat dijual atau digunakan untuk kebutuhan lain.  
* \[ \] Pelepasan alokasi memperbarui saldo dengan benar.

### **12.4 Stock Opname**

* \[ \] Owner dapat memulai Stock Opname melalui saklar Stock Opname Mode.  
* \[ \] Tidak diperlukan Draft Session sebelum Stock Opname dimulai.  
* \[ \] Aktivitas baru yang mengubah stok atau kuota diblokir setelah mode aktif.  
* \[ \] Order yang masih berjalan diselesaikan atau dibatalkan sebelum penghitungan fisik dimulai.  
* \[ \] Sistem menyimpan snapshot saat penghitungan fisik dimulai.  
* \[ \] Penghitungan dapat dilakukan secara bertahap.  
* \[ \] Selisih dapat ditinjau dan dihitung ulang.  
* \[ \] Hasil yang disubmit terkunci.  
* \[ \] Adjustment menghasilkan movement dan langsung disetujui Owner.  
* \[ \] Owner menutup sesi dan menonaktifkan mode secara manual.  
* \[ \] Tidak ada timeout otomatis.

### **12.5 Assembly dan Breakdown**

* \[ \] Sistem membaca komposisi dari `sku_components`.  
* \[ \] Assembly mengurangi stok komponen dan menambah stok paket.  
* \[ \] Breakdown mengurangi stok paket dan menambah stok komponen.  
* \[ \] Kondisi komponen hasil Breakdown diperiksa.  
* \[ \] Barang Damaged tidak masuk stok jual.  
* \[ \] Semua movement multi-SKU dilakukan secara atomik.  
* \[ \] Admin dapat melakukan Assembly dan Breakdown tanpa persetujuan Owner.

### **12.6 Retur dan Nilai Persediaan**

* \[ \] Barang retur diperiksa sebelum masuk kembali ke stok.  
* \[ \] Barang retur dapat dimasukkan sebagai Good Condition atau Defect.  
* \[ \] Barang Damaged tidak masuk stok jual.  
* \[ \] Nilai persediaan Defect tetap menggunakan HPP yang sama dengan Good Condition.  
* \[ \] Kerugian barang rusak atau hilang dicatat ketika barang dikeluarkan dari inventori.

### **12.7 Audit**

* \[ \] Aktivitas penting inventori tercatat dalam Audit Log.  
* \[ \] Perubahan saldo dapat ditelusuri ke movement.  
* \[ \] Movement dapat ditelusuri ke transaksi sumber.  
* \[ \] Koreksi tidak menghapus jejak lama.  
* \[ \] Akses Audit Log dibatasi sesuai role.

## **13\. Open Questions**

Tidak ada Open Questions bisnis utama yang tersisa untuk rancangan awal modul ini.

Detail teknis yang masih perlu diselaraskan pada dokumen database dan saat implementasi:

1. Nama dan struktur tabel Stock Opname, Stock Adjustment, Assembly, dan Breakdown.  
2. Mekanisme pengelompokan Inventory Movement untuk transaksi multi-SKU.  
3. Struktur penyimpanan konfigurasi global Stock Opname Mode.  
4. Detail pencatatan kapasitas virtual Preorder agar kuota, kebutuhan pengadaan, penerimaan, dan alokasi tidak dihitung ganda.  
5. Detail implementasi FIFO tanpa pelacakan batch pada alokasi Checkout.

Keputusan bisnis yang sudah disepakati dalam dokumen ini menjadi acuan implementasi. Detail teknis dapat disesuaikan sepanjang tidak mengubah perilaku bisnis yang telah ditetapkan.

&nbsp;