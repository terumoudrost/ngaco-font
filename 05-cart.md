# **Modul Cart**

## **1\. Tujuan Modul**

Modul Cart mengelola dua kebutuhan utama pelanggan:

1. Menampung SKU yang ingin diajukan untuk Preorder sebelum toko memperoleh dan menerima barang secara fisik.  
2. Menampung barang yang sudah dapat dibeli, baik Ready Stock biasa maupun barang Preorder yang sudah diterima dan dialokasikan untuk pelanggan.

Modul Cart menjadi penghubung antara proses Preorder dengan proses Checkout tanpa mencampurkan keduanya.

## **2\. Ruang Lingkup**

Modul Cart mencakup:

* Satu ikon Cart pada navigasi Customer.  
* Satu halaman Cart dengan dua tab:  
  * Reservasi Preorder.  
  * Reguler.  
* Pengelolaan SKU yang akan diajukan untuk Preorder.  
* Pengelolaan SKU Ready Stock yang akan dibeli.  
* Pengelolaan SKU Preorder yang sudah diterima dan dialokasikan untuk pelanggan.  
* Penambahan barang Preorder ke keranjang Reguler.  
* Pengaturan kuantitas barang.  
* Penghitungan subtotal dan total sementara.  
* Validasi ketersediaan dan alokasi barang.  
* Penyimpanan isi keranjang.  
* Pengalihan ke proses reservasi Preorder atau Checkout.

Modul Cart tidak bertanggung jawab atas:

* Pengadaan dan pemenuhan barang Preorder.  
* Pengelolaan stok fisik dan alokasi persediaan.  
* Penentuan harga produk dan promosi.  
* Pembuatan pesanan penjualan.  
* Pembayaran dan pengiriman.

Tanggung jawab tersebut berada pada modul Procurement and Sourcing, Preorder, Inventory and Stock, Pricing, Checkout and Orders, Payment, serta Shipping and Delivery.

## **3\. Business Rules**

### **3.1 Struktur Cart**

1. Setiap pelanggan memiliki satu halaman Cart yang dapat diakses melalui satu ikon Cart.  
2. Halaman Cart memiliki dua tab:  
   1. **Reservasi Preorder**: menampung SKU yang ingin diajukan pelanggan untuk Preorder.  
   2. **Reguler**: menampung barang yang sudah dapat dilanjutkan ke proses Checkout.  
3. Kedua tab merupakan dua kelompok fungsi dalam satu halaman Cart, bukan dua keranjang dengan ikon atau halaman terpisah.  
4. Tab Reguler memiliki dua kelompok barang:  
   1. **Pesanan Preorder**: SKU Preorder yang sudah diterima secara fisik oleh toko, dialokasikan untuk pelanggan, dan telah ditambahkan pelanggan ke keranjang Reguler.  
   2. **Produk Ready Stock**: SKU yang tersedia sebagai stok reguler toko.  
5. Barang dari kedua kelompok pada tab Reguler dapat dibeli bersamaan dalam satu proses Checkout.

### **3.2 Cart Reservasi Preorder**

1. Pelanggan dapat memasukkan SKU yang ingin diajukan untuk Preorder ke tab Reservasi Preorder.  
2. Pelanggan dapat mengubah kuantitas atau menghapus SKU sebelum mengajukan reservasi.  
3. Tombol utama pada tab ini adalah **Reservasi Sekarang**.  
4. Ketika pelanggan mengajukan reservasi, sistem memproses permintaan melalui modul Preorder.  
5. Pengajuan reservasi belum merupakan transaksi jual beli dan tidak langsung menimbulkan kewajiban pembayaran.  
6. Tidak ada pembayaran pada tahap pengajuan minat atau reservasi Preorder.  
7. Proses pembelian baru dapat dilanjutkan setelah barang diterima secara fisik oleh toko dan dialokasikan untuk pelanggan.  
8. Ketentuan fase harga Preorder, kuota, dan diskon mengikuti aturan pada modul Preorder.

### **3.3 Barang Preorder yang Sudah Ready**

1. Barang Preorder baru dapat ditambahkan ke keranjang Reguler apabila:  
   1. Barang telah diterima secara fisik oleh toko.  
   2. Barang telah dialokasikan untuk pelanggan yang bersangkutan.  
   3. Alokasi masih berlaku.  
2. Ketika barang sudah siap, pelanggan menerima notifikasi dengan informasi:

   &nbsp;Pesanan Preorder kamu sudah tersedia dan siap dilanjutkan ke pembayaran.

