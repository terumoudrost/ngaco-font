# **Customer and Admin Features**

**Status dokumen:** Draft konsolidasi  
&nbsp;**Fokus:** Fitur pelanggan, dashboard admin, peran pengguna, notifikasi, katalog PDF, review, dan rekomendasi.

## **1\. Area aplikasi**

Aplikasi terdiri dari:

* Customer website/PWA.  
* Admin dashboard/web.

Keduanya merupakan area aplikasi terpisah dan menggunakan backend yang sama.

Pemisahan subdomain dapat menggunakan pola:

* `www.namatoko.com`  
* `admin.namatoko.com`  
* `api.namatoko.com`

Nama domain merupakan contoh.

## **2\. Fitur pelanggan**

### **2.1 Akun dan login**

Metode login yang direncanakan:

* Google Sign-In.  
* Email dan password.  
* Nomor telepon dan password.

Akun pelanggan aktif langsung. Verifikasi tambahan tidak diwajibkan untuk mulai berbelanja. OTP berbayar tidak digunakan pada tahap awal.

Customer dan admin menggunakan area login serta session yang terpisah.

### **2.2 Katalog dan pencarian**

Fitur:

* Browse kategori.  
* Browse Age Group.  
* Pencarian dan autocomplete.  
* Filter dan sorting.  
* Halaman detail produk.  
* Pilihan format lain dari judul yang sama jika tersedia.  
* Produk terkait berdasarkan penulis, ilustrator, seri, atau kategori.  
* Bundle terkait.  
* Informasi ketersediaan per lokasi.

Age Group hanya menggunakan rentang numerik: 0–3, 4–6, 7–9, 10–12, 13–15, dan 16+ tahun.

### **2.3 Cart dan wishlist**

* Cart tersimpan pada akun.  
* Wishlist tersimpan pada akun.  
* Data tersinkronisasi antarperangkat.  
* Data dibersihkan setelah satu tahun tidak aktif, dihitung dari aktivitas terakhir.  
* Pembersihan dilakukan melalui scheduled backend job.

### **2.4 Checkout dan pesanan**

* Pelanggan memilih sumber lokasi per SKU.  
* Ready stock dan preorder tidak dapat digabung dalam satu checkout.  
* Satu checkout preorder hanya untuk satu event.  
* Ready stock dari beberapa gudang dapat digabung dalam satu checkout.  
* Pelanggan melihat ongkir dan total pembayaran sebelum konfirmasi.

### **2.5 Notifikasi pelanggan**

Notifikasi pelanggan tersedia melalui inbox/bell di website.

Admin dapat mengirim notifikasi manual dengan segmentasi berdasarkan:

* Riwayat pencarian.  
* Wishlist.  
* Cart.  
* Segmentasi lain yang tersedia.

Fitur pengiriman:

* Preview konten.  
* Jumlah penerima.  
* Riwayat pengiriman.  
* Status read/unread.  
* Masa berlaku opsional.  
* Pengecualian penerima.

Tidak ada notifikasi otomatis setiap kali stok atau data produk berubah. Push notification pelanggan dan email rutin tidak termasuk ruang lingkup awal.

### **2.6 Review**

Review hanya dapat diberikan setelah order selesai.

Review dimoderasi admin dengan status:

* Pending.  
* Approved.  
* Rejected.

Simpan alasan penolakan dan riwayat moderasi.

### **2.7 Reseller**

Reseller merupakan status pelanggan, bukan dropshipper.

Ketentuan awal:

* Tidak ada minimum pembelian khusus.  
* Tidak ada diskon reseller khusus.  
* Menggunakan quantity discount yang sama.  
* Dapat mengunduh PDF katalog tanpa harga.

## **3\. Tampilan customer homepage**

Komposisi homepage yang direncanakan:

1. Header.  
2. Search.  
3. Hero poster.  
4. Category icon horizontal scroll.  
5. Age Group.  
6. Campaign dan koleksi produk.  
7. Preorder.  
8. Produk diskon.  
9. Katalog lengkap.

Header mobile:

* Search selalu terlihat.  
* Notification.  
* Cart.  
* Tidak menggunakan hamburger sebagai navigasi utama.

Bottom navigation:

* Home.  
* Categories.  
* Wishlist.  
* Account.

## **4\. Halaman detail produk**

Urutan informasi yang direncanakan:

1. Galeri foto/video.  
2. Harga dan diskon.  
3. Wishlist dan share.  
4. Seri, judul, dan subjudul.  
5. Pilihan format.  
6. Voucher dengan fungsi copy code.  
7. Quantity dan Add to Cart.  
8. Sinopsis.  
9. Rekomendasi usia.  
10. Bibliografi.  
11. Spesifikasi.  
12. Ketersediaan per lokasi.  
13. Informasi preorder bila berlaku.  
14. Video tambahan atau testimonial bila tersedia.

