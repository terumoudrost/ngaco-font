# **Modul Reservasi Preorder**

**Status Dokumen:** Draft Konsolidasi  
&nbsp;**Modul:** Reservasi Preorder  
&nbsp;**Tujuan Utama:** Mengelola permintaan pemesanan produk Preorder oleh pelanggan sebelum barang tersedia secara fisik di toko, tanpa pembayaran pada tahap reservasi.

## **1\. Tujuan Modul**

Modul Reservasi Preorder mengelola proses pemesanan SKU yang belum tersedia sebagai stok fisik toko.

Reservasi berfungsi untuk:

* Mencatat minat dan komitmen pemesanan pelanggan terhadap SKU Preorder.  
* Mencatat jumlah buku yang perlu diadakan oleh toko.  
* Mengunci harga Preorder yang menjadi hak pelanggan pada saat reservasi.  
* Menjadi dasar perencanaan dan rekap pengadaan kepada penerbit, supplier, atau reseller.  
* Mengelola alokasi barang kepada pelanggan setelah barang diterima secara fisik oleh toko.  
* Menghubungkan proses reservasi dengan Cart Reguler dan Checkout setelah barang siap dibeli.

Reservasi bukan transaksi penjualan yang sudah selesai. Tidak ada pembayaran, biaya pengiriman, maupun pelunasan pada tahap ini.

Proses jual beli dan pembayaran baru dilanjutkan setelah barang diterima secara fisik oleh toko dan dialokasikan untuk pelanggan.

## **2\. Ruang Lingkup**

Modul ini mencakup:

1. Pengajuan Reservasi Preorder oleh pelanggan.  
2. Pencatatan SKU dan kuantitas yang dipesan.  
3. Penetapan dan penguncian harga Preorder.  
4. Pencatatan kebutuhan pengadaan.  
5. Pengelolaan status reservasi.  
6. Penerimaan barang dan alokasi untuk pelanggan melalui integrasi Inventory.  
7. Masa berlaku alokasi setelah barang diterima.  
8. Pengingat kepada pelanggan.  
9. Pelepasan alokasi yang kedaluwarsa.  
10. Penambahan barang yang sudah dialokasikan ke Cart Reguler.

Di luar ruang lingkup modul ini:

* Pengelolaan event dan konfigurasi harga Preorder secara menyeluruh.  
* Detail proses pengadaan dan komunikasi dengan supplier.  
* Pengelolaan stok fisik dan mutasi inventori.  
* Proses Checkout, pembayaran, invoice, dan pengiriman.

Proses tersebut ditangani oleh modul terkait.

## **3\. Business Rules**

### **3.1 Prinsip Reservasi Preorder**

1. Reservasi hanya berlaku untuk SKU yang ditawarkan melalui event Preorder yang masih aktif dan memenuhi ketentuan pemesanan.  
2. Pelanggan melakukan reservasi melalui tab **Reservasi Preorder** pada halaman Cart.  
3. Reservasi mencatat SKU, jumlah, harga yang berlaku, dan identitas pelanggan.  
4. Reservasi tidak memungut DP atau pembayaran apa pun.  
5. Tidak ada biaya pengiriman pada tahap reservasi.  
6. Reservasi belum merupakan transaksi jual beli final.  
7. Reservasi menjadi dasar pencatatan kebutuhan pengadaan toko.  
8. Stok penerbit, supplier, atau reseller bukan stok fisik milik toko dan tidak boleh ditampilkan sebagai stok Ready Stock toko.  
9. Reservasi tidak boleh melebihi kuota pemesanan yang tersedia sesuai ketentuan event Preorder.

### **3.2 Tahapan Harga Preorder**

Event Preorder dapat memiliki tahapan harga:

* Super Early Bird.  
* Early Bird.  
* Preorder Reguler.

Ketentuan:

1. Harga ditentukan berdasarkan waktu reservasi (`reserved_at`), bukan waktu barang tiba atau waktu Checkout.  
2. Sistem menentukan tahap harga yang berlaku ketika pelanggan mengonfirmasi reservasi.  
3. Harga satuan yang disepakati disimpan sebagai snapshot pada setiap item reservasi.  
4. Perubahan tahap harga atau harga aktif event tidak mengubah harga reservasi yang sudah tercatat.  
5. Hak atas harga tersebut tetap berlaku selama reservasi dan alokasinya masih sah.  
6. Setelah alokasi kedaluwarsa, hak atas harga Preorder tersebut berakhir.  
7. Jika pelanggan memiliki beberapa reservasi untuk SKU yang sama dengan harga berbeda, setiap reservasi tetap mempertahankan harga masing-masing.

### **3.3 Penguncian Harga per Item Reservasi**