3. Pada informasi barang Preorder yang sudah dialokasikan, pelanggan mendapatkan tombol **Tambahkan ke Keranjang**.  
4. Barang tidak otomatis masuk ke keranjang Reguler ketika statusnya berubah menjadi siap.  
5. Barang baru masuk ke kelompok Pesanan Preorder pada tab Reguler setelah pelanggan menekan tombol Tambahkan ke Keranjang.  
6. Harga yang digunakan adalah harga Preorder yang menjadi hak pelanggan berdasarkan ketentuan saat reservasi, bukan harga reguler terbaru.  
7. Penambahan barang ke keranjang tidak mengubah atau memperpanjang masa berlaku alokasi.  
8. Barang Preorder yang sudah ditambahkan ke keranjang tetap menggunakan alokasi yang sama dan tidak dianggap sebagai alokasi baru.

### **3.4 Counter Sisa Alokasi Preorder**

1. Sistem menampilkan jumlah alokasi yang belum dimasukkan ke keranjang Reguler.  
2. Counter ditampilkan di bawah informasi SKU pada daftar barang Preorder yang sudah dialokasikan.  
3. Format counter:

   &nbsp;**Sisa {jumlah} unit**

4. Contoh:  
   1. Total alokasi pelanggan: 10 unit.  
   2. Sudah dimasukkan ke keranjang Reguler: 7 unit.  
   3. Counter yang ditampilkan: **Sisa 3 unit**.  
5. Counter menunjukkan sisa alokasi yang belum dimasukkan ke keranjang, bukan sisa stok toko.  
6. Pelanggan tidak dapat menambahkan kuantitas melebihi sisa alokasinya.  
7. Jika seluruh alokasi sudah dimasukkan ke keranjang, counter tidak perlu ditampilkan lagi.  
8. Jika pelanggan mengurangi kuantitas atau menghapus barang Preorder dari keranjang Reguler, kuantitas tersebut kembali menjadi sisa alokasi yang belum dimasukkan ke keranjang.  
9. Perubahan kuantitas tidak boleh menyebabkan total kuantitas yang berada di keranjang dan yang belum dimasukkan melebihi total alokasi.

### **3.5 Masa Berlaku Alokasi Preorder**

1. Masa berlaku alokasi adalah **14 hari kalender**.  
2. Perhitungan dimulai sejak barang diterima secara fisik oleh toko dan dialokasikan untuk pelanggan.  
3. Tanggal penambahan barang ke keranjang tidak mengubah tanggal awal maupun batas akhir alokasi.  
4. Sistem mengirimkan notifikasi:  
   1. Hari ke-0: pemberitahuan barang sudah tersedia dan siap dilanjutkan ke pembayaran.  
   2. Hari ke-7: pengingat pertama.  
   3. Hari ke-12: pengingat terakhir.  
5. Jika pelanggan belum menyelesaikan pembelian hingga batas waktu berakhir, alokasi otomatis dibatalkan.  
6. Sisa barang yang tidak berhasil dibeli dikembalikan menjadi stok Ready Stock biasa.  
7. Setelah masa alokasi berakhir, pelanggan tidak lagi berhak menggunakan harga khusus Preorder untuk alokasi tersebut.  
8. Barang Preorder yang sudah berada di keranjang Reguler tetapi belum berhasil dibeli tetap tunduk pada batas waktu alokasi.  
9. Ketika alokasi kedaluwarsa, barang terkait tidak boleh lagi dilanjutkan ke Checkout menggunakan alokasi dan harga Preorder yang sudah kedaluwarsa.  
10. Pengembalian stok dilakukan melalui modul Inventory and Stock dengan pencatatan pergerakan stok.

### **3.6 Cart Reguler**

1. Tab Reguler menampung:  
   1. Barang Preorder yang sudah dialokasikan dan ditambahkan pelanggan ke keranjang.  
   2. Barang Ready Stock biasa.  
2. Kedua kelompok dapat berada dalam keranjang secara bersamaan.  
3. Pelanggan dapat mengubah kuantitas dan menghapus barang selama masih memenuhi aturan ketersediaan dan alokasi.  
4. Jumlah barang Ready Stock tidak boleh melebihi jumlah stok yang dapat dijual.  
5. Jumlah barang Preorder tidak boleh melebihi sisa alokasi pelanggan.  
6. Penghapusan barang Preorder dari keranjang tidak otomatis membatalkan alokasi selama masa berlakunya masih berjalan.  
7. Penghapusan barang Ready Stock dari keranjang tidak mengubah stok fisik toko.  
8. Tombol utama pada tab Reguler adalah **Checkout Sekarang**.  
9. Barang Preorder dan Ready Stock dapat dilanjutkan ke satu proses Checkout.  
10. Penggabungan barang dalam satu Checkout mengikuti ketentuan satu invoice untuk satu pengiriman.  
11. Barang yang hanya berada di keranjang belum dianggap sebagai pesanan yang telah berhasil dibeli.

### **3.7 Harga dan Ringkasan Belanja**