Informasi stok pelanggan hanya menunjukkan Tersedia/Tidak tersedia, bukan jumlah.

## **5\. Peran admin**

### **5.1 Owner**

* Akses penuh ke seluruh fitur.  
* Mengelola pengaturan dan role.  
* Melihat seluruh audit log melalui dashboard admin.  
* Menyetujui tindakan yang secara khusus memerlukan persetujuan Owner, misalnya proses donasi refund tidak diklaim.

### **5.2 Admin Invoice & Payment**

* Mengelola invoice.  
* Memeriksa dan memverifikasi pembayaran.  
* Mengelola DP dan pelunasan.  
* Mengelola refund.  
* Melihat order dan informasi pengiriman yang diperlukan.  
* Tidak mengubah operasi shipment.

Admin Invoice & Payment dapat menyetujui dan memproses refund tanpa persetujuan Owner, kecuali tindakan yang secara khusus mensyaratkan persetujuan Owner.

### **5.3 Admin Warehouse**

* Mengelola stok dan penerimaan.  
* Mengelola fulfillment.  
* Berkoordinasi dengan gudang penerbit dan supplier.  
* Mengelola kurir, layanan, resi, dan status pengiriman.  
* Melakukan stocktake gudang milik toko.  
* Dapat mengakses seluruh lokasi gudang.  
* Dapat melihat informasi pembayaran yang dibutuhkan untuk operasional, tetapi tidak dapat memverifikasi pembayaran.

### **5.4 Customer, Member, Reseller**

Ketiganya berada pada sisi pelanggan. Perbedaan hak dan fitur reseller dijelaskan pada bagian reseller. Member tidak memiliki diskon khusus berdasarkan status.

## **6\. RBAC dan izin**

Izin disusun granular, misalnya:

* `product.view`  
* `product.create`  
* `product.update`  
* `product.archive`  
* `product.delete`  
* `inventory.view`  
* `inventory.adjust`  
* `order.view`  
* `payment.verify`  
* `shipment.update`  
* `promotion.manage`  
* `user.manage`  
* `reseller.manage`  
* `report.view`  
* `settings.manage`  
* `role.manage`  
* `audit.view`

Akses ditentukan berdasarkan role dan permission. Pembatasan harus diterapkan pada backend, bukan hanya menyembunyikan menu di frontend.

## **7\. Audit log**

Jenis log:

* Login Activity Log.  
* User Activity Log.  
* Audit log transaksi, stok, keuangan, promo, dan perubahan penting.

Aturan:

* Owner dapat melihat seluruh log di dashboard admin.  
* Admin operasional tidak dapat melihat audit log.  
* Administrator database/developer dapat mengakses data teknis sesuai kebutuhan pengelolaan sistem.  
* Login Activity Log disimpan selama dua tahun.  
* Log bisnis disimpan permanen.  
* Perubahan penting menyimpan pengguna, waktu, objek, tindakan, serta nilai sebelum/sesudah bila relevan.

## **8\. Notifikasi admin**

Admin perlu mendapatkan notifikasi order baru meskipun dashboard sedang tertutup.

Firebase Cloud Messaging (FCM) atau browser push merupakan kandidat implementasi, belum keputusan final.

Trigger dilakukan backend setelah order berhasil disimpan.

## **9\. PDF katalog**

Admin dapat membuat katalog PDF berdasarkan:

* Kategori.  
* Tema.  
* Promo.  
* Koleksi kurasi.

PDF katalog admin dapat memiliki:

* Tanggal dibuat/diperbarui.  
* Riwayat versi.  
* Snapshot produk, gambar, harga, dan ketersediaan sesuai kebutuhan.

Reseller dapat:

* Memilih produk.  
* Mengatur urutan.  
* Mengisi judul katalog.  
* Menggunakan cover, logo, identitas, dan kontak.  
* Memilih template.  
* Mengunduh PDF tanpa harga dan tanpa HPP atau stok internal.

Data dan gambar di-snapshot ketika PDF dibuat agar dokumen lama tidak berubah ketika katalog diperbarui.

## **10\. Rekomendasi produk**

Fitur rekomendasi dapat menampilkan:

* Buku serupa.  
* Buku dari penulis yang sama.  
* Buku dari ilustrator yang sama.  
* Buku dalam seri yang sama.  
* Bundle terkait.

Logika rekomendasi awal dapat berbasis atribut dan relasi katalog. Personalisasi lanjutan dapat dipertimbangkan kemudian.

## **11\. Hal yang belum diputuskan**

* Framework frontend final.  
* FCM/browser push untuk notifikasi admin.  
* Detail segmentasi pelanggan dan batas pengiriman notifikasi.  
* Detail template PDF katalog.  
* Apakah review menyediakan rating saja, teks, foto, atau video.  
* Algoritma rekomendasi lanjutan.

&nbsp;