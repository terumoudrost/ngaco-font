# **Modul Checkout dan Orders**

## **1\. Tujuan Modul**

Modul Checkout dan Orders menangani proses konversi item dalam Cart menjadi Order resmi setelah pelanggan menyelesaikan proses Checkout.

Modul ini memastikan bahwa:

* Item yang dibeli masih memenuhi syarat untuk dipesan.  
* Ketersediaan stok divalidasi sebelum Order dibuat.  
* Stok fisik yang dipesan mendapatkan reservasi yang sesuai.  
* Informasi pelanggan, alamat pengiriman, item, harga, dan diskon tersimpan sebagai snapshot transaksi.  
* Order dapat diproses lebih lanjut oleh modul Payment dan Shipping and Delivery.  
* Perubahan status Order tercatat dan dapat ditelusuri.

## **2\. Ruang Lingkup**

Modul ini mencakup:

1. Proses Checkout dari Cart Reguler.  
2. Validasi item dan ketersediaan stok.  
3. Pemilihan dan pengelolaan alamat pengiriman.  
4. Pemilihan ekspedisi.  
5. Pembuatan Order dan Order Items.  
6. Reservasi stok untuk Order.  
7. Pembuatan Invoice.  
8. Pengelolaan status Order.  
9. Pembatalan Order oleh pelanggan dan Admin.  
10. Riwayat dan detail Order pelanggan.  
11. Pengelolaan Order melalui Admin Platform.  
12. Pencatatan informasi biaya pengiriman yang dimasukkan secara manual oleh Admin sebelum integrasi kurir tersedia.

Di luar ruang lingkup utama:

* Pengelolaan pembayaran dan verifikasi bukti transfer secara detail ditangani Modul Payment.  
* Pengelolaan kurir, nomor resi, dan pengiriman ditangani Modul Shipping and Delivery.  
* Pengelolaan stok fisik dan alokasi Preorder ditangani Modul Inventory and Stock.  
* Pengelolaan reservasi Preorder sebelum barang tersedia ditangani Modul Reservasi Preorder.

## **3\. Business Rules**

### **3.1 Syarat Checkout**

1. Pelanggan harus login sebelum melakukan Checkout.  
2. Checkout dilakukan dari Cart Reguler, bukan dari tab Reservasi Preorder.  
3. Cart Reguler dapat berisi:  
   1. Produk Ready Stock.  
   2. Produk Preorder yang sudah tersedia secara fisik dan telah dialokasikan kepada pelanggan.  
4. Produk Preorder yang belum diterima secara fisik oleh toko tidak dapat langsung di-Checkout.  
5. Pelanggan dapat menggabungkan Produk Ready Stock dan Produk Preorder yang sudah dialokasikan dalam satu Checkout.  
6. Satu Checkout menghasilkan satu Order.  
7. Satu Order menghasilkan satu Invoice dan satu Shipment.  
8. Tidak ada pemenuhan sebagian dalam satu Order. Seluruh item dalam Order harus dikirim bersamaan dalam satu Shipment.

### **3.2 Validasi Item**

Saat pelanggan memulai Checkout dan sebelum Order dibuat, sistem harus memvalidasi ulang seluruh item.

Validasi mencakup:

1. SKU masih aktif dan dapat dijual.  
2. Kuantitas yang diminta masih memenuhi ketersediaan.  
3. Harga dan diskon masih berlaku untuk item Ready Stock.  
4. Harga Preorder masih sesuai dengan harga yang telah dikunci pada reservasi dan alokasi pelanggan.  
5. Alokasi Preorder masih aktif dan belum melewati masa berlaku.  
6. Item tidak sedang diblokir dari transaksi karena Stock Opname Mode.  
7. Tidak ada perubahan kondisi atau status stok yang menyebabkan item tidak layak dijual.

Jika salah satu item gagal divalidasi, sistem tidak boleh membuat Order. Pelanggan harus diberi informasi item mana yang bermasalah dan tindakan yang perlu dilakukan.

### **3.3 Alamat Pengiriman**

1. Pelanggan dapat memilih alamat yang sudah tersimpan.  
2. Pelanggan dapat menambahkan alamat baru langsung dari halaman Checkout.  
3. Pelanggan dapat mengubah alamat tersimpan langsung dari halaman Checkout.  
4. Alamat baru atau hasil perubahan otomatis disimpan ke daftar alamat akun pelanggan.  
5. Alamat yang digunakan dalam Order harus disimpan sebagai snapshot.  
6. Perubahan alamat pada daftar alamat akun setelah Order dibuat tidak boleh mengubah alamat pada Order yang sudah ada.  
7. Perubahan alamat untuk Order yang sudah dibuat tidak dapat dilakukan melalui fitur edit Order. Jika diperlukan, penanganannya mengikuti prosedur perubahan pesanan secara terpisah.

### **3.4 Pemilihan Ekspedisi**

1. Pelanggan memilih ekspedisi yang diinginkan saat Checkout.  
2. Pada tahap sebelum integrasi otomatis, sistem hanya menampilkan pilihan ekspedisi yang tersedia.  
3. Pelanggan mengecek estimasi ongkir secara mandiri melalui kanal masing-masing ekspedisi jika diperlukan.  
4. Sistem belum menghitung atau menampilkan tarif ongkir otomatis.  
5. Nominal ongkir diperiksa dan dimasukkan secara manual oleh Admin setelah Order dibuat.  
6. Informasi ekspedisi yang dipilih pelanggan disimpan pada Order atau data Shipment terkait.  
7. Setelah integrasi kurir tersedia, mekanisme pemilihan layanan dan perhitungan ongkir dapat dikembangkan lebih lanjut.

### **3.5 Harga dan Perhitungan Transaksi**