1. Harga barang ditampilkan berdasarkan data dari modul Pricing.  
2. Barang Preorder menggunakan harga yang telah menjadi hak pelanggan.  
3. Barang Ready Stock menggunakan harga yang berlaku saat proses pembelian, dengan validasi ulang pada saat Checkout.  
4. Sistem menampilkan subtotal masing-masing kelompok barang.  
5. Sistem menampilkan total sementara seluruh barang pada tab Reguler.  
6. Ongkos kirim dihitung pada proses Checkout.  
7. Keranjang tidak menjadi sumber data utama harga maupun stok.

### **3.8 Penyimpanan Cart**

1. Isi Cart pelanggan tersimpan ketika pelanggan berpindah halaman atau keluar dari aplikasi.  
2. Isi Cart dapat dipulihkan ketika pelanggan kembali login.  
3. Sistem harus menjaga agar isi Cart tidak menyebabkan alokasi ganda atau penjualan melebihi stok.  
4. Data Cart harus divalidasi ulang sebelum Checkout atau pengajuan reservasi.

### **3.9 Validasi Sebelum Checkout**

Sebelum pelanggan melanjutkan Checkout, sistem memeriksa:

* Status produk dan SKU.  
* Ketersediaan stok Ready Stock.  
* Validitas alokasi Preorder.  
* Batas kuantitas sesuai alokasi.  
* Masa berlaku alokasi Preorder.  
* Harga yang berlaku dan harga khusus Preorder.  
* Kelayakan barang untuk diproses dalam satu pengiriman.

Jika terdapat perubahan, pelanggan harus diberi informasi dan diminta menyesuaikan keranjang sebelum melanjutkan.

## **4\. User Flow**

### **4.1 Membuka Cart**

1. Pelanggan menekan ikon Cart.  
2. Sistem menampilkan halaman Cart.  
3. Sistem menampilkan dua tab: Reservasi Preorder dan Reguler.  
4. Sistem menampilkan isi masing-masing tab sesuai data pelanggan.

### **4.2 Mengajukan Reservasi Preorder**

1. Pelanggan membuka tab Reservasi Preorder.  
2. Pelanggan melihat daftar SKU yang ingin diajukan.  
3. Pelanggan mengubah kuantitas atau menghapus SKU jika diperlukan.  
4. Pelanggan menekan Reservasi Sekarang.  
5. Sistem memvalidasi data dan ketentuan Preorder.  
6. Sistem mengirim permintaan ke modul Preorder.  
7. Jika berhasil, sistem menampilkan konfirmasi pengajuan.  
8. Permintaan selanjutnya dikelola oleh modul Preorder.

### **4.3 Menambahkan Pesanan Preorder yang Sudah Ready**

1. Toko menerima barang Preorder secara fisik.  
2. Toko melakukan pencatatan penerimaan dan alokasi barang untuk pelanggan.  
3. Sistem mengaktifkan kesempatan pembelian dengan masa berlaku 14 hari.  
4. Sistem mengirim notifikasi kepada pelanggan.  
5. Pelanggan membuka informasi pesanan Preorder.  
6. Pelanggan melihat informasi barang, harga yang menjadi haknya, batas waktu, dan jumlah alokasi.  
7. Pelanggan menekan Tambahkan ke Keranjang.  
8. Sistem memvalidasi masa berlaku dan sisa alokasi.  
9. Jika valid, sistem memasukkan kuantitas yang dipilih ke kelompok Pesanan Preorder pada tab Reguler.  
10. Sistem memperbarui counter sisa alokasi.  
11. Pelanggan dapat melanjutkan Checkout atau kembali nanti selama alokasi masih berlaku.

### **4.4 Melihat dan Mengelola Keranjang Reguler**

1. Pelanggan membuka tab Reguler.  
2. Sistem menampilkan kelompok Pesanan Preorder dan Produk Ready Stock.  
3. Pelanggan mengubah kuantitas atau menghapus barang.  
4. Sistem memvalidasi perubahan terhadap alokasi atau stok yang tersedia.  
5. Sistem memperbarui subtotal dan total sementara.  
6. Pelanggan menekan Checkout Sekarang.  
7. Sistem melakukan validasi akhir.  
8. Jika valid, pelanggan diarahkan ke modul Checkout.  
9. Jika tidak valid, sistem menampilkan informasi perubahan yang perlu diperhatikan pelanggan.

### **4.5 Alokasi Preorder Kedaluwarsa**

1. Sistem memeriksa batas waktu alokasi secara otomatis.  
2. Jika masa 14 hari berakhir dan pembelian belum berhasil diselesaikan, sistem membatalkan sisa alokasi.  
3. Jika barang terkait masih berada di keranjang Reguler, sistem menandainya tidak lagi valid untuk Checkout.  
4. Sistem mengembalikan kuantitas yang tidak jadi dibeli ke stok Ready Stock.  
5. Sistem memperbarui isi keranjang dan status alokasi.  
6. Sistem mencatat pembatalan dan pergerakan stok.