Penguncian harga dilakukan pada tingkat item reservasi, bukan berdasarkan kombinasi pelanggan dan SKU.

Contoh:

| Reservasi | SKU | Tahap Harga | Harga Satuan | Jumlah |
| :---- | :---- | :---- | :---- | :---- |
| R-001 | SKU A | Super Early Bird | Rp80.000 | 2 |
| R-002 | SKU A | Early Bird | Rp90.000 | 3 |
| R-003 | SKU A | Reguler | Rp100.000 | 1 |

Ketentuan:

1. Setiap reservasi baru dibuat sebagai catatan tersendiri.  
2. Reservasi dengan pelanggan dan SKU yang sama tidak otomatis digabungkan.  
3. Setiap item reservasi menyimpan harga satuan, tahap harga, kuantitas, dan waktu reservasi.  
4. Perubahan harga event tidak mengubah snapshot harga reservasi sebelumnya.  
5. Ketika barang dialokasikan dan ditambahkan ke Cart Reguler, harga dari item reservasi asal tetap digunakan.  
6. Sistem tidak boleh mengganti harga reservasi menjadi harga Ready Stock reguler.  
7. Jika satu pelanggan memiliki beberapa reservasi untuk SKU yang sama, setiap reservasi harus tetap dapat ditelusuri secara terpisah sampai Checkout.

### **3.4 Diskon Kuantitas**

1. Event Preorder dapat menerapkan diskon berdasarkan jumlah pemesanan.  
2. Perhitungan kuantitas mengikuti ketentuan event Preorder yang berlaku.  
3. Jika diskon kuantitas diterapkan, harga akhir yang menjadi hak pelanggan harus disimpan sebagai snapshot pada item reservasi.  
4. Perubahan jumlah reservasi di kemudian hari tidak boleh mengubah harga reservasi lama secara otomatis.  
5. Diskon kuantitas Preorder tidak digabungkan dengan diskon kuantitas reguler.

### **3.5 Kebutuhan Pengadaan**

1. Setiap reservasi yang berhasil dicatat menambah kebutuhan pengadaan toko.  
2. Rekap kebutuhan pengadaan dapat dikelompokkan berdasarkan event, penerbit, supplier, dan SKU.  
3. Pengadaan dapat dilakukan dalam beberapa batch.  
4. Sistem harus dapat melacak jumlah yang sudah diajukan, dipenuhi, dan masih belum terpenuhi.  
5. Satu item reservasi tidak boleh dialokasikan atau dikirim dalam pengadaan melebihi jumlah yang dipesan.  
6. Satu item reservasi tidak boleh dicatat dua kali dalam batch pengadaan yang sama untuk kuantitas yang sama.  
7. Detail proses pengadaan dikelola oleh modul Procurement and Sourcing.

### **3.6 Penerimaan dan Alokasi Barang**

1. Barang harus diterima secara fisik oleh toko sebelum dapat dialokasikan kepada pelanggan.  
2. Penerimaan barang dicatat melalui modul Inventory.  
3. Barang yang sudah diterima dapat dialokasikan berdasarkan item reservasi pelanggan.  
4. Alokasi tidak boleh melebihi jumlah reservasi yang masih aktif dan belum dipenuhi.  
5. Barang yang sudah dialokasikan tidak boleh dialokasikan kembali kepada pelanggan lain.  
6. Alokasi Preorder tidak otomatis dimasukkan ke Cart Reguler.  
7. Pelanggan harus menekan tombol **Tambahkan ke Keranjang** untuk memasukkan barang ke Cart Reguler.  
8. Penambahan ke Cart Reguler tidak memperpanjang masa berlaku alokasi.  
9. Harga Preorder tetap mengikuti snapshot harga reservasi selama alokasi masih berlaku.

### **3.7 Masa Berlaku Alokasi**

1. Masa berlaku alokasi adalah **14 hari kalender**.  
2. Hari pertama perhitungan adalah hari ketika barang sudah diterima secara fisik dan dialokasikan untuk pelanggan (hari ke-0).  
3. Pengingat diberikan:  
   1. Hari ke-0: pemberitahuan barang tersedia.  
   2. Hari ke-7: pengingat pertama.  
   3. Hari ke-12: pengingat terakhir.  
4. Pada akhir masa berlaku hari ke-14, sisa alokasi yang belum dibeli otomatis dibatalkan.  
5. Sisa stok yang dilepaskan kembali menjadi Ready Stock toko.  
6. Hak atas harga Preorder untuk kuantitas yang belum dibeli ikut berakhir.  
7. Jika sebagian kuantitas sudah dibeli, sisa kuantitas tetap mengikuti batas waktu alokasi awal.  
8. Barang yang sudah ditambahkan ke Cart Reguler tetap tunduk pada masa berlaku alokasi asalnya.  
9. Barang dengan alokasi yang sudah kedaluwarsa tidak dapat di-Checkout menggunakan harga Preorder lama.