1. Harga dan diskon item Ready Stock menggunakan harga yang berlaku saat Checkout berhasil.  
2. Harga item Preorder menggunakan harga yang sudah dikunci pada saat reservasi Preorder.  
3. Harga item disimpan sebagai snapshot pada `order_items`, sehingga perubahan harga katalog setelah Order dibuat tidak mengubah transaksi tersebut.  
4. Diskon yang berlaku harus disimpan sebagai bagian dari snapshot transaksi.  
5. Subtotal dihitung dari kuantitas dikalikan harga setelah diskon sesuai aturan bisnis.  
6. Harga produk sudah termasuk pajak. Tidak ada penambahan pajak secara terpisah saat Checkout.  
7. Nominal ongkir belum menjadi bagian dari perhitungan tagihan produk saat Order dibuat karena nominalnya baru dimasukkan oleh Admin setelah pengecekan manual.  
8. Sistem tidak boleh menghitung ulang transaksi lama menggunakan harga katalog terbaru.  
9. Informasi tagihan produk dan informasi biaya pengiriman harus dapat dibedakan.

### **3.6 Pembuatan Order dan Invoice**

1. Order hanya dibuat setelah seluruh validasi Checkout berhasil.  
2. Setiap Order memiliki nomor Order unik.  
3. Nomor Order menggunakan format dan prefix yang ditetapkan secara terpusat.  
4. Nomor Order di-reset setiap hari sesuai ketentuan penomoran yang berlaku.  
5. Satu Order menghasilkan satu Invoice.  
6. Satu Invoice hanya terkait dengan satu Order.  
7. Satu Invoice menghasilkan satu Shipment.  
8. Order Items menyimpan identitas SKU, kuantitas, sumber pemenuhan, snapshot harga, diskon, dan subtotal.  
9. SKU yang sama dapat muncul sebagai baris berbeda apabila sumber pemenuhan atau harga transaksinya berbeda.  
10. Invoice menjadi dokumen tagihan transaksi dan tidak boleh berubah akibat perubahan harga katalog.  
11. Nomor Invoice menggunakan format dan penomoran tersendiri, berbeda dari nomor Order dan nomor Preorder.

### **3.7 Reservasi Stok untuk Order**

1. Penambahan item ke Cart tidak mengurangi stok tersedia dan tidak membuat reservasi stok.  
2. Stok Ready Stock baru berstatus `Reserved (Checkout)` setelah Order berhasil dibuat.  
3. Reservasi stok Checkout harus dilakukan secara atomik bersama pembuatan Order agar tidak terjadi overselling.  
4. Stok Ready Stock yang direservasi mengurangi Available Good Condition atau Available Defect sesuai kondisi item yang dijual.  
5. Item Preorder yang sudah dialokasikan tetap memiliki identitas `preorder_item_id` dan mempertahankan alokasi Preorder-nya.  
6. Pembuatan Order untuk item Preorder tidak boleh membuat reservasi fisik kedua atas stok yang sama.  
7. Jika Order dibatalkan sebelum pembayaran berhasil, reservasi Checkout untuk Ready Stock dilepaskan kembali menjadi Available.  
8. Untuk item Preorder, pembatalan Order tidak otomatis mengakhiri hak alokasi Preorder. Alokasi tetap mengikuti masa berlaku Preorder yang terpisah.  
9. Pelepasan atau perubahan alokasi harus tercatat melalui mekanisme Inventory.

### **3.8 Batas Waktu Pembayaran**

1. Batas waktu pembayaran tagihan produk adalah 24 jam sejak Order dibuat.  
2. Perhitungan menggunakan waktu server dan tidak bergantung pada jam operasional toko.  
3. Jika pembayaran belum berhasil sampai batas waktu tersebut, sistem membatalkan Order secara otomatis sesuai ketentuan berikut.  
4. Jika pelanggan sudah mengunggah bukti transfer sebelum batas waktu pembayaran berakhir, Order tidak boleh otomatis dibatalkan hanya karena Admin belum selesai memverifikasi bukti transfer.  
5. Jika bukti transfer ditolak setelah melewati batas waktu pembayaran, Admin menentukan secara manual apakah Order dibatalkan atau tetap dipertahankan dalam status menunggu pembayaran dengan kesempatan mengunggah bukti pengganti.  
6. Tidak ada pembatalan otomatis setelah bukti transfer ditolak.  
7. Detail status pembayaran dan proses verifikasi mengikuti Modul Payment.  
8. Pembayaran ongkir yang menggunakan COD kepada kurir tidak termasuk dalam batas waktu pembayaran tagihan produk.

### **3.9 Pembayaran dan Status Pembayaran**

1. Tagihan produk harus dibayar lunas sebelum Order dapat dilanjutkan ke proses pemenuhan normal.  
2. Pembayaran sebagian bukan metode pembayaran bertahap yang disediakan untuk pelanggan.  
3. Status `Partially Paid` tetap disediakan untuk menandai kondisi ketika pembayaran yang diterima dan diverifikasi masih kurang dari total tagihan produk.  
4. Order dengan status pembayaran `Partially Paid` belum dianggap lunas.  
5. Detail penanganan kekurangan pembayaran mengikuti Modul Payment.  
6. Status pembayaran ongkir harus dibedakan dari status pembayaran tagihan produk.  
7. Ongkir yang dibayar secara COD kepada kurir tidak membuat status pembayaran produk menjadi belum lunas.

### **3.10 Pembatalan Order**

1. Pelanggan hanya dapat membatalkan Order sebelum pembayaran produk berhasil dilunasi.  
2. Setelah pembayaran produk berhasil dilunasi, pelanggan tidak dapat membatalkan Order secara mandiri.  
3. Admin dapat membatalkan Order kapan saja dengan alasan yang jelas.  
4. Pembatalan Order oleh Admin setelah pembayaran berhasil harus mengikuti proses konfirmasi dan pengembalian dana melalui Modul Payment.  
5. Setiap pembatalan harus menyimpan alasan, pelaku, dan waktu pembatalan.  
6. Pembatalan Order harus memicu penyesuaian reservasi stok dan alokasi sesuai sumber pemenuhan item.  
7. Pembatalan tidak boleh menghapus riwayat Order.

### **3.11 Perubahan Order**