## **5\. UI/UX**

### **5.1 Halaman**

Cart menggunakan satu halaman dengan dua tab:

**A. Tab Reservasi Preorder**

Menampilkan SKU yang ingin diajukan pelanggan untuk Preorder.

Komponen utama:

* Daftar SKU.  
* Gambar dan nama produk.  
* Informasi varian atau SKU.  
* Harga atau informasi fase Preorder jika relevan.  
* Pengaturan kuantitas.  
* Tombol hapus.  
* Ringkasan jumlah barang.  
* Tombol Reservasi Sekarang.

**B. Tab Reguler**

Menampilkan barang yang dapat dilanjutkan ke proses Checkout.

Tab ini memiliki dua kelompok:

1. **Pesanan Preorder**  
   1. Menampilkan barang Preorder yang sudah diterima secara fisik dan dialokasikan untuk pelanggan.  
   2. Barang hanya tampil di kelompok ini setelah pelanggan menekan Tambahkan ke Keranjang.  
   3. Menampilkan harga Preorder yang menjadi hak pelanggan.  
   4. Menampilkan informasi masa berlaku alokasi.  
   5. Barang yang belum dimasukkan ke keranjang tetap dapat ditambahkan selama alokasi masih berlaku.  
2. **Produk Ready Stock**  
   1. Menampilkan barang reguler yang tersedia untuk dibeli.  
   2. Menampilkan harga dan informasi SKU.  
   3. Menyediakan pengaturan kuantitas dan tombol hapus.

Komponen tambahan:

* Subtotal Pesanan Preorder.  
* Subtotal Produk Ready Stock.  
* Total sementara.  
* Tombol Checkout Sekarang.

### **5.2 Layout**

1. Ikon Cart hanya satu dan tetap berada pada header Customer.  
2. Halaman Cart menggunakan layout yang sama untuk kedua tab.  
3. Dua tab ditampilkan di bagian atas halaman menggunakan segmented tab atau pill tab.  
4. Kelompok Pesanan Preorder dan Produk Ready Stock dipisahkan secara visual di dalam tab Reguler.  
5. Setiap kelompok memiliki daftar barang masing-masing.  
6. Ringkasan belanja ditempatkan setelah daftar barang.  
7. Tombol utama ditampilkan secara jelas:  
   1. Reservasi Sekarang pada tab Reservasi Preorder.  
   2. Checkout Sekarang pada tab Reguler.  
8. Pada perangkat mobile, tombol utama dapat menggunakan sticky bottom area selama tidak menutupi informasi atau kontrol penting.

### **5.3 Komponen**

Komponen Cart meliputi:

* Cart Tab Navigation.  
* Cart Item Card.  
* Product Thumbnail.  
* SKU Information.  
* Price Display.  
* Quantity Selector.  
* Remove Item Action.  
* Preorder Allocation Information.  
* Preorder Allocation Counter.  
* Cart Group Heading.  
* Subtotal Display.  
* Cart Summary.  
* Primary Action Button.  
* Empty Cart State.  
* Cart Validation Message.

Counter sisa alokasi menggunakan teks sederhana di bawah informasi SKU.

Contoh:

**Sisa 3 unit**

Tidak menggunakan progress bar atau indikator visual tambahan.

Informasi kesiapan barang Preorder menggunakan kalimat:

Pesanan Preorder kamu sudah tersedia dan siap dilanjutkan ke pembayaran.

Tombol untuk barang yang sudah dialokasikan:

**Tambahkan ke Keranjang**

### **5.4 Interaksi**

1. Pelanggan dapat berpindah antara tab Reservasi Preorder dan Reguler tanpa meninggalkan halaman Cart.  
2. Pelanggan dapat mengubah kuantitas barang melalui Quantity Selector.  
3. Sistem memperbarui subtotal dan total sementara setelah perubahan kuantitas.  
4. Pelanggan dapat menghapus barang dari keranjang.  
5. Ketika barang Preorder ditambahkan ke keranjang, sistem memperbarui jumlah yang sudah masuk dan sisa alokasi.  
6. Pelanggan tidak dapat menambahkan barang melebihi sisa alokasi.  
7. Jika semua alokasi sudah dimasukkan, tombol Tambahkan ke Keranjang tidak lagi ditampilkan untuk alokasi tersebut.  
8. Jika barang Preorder dihapus atau kuantitasnya dikurangi, jumlah yang dilepas kembali menjadi sisa alokasi yang dapat ditambahkan.  
9. Jika alokasi kedaluwarsa, sistem menampilkan informasi bahwa kesempatan pembelian telah berakhir.  
10. Sebelum melanjutkan Checkout, sistem melakukan validasi ulang dan menampilkan pesan jika terdapat barang yang tidak lagi valid.