### **3.8 Pembatalan Reservasi**

1. Pembatalan oleh pelanggan mengikuti aturan pembatalan pada dokumen Business Rules and Workflows.  
2. Secara umum, pelanggan hanya dapat membatalkan sebelum pembayaran.  
3. Pembatalan oleh admin dapat dilakukan kapan saja sesuai prosedur dan kewenangan yang berlaku.  
4. Pembatalan tidak boleh menghapus riwayat reservasi dan perubahan statusnya.  
5. Jika pembatalan menyebabkan jumlah kebutuhan pengadaan berubah, rekap pengadaan harus diperbarui.  
6. Jika barang sudah dialokasikan, pelepasan alokasi harus tercatat dalam Inventory.  
7. Tidak ada ketentuan forfeiture atau pengembalian DP karena reservasi tidak menggunakan DP.

Ketentuan lebih rinci mengenai pembatalan setelah proses pengadaan dimulai perlu ditetapkan dalam SOP.

## **4\. User Flow**

### **4.1 Flow Reservasi oleh Pelanggan**

1. Pelanggan membuka halaman detail produk Preorder.  
2. Pelanggan memilih SKU dan jumlah yang ingin dipesan.  
3. Pelanggan menambahkan item ke tab Reservasi Preorder pada Cart.  
4. Pelanggan membuka tab **Reservasi Preorder**.  
5. Sistem menampilkan daftar SKU, jumlah, harga, dan ringkasan reservasi.  
6. Pelanggan memeriksa kembali pesanan.  
7. Pelanggan menekan tombol **Reservasi Sekarang**.  
8. Sistem memvalidasi event, SKU, kuota, jumlah, dan harga.  
9. Sistem membuat catatan reservasi beserta snapshot harga setiap item.  
10. Sistem mencatat kebutuhan pengadaan.  
11. Sistem menampilkan konfirmasi bahwa reservasi berhasil.

Tidak ada pembayaran atau biaya pengiriman pada proses ini.

### **4.2 Flow Pengadaan**

1. Admin membuka rekap kebutuhan Preorder.  
2. Sistem menampilkan kebutuhan berdasarkan event, penerbit, supplier, dan SKU.  
3. Admin menentukan jumlah yang akan diajukan kepada supplier atau penerbit.  
4. Admin membuat batch pengadaan.  
5. Sistem mencatat item reservasi dan kuantitas yang tercakup dalam batch.  
6. Admin memperbarui status pengadaan sesuai perkembangan.  
7. Ketika barang tiba, admin mencatat penerimaan melalui modul Inventory.

### **4.3 Flow Penerimaan dan Alokasi**

1. Admin mencatat barang yang diterima secara fisik.  
2. Sistem memperbarui stok fisik toko.  
3. Sistem mencocokkan barang yang diterima dengan kebutuhan Preorder.  
4. Admin atau proses sistem mengalokasikan kuantitas kepada item reservasi yang berhak.  
5. Sistem mencatat waktu penerimaan dan alokasi.  
6. Sistem menetapkan masa berlaku alokasi selama 14 hari kalender.  
7. Sistem mengirim notifikasi kepada pelanggan.  
8. Pelanggan dapat menambahkan barang ke Cart Reguler.

### **4.4 Flow Penambahan ke Cart Reguler**

1. Pelanggan membuka daftar reservasi yang sudah tersedia.  
2. Pelanggan memilih SKU yang telah dialokasikan untuknya.  
3. Sistem menampilkan jumlah yang masih dapat ditambahkan dengan format **Sisa {jumlah} unit**.  
4. Pelanggan menekan **Tambahkan ke Keranjang**.  
5. Sistem memindahkan kuantitas yang dipilih ke Cart Reguler dengan referensi item reservasi asal.  
6. Harga Preorder tetap dipertahankan.  
7. Kuantitas sisa alokasi diperbarui.  
8. Pelanggan dapat melakukan Checkout bersama produk Ready Stock.

### **4.5 Flow Alokasi Kedaluwarsa**

1. Sistem memeriksa masa berlaku alokasi.  
2. Jika sudah melewati batas 14 hari kalender, sistem mengidentifikasi sisa kuantitas yang belum dibeli.  
3. Sistem membatalkan sisa alokasi.  
4. Sistem melepaskan stok ke Ready Stock.  
5. Sistem mengakhiri hak harga Preorder untuk sisa kuantitas tersebut.  
6. Jika item masih berada di Cart Reguler, item tidak dapat dilanjutkan menggunakan harga dan alokasi lama.  
7. Sistem mencatat riwayat kedaluwarsa dan mengirim notifikasi kepada pelanggan.