1. Order yang sudah berhasil dibuat tidak dapat diedit, baik oleh pelanggan maupun Admin.  
2. Admin tidak dapat menambah, menghapus, atau mengubah item, kuantitas, harga, diskon, alamat, maupun detail transaksi Order yang sudah dibuat.  
3. Jika pelanggan meminta perubahan pesanan, Admin dapat menangani permintaan tersebut secara manual di luar fitur edit Order.  
4. Jika perubahan membutuhkan transaksi baru, Order lama harus dibatalkan terlebih dahulu sesuai ketentuan pembatalan.  
5. Setelah itu, pelanggan dapat membuat Order baru dengan detail yang benar.  
6. Jika Order lama sudah dibayar, pembatalan dan pengembalian dana mengikuti Modul Payment.  
7. Riwayat Order lama tetap disimpan dan tidak boleh dihapus.  
8. Sistem tidak menyediakan fitur edit Order yang sudah dibuat.

### **3.12 Stock Opname Mode**

1. Checkout baru tidak dapat dilakukan ketika Stock Opname Mode aktif.  
2. Pembatasan harus diberlakukan di backend, bukan hanya dengan menyembunyikan atau menonaktifkan tombol Checkout.  
3. Pelanggan tetap dapat melihat katalog, mencari produk, memasukkan item ke Cart, dan mengakses fitur lain yang tidak mengubah stok.  
4. Order yang sudah ada sebelum Stock Opname Mode diaktifkan harus diselesaikan terlebih dahulu sebelum penghitungan fisik dimulai, sesuai prosedur Stock Opname.  
5. Sistem harus mencegah pembuatan Order baru selama mode tersebut aktif.

## **4\. User Flow**

### **4.1 Checkout oleh Pelanggan**

1. Pelanggan membuka Cart Reguler.  
2. Pelanggan memeriksa item Ready Stock dan Preorder yang sudah dialokasikan.  
3. Pelanggan memilih item dan kuantitas yang ingin dibeli.  
4. Pelanggan menekan tombol Checkout.  
5. Sistem memeriksa apakah Stock Opname Mode sedang aktif.  
6. Jika mode aktif, Checkout ditolak dan pelanggan menerima informasi bahwa Checkout sementara tidak tersedia.  
7. Jika mode tidak aktif, sistem memvalidasi ulang seluruh item.  
8. Pelanggan memilih alamat tersimpan, menambahkan alamat baru, atau mengubah alamat yang sudah ada.  
9. Alamat baru atau hasil perubahan disimpan ke daftar alamat akun.  
10. Pelanggan memilih ekspedisi yang diinginkan.  
11. Sistem menampilkan ringkasan item, harga, diskon, dan tagihan produk. Nominal ongkir belum ditampilkan sebagai tarif final.  
12. Pelanggan menyetujui ringkasan transaksi dan menekan tombol Buat Pesanan.  
13. Sistem melakukan validasi akhir dan mengamankan stok secara atomik.  
14. Sistem membuat Order, Order Items, dan Invoice.  
15. Sistem mengurangi Available Stock melalui reservasi Checkout untuk item Ready Stock.  
16. Sistem menghubungkan item Preorder dengan alokasi Preorder yang sesuai tanpa membuat reservasi fisik ganda.  
17. Sistem menampilkan halaman konfirmasi Order beserta nomor Order, Invoice, total tagihan produk, dan batas waktu pembayaran.  
18. Pelanggan melanjutkan ke proses pembayaran melalui Modul Payment.

### **4.2 Penetapan Ongkir oleh Admin**

1. Admin membuka detail Order yang sudah dibuat.  
2. Admin melihat alamat tujuan dan ekspedisi pilihan pelanggan.  
3. Admin mengecek ongkir secara manual melalui kanal ekspedisi terkait.  
4. Admin memasukkan nominal ongkir.  
5. Admin menentukan mekanisme pembayaran ongkir sesuai dukungan ekspedisi:  
   1. COD kepada kurir; atau  
   2. Pembayaran kepada toko.  
6. Sistem menyimpan nominal ongkir dan mekanisme pembayarannya.  
7. Pelanggan menerima informasi nominal ongkir dan cara pembayarannya.  
8. Jika ongkir dibayar kepada toko, pelanggan mengikuti instruksi pembayaran dari Admin.  
9. Jika ongkir COD, pelanggan membayar kepada kurir saat paket diterima.

### **4.3 Order Otomatis Dibatalkan**

1. Sistem memeriksa Order yang belum lunas dan telah melewati batas waktu 24 jam.  
2. Sistem memastikan tidak ada bukti transfer yang diunggah sebelum tenggat dan masih menunggu verifikasi Admin.  
3. Jika memenuhi syarat pembatalan otomatis, sistem mengubah status Order menjadi dibatalkan.  
4. Sistem melepaskan reservasi Checkout untuk item Ready Stock.  
5. Sistem mempertahankan atau melepaskan alokasi Preorder berdasarkan aturan masa berlaku alokasi Preorder.  
6. Sistem mencatat pembatalan otomatis.  
7. Sistem mengirimkan notifikasi kepada pelanggan.

### **4.4 Pembatalan oleh Pelanggan**

1. Pelanggan membuka detail Order.  
2. Sistem memeriksa status pembayaran produk.  
3. Jika pembayaran belum berhasil dilunasi, tombol Batalkan Pesanan tersedia.  
4. Pelanggan memilih Batalkan Pesanan dan memberikan konfirmasi.  
5. Sistem membatalkan Order.  
6. Sistem melepaskan reservasi Checkout untuk Ready Stock.  
7. Sistem mempertahankan alokasi Preorder sesuai ketentuan masa berlaku.  
8. Sistem mencatat pembatalan dan mengirimkan notifikasi.

### **4.5 Pembatalan oleh Admin**

1. Admin membuka daftar Order.  
2. Admin memilih Order yang akan dibatalkan.  
3. Admin memeriksa detail Order dan status pembayaran.  
4. Admin memilih tindakan Batalkan Order.  
5. Admin wajib mengisi alasan pembatalan.  
6. Sistem menampilkan konfirmasi sebelum pembatalan diproses.  
7. Setelah dikonfirmasi, sistem membatalkan Order dan menyesuaikan reservasi stok.  
8. Jika sudah dibayar, proses Refund diteruskan melalui Modul Payment.  
9. Sistem mencatat tindakan Admin ke Audit Log.  
10. Pelanggan menerima notifikasi pembatalan.

## **5\. UI/UX**

### **5.1 Halaman**