### **5.5 Responsive Behavior**

1. Halaman Cart menggunakan pendekatan mobile-first.  
2. Tab harus mudah dijangkau dan digunakan pada layar kecil.  
3. Informasi produk, SKU, harga, kuantitas, dan tindakan tetap terbaca pada perangkat mobile.  
4. Quantity Selector dan tombol hapus harus mudah digunakan dengan sentuhan.  
5. Ringkasan belanja dapat ditempatkan pada bagian bawah daftar barang.  
6. Tombol utama harus mudah ditemukan tanpa menutupi isi keranjang.  
7. Pada layar lebih besar, daftar barang dan ringkasan belanja dapat menggunakan layout yang lebih lebar.

## **6\. Backend Logic**

### **6.1 Proses**

Backend Cart bertanggung jawab untuk:

* Mengambil isi Cart berdasarkan pelanggan.  
* Menambah, mengubah, dan menghapus item Cart.  
* Memisahkan item berdasarkan jenis fungsi dan sumber barang.  
* Mengelola kuantitas barang.  
* Memeriksa sisa alokasi Preorder.  
* Menampilkan harga dari modul Pricing.  
* Mengambil ketersediaan stok dari modul Inventory.  
* Menyiapkan data untuk proses reservasi dan Checkout.

Proses utama:

**A. Pengelolaan Cart Reservasi Preorder**

1. Menerima permintaan penambahan SKU.  
2. Memvalidasi SKU dan aturan Preorder.  
3. Menyimpan item ke Cart Reservasi Preorder.  
4. Mengirim permintaan reservasi ke modul Preorder ketika pelanggan menekan Reservasi Sekarang.

**B. Pengelolaan Cart Reguler**

1. Mengambil barang Ready Stock dan barang Preorder yang sudah dimasukkan pelanggan.  
2. Mengelompokkan item berdasarkan sumbernya.  
3. Mengambil harga yang sesuai dari modul Pricing.  
4. Mengambil stok dan alokasi dari modul Inventory dan Preorder.  
5. Menghitung subtotal dan total sementara.  
6. Memvalidasi ulang sebelum Checkout.

**C. Penambahan Barang Preorder ke Cart Reguler**

1. Menerima permintaan penambahan barang.  
2. Memastikan alokasi masih aktif.  
3. Menghitung kuantitas yang sudah masuk keranjang.  
4. Menghitung sisa alokasi.  
5. Memastikan kuantitas baru tidak melebihi sisa alokasi.  
6. Menambahkan barang ke Cart Reguler.  
7. Mempertahankan harga Preorder yang menjadi hak pelanggan.  
8. Memperbarui counter sisa alokasi.

**D. Penghapusan atau Pengurangan Barang**

1. Menerima permintaan pengurangan kuantitas atau penghapusan.  
2. Memvalidasi kepemilikan Cart dan status barang.  
3. Memperbarui jumlah dalam Cart.  
4. Jika barang merupakan Preorder, mengembalikan jumlah yang dilepas ke sisa alokasi selama alokasi masih berlaku.  
5. Jika barang Ready Stock, memperbarui Cart tanpa mengubah stok fisik.

**E. Pemrosesan Alokasi Kedaluwarsa**

1. Menjalankan pemeriksaan alokasi yang telah melewati batas waktu.  
2. Memastikan alokasi belum selesai dibeli.  
3. Membatalkan sisa alokasi.  
4. Melepaskan stok ke Ready Stock melalui Inventory.  
5. Menandai item Cart terkait sebagai tidak valid atau menghapusnya sesuai kebijakan teknis.  
6. Mencatat riwayat perubahan status dan pergerakan stok.

### **6.2 Validasi**

Validasi dilakukan pada sisi backend, bukan hanya melalui tampilan frontend.

Validasi meliputi:

* Pelanggan harus memiliki sesi autentikasi yang valid.  
* SKU harus masih dapat digunakan.  
* Produk harus berstatus Active.  
* Kuantitas harus berupa bilangan bulat positif.  
* Kuantitas Ready Stock tidak boleh melebihi stok yang dapat dijual.  
* Kuantitas Preorder tidak boleh melebihi sisa alokasi.  
* Alokasi Preorder harus masih aktif.  
* Harga Preorder harus sesuai dengan hak pelanggan.  
* Barang yang sudah kedaluwarsa tidak dapat diproses menggunakan alokasi lama.  
* Cart tidak boleh memuat duplikasi item yang seharusnya digabungkan berdasarkan identitas SKU dan sumber alokasinya.  
* Semua perubahan harus memeriksa kepemilikan data oleh pelanggan.

### **6.3 Status dan Transisi**

Status Cart dan item Cart harus dibedakan dari status Preorder maupun status Order.