## **5\. UI/UX**

### **5.1 Halaman**

Halaman yang berkaitan dengan modul ini:

1. Detail Produk Preorder.  
2. Cart — tab Reservasi Preorder.  
3. Riwayat Reservasi pada akun pelanggan.  
4. Detail Reservasi.  
5. Halaman atau bagian informasi ketersediaan barang yang telah dialokasikan.

### **5.2 Layout**

**A. Detail Produk Preorder**

Menampilkan:

* Informasi produk dan SKU.  
* Harga berdasarkan tahap Preorder yang sedang berlangsung.  
* Periode Preorder.  
* Estimasi ketersediaan.  
* Ketentuan Preorder.  
* Pemilihan jumlah.  
* Tombol untuk menambahkan produk ke Reservasi Preorder.

**B. Cart — Reservasi Preorder**

Menggunakan satu halaman Cart dengan tab:

* Reservasi Preorder.  
* Reguler.

Pada tab Reservasi Preorder ditampilkan:

* Daftar produk dan SKU.  
* Jumlah pesanan.  
* Harga satuan.  
* Subtotal per item.  
* Ringkasan jumlah reservasi.  
* Tombol **Reservasi Sekarang**.

**C. Daftar Reservasi**

Menampilkan reservasi berdasarkan identitas reservasi masing-masing.

Jika pelanggan memiliki beberapa reservasi untuk SKU yang sama, masing-masing reservasi tetap ditampilkan atau dapat ditelusuri secara terpisah.

**D. Barang yang Sudah Dialokasikan**

Menampilkan:

* SKU dan nama produk.  
* Jumlah yang dialokasikan.  
* Jumlah yang sudah ditambahkan ke Cart Reguler.  
* Sisa kuantitas yang masih dapat ditambahkan.  
* Harga Preorder yang berlaku.  
* Batas akhir alokasi.  
* Tombol **Tambahkan ke Keranjang** jika masih ada kuantitas yang dapat ditambahkan.

### **5.3 Komponen**

Komponen utama:

* Product Preorder Card.  
* Price Phase Indicator.  
* Quantity Selector.  
* Reservation Item Card.  
* Reservation Summary.  
* Reservation Status Badge.  
* Allocation Expiry Information.  
* Add to Cart Button.  
* Reservation History List.

### **5.4 Interaksi**

1. Pelanggan dapat menambahkan beberapa SKU ke Reservasi Preorder.  
2. Pelanggan dapat mengubah kuantitas selama reservasi belum dikonfirmasi.  
3. Setelah reservasi dikonfirmasi, harga dan jumlah yang tercatat menjadi snapshot reservasi.  
4. Pelanggan dapat melakukan reservasi baru untuk SKU yang sama tanpa mengubah reservasi sebelumnya.  
5. Jika SKU yang sama memiliki harga berbeda pada beberapa reservasi, sistem menampilkan masing-masing harga sesuai reservasi asal.  
6. Tombol **Tambahkan ke Keranjang** hanya tersedia untuk barang yang sudah diterima dan dialokasikan.  
7. Penambahan ke Cart Reguler dibatasi oleh jumlah alokasi yang masih tersedia.  
8. Sistem menampilkan **Sisa {jumlah} unit** selama masih ada kuantitas alokasi yang belum dimasukkan ke Cart Reguler.  
9. Jika seluruh kuantitas alokasi sudah dimasukkan ke Cart Reguler, informasi sisa dan tombol penambahan disembunyikan.  
10. Jika pelanggan mengurangi atau menghapus kuantitas dari Cart Reguler, kuantitas tersebut dikembalikan ke alokasi reservasi asal selama alokasi masih aktif.  
11. Jika alokasi kedaluwarsa, tombol penambahan tidak lagi tersedia.

### **5.5 Responsive Behavior**

* Tampilan mobile mengutamakan informasi produk, harga, jumlah, dan status reservasi.  
* Ringkasan reservasi dan tombol utama mudah dijangkau.  
* Daftar reservasi menggunakan layout card pada layar kecil.  
* Informasi masa berlaku alokasi harus tetap mudah ditemukan.  
* Tampilan desktop dapat menggunakan tabel untuk memudahkan pemeriksaan beberapa reservasi sekaligus.

## **6\. Backend Logic**

### **6.1 Proses**

**A. Pembuatan Reservasi**

1. Sistem menerima permintaan reservasi dari pelanggan.  
2. Sistem memvalidasi event Preorder dan SKU.  
3. Sistem menentukan tahap harga yang berlaku berdasarkan waktu reservasi.  
4. Sistem menghitung harga sesuai ketentuan event dan diskon kuantitas.  
5. Sistem menyimpan data reservasi dan snapshot setiap item.  
6. Sistem mencatat kebutuhan pengadaan.  
7. Sistem mengirim konfirmasi reservasi.