**Customer Platform:**

1. Halaman Checkout.  
2. Halaman Konfirmasi Order.  
3. Halaman Daftar Pesanan.  
4. Halaman Detail Pesanan.

**Admin Platform:**

1. Halaman Daftar Order.  
2. Halaman Detail Order.  
3. Halaman Konfirmasi Pembatalan Order.  
4. Komponen pengisian informasi ongkir dan metode pembayaran ongkir.

### **5.2 Layout**

**Halaman Checkout:**

Urutan informasi:

1. Alamat Pengiriman.  
2. Pilihan Ekspedisi.  
3. Daftar item yang akan dibeli.  
4. Ringkasan harga dan diskon.  
5. Ringkasan tagihan produk.  
6. Tombol Buat Pesanan.

Item Preorder dan Ready Stock tetap dapat dibedakan secara visual meskipun berada dalam satu Order.

Informasi ongkir diberikan keterangan bahwa nominal final akan diinformasikan Admin setelah pengecekan manual.

**Halaman Konfirmasi Order:**

Menampilkan:

* Nomor Order.  
* Nomor Invoice.  
* Tanggal Order.  
* Status Order.  
* Batas waktu pembayaran produk.  
* Ringkasan item.  
* Total tagihan produk.  
* Ekspedisi pilihan.  
* Informasi bahwa ongkir akan dikonfirmasi Admin.  
* Tombol Lanjutkan Pembayaran.

**Halaman Daftar Pesanan:**

Menampilkan daftar Order pelanggan dengan informasi:

* Nomor Order.  
* Tanggal Order.  
* Ringkasan item.  
* Total tagihan produk.  
* Status Order.  
* Status pembayaran produk.  
* Tombol Lihat Detail.

**Halaman Detail Order Admin:**

Menampilkan informasi pelanggan, alamat snapshot, item, sumber pemenuhan, harga snapshot, pembayaran, ekspedisi, informasi ongkir, pengiriman, riwayat status, dan tindakan yang diizinkan sesuai hak akses Admin.

Detail transaksi yang sudah dibuat bersifat read-only. Admin tidak memiliki fitur untuk mengedit isi Order.

### **5.3 Komponen**

1. Address Selector.  
2. Address Form.  
3. Order Item Summary.  
4. Fulfillment Source Label.  
5. Expedition Selector.  
6. Price Summary.  
7. Shipping Information.  
8. Payment Summary.  
9. Order Status Badge.  
10. Payment Status Badge.  
11. Payment Deadline Indicator.  
12. Order Timeline.  
13. Cancel Order Confirmation Modal.  
14. Empty State.  
15. Validation Error Message.

### **5.4 Interaksi**

1. Pelanggan dapat memilih alamat yang sudah tersimpan.  
2. Pelanggan dapat menambahkan atau mengubah alamat langsung dari Checkout.  
3. Perubahan alamat otomatis disimpan ke daftar alamat akun.  
4. Pelanggan dapat kembali ke Cart untuk mengubah item.  
5. Perubahan kuantitas dilakukan melalui Cart, bukan dengan mengedit item langsung di halaman Checkout.  
6. Pelanggan memilih ekspedisi dari daftar yang tersedia.  
7. Pelanggan harus melakukan konfirmasi sebelum Order dibuat.  
8. Tombol Buat Pesanan harus mencegah pengiriman permintaan berulang yang menghasilkan Order duplikat.  
9. Setelah Order berhasil dibuat, pelanggan diarahkan ke halaman konfirmasi Order.  
10. Pelanggan dapat melihat perkembangan status Order dari halaman Detail Pesanan.  
11. Tombol Batalkan Pesanan hanya ditampilkan jika status pembayaran memenuhi syarat pembatalan oleh pelanggan.  
12. Admin dapat memasukkan informasi ongkir secara manual.  
13. Admin harus melakukan konfirmasi sebelum membatalkan Order.  
14. Admin hanya dapat melihat detail transaksi yang sudah dibuat, bukan mengubahnya.

### **5.5 Responsive Behavior**

1. Halaman Checkout menggunakan layout mobile-first.  
2. Pada layar mobile, informasi ditampilkan dalam satu kolom.  
3. Ringkasan pembayaran dapat ditempatkan pada bagian bawah halaman sebelum tombol Buat Pesanan.  
4. Tombol aksi utama mudah dijangkau tanpa menutupi informasi penting.  
5. Pada layar desktop, alamat, item, dan ringkasan pembayaran dapat ditampilkan dalam dua kolom.  
6. Daftar Order Admin menggunakan tabel yang responsif dan menyediakan akses ke detail Order.

## **6\. Backend Logic**

### **6.1 Proses**

1. Menerima permintaan Checkout dari pelanggan.  
2. Memastikan pelanggan sudah login.  
3. Memeriksa Stock Opname Mode.  
4. Mengambil item Cart yang dipilih.  
5. Memvalidasi SKU, kuantitas, harga, diskon, kondisi stok, dan alokasi Preorder.  
6. Memvalidasi alamat pengiriman.  
7. Memastikan alamat tersimpan atau diperbarui pada daftar alamat akun.  
8. Memvalidasi pilihan ekspedisi.  
9. Menghitung ulang total tagihan produk di backend.  
10. Memulai database transaction.  
11. Mengunci data stok yang relevan untuk mencegah race condition.  
12. Memastikan stok Ready Stock masih mencukupi.  
13. Memastikan alokasi Preorder masih aktif dan mencukupi.  
14. Membuat Order.  
15. Membuat Order Items dengan snapshot transaksi.  
16. Membuat reservasi Checkout untuk item Ready Stock.  
17. Menghubungkan item Preorder dengan `preorder_item_id` yang sesuai tanpa menggandakan reservasi stok fisik.  
18. Membuat Invoice.  
19. Menetapkan batas waktu pembayaran produk.  
20. Memperbarui saldo reservasi dan mencatat Inventory Movement yang diperlukan.  
21. Menyelesaikan database transaction.  
22. Menghapus atau menandai item Cart yang berhasil di-Checkout agar tidak diproses ulang.  
23. Mengirim notifikasi Order berhasil dibuat.