Status item Cart yang dapat digunakan sebagai rancangan:

| Status | Keterangan |
| :---- | :---- |
| Active | Item masih berada dalam Cart dan dapat diproses. |
| Invalid | Item tidak lagi memenuhi ketentuan untuk dilanjutkan. |
| Removed | Item dihapus dari Cart. |
| Converted | Item telah diteruskan ke proses berikutnya, seperti reservasi atau Checkout. |

Status tersebut merupakan status internal Cart dan tidak menggantikan status bisnis pada modul Preorder, Inventory, maupun Orders.

### **6.4 Error Handling**

Sistem harus menangani kondisi berikut:

* SKU sudah tidak aktif.  
* Stok Ready Stock tidak mencukupi.  
* Alokasi Preorder sudah kedaluwarsa.  
* Kuantitas melebihi sisa alokasi.  
* Harga berubah sebelum Checkout.  
* Barang sudah tidak memenuhi syarat pembelian.  
* Cart gagal disimpan.  
* Terjadi perubahan Cart dari sesi atau perangkat lain.  
* Terjadi permintaan bersamaan yang berpotensi menyebabkan overselling atau penggunaan alokasi melebihi batas.

Pesan kesalahan harus menjelaskan masalah dan tindakan yang perlu dilakukan pelanggan. Sistem tidak boleh diam-diam mengubah kuantitas atau harga tanpa memberikan informasi.

## **7\. Database Interaction**

Rancangan tabel berikut merupakan kebutuhan konseptual modul Cart. Struktur final dan relasi harus diselaraskan dengan dokumen Database and Relationships serta modul terkait.

### **7.1 Tabel Cart**

**`carts`**

Menyimpan identitas keranjang pelanggan.

Kolom konseptual:

* `id`  
* `user_id`  
* `created_at`  
* `updated_at`

Satu pelanggan memiliki satu Cart aktif.

### **7.2 Tabel Cart Items**

**`cart_items`**

Menyimpan item yang berada di dalam Cart.

Kolom konseptual:

* `id`  
* `cart_id`  
* `sku_id`  
* `preorder_item_id` (nullable, untuk item yang berasal dari alokasi Preorder)  
* `cart_type` (preorder atau regular)  
* `quantity`  
* `created_at`  
* `updated_at`

Ketentuan:

* Item Reservasi Preorder dibedakan dari item Reguler.  
* Item Preorder yang sudah dialokasikan harus memiliki referensi ke data alokasi Preorder yang relevan.  
* Item Ready Stock tidak memerlukan referensi alokasi Preorder.  
* Identitas item harus mencegah duplikasi yang tidak diinginkan.  
* Harga dan stok tetap mengambil sumber data dari modul yang berwenang.  
* Jika diperlukan snapshot harga atau data hak harga Preorder, implementasinya harus mengikuti rancangan modul Pricing dan Preorder.

### **7.3 Relasi dengan Modul Lain**

Cart berinteraksi dengan:

* `users`: pemilik Cart.  
* `skus`: barang yang dimasukkan ke Cart.  
* `products`: informasi bibliografi dan tampilan produk.  
* `preorders` dan `preorder_items`: sumber permintaan dan alokasi Preorder.  
* Inventory: ketersediaan stok fisik, stok yang dialokasikan, dan pelepasan stok.  
* Pricing: harga Ready Stock dan harga khusus Preorder.  
* Orders: proses pembentukan pesanan dari Checkout.

Cart tidak menjadi sumber kebenaran untuk jumlah stok, harga, alokasi, atau transaksi penjualan.

## **8\. Authorization**

1. Cart hanya dapat diakses oleh pelanggan yang telah login.  
2. Pelanggan hanya dapat melihat dan mengelola Cart miliknya sendiri.  
3. Pelanggan tidak boleh mengakses Cart pelanggan lain melalui manipulasi ID atau parameter request.  
4. Operasi penambahan, perubahan, dan penghapusan item harus memeriksa kepemilikan Cart.  
5. Operasi yang berkaitan dengan alokasi Preorder harus memeriksa kepemilikan alokasi.  
6. Admin memiliki akses sesuai role dan permission untuk keperluan operasional serta dukungan pelanggan.  
7. Perubahan stok, harga, dan alokasi tetap mengikuti authorization pada modul yang menjadi pemilik data tersebut.

## **9\. API / Server Actions**