**B. Penguncian Harga**

1. Harga aktif event digunakan untuk menghitung harga saat reservasi.  
2. Harga satuan akhir disimpan pada item reservasi.  
3. Tahap harga dan rincian perhitungan yang relevan disimpan sebagai snapshot.  
4. Perubahan harga event tidak memperbarui snapshot reservasi yang sudah ada.  
5. Ketika item masuk Cart Reguler, harga diambil dari snapshot reservasi asal.

**C. Penerimaan dan Alokasi**

1. Inventory mencatat penerimaan barang secara fisik.  
2. Sistem mencocokkan penerimaan dengan kebutuhan Preorder.  
3. Sistem mencatat jumlah yang dialokasikan untuk setiap item reservasi.  
4. Sistem menyimpan waktu alokasi.  
5. Sistem menetapkan batas akhir alokasi.  
6. Sistem mengirim notifikasi ketersediaan kepada pelanggan.

**D. Penambahan ke Cart Reguler**

1. Sistem memeriksa status reservasi dan alokasi.  
2. Sistem memeriksa masa berlaku.  
3. Sistem memeriksa kuantitas alokasi yang belum dimasukkan ke Cart Reguler.  
4. Sistem membuat atau memperbarui item Cart dengan referensi ke item reservasi asal.  
5. Sistem menggunakan harga snapshot reservasi.  
6. Sistem memperbarui jumlah alokasi yang masih dapat ditambahkan.

**E. Kedaluwarsa Alokasi**

1. Sistem menjalankan pemeriksaan alokasi yang sudah melewati batas waktu.  
2. Sistem menghitung sisa kuantitas yang belum dibeli.  
3. Sistem membatalkan sisa alokasi.  
4. Sistem melepaskan stok ke Ready Stock.  
5. Sistem menandai hak harga Preorder untuk sisa kuantitas sebagai kedaluwarsa.  
6. Sistem menonaktifkan item terkait di Cart Reguler jika masih menggunakan alokasi tersebut.  
7. Sistem menyimpan riwayat proses.

### **6.2 Validasi**

Sistem harus memvalidasi:

* Pelanggan sudah login.  
* Event Preorder masih menerima reservasi.  
* SKU termasuk dalam event dan memenuhi syarat pemesanan.  
* Kuota pemesanan masih tersedia.  
* Jumlah pemesanan memenuhi batas minimum atau maksimum jika ada.  
* Harga dan tahap harga sesuai waktu reservasi.  
* Snapshot harga tersimpan dengan benar.  
* Kuantitas yang dialokasikan tidak melebihi kuantitas reservasi yang masih aktif.  
* Kuantitas yang dimasukkan ke Cart Reguler tidak melebihi sisa alokasi.  
* Alokasi belum kedaluwarsa.  
* Referensi item Cart tetap menunjuk pada item reservasi asal.

### **6.3 Status dan Transisi**

Status reservasi perlu membedakan status proses reservasi, pengadaan, dan alokasi agar satu status tidak mewakili beberapa kondisi yang berbeda.

**Status Reservasi:**

| Status | Keterangan |
| :---- | :---- |
| Pending | Reservasi sedang diproses atau menunggu konfirmasi sistem. |
| Confirmed | Reservasi berhasil dicatat dan menjadi kebutuhan pengadaan. |
| Cancelled | Reservasi dibatalkan. |
| Completed | Seluruh kuantitas reservasi sudah dibeli melalui Checkout. |

**Status Pengadaan** dikelola oleh modul Procurement and Sourcing.

**Status Alokasi:**

| Status | Keterangan |
| :---- | :---- |
| Not Allocated | Barang belum diterima atau belum dialokasikan. |
| Partially Allocated | Sebagian kuantitas sudah dialokasikan. |
| Allocated | Kuantitas reservasi sudah dialokasikan seluruhnya. |
| Partially Purchased | Sebagian kuantitas alokasi sudah dibeli. |
| Completed | Seluruh kuantitas reservasi sudah dibeli. |
| Expired | Sisa alokasi kedaluwarsa dan dilepaskan. |
| Cancelled | Alokasi dibatalkan melalui proses pembatalan. |

Status aktual dapat dikelola per item reservasi agar beberapa SKU dalam satu reservasi dapat memiliki perkembangan yang berbeda.

### **6.4 Error Handling**