Seluruh proses yang mengubah Order dan reservasi stok harus berhasil secara atomik. Jika terjadi kegagalan, perubahan transaksi harus di-rollback.

**Proses penetapan ongkir oleh Admin:**

1. Admin membuka Order yang sudah dibuat.  
2. Backend mengambil alamat tujuan dan ekspedisi pilihan pelanggan.  
3. Admin memasukkan nominal ongkir.  
4. Admin menentukan metode pembayaran ongkir: COD kepada kurir atau dibayar kepada toko.  
5. Backend memvalidasi nominal dan metode pembayaran.  
6. Sistem menyimpan informasi ongkir dan riwayat perubahan.  
7. Sistem mengirimkan informasi ongkir kepada pelanggan.

### **6.2 Validasi**

Validasi backend mencakup:

* Autentikasi pelanggan.  
* Kepemilikan Cart.  
* Kepemilikan alamat pengiriman.  
* SKU aktif dan dapat dijual.  
* Kuantitas valid dan lebih besar dari nol.  
* Available Stock mencukupi.  
* Kondisi stok sesuai dengan penawaran yang dibeli.  
* Alokasi Preorder masih aktif dan belum kedaluwarsa.  
* Harga dan diskon sesuai sumber pemenuhan.  
* Pilihan ekspedisi tersedia.  
* Stock Opname Mode tidak aktif.  
* Tidak ada duplikasi pemrosesan Checkout.  
* Total tagihan produk dihitung ulang di backend.  
* Seluruh item memenuhi syarat sebelum Order dibuat.  
* Nominal ongkir yang dimasukkan Admin valid dan tidak negatif.  
* Metode pembayaran ongkir sesuai pilihan yang tersedia.

### **6.3 Status dan Transisi**

**Status Order:**

| Status | Keterangan |
| :---- | :---- |
| `Pending Payment` | Order berhasil dibuat dan menunggu pelunasan tagihan produk. |
| `Paid` | Tagihan produk telah lunas dan pembayaran dikonfirmasi. |
| `Processing` | Order sedang diproses untuk pemenuhan. |
| `Shipped` | Order sudah diserahkan kepada kurir. |
| `Completed` | Order telah selesai. |
| `Cancelled` | Order dibatalkan. |

**Status Payment:**

Status pembayaran dikelola secara terpisah oleh Modul Payment. Status `Partially Paid` digunakan untuk menandai pembayaran yang sudah diterima tetapi belum mencukupi total tagihan.

**Status Ongkir:**

Informasi ongkir dan pembayaran ongkir harus dikelola terpisah dari status pembayaran produk. Contoh kondisi yang perlu didukung:

* Ongkir belum ditetapkan.  
* Ongkir sudah ditetapkan.  
* Ongkir dibayar kepada kurir melalui COD.  
* Ongkir dibayar kepada toko.  
* Ongkir sudah dibayar.

Status rinci dan aturan transisinya diselaraskan dengan Modul Payment dan Shipping and Delivery.

Ketentuan umum:

1. Status Order dan status Payment merupakan dua hal berbeda.  
2. Status pembayaran produk dan pembayaran ongkir juga harus dapat dibedakan.  
3. Status pengiriman yang lebih rinci dikelola oleh Modul Shipping and Delivery.  
4. Perubahan status Order harus melalui backend dan dicatat dalam riwayat status.  
5. Transisi status harus mengikuti aturan bisnis dan hak akses.  
6. Status Order tidak boleh diubah langsung melalui manipulasi data tanpa proses bisnis yang sesuai.

Transisi umum:

`Pending Payment` → `Paid` → `Processing` → `Shipped` → `Completed`

Order juga dapat berubah menjadi `Cancelled` sesuai ketentuan pembatalan.

### **6.4 Error Handling**

1. Jika stok berubah atau tidak mencukupi, Checkout dibatalkan dan pelanggan diminta memperbarui Cart.  
2. Jika harga atau diskon berubah sebelum Order dibuat, sistem menampilkan nilai terbaru dan meminta persetujuan pelanggan.  
3. Jika alokasi Preorder sudah kedaluwarsa, item terkait tidak dapat di-Checkout.  
4. Jika Stock Opname Mode aktif, sistem menolak Checkout dengan pesan yang jelas.  
5. Jika alamat tidak valid atau tidak ditemukan, pelanggan diminta memilih alamat lain.  
6. Jika pembuatan Order gagal, seluruh perubahan stok dan transaksi di-rollback.  
7. Jika permintaan Checkout dikirim berulang, sistem harus mencegah pembuatan Order duplikat.  
8. Jika Admin memasukkan ongkir yang tidak valid, sistem menolak penyimpanan dan menampilkan pesan kesalahan.  
9. Jika notifikasi gagal dikirim, Order tetap tersimpan dan notifikasi dapat dicoba kembali.  
10. Semua error penting dicatat untuk kebutuhan monitoring dan debugging.

## **7\. Database Interaction**

Tabel utama yang digunakan:

### **7.1 `carts`**

Menyimpan Cart milik pelanggan.

### **7.2 `cart_items`**

Menyimpan item Cart, termasuk:

* `sku_id`  
* `preorder_item_id` (nullable)  
* `quantity`  
* Informasi harga sementara yang relevan.

Item Ready Stock memiliki `preorder_item_id` NULL. Item Preorder yang sudah dialokasikan memiliki referensi ke `preorder_item_id`.

### **7.3 `orders`**

Menyimpan data utama Order, antara lain:

* `id`  
* `order_number`  
* `customer_id`  
* `order_status`  
* `ordered_at`  
* `expires_at`  
* Snapshot alamat pengiriman.  
* `expedition_id` atau identitas ekspedisi yang dipilih.  
* Subtotal, diskon, dan total tagihan produk.  
* `created_at`  
* `updated_at`

Nominal ongkir dan metode pembayaran ongkir dapat disimpan pada tabel Order atau tabel Shipment sesuai desain final database. Nominal ongkir tidak boleh mengubah snapshot tagihan produk secara tidak sengaja.

### **7.4 `order_items`**

Menyimpan detail item dalam Order, antara lain:

* `id`  
* `order_id`  
* `sku_id`  
* `preorder_item_id` (nullable)  
* `price_campaign_item_id` (nullable, jika relevan)  
* `quantity`  
* Snapshot nama produk/SKU yang diperlukan.  
* Snapshot harga.  
* Snapshot diskon.  
* `subtotal`  
* `fulfillment_source`  
* `created_at`  
* `updated_at`

Aturan:

* Item Ready Stock memiliki `preorder_item_id` NULL.  
* Item Preorder yang sudah dialokasikan memiliki `preorder_item_id` terisi.  
* SKU yang sama dengan sumber pemenuhan berbeda disimpan sebagai baris terpisah.  
* Snapshot transaksi tidak bergantung pada perubahan data katalog setelah Order dibuat.

### **7.5 `invoices`**

Menyimpan Invoice yang berhubungan dengan Order.

Relasi:

* Satu Order memiliki satu Invoice.  
* Satu Invoice hanya dimiliki satu Order.

Nomor Invoice menggunakan identitas tersendiri, bukan nomor Order atau nomor Preorder.

### **7.6 `stock_allocations`**

Menyimpan reservasi stok untuk sumber pemenuhan Order dan Preorder.

Untuk Checkout Ready Stock:

* `order_item_id` terisi.  
* `preorder_item_id` NULL.  
* `goods_receipt_item_id` NULL.

Untuk alokasi Preorder:

* `preorder_item_id` terisi.  
* `order_item_id` NULL.  
* `goods_receipt_item_id` wajib terisi.

Satu record hanya memiliki satu sumber reservasi utama. Order Item yang berasal dari Preorder mempertahankan referensi `preorder_item_id` dan menggunakan alokasi Preorder yang sudah ada, sehingga tidak terjadi reservasi fisik ganda.

### **7.7 `inventory_stocks`**

Saldo stok fisik dan reservasi diperbarui sesuai kondisi stok dan jenis reservasi, yaitu Good Condition atau Defect serta Reserved Preorder atau Reserved Checkout.

### **7.8 `inventory_movements`**

Mencatat pergerakan stok yang terjadi akibat proses reservasi, pelepasan reservasi, dan pemenuhan Order sesuai rancangan Modul Inventory and Stock.

### **7.9 `order_status_logs`**

Mencatat riwayat perubahan status Order, antara lain:

* Order dibuat.  
* Pembayaran produk dikonfirmasi.  
* Order mulai diproses.  
* Order dikirim.  
* Order selesai.  
* Order dibatalkan.

Setiap log menyimpan status sebelumnya, status baru, pelaku, waktu, dan catatan jika diperlukan.

### **7.10 Data Ongkir dan Ekspedisi**

Data yang perlu disimpan:

* Ekspedisi pilihan pelanggan.  
* Nominal ongkir yang ditetapkan Admin.  
* Metode pembayaran ongkir.  
* Status pembayaran ongkir.  
* Waktu penetapan ongkir.  
* Admin yang memasukkan nominal ongkir.

Riwayat perubahan informasi ongkir perlu dapat ditelusuri. Struktur tabel final diselaraskan dengan Modul Shipping and Delivery dan Modul Payment.

## **8\. Authorization**

### **Customer**

Pelanggan dapat:

* Melakukan Checkout atas Cart miliknya.  
* Melihat daftar Order miliknya.  
* Melihat detail Order miliknya.  
* Memilih dan mengelola alamat pengiriman.  
* Memilih ekspedisi.  
* Membatalkan Order miliknya jika belum dibayar.  
* Melihat riwayat status Order miliknya.

Pelanggan tidak dapat:

* Melihat Order pelanggan lain.  
* Mengubah harga snapshot Order.  
* Mengubah isi Order yang sudah dibuat.  
* Mengubah status Order secara langsung.  
* Membatalkan Order yang sudah dibayar secara mandiri.  
* Mengubah data reservasi stok secara langsung.  
* Mengubah nominal ongkir yang ditetapkan Admin.

### **Admin**

Admin dengan permission yang sesuai dapat:

* Melihat daftar Order.  
* Melihat detail Order.  
* Memproses Order.  
* Mengubah status Order sesuai alur kerja.  
* Membatalkan Order dengan alasan.  
* Memasukkan nominal ongkir secara manual.  
* Menentukan metode pembayaran ongkir sesuai ketentuan.  
* Melihat riwayat perubahan Order dan informasi ongkir.

Admin tidak dapat mengubah isi transaksi Order yang sudah dibuat, termasuk item, kuantitas, harga, diskon, dan snapshot alamat.

### **Owner**

Owner memiliki akses penuh terhadap pengelolaan Order sesuai RBAC.

Seluruh tindakan Admin dan Owner yang berdampak pada status Order, pembatalan, penetapan ongkir, atau transaksi penting harus tercatat dalam Audit Log.

## **9\. API / Server Actions**

Endpoint berikut merupakan rancangan awal REST API:

### **Customer**

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| `POST` | `/api/v1/checkout` | Membuat Order dari item Cart yang dipilih. |
| `GET` | `/api/v1/orders` | Mengambil daftar Order pelanggan. |
| `GET` | `/api/v1/orders/{id}` | Mengambil detail Order milik pelanggan. |
| `POST` | `/api/v1/orders/{id}/cancel` | Membatalkan Order sebelum pembayaran. |

### **Admin**

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| `GET` | `/api/v1/admin/orders` | Mengambil daftar Order. |
| `GET` | `/api/v1/admin/orders/{id}` | Mengambil detail Order. |
| `PATCH` | `/api/v1/admin/orders/{id}/status` | Mengubah status Order sesuai permission. |
| `POST` | `/api/v1/admin/orders/{id}/cancel` | Membatalkan Order oleh Admin. |
| `POST` | `/api/v1/admin/orders/{id}/shipping-fee` | Menetapkan informasi ongkir secara manual. |

Catatan:

1. Tidak disediakan endpoint untuk mengedit item atau kuantitas Order yang sudah dibuat.  
2. Endpoint harus memeriksa autentikasi dan authorization.  
3. Validasi bisnis tetap dilakukan di backend.  
4. Perubahan status harus menggunakan mekanisme transisi yang sah.  
5. Endpoint Checkout harus aman terhadap request duplikat dan race condition.  
6. Format response dan error mengikuti standar API global proyek.