Endpoint berikut merupakan rancangan awal. Penamaan dan detail implementasi diselaraskan dengan arsitektur API proyek.

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| GET | `/api/v1/cart` | Mengambil isi Cart pelanggan. |
| POST | `/api/v1/cart/items` | Menambahkan item ke Cart. |
| PATCH | `/api/v1/cart/items/{id}` | Mengubah kuantitas item. |
| DELETE | `/api/v1/cart/items/{id}` | Menghapus item dari Cart. |
| POST | `/api/v1/cart/preorders/{preorder_item_id}/add-to-cart` | Menambahkan alokasi Preorder ke Cart Reguler. |
| POST | `/api/v1/cart/validate` | Memvalidasi isi Cart sebelum proses selanjutnya. |
| POST | `/api/v1/cart/reserve` | Mengajukan reservasi Preorder dari Cart. |
| POST | `/api/v1/cart/checkout` | Meneruskan Cart Reguler ke proses Checkout. |

Seluruh endpoint harus:

* Memerlukan autentikasi sesuai kebutuhan.  
* Memvalidasi kepemilikan data.  
* Memvalidasi kuantitas dan status barang.  
* Menggunakan transaksi database untuk operasi yang membutuhkan konsistensi beberapa tabel.  
* Tidak mempercayai harga, stok, atau kuantitas yang dikirim langsung oleh frontend tanpa validasi backend.

## **10\. Notification**

Modul Cart menampilkan informasi perubahan yang relevan kepada pelanggan.

Notifikasi utama terkait barang Preorder yang sudah dialokasikan dikelola melalui modul Notification berdasarkan peristiwa dari modul Preorder.

Jadwal notifikasi:

| Waktu | Isi notifikasi |
| :---- | :---- |
| Hari ke-0 | Pesanan Preorder sudah tersedia dan siap dilanjutkan ke pembayaran. |
| Hari ke-7 | Pengingat bahwa masa alokasi masih berlangsung. |
| Hari ke-12 | Pengingat terakhir sebelum alokasi berakhir. |
| Hari ke-14 | Informasi bahwa alokasi telah kedaluwarsa dan dibatalkan jika belum dibeli. |

Notifikasi harus menyertakan informasi barang dan batas waktu yang relevan. Pengiriman notifikasi tidak boleh memperpanjang masa alokasi.

## **11\. Edge Cases**

1. **Pelanggan memasukkan sebagian alokasi Preorder ke Cart Reguler.**  
   &nbsp;Sistem menampilkan counter sisa alokasi dan hanya mengizinkan penambahan sampai batas alokasi.  
2. **Pelanggan memasukkan seluruh alokasi Preorder.**  
   &nbsp;Counter tidak lagi ditampilkan dan tombol Tambahkan ke Keranjang tidak lagi tersedia untuk alokasi tersebut.  
3. **Pelanggan menghapus sebagian barang Preorder dari Cart Reguler.**  
   &nbsp;Kuantitas yang dihapus kembali menjadi sisa alokasi selama masa alokasi masih berlaku.  
4. **Pelanggan menghapus seluruh barang Preorder dari Cart Reguler.**  
   &nbsp;Alokasi tetap berlaku. Pelanggan dapat menambahkan barang kembali selama masa alokasi belum berakhir.  
5. **Pelanggan belum menambahkan barang Preorder ke Cart Reguler.**  
   &nbsp;Barang tetap dialokasikan untuk pelanggan sampai batas 14 hari. Setelah itu, sisa alokasi dibatalkan dan stok dikembalikan menjadi Ready Stock.  
6. **Pelanggan sudah menambahkan barang Preorder tetapi belum Checkout.**  
   &nbsp;Barang tetap terikat pada alokasi dan batas waktu 14 hari. Penambahan ke Cart tidak memperpanjang masa berlaku.  
7. **Alokasi kedaluwarsa ketika barang masih berada di Cart Reguler.**  
   &nbsp;Sistem menandai item tidak valid atau menghapusnya dari Cart, memberi informasi kepada pelanggan, dan melepaskan stok sesuai aturan Inventory.  
8. **Pelanggan membuka Cart dari dua perangkat.**  
   &nbsp;Perubahan harus disinkronkan dan divalidasi agar kuantitas tidak melebihi stok maupun alokasi.  
9. **Stok Ready Stock berubah ketika barang berada di Cart.**  
   &nbsp;Sistem memvalidasi ulang stok saat Checkout. Keberadaan barang di Cart tidak menjamin stok akan selalu tersedia.  
10. **Harga Ready Stock berubah ketika barang berada di Cart.**  
    &nbsp;Sistem menampilkan harga terbaru dan meminta persetujuan pelanggan jika terdapat perubahan sebelum Checkout.  
11. **Harga Preorder berubah setelah barang dialokasikan.**  
    &nbsp;Hak harga pelanggan tetap mengikuti ketentuan Preorder yang berlaku untuk alokasinya.  
12. **Pelanggan memiliki barang Preorder dan Ready Stock sekaligus.**  
    &nbsp;Kedua kelompok dapat diproses dalam satu Checkout selama memenuhi ketentuan satu invoice untuk satu pengiriman.  