* Event sudah ditutup: reservasi baru ditolak.  
* SKU tidak lagi memenuhi syarat Preorder: sistem menolak reservasi dan memberikan informasi yang sesuai.  
* Kuota tidak mencukupi: sistem menampilkan jumlah yang masih dapat dipesan jika informasi tersebut tersedia.  
* Harga berubah ketika pelanggan sedang membuka halaman: sistem menggunakan harga terbaru saat konfirmasi dan meminta pelanggan meninjau ulang jika berbeda.  
* Gagal menyimpan reservasi: sistem tidak boleh membuat catatan pengadaan parsial.  
* Barang diterima kurang dari jumlah kebutuhan: alokasi dilakukan sesuai jumlah fisik yang tersedia.  
* Barang diterima melebihi kebutuhan reservasi: kelebihan masuk ke stok Ready Stock setelah pencatatan Inventory.  
* Alokasi kedaluwarsa: sistem menolak penambahan ke Cart Reguler menggunakan alokasi lama.  
* Item Cart mengacu pada alokasi kedaluwarsa: sistem meminta pelanggan memperbarui keranjang sebelum Checkout.  
* Terjadi permintaan bersamaan untuk kuota yang sama: sistem harus mencegah reservasi atau alokasi melebihi batas melalui transaksi database dan penguncian yang sesuai.

## **7\. Database Interaction**

### **7.1 Tabel Utama**

Nama tabel internal yang digunakan:

* `preorders`  
* `preorder_items`

Tidak menggunakan nama tabel `reservations` atau `reservation_items`.

**Tabel `preorders`**

Mencatat transaksi atau kelompok reservasi Preorder milik pelanggan.

Data yang diperlukan antara lain:

* ID reservasi.  
* Customer ID.  
* Preorder event ID.  
* Nomor atau kode reservasi.  
* Waktu reservasi.  
* Status reservasi.  
* Waktu pembatalan jika ada.  
* Catatan yang relevan.

**Tabel `preorder_items`**

Mencatat setiap SKU dan jumlah yang dipesan dalam satu reservasi.

Data yang diperlukan antara lain:

* ID item reservasi.  
* Preorder ID.  
* SKU ID.  
* Quantity.  
* Unit price snapshot.  
* Price phase snapshot.  
* Price calculation snapshot jika diperlukan.  
* Subtotal snapshot.  
* Quantity yang sudah dipenuhi.  
* Quantity yang sudah dialokasikan.  
* Quantity yang sudah dibeli.  
* Status pemenuhan.  
* Waktu alokasi.  
* Batas akhir alokasi.

Struktur final dan detail kolom mengikuti dokumen Database and Relationships.

### **7.2 Relasi dengan Tabel Lain**

* `preorders` berelasi dengan customer.  
* `preorders` berelasi dengan event Preorder.  
* `preorder_items` berelasi dengan `preorders`.  
* `preorder_items` berelasi dengan SKU.  
* `preorder_items` berelasi dengan data pengadaan.  
* `preorder_items` berelasi dengan alokasi inventori.  
* `cart_items` dapat menyimpan referensi nullable ke `preorder_item_id` untuk barang Preorder yang sudah dialokasikan dan dimasukkan ke Cart Reguler.  
* Item Cart yang berasal dari Preorder harus tetap dapat ditelusuri ke snapshot harga reservasi asal.

### **7.3 Prinsip Konsistensi Data**

1. Setiap reservasi baru memiliki identitas tersendiri.  
2. Beberapa reservasi dari pelanggan yang sama untuk SKU yang sama tidak boleh digabungkan secara otomatis.  
3. Harga snapshot tidak diperbarui hanya karena harga event berubah.  
4. Perubahan kuantitas dan alokasi harus tercatat.  
5. Kuantitas yang sudah dibeli tidak boleh dilepaskan kembali sebagai stok.  
6. Penghapusan atau pembatalan tidak boleh menghilangkan riwayat transaksi.  
7. Semua perubahan penting harus dapat diaudit.

## **8\. Authorization**

**Customer**

* Melihat event Preorder yang aktif.  
* Membuat reservasi.  
* Melihat reservasi miliknya.  
* Melihat status pengadaan dan alokasi yang boleh diinformasikan.  
* Menambahkan barang yang sudah dialokasikan ke Cart Reguler.  
* Mengajukan pembatalan sesuai aturan bisnis.

**Admin**

* Melihat seluruh reservasi.  
* Melihat rekap kebutuhan Preorder.  
* Mengelola status reservasi sesuai kewenangan.  
* Mengelola proses alokasi melalui integrasi Inventory.  
* Membatalkan reservasi sesuai kewenangan.  
* Melihat riwayat perubahan dan aktivitas.

**Owner**

* Memiliki akses pengawasan dan pengelolaan sesuai role dan permission.  
* Dapat melihat laporan reservasi, pengadaan, alokasi, serta riwayat audit.