## **10\. Notification**

Notifikasi dikirim untuk kejadian berikut:

| Kejadian | Penerima | Informasi |
| :---- | :---- | :---- |
| Order berhasil dibuat | Customer | Nomor Order, total tagihan produk, dan batas waktu pembayaran. |
| Bukti transfer diunggah | Customer | Konfirmasi bukti diterima untuk verifikasi. |
| Pembayaran produk dikonfirmasi | Customer | Pembayaran berhasil dan Order akan diproses. |
| Ongkir ditetapkan Admin | Customer | Nominal ongkir dan metode pembayarannya. |
| Order dibatalkan otomatis | Customer | Informasi pembatalan karena melewati batas pembayaran. |
| Order dibatalkan pelanggan | Customer | Konfirmasi pembatalan. |
| Order dibatalkan Admin | Customer | Informasi pembatalan dan tindak lanjut jika sudah dibayar. |
| Order mulai diproses | Customer | Informasi bahwa Order sedang diproses. |
| Order dikirim | Customer | Informasi pengiriman dan nomor resi jika tersedia. |
| Order selesai | Customer | Konfirmasi Order selesai. |

Notifikasi dapat menggunakan kanal yang tersedia pada Modul Notification. Kegagalan pengiriman notifikasi tidak boleh membatalkan transaksi yang sudah berhasil dibuat.

## **11\. Edge Cases**

1. **Stok habis saat Checkout:** Jika stok sudah diambil pelanggan lain sebelum Order berhasil dibuat, Checkout ditolak untuk item terkait.  
2. **Dua pelanggan Checkout bersamaan:** Sistem harus mencegah kedua transaksi mengambil stok yang sama melebihi Available Stock.  
3. **Harga berubah saat Checkout:** Sistem menampilkan perubahan harga dan meminta persetujuan pelanggan sebelum membuat Order.  
4. **Alokasi Preorder kedaluwarsa:** Item tidak dapat di-Checkout dengan harga Preorder lama setelah hak alokasinya berakhir.  
5. **Order berisi Ready Stock dan Preorder:** Keduanya dapat berada dalam satu Order, tetapi sumber pemenuhan masing-masing item tetap dicatat terpisah.  
6. **Order berisi Good Condition dan Defect:** Kondisi stok masing-masing item harus dipertahankan dalam proses reservasi dan pemenuhan.  
7. **Checkout dikirim dua kali:** Sistem mencegah duplikasi Order akibat double click, retry, atau request berulang.  
8. **Pelanggan menutup halaman setelah menekan Buat Pesanan:** Jika Order berhasil dibuat, pelanggan tetap dapat menemukannya melalui halaman Daftar Pesanan.  
9. **Pembayaran belum diverifikasi saat tenggat:** Jika bukti transfer sudah diunggah sebelum tenggat, Order tidak dibatalkan otomatis hanya karena verifikasi Admin belum selesai.  
10. **Bukti transfer ditolak setelah tenggat:** Admin memutuskan apakah Order dibatalkan atau tetap menunggu bukti pengganti.  
11. **Stock Opname Mode aktif ketika pelanggan membuka Checkout:** Sistem harus memeriksa kembali mode saat permintaan Checkout diterima, bukan hanya saat halaman dibuka.  
12. **Order dibatalkan setelah stok dialokasikan:** Sistem harus melepaskan reservasi Ready Stock dan mempertahankan aturan alokasi Preorder secara terpisah.  
13. **Admin membatalkan Order yang sudah dibayar:** Sistem meneruskan proses Refund ke Modul Payment dan tidak menghapus transaksi asli.  
14. **Perubahan alamat setelah Order dibuat:** Alamat snapshot Order tidak boleh berubah otomatis ketika pelanggan mengubah alamat di buku alamat akun.  
15. **Notifikasi gagal:** Order tetap tersimpan dan kegagalan notifikasi dapat diproses ulang.  
16. **Database transaction gagal:** Tidak boleh ada Order tanpa reservasi stok yang semestinya atau reservasi stok tanpa Order yang sah.  
17. **Ongkir belum ditetapkan:** Order tetap dapat tersimpan dengan informasi ongkir yang belum tersedia. Admin perlu menetapkan nominal ongkir sebelum pengiriman diproses.  
18. **Ekspedisi mendukung COD:** Ongkir dibayarkan pelanggan kepada kurir saat paket diterima.  
19. **Ekspedisi tidak mendukung COD:** Ongkir dibayarkan pelanggan kepada toko melalui metode pembayaran yang tersedia.  
20. **Ongkir COD belum dibayar:** Pembayaran ongkir kepada kurir tidak mengubah status pelunasan tagihan produk.  
21. **Pelanggan meminta perubahan Order:** Admin menangani permintaan secara manual. Jika membutuhkan transaksi baru, Order lama dibatalkan dan pelanggan membuat Order baru.  
22. **Admin salah memasukkan ongkir:** Koreksi informasi ongkir harus tercatat dalam riwayat perubahan dan tidak mengubah snapshot tagihan produk.

## **12\. Acceptance Criteria**