13. **Pelanggan mengirim permintaan penambahan barang secara bersamaan.**  
    &nbsp;Backend harus mencegah kuantitas yang dimasukkan melebihi sisa alokasi akibat request ganda.  
14. **Pelanggan menekan tombol Reservasi Sekarang berulang kali.**  
    &nbsp;Sistem harus mencegah pengajuan reservasi ganda akibat pengiriman request berulang.  
15. **Produk berubah menjadi Nonactive.**  
    &nbsp;Sistem harus memvalidasi status produk dan menentukan apakah item masih dapat diproses sesuai aturan Catalog dan Preorder.  
16. **Barang Preorder hanya sebagian yang berhasil dibeli.**  
    &nbsp;Kuantitas yang telah menjadi transaksi tidak lagi menjadi bagian dari alokasi aktif. Sisa kuantitas mengikuti masa berlaku dan aturan pembatalan alokasi.

## **12\. Acceptance Criteria**

Modul Cart dianggap memenuhi kebutuhan apabila:

* \[ \] Pelanggan hanya memiliki satu ikon Cart.  
* \[ \] Halaman Cart memiliki tab Reservasi Preorder dan Reguler.  
* \[ \] Tab Reservasi Preorder memiliki tombol Reservasi Sekarang.  
* \[ \] Tab Reguler memiliki kelompok Pesanan Preorder dan Produk Ready Stock.  
* \[ \] Barang Preorder tidak otomatis masuk ke Cart Reguler ketika sudah diterima toko.  
* \[ \] Pelanggan harus menekan Tambahkan ke Keranjang untuk memasukkan barang Preorder yang telah dialokasikan.  
* \[ \] Harga Preorder yang menjadi hak pelanggan tetap dipertahankan.  
* \[ \] Sistem menampilkan counter dengan format Sisa {jumlah} unit.  
* \[ \] Jumlah barang yang ditambahkan tidak dapat melebihi alokasi.  
* \[ \] Pengurangan atau penghapusan barang Preorder dari Cart mengembalikan jumlahnya ke sisa alokasi selama alokasi masih berlaku.  
* \[ \] Masa berlaku alokasi adalah 14 hari kalender sejak barang diterima dan dialokasikan.  
* \[ \] Penambahan barang ke Cart tidak memperpanjang masa alokasi.  
* \[ \] Sistem mengirim notifikasi pada hari ke-0, 7, dan 12\.  
* \[ \] Alokasi yang tidak diselesaikan sampai batas waktu otomatis dibatalkan.  
* \[ \] Stok dari alokasi yang dibatalkan kembali menjadi Ready Stock.  
* \[ \] Barang Preorder yang sudah kedaluwarsa tidak dapat dilanjutkan ke Checkout dengan hak harga lama.  
* \[ \] Barang Preorder dan Ready Stock dapat dibeli bersamaan dalam satu Checkout.  
* \[ \] Validasi stok, alokasi, dan harga dilakukan ulang sebelum Checkout.  
* \[ \] Isi Cart tersimpan dan dapat dipulihkan ketika pelanggan kembali.  
* \[ \] Sistem mencegah overselling dan penggunaan alokasi melebihi batas.  
* \[ \] Seluruh perubahan Cart memeriksa kepemilikan data pelanggan.

## **13\. Open Questions**

Hal-hal berikut masih perlu diselaraskan dengan dokumen modul lain sebelum implementasi:

1. **Struktur penyimpanan Cart Reservasi Preorder:** perlu dipastikan apakah item yang belum diajukan sebagai reservasi disimpan dalam `cart_items` yang sama dengan item Reguler menggunakan pembeda `cart_type`, atau menggunakan struktur tabel terpisah.  
2. **Masa berlaku dan batas waktu:** perlu ditentukan aturan teknis mengenai tanggal dan jam kedaluwarsa, termasuk zona waktu tampilan pelanggan. Perhitungan waktu backend tetap menggunakan standar UTC proyek.  
3. **Penanganan Cart pelanggan yang belum login:** perlu ditentukan apakah Cart guest didukung atau pelanggan harus login sebelum menambahkan barang.  
4. **Penggabungan item yang sama:** perlu ditentukan apakah SKU yang sama dari sumber berbeda dapat digabung secara visual atau tetap ditampilkan sebagai item terpisah. Item Preorder harus tetap mempertahankan referensi alokasi dan hak harganya.  
5. **Detail pembatalan dan pelepasan alokasi:** perlu diselaraskan dengan modul Preorder dan Inventory agar pelepasan stok saat kedaluwarsa tercatat secara konsisten.  
6. **Penanganan Checkout yang dimulai mendekati batas kedaluwarsa:** perlu ditentukan bagaimana sistem menangani alokasi yang kedaluwarsa ketika pelanggan sedang berada dalam proses Checkout.

&nbsp;