Semua tindakan admin yang memengaruhi reservasi, harga, pembatalan, atau alokasi harus tercatat dalam audit log.

## **9\. API / Server Actions**

Endpoint REST API direncanakan menggunakan prefix `/api/v1/`.

Contoh endpoint:

**Customer**

* `GET /api/v1/preorders`  
* `GET /api/v1/preorders/{id}`  
* `POST /api/v1/preorders`  
* `GET /api/v1/account/preorders`  
* `GET /api/v1/account/preorders/{id}`  
* `POST /api/v1/preorders/{id}/cancel`  
* `POST /api/v1/preorder-items/{id}/add-to-cart`

**Admin**

* `GET /api/v1/admin/preorders`  
* `GET /api/v1/admin/preorders/{id}`  
* `GET /api/v1/admin/preorders/summary`  
* `POST /api/v1/admin/preorder-items/{id}/allocate`  
* `POST /api/v1/admin/preorders/{id}/cancel`

Daftar endpoint merupakan rancangan awal. Implementasi customer tetap mengutamakan server-rendered flow CodeIgniter 4\. REST API terutama digunakan untuk kebutuhan backend, admin, dan pengujian.

## **10\. Notification**

Notifikasi yang diperlukan:

| Peristiwa | Waktu | Pesan atau Tujuan |
| :---- | :---- | :---- |
| Reservasi berhasil | Setelah reservasi dikonfirmasi | Memberikan ringkasan reservasi dan harga yang tercatat. |
| Perubahan informasi pengadaan | Jika ada perkembangan yang relevan | Memberikan informasi perkembangan kepada pelanggan. |
| Barang tersedia | Hari ke-0 | "Pesanan Preorder kamu sudah tersedia dan siap dilanjutkan ke pembayaran." |
| Pengingat pertama | Hari ke-7 | Mengingatkan pelanggan untuk melanjutkan pembelian. |
| Pengingat terakhir | Hari ke-12 | Mengingatkan pelanggan bahwa masa alokasi segera berakhir. |
| Alokasi kedaluwarsa | Hari ke-14 | Memberitahukan bahwa sisa alokasi dan hak harga Preorder telah berakhir. |
| Pembatalan reservasi | Setelah pembatalan | Memberikan informasi pembatalan dan konsekuensinya. |

Kanal notifikasi:

* Inbox website.  
* Push notification jika PWA dan izin notifikasi tersedia.  
* Google Calendar sebagai integrasi opsional apabila pelanggan memberikan persetujuan.

Tidak diasumsikan adanya email rutin atau WhatsApp Business API berbayar.

## **11\. Edge Cases**

1. **Pelanggan memesan SKU yang sama pada tanggal berbeda.**  
   &nbsp;Sistem membuat item reservasi terpisah dan menyimpan snapshot harga masing-masing.  
2. **Pelanggan memiliki beberapa reservasi untuk SKU yang sama dalam satu event.**  
   &nbsp;Setiap reservasi tetap dapat ditelusuri secara terpisah meskipun SKU-nya sama.  
3. **Tahap harga berubah setelah reservasi dibuat.**  
   &nbsp;Harga reservasi lama tetap menggunakan snapshot harga saat reservasi.  
4. **Event Preorder berakhir sebelum barang tiba.**  
   &nbsp;Reservasi yang sudah dikonfirmasi tetap diproses sesuai ketentuan event.  
5. **Supplier tidak dapat memenuhi seluruh kebutuhan.**  
   &nbsp;Sistem mencatat kuantitas yang belum terpenuhi dan admin melakukan tindak lanjut sesuai prosedur pengadaan dan pembatalan.  
6. **Barang diterima sebagian.**  
   &nbsp;Sistem hanya mengalokasikan jumlah yang benar-benar sudah diterima secara fisik.  
7. **Barang diterima tetapi belum dialokasikan.**  
   &nbsp;Barang tetap tercatat sebagai stok fisik toko, tetapi belum dianggap sebagai alokasi pelanggan.  
8. **Pelanggan memiliki beberapa reservasi dengan harga berbeda dan barang tiba bersamaan.**  
   &nbsp;Sistem tetap mengalokasikan dan menampilkan setiap reservasi dengan harga asalnya.  
9. **Pelanggan memasukkan sebagian kuantitas ke Cart Reguler.**  
   &nbsp;Sisa alokasi tetap tersedia untuk ditambahkan sampai batas waktu alokasi.  
10. **Pelanggan menghapus atau mengurangi item dari Cart Reguler.**  
    &nbsp;Kuantitas dikembalikan ke alokasi asal selama masa alokasi masih berlaku.  
11. **Alokasi kedaluwarsa ketika item masih berada di Cart Reguler.**  
    &nbsp;Item tidak dapat di-Checkout menggunakan harga Preorder lama.  
12. **Sebagian kuantitas sudah dibeli dan sisanya belum.**  
    &nbsp;Kuantitas yang sudah dibeli menjadi bagian dari order, sedangkan sisanya tetap mengikuti batas waktu alokasi awal.  
13. **Pelanggan membatalkan reservasi setelah toko mulai melakukan pengadaan.**  
    &nbsp;Sistem mencatat pembatalan dan admin menangani konsekuensi operasional sesuai SOP yang berlaku.  
14. **Terjadi pembatalan oleh admin setelah barang diterima.**  
    &nbsp;Sistem harus memperbarui status reservasi dan melepaskan alokasi melalui Inventory jika barang belum dibeli.  
15. **Checkout dimulai sebelum alokasi kedaluwarsa tetapi pembayaran belum selesai ketika batas waktu terlewati.**  
    &nbsp;Sistem perlu memiliki aturan konsistensi waktu dan status Checkout agar tidak terjadi penjualan dengan alokasi yang sudah kedaluwarsa.

## **12\. Acceptance Criteria**

Modul dianggap memenuhi kebutuhan apabila:

* \[ \] Pelanggan dapat membuat reservasi untuk SKU Preorder yang memenuhi syarat.  
* \[ \] Reservasi tidak meminta DP atau pembayaran.  
* \[ \] Reservasi tidak menghitung biaya pengiriman.  
* \[ \] Sistem menyimpan snapshot harga dan tahap harga setiap item reservasi.  
* \[ \] Pelanggan dapat memiliki beberapa reservasi untuk SKU yang sama dengan harga berbeda.  
* \[ \] Reservasi baru tidak mengubah harga atau kuantitas reservasi sebelumnya.  
* \[ \] Reservasi menjadi dasar pencatatan kebutuhan pengadaan.  
* \[ \] Barang hanya dapat dialokasikan setelah diterima secara fisik oleh toko.  
* \[ \] Alokasi tidak melebihi kuantitas reservasi yang masih aktif.  
* \[ \] Barang yang dialokasikan tidak otomatis masuk ke Cart Reguler.  
* \[ \] Pelanggan dapat menambahkan barang ke Cart Reguler secara manual.  
* \[ \] Harga Preorder tetap dipertahankan ketika barang ditambahkan ke Cart Reguler.  
* \[ \] Sistem membatasi penambahan berdasarkan sisa alokasi.  
* \[ \] Masa berlaku alokasi adalah 14 hari kalender sejak penerimaan dan alokasi.  
* \[ \] Sistem mengirim pengingat pada hari ke-0, ke-7, dan ke-12.  
* \[ \] Sisa alokasi yang kedaluwarsa dilepaskan menjadi Ready Stock.  
* \[ \] Hak harga Preorder berakhir untuk kuantitas yang belum dibeli setelah alokasi kedaluwarsa.  
* \[ \] Riwayat reservasi, perubahan status, pengadaan, dan alokasi dapat ditelusuri.  
* \[ \] Proses Checkout dan pembayaran tetap ditangani oleh modul terkait.

## **13\. Open Questions**

Hal-hal berikut masih memerlukan keputusan sebelum implementasi final:

1. **Pembatalan setelah pengadaan dimulai:** Apakah pelanggan tetap dapat membatalkan reservasi setelah toko mengajukan pesanan kepada supplier atau penerbit? Bagaimana jika barang sudah dipesan khusus dan tidak dapat dibatalkan?  
2. **Supplier gagal memenuhi pesanan:** Apakah reservasi otomatis dibatalkan setelah batas waktu pengadaan tertentu, atau admin harus melakukan konfirmasi terlebih dahulu kepada pelanggan?  
3. **Batas waktu pengadaan:** Apakah setiap event Preorder memiliki batas waktu pemenuhan yang dapat dikonfigurasi?  
4. **Perubahan event:** Apakah admin boleh mengubah harga, periode, atau ketentuan event setelah event dimulai? Bagaimana perubahan tersebut diterapkan tanpa mengubah reservasi yang sudah ada?  
5. **Batas waktu alokasi:** Perlu ditetapkan aturan teknis yang tegas mengenai waktu kedaluwarsa hari ke-14 dan perlakuan Checkout yang sedang berlangsung ketika batas waktu tercapai.  
6. **Kode reservasi:** Format nomor reservasi dan apakah nomor dibuat per transaksi reservasi atau per item reservasi.  
7. **Google Calendar:** Apakah integrasi kalender akan disediakan untuk mengingatkan pelanggan tentang masa berlaku alokasi atau hanya untuk jadwal event Preorder?

Pertanyaan yang belum diputuskan tidak boleh dianggap sebagai aturan final sebelum disepakati.

&nbsp;