1. Pelanggan yang belum login tidak dapat melakukan Checkout.  
2. Pelanggan dapat menggabungkan Ready Stock dan Preorder yang sudah dialokasikan dalam satu Order.  
3. Preorder yang belum diterima secara fisik tidak dapat di-Checkout.  
4. Sistem memvalidasi ulang harga, kuantitas, kondisi stok, dan alokasi sebelum membuat Order.  
5. Order hanya berhasil dibuat jika seluruh item memenuhi syarat.  
6. Stok Ready Stock baru direservasi setelah Order berhasil dibuat.  
7. Item Preorder mempertahankan referensi dan harga Preorder yang sudah dikunci.  
8. Satu Order menghasilkan satu Invoice.  
9. Satu Invoice hanya memiliki satu Shipment.  
10. Order memiliki batas pembayaran produk 24 jam.  
11. Order yang memenuhi syarat dibatalkan otomatis setelah batas pembayaran.  
12. Order dengan bukti transfer yang diunggah sebelum tenggat tidak dibatalkan otomatis hanya karena belum diverifikasi.  
13. Admin dapat memutuskan tindak lanjut bukti transfer yang ditolak setelah tenggat.  
14. Pelanggan hanya dapat membatalkan Order sebelum pembayaran produk berhasil dilunasi.  
15. Admin dapat membatalkan Order kapan saja dengan alasan.  
16. Pembatalan mengembalikan reservasi Ready Stock secara benar tanpa merusak masa berlaku alokasi Preorder.  
17. Stock Opname Mode memblokir Checkout baru di backend.  
18. Sistem mencegah overselling dan duplikasi Order.  
19. Snapshot transaksi tetap konsisten meskipun data katalog berubah setelah Order dibuat.  
20. Pelanggan dapat memilih, menambah, dan mengubah alamat saat Checkout.  
21. Alamat yang digunakan dalam Order disimpan sebagai snapshot.  
22. Pelanggan dapat memilih ekspedisi saat Checkout.  
23. Admin dapat memasukkan nominal ongkir secara manual.  
24. Sistem dapat membedakan pembayaran produk dan pembayaran ongkir.  
25. Admin tidak dapat mengedit item, kuantitas, harga, diskon, maupun snapshot alamat Order yang sudah dibuat.  
26. Perubahan status, pembatalan, dan penetapan ongkir tercatat sesuai kebutuhan audit.

## **13\. Open Questions**

1. Detail status dan penanganan pembayaran sebagian akan ditetapkan pada Modul Payment.  
2. Detail pencatatan biaya ongkir, metode pembayaran ongkir, dan status pembayaran ongkir akan diselaraskan dengan Modul Payment dan Shipping and Delivery.  
3. Integrasi otomatis ekspedisi, pemilihan layanan, dan perhitungan tarif ongkir akan dikembangkan pada tahap integrasi kurir.

---

## **Catatan Keputusan Tambahan — Mekanisme Pembayaran Ongkir Sebelum Integrasi Kurir**

Bagian ini disimpan sebagai catatan khusus agar keputusan operasional awal mudah ditelusuri ketika dilakukan evaluasi atau pengembangan integrasi kurir.

1. Pelanggan memilih ekspedisi saat Checkout.  
2. Sebelum integrasi kurir tersedia, pelanggan mengecek tarif ongkir secara mandiri melalui kanal masing-masing ekspedisi.  
3. Sistem tidak menghitung tarif ongkir secara otomatis pada tahap ini.  
4. Setelah Order dibuat, Admin mengecek ongkir berdasarkan alamat tujuan dan ekspedisi pilihan pelanggan.  
5. Nominal ongkir dimasukkan secara manual oleh Admin.  
6. Seluruh ongkir menggunakan mekanisme COD selama tahap sebelum integrasi, sepanjang ekspedisi mendukung COD.  
7. Jika ekspedisi tidak mendukung COD, ongkir dibayarkan kepada toko melalui metode pembayaran yang tersedia.  
8. Nominal ongkir dan mekanisme pembayarannya diinformasikan kepada pelanggan setelah ditetapkan Admin.  
9. Tagihan produk dan pembayaran ongkir diperlakukan sebagai dua komponen yang berbeda.  
10. Pembayaran ongkir COD kepada kurir tidak memengaruhi status pelunasan tagihan produk.  
11. Jika ongkir dibayar kepada toko, pencatatan pembayarannya mengikuti Modul Payment.  
12. Setelah integrasi kurir tersedia, mekanisme manual ini dapat digantikan atau disesuaikan dengan fitur perhitungan tarif dan layanan kurir otomatis.

#### **Aturan Estimasi Berat dan Dimensi Packing**

* **Sumber data:** Berat, panjang, lebar, dan tinggi produk diambil dari data fisik masing-masing SKU.  
* **Berat produk:** Dihitung dari penjumlahan berat setiap SKU dikalikan kuantitasnya. \[ W\_{\\text{produk}} \= \\sum (W\_i \\times Q\_i) \]  
* **Panjang paket:** Menggunakan panjang SKU terbesar ditambah toleransi 1 cm. \[ P \= P\_{\\max} \+ 1 \]  
* **Lebar paket:** Menggunakan lebar SKU terbesar ditambah toleransi 1 cm. \[ L \= L\_{\\max} \+ 1 \]  
* **Tinggi paket:** Menggunakan akumulasi tinggi setiap SKU berdasarkan kuantitas, ditambah toleransi 1 cm. \[ T \= \\sum (T\_i \\times Q\_i) \+ 1 \]  
* **Bahan pengemasan:** Menggunakan kardus bekas mi instan yang tebal, bubble wrap tiga lapis, lakban, dan bahan tambahan.  
* **Asumsi berat bahan pengemasan:**  
  * Kardus tebal: 0,06 gram/cm².  
  * Bubble wrap: 0,02 gram/cm² per lapis.  
  * Bubble wrap: 3 lapis.  
  * Lakban dan bahan tambahan: 30 gram.  
* **Luas permukaan paket:** \[ A \= 2(PL \+ PT \+ LT) \]  
* **Berat kardus:** \[ W\_{\\text{kardus}} \= A \\times 0{,}06 \]  
* **Berat bubble wrap:** \[ W\_{\\text{bubble}} \= A \\times 0{,}02 \\times 3 \]  
* **Total berat bahan pengemasan:** \[ W\_{\\text{kemasan}} \= A \\times 0{,}12 \+ 30 \]  
* **Total berat paket:** \[ W\_{\\text{total}} \= W\_{\\text{produk}} \+ W\_{\\text{kemasan}} \]  
* **Penyimpanan:** Hasil estimasi berat dan dimensi disimpan sebagai snapshot pada Shipment, sehingga tidak berubah ketika data SKU diperbarui.  
* **Kalibrasi:** Koefisien berat bahan pengemasan merupakan asumsi awal dan dapat disesuaikan berdasarkan hasil pengukuran paket aktual.  
* **Catatan:** Perhitungan merupakan estimasi operasional dengan asumsi produk disusun dalam satu paket berbentuk balok, bukan simulasi geometris penyusunan produk.

&nbsp;