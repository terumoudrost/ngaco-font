# **07 — Testing and Quality Assurance**

**Project:** Bookstore E-Commerce Platform — Jajan Buku Jogja  
&nbsp;**Status:** Draft  
&nbsp;**Last Updated:** 19 December 2026

---

## **1\. Tujuan dan Ruang Lingkup**

Dokumen ini menjelaskan strategi, standar, dan prosedur pengujian serta penjaminan kualitas (Quality Assurance/QA) untuk memastikan seluruh bagian platform Jajan Buku Jogja berjalan sesuai kebutuhan fungsional, aturan bisnis, keamanan, dan standar kualitas yang telah ditetapkan.

Pengujian mencakup:

* Customer Platform.  
* Admin Dashboard.  
* Backend dan REST API.  
* Database dan pengelolaan transaksi.  
* Integrasi layanan pihak ketiga.  
* Tampilan responsif dan pengalaman pengguna.  
* SEO dan performa website.  
* PWA.  
* Keamanan dan hak akses.  
* Proses deployment dan kesiapan rilis.

Dokumen ini menjadi pedoman pengujian selama pengembangan, sebelum peluncuran, dan setelah platform beroperasi.

## **2\. Prinsip Pengujian**

Pengujian mengikuti prinsip berikut:

1. **Requirements-based testing:** setiap fitur diuji berdasarkan kebutuhan dan aturan yang telah didokumentasikan.  
2. **Business rules first:** alur transaksi, stok, Preorder, pembayaran, dan refund harus mengikuti dokumen Business Rules and Workflows.  
3. **Test before release:** fitur harus melalui pengujian yang relevan sebelum digunakan di lingkungan produksi.  
4. **Regression testing:** perubahan kode tidak boleh merusak fitur yang sebelumnya sudah berjalan.  
5. **Security by design:** keamanan dan pembatasan hak akses diuji sejak awal pengembangan.  
6. **Realistic scenarios:** pengujian mencakup kondisi normal, kondisi gagal, batas nilai, dan penggunaan yang tidak sesuai aturan.  
7. **Traceable results:** hasil pengujian dan bug penting harus dapat ditelusuri.  
8. **No unverified claims:** AI coding assistant atau developer tidak boleh menyatakan suatu fitur berhasil diuji apabila pengujian yang relevan belum benar-benar dijalankan.

Pengujian tidak hanya memastikan fitur dapat digunakan, tetapi juga memastikan sistem menolak tindakan yang tidak diperbolehkan.

## **3\. Strategi Pengujian**

Pengujian dilakukan secara bertahap dan berlapis.

### **3.1 Unit Testing**

Menguji fungsi atau komponen terkecil secara terpisah, seperti:

* Perhitungan harga.  
* Perhitungan diskon.  
* Perhitungan ongkos kirim.  
* Validasi input.  
* Perhitungan stok.  
* Penentuan status transaksi.  
* Pengecekan hak akses.  
* Pemrosesan data tertentu.

### **3.2 Integration Testing**

Menguji hubungan antarbagian sistem, seperti:

* Controller dengan model dan database.  
* Service dengan service lainnya.  
* Backend dengan REST API.  
* Sistem pembayaran dengan order.  
* Sistem stok dengan proses checkout.  
* Sistem Preorder dengan penerimaan barang.  
* Sistem dengan layanan RajaOngkir.  
* Google Sign-In dengan sistem autentikasi.

### **3.3 Functional Testing**

Menguji apakah fitur berjalan sesuai kebutuhan pengguna dan aturan bisnis.

Contohnya:

* Registrasi dan login.  
* Pencarian buku.  
* Katalog dan detail produk.  
* Keranjang belanja.  
* Checkout.  
* Pembayaran.  
* Pengelolaan Preorder.  
* Pengelolaan stok.  
* Pengiriman.  
* Refund.  
* Dashboard admin.

### **3.4 System Testing**

Menguji platform secara menyeluruh sebagai satu sistem, termasuk alur yang melibatkan beberapa modul sekaligus.

### **3.5 User Acceptance Testing (UAT)**

Pengujian oleh pihak yang mewakili pengguna atau operasional toko untuk memastikan sistem sudah memenuhi kebutuhan penggunaan sebenarnya.

Tidak semua jenis pengujian harus otomatis sejak awal. Tingkat otomatisasi dapat ditingkatkan secara bertahap sesuai kompleksitas dan kestabilan sistem.

## **4\. Unit Testing**

Unit testing digunakan untuk menguji fungsi secara terisolasi tanpa harus menjalankan keseluruhan alur aplikasi.

Prioritas unit testing meliputi:

* Perhitungan harga produk.  
* Perhitungan diskon berdasarkan kuantitas.  
* Perhitungan harga Preorder berdasarkan fase.  
* Perhitungan total pembayaran.  
* Perhitungan sisa pembayaran dan kelebihan pembayaran.  
* Perhitungan ongkos kirim.  
* Validasi kuantitas pembelian.  
* Validasi ketersediaan stok.  
* Validasi perubahan status.  
* Validasi aturan pembatalan.  
* Pemeriksaan permission dan role.

Fungsi yang berhubungan dengan transaksi keuangan, harga, stok, dan hak akses harus mendapat prioritas pengujian lebih tinggi.

## **5\. Integration Testing**

Integration testing memastikan setiap modul dapat bekerja bersama tanpa menghasilkan inkonsistensi data.

Skenario yang perlu diuji antara lain:

* Pembuatan order menghasilkan data transaksi yang konsisten.  
* Order terhubung dengan detail item dan snapshot harga yang benar.  
* Pembayaran tercatat pada order yang tepat.  
* Verifikasi pembayaran memperbarui status pembayaran sesuai jumlah yang diterima.  
* Penerimaan barang Preorder memperbarui ketersediaan barang.  
* Perubahan stok tercatat pada stock ledger.  
* Pembatalan item memperbarui jumlah item, nilai order, dan kebutuhan refund.  
* Pengiriman terhubung dengan order yang benar.  
* Perubahan status pengiriman memperbarui status order sesuai aturan.  
* Integrasi RajaOngkir menghasilkan perhitungan ongkos kirim yang dapat digunakan pada checkout.

Pengujian integrasi harus mencakup kondisi berhasil maupun gagal, termasuk ketika layanan eksternal tidak tersedia.

## **6\. Functional Testing**

Setiap modul harus memiliki skenario pengujian sesuai fungsi dan hak aksesnya.

### **6.1 Customer Platform**

Pengujian mencakup:

* Registrasi, login, logout, dan autentikasi Google.  
* Pengelolaan profil dan alamat.  
* Katalog, kategori, dan filter.  
* Pencarian dan autocomplete.  
* Detail produk dan variasi SKU.  
* Wishlist.  
* Keranjang Ready Stock.  
* Keranjang Preorder.  
* Checkout.  
* Pemilihan alamat dan ongkos kirim.  
* Informasi pembayaran.  
* Riwayat order.  
* Status pembayaran dan pengiriman.  
* Notifikasi dan website inbox.

### **6.2 Admin Dashboard**

Pengujian mencakup:

* Login dan logout admin.  
* Dashboard sesuai role.  
* Pengelolaan produk, SKU, media, dan katalog.  
* Pengelolaan harga dan promosi.  
* Pengelolaan event Preorder.  
* Pencatatan pembelian kepada supplier.  
* Penerimaan dan pemeriksaan barang.  
* Pengelolaan stok dan stock ledger.  
* Pengelolaan order.  
* Verifikasi pembayaran.  
* Pengelolaan titipan pembayaran.  
* Pengelolaan refund.  
* Pengelolaan fulfillment dan pengiriman.  
* Pengelolaan pengguna dan hak akses.  
* Audit log dan laporan.

Setiap fitur admin harus diuji menggunakan akun dengan role yang sesuai, bukan hanya menggunakan akun Owner.

## **7\. Business Rules Testing**

Pengujian aturan bisnis merupakan salah satu prioritas utama karena kesalahan pada bagian ini dapat berdampak pada transaksi, stok, dan operasional toko.

### **7.1 Ready Stock**

Skenario yang harus diuji:

* Hanya stok fisik milik toko di gudang internal yang dapat dijual sebagai Ready Stock.  
* Produk tanpa stok tidak dapat dibeli melalui checkout.  
* Jumlah stok tidak ditampilkan kepada pelanggan.  
* Stok yang digunakan dalam checkout harus direservasi.  
* Reservasi stok berlaku selama 1 × 24 jam sesuai aturan sistem.  
* Reservasi yang kedaluwarsa dilepaskan apabila belum digunakan dalam transaksi.  
* Stok yang sudah digunakan dalam order tidak boleh dilepaskan kembali hanya karena proses reservasi awal berakhir.  
* Pembatalan order harus mengembalikan stok sesuai kondisi barang dan aturan bisnis.  
* Jumlah stok pada sistem harus sesuai dengan stock ledger.

### **7.2 Preorder**

Skenario yang harus diuji:

* Preorder memiliki fase Super Early Bird, Early Bird, dan Reguler.  
* Harga Preorder mengikuti fase yang berlaku ketika pelanggan melakukan Preorder.  
* Diskon kuantitas dihitung berdasarkan jumlah dalam event Preorder yang sama.  
* Jumlah Preorder dari event berbeda tidak digabungkan untuk menentukan diskon.  
* Harga dan diskon Preorder yang telah dikunci tidak berubah ketika barang tiba.  
* Barang yang belum diterima toko tidak dapat masuk ke purchase cart dan checkout.  
* Setelah barang diterima dan diproses admin, barang dapat dinyatakan siap dibeli.  
* Barang Preorder yang sudah siap dibeli dapat digabung dengan Ready Stock dalam satu checkout.  
* Barang siap dibeli dari beberapa event Preorder dapat digabung dalam satu checkout.  
* Diskon kuantitas Ready Stock tidak diterapkan kembali pada item Preorder yang sudah memiliki harga terkunci.  
* Ketersediaan barang harus mengikuti proses penerimaan dan pencatatan stok.

### **7.3 Titipan Pembayaran Preorder**

Skenario yang harus diuji:

* Titipan pembayaran tidak dianggap sebagai pelunasan transaksi jual beli.  
* Titipan tidak mengubah Preorder menjadi order pembelian final.  
* Jumlah titipan dapat lebih kecil, sama dengan, atau lebih besar dari nilai yang perlu dicatat.  
* Pencatatan titipan harus dapat ditelusuri berdasarkan pelanggan dan Preorder terkait.  
* Rekonsiliasi titipan dengan pembayaran pembelian final harus menghasilkan nilai yang benar.  
* Kelebihan pembayaran harus dapat dicatat dan ditangani sesuai prosedur.  
* Titipan dan pembayaran final harus dibedakan dalam laporan dan pencatatan keuangan.

### **7.4 Checkout dan Order**

Skenario yang harus diuji:

* Ready Stock dan Preorder yang sudah siap dibeli dapat berada dalam satu order.  
* Preorder yang belum siap dibeli tidak dapat dimasukkan ke order pembelian.  
* Satu order hanya menggunakan satu gudang dan satu pengiriman.  
* Snapshot harga dan diskon harus tersimpan pada transaksi.  
* Perubahan harga katalog setelah order dibuat tidak mengubah nilai order yang sudah terbentuk.  
* Perubahan keranjang sebelum checkout harus divalidasi ulang oleh server.

### **7.5 Pembayaran**

Skenario yang harus diuji:

* Pembayaran dapat dicatat sebagai belum dibayar, sebagian, lunas, atau lebihan.  
* Verifikasi pembayaran hanya dapat dilakukan oleh role yang berwenang.  
* Pembayaran sebagian tidak boleh dianggap lunas.  
* Pembayaran berlebih harus tercatat dengan benar.  
* Pembayaran tidak boleh terhubung ke order yang salah.  
* Pengiriman tidak boleh diproses sebelum persyaratan pembayaran terpenuhi.  
* Permintaan pembayaran yang sama tidak boleh tercatat dua kali akibat pengiriman request berulang.

### **7.6 Pembatalan dan Refund**

Skenario yang harus diuji:

* Pelanggan hanya dapat membatalkan order sendiri sebelum pembayaran.  
* Pelanggan tidak dapat membatalkan sendiri order yang sudah dibayar.  
* Admin dapat membatalkan order kapan saja sesuai kewenangannya.  
* Pembatalan sebagian hanya memengaruhi item yang dibatalkan.  
* Item yang tidak dibatalkan tetap dapat diproses sesuai ketentuan.  
* Nilai refund dihitung berdasarkan item yang dibatalkan dan penyesuaian ongkos kirim yang berlaku.  
* Refund yang sudah diproses harus tercatat dan dapat ditelusuri.  
* Pembatalan dan refund tidak boleh menghasilkan pengembalian stok atau pembayaran ganda.

## **8\. Database dan Transaction Testing**

Pengujian database berfokus pada konsistensi, integritas, dan keamanan data.

Hal yang perlu diuji:

* Primary key dan foreign key.  
* Constraint dan validasi data.  
* Relasi antartabel.  
* Transaksi database dan rollback.  
* Konsistensi data setelah proses gagal.  
* Pencegahan data duplikat.  
* Ketepatan penyimpanan nilai DECIMAL.  
* Ketepatan snapshot harga transaksi.  
* Ketepatan timestamp.  
* Pencatatan stock ledger.  
* Pencatatan audit log.  
* Pengarsipan dan penonaktifan master data.

### **8.1 Concurrency Testing**

Sistem harus diuji terhadap beberapa pengguna yang melakukan tindakan bersamaan.

Skenario penting:

* Dua pelanggan mencoba membeli stok terakhir SKU yang sama.  
* Dua admin melakukan perubahan stok pada waktu berdekatan.  
* Request checkout dikirim berulang.  
* Pembayaran diverifikasi bersamaan dengan perubahan status order.  
* Penerimaan barang dan proses pembelian terjadi dalam waktu berdekatan.

Sistem harus menjaga konsistensi data dan mencegah overselling, duplikasi transaksi, serta perubahan stok yang tidak valid.

### **8.2 Transaction Rollback**

Jika proses transaksi gagal di tengah jalan, perubahan data yang seharusnya menjadi satu kesatuan harus dibatalkan secara konsisten.

Contoh:

* Order berhasil dibuat tetapi detail item gagal disimpan.  
* Stok berhasil dikurangi tetapi pencatatan order gagal.  
* Pembayaran tercatat tetapi pembaruan status gagal.  
* Pembatalan order berhasil tetapi pengembalian stok gagal.

Sistem harus memiliki mekanisme penanganan kegagalan yang mencegah data berada dalam kondisi tidak konsisten.

## **9\. Security Testing**

Pengujian keamanan dilakukan untuk menemukan celah yang dapat dimanfaatkan untuk mengakses, mengubah, atau merusak data.

Pengujian mencakup:

* Autentikasi dan manajemen session.  
* Otorisasi berdasarkan role dan permission.  
* Proteksi halaman admin.  
* Proteksi REST API.  
* CSRF.  
* SQL Injection.  
* Cross-Site Scripting (XSS).  
* Validasi dan sanitasi input.  
* Validasi upload file.  
* Pembatasan akses terhadap file privat.  
* Pengamanan informasi sensitif.  
* Password hashing.  
* Proteksi terhadap percobaan login berulang.  
* Validasi harga dan jumlah dari sisi server.  
* Pencegahan manipulasi stok melalui request langsung.  
* Pencegahan akses terhadap data milik pelanggan lain.

### **9.1 Role and Permission Testing**

Skenario yang wajib diuji:

* Customer tidak dapat membuka halaman admin.  
* Admin Warehouse tidak dapat melakukan verifikasi pembayaran.  
* Admin Invoice & Payment tidak dapat melakukan operasi pengiriman dan stok yang berada di luar kewenangannya.  
* Admin operasional tidak dapat membuka audit log yang hanya boleh dilihat Owner.  
* Hanya Owner yang dapat mengelola role, permission, dan pengaturan sistem yang dibatasi untuk Owner.  
* Pembatasan hak akses harus diterapkan pada backend, bukan hanya menyembunyikan tombol atau menu di frontend.

## **10\. UI/UX dan Responsive Testing**

Pengujian UI/UX memastikan tampilan dan interaksi dapat digunakan dengan baik pada berbagai ukuran layar.

Prioritas pengujian:

* Mobile-first layout.  
* Header dan bottom navigation.  
* Katalog dan product card.  
* Pencarian dan autocomplete.  
* Detail produk.  
* Keranjang.  
* Checkout.  
* Form alamat.  
* Halaman pembayaran.  
* Riwayat transaksi.  
* Dashboard admin.  
* Tabel dan form administrasi.  
* Modal, dropdown, popover, dan notifikasi.  
* Loading state, skeleton, empty state, dan error state.  
* Pesan validasi form.  
* Konsistensi warna, tipografi, ikon, jarak, dan komponen reusable.

Pengujian harus memastikan tidak ada elemen penting yang terpotong, saling menutupi, atau sulit digunakan pada layar kecil.

## **11\. Browser dan Device Compatibility Testing**

Platform diuji pada browser dan perangkat yang relevan dengan target pengguna.

Cakupan awal:

* Google Chrome Android.  
* Safari iOS.  
* Google Chrome desktop.  
* Microsoft Edge desktop.  
* Browser lain yang memiliki pangsa penggunaan relevan.

Pengujian mencakup:

* Rendering halaman.  
* Navigasi.  
* Form dan validasi.  
* JavaScript.  
* Upload file.  
* Interaksi keranjang dan checkout.  
* Responsivitas.  
* PWA dan instalasi jika didukung browser.

Daftar browser dan perangkat dapat diperbarui berdasarkan data penggunaan setelah platform diluncurkan.

## **12\. Performance Testing**

Pengujian performa dilakukan untuk memastikan website dapat diakses dengan cepat dan tetap stabil.

Hal yang perlu diperhatikan:

* Waktu pemuatan halaman.  
* Ukuran halaman dan aset.  
* Optimasi gambar.  
* Penggunaan CSS dan JavaScript.  
* Efisiensi query database.  
* Penggunaan index.  
* Pagination katalog.  
* Performa pencarian.  
* Cache.  
* Penggunaan resource server.  
* Performa ketika banyak pengguna mengakses secara bersamaan.

Pengujian performa harus memprioritaskan halaman yang paling sering digunakan:

* Homepage.  
* Katalog.  
* Hasil pencarian.  
* Detail produk.  
* Keranjang.  
* Checkout.  
* Dashboard admin.

Target performa dapat ditetapkan dan disesuaikan setelah infrastruktur hosting dan baseline performa tersedia.

## **13\. SEO Testing**

Pengujian SEO memastikan halaman publik dapat dipahami dan diindeks oleh mesin pencari sesuai kebutuhan.

Cakupan pengujian:

* Konten utama tersedia dalam HTML hasil SSR.  
* Setiap halaman memiliki title dan meta description yang sesuai.  
* URL bersih dan konsisten.  
* Canonical URL benar.  
* Sitemap XML tersedia dan valid.  
* Robots.txt sesuai kebijakan pengindeksan.  
* Halaman privat dan halaman yang tidak seharusnya diindeks diberi pembatasan yang tepat.  
* Internal link dapat dirayapi.  
* Gambar memiliki alt text yang relevan.  
* Structured data sesuai isi halaman.  
* Product dan Offer structured data hanya menampilkan informasi yang benar.  
* BreadcrumbList, Organization, dan WebSite structured data digunakan jika relevan.  
* Halaman 404 dan redirect berjalan dengan benar.  
* Tidak ada halaman produk penting yang terhalang untuk dirayapi.

Pengujian dapat menggunakan Google Search Console, Lighthouse, dan Rich Results Test.

SEO tidak menjamin peringkat tertentu di mesin pencari. Pengujian hanya memastikan aspek teknis dan implementasi SEO berjalan sesuai praktik yang direkomendasikan.

## **14\. Accessibility Testing**

Pengujian aksesibilitas memastikan website dapat digunakan oleh sebanyak mungkin pengguna, termasuk pengguna dengan keterbatasan tertentu.

Hal yang perlu diperhatikan:

* Struktur heading yang benar.  
* Label pada input form.  
* Alt text pada gambar informatif.  
* Kontras warna teks dan latar belakang.  
* Navigasi menggunakan keyboard.  
* Focus state yang terlihat.  
* Tombol dan link memiliki nama yang jelas.  
* Pesan error dapat dipahami.  
* Elemen interaktif dapat digunakan dengan teknologi bantu.

Pengujian aksesibilitas dilakukan secara bertahap, dengan mengacu pada pedoman WCAG yang relevan.

## **15\. PWA Testing**

Pengujian PWA mencakup:

* Web app manifest.  
* Ikon aplikasi.  
* Instalasi ke perangkat.  
* Tampilan standalone.  
* Service worker.  
* Cache aset statis.  
* Pembaruan versi aplikasi.  
* Penanganan koneksi terputus.  
* Tampilan halaman ketika offline.

PWA tidak boleh menampilkan seolah-olah transaksi berhasil ketika perangkat sedang offline.

Fitur yang membutuhkan data terbaru atau perubahan data transaksi, seperti checkout, pembayaran, stok, order, dan Preorder, harus membutuhkan koneksi ke server.

Pengujian juga harus memastikan data transaksi tidak tersimpan secara tidak aman atau terkirim berulang akibat pemulihan koneksi.

## **16\. Regression Testing**

Regression testing dilakukan setelah ada perubahan kode, perbaikan bug, penambahan fitur, atau perubahan konfigurasi yang berpotensi memengaruhi fitur lain.

Prioritas regression testing:

* Login dan autentikasi.  
* Katalog dan pencarian.  
* Harga dan diskon.  
* Keranjang.  
* Checkout.  
* Pembayaran.  
* Stok dan stock ledger.  
* Preorder.  
* Pembatalan dan refund.  
* Pengiriman.  
* Hak akses admin.  
* Audit log.

Setiap bug yang telah diperbaiki sebaiknya memiliki skenario pengujian ulang agar masalah yang sama tidak muncul kembali.

Regression test dapat dilakukan secara manual maupun otomatis. Fitur yang kritis dan sering berubah sebaiknya diprioritaskan untuk otomatisasi.

## **17\. User Acceptance Testing (UAT)**

UAT dilakukan sebelum fitur atau modul dinyatakan siap digunakan secara operasional.

Pengujian dilakukan berdasarkan skenario penggunaan nyata, bukan hanya berdasarkan keberhasilan teknis.

Contoh skenario:

* Pelanggan mencari dan membeli buku Ready Stock.  
* Pelanggan mengikuti event Preorder.  
* Admin mencatat pemesanan kepada supplier.  
* Admin menerima barang Preorder.  
* Pelanggan melakukan pembelian setelah barang siap.  
* Admin memverifikasi pembayaran.  
* Admin memproses order dan pengiriman.  
* Admin membatalkan order dan memproses refund.  
* Owner memeriksa laporan dan audit log.

Hasil UAT dicatat sebagai:

* Diterima.  
* Diterima dengan catatan.  
* Perlu perbaikan dan pengujian ulang.

Fitur yang belum memenuhi kebutuhan operasional tidak boleh dinyatakan selesai hanya karena tidak memiliki error teknis.

## **18\. Bug Management**

Setiap bug yang ditemukan harus dicatat dan ditangani secara terstruktur.

Informasi minimum:

* ID bug.  
* Judul dan deskripsi.  
* Modul atau halaman terkait.  
* Langkah untuk mereproduksi.  
* Hasil yang diharapkan.  
* Hasil aktual.  
* Screenshot atau bukti pendukung jika diperlukan.  
* Tingkat keparahan.  
* Status penanganan.  
* Hasil pengujian ulang.

### **18.1 Tingkat Keparahan**

| Level | Keterangan |
| :---- | :---- |
| Critical | Menyebabkan kebocoran data, kerusakan data transaksi, kehilangan dana, atau sistem tidak dapat digunakan secara menyeluruh. |
| High | Mengganggu fitur utama seperti checkout, pembayaran, stok, autentikasi, atau hak akses secara signifikan. |
| Medium | Mengganggu sebagian fungsi, tetapi masih tersedia cara alternatif untuk melanjutkan proses. |
| Low | Masalah minor pada tampilan, teks, atau interaksi yang tidak menghambat fungsi utama. |

### **18.2 Status Bug**

Status penanganan dapat menggunakan:

* Open.  
* In Progress.  
* Fixed.  
* Retest.  
* Closed.  
* Reopened.  
* Deferred.

Bug yang dinyatakan Fixed harus diuji ulang sebelum ditutup.

Bug yang ditunda harus memiliki alasan dan catatan risiko.

## **19\. Test Environment dan Test Data**

Pengujian harus dilakukan pada lingkungan yang terpisah dari produksi.

Lingkungan yang direncanakan:

* Development.  
* Testing/Staging.  
* Production.

Ketentuan:

1. Pengujian fitur baru dilakukan di development.  
2. Pengujian integrasi dan UAT dilakukan di testing/staging.  
3. Production hanya digunakan untuk operasional sebenarnya dan pengujian terbatas yang aman.  
4. Database testing harus terpisah dari database produksi.  
5. Data pengujian tidak boleh tercampur dengan data transaksi pelanggan sebenarnya.  
6. Data pribadi dan informasi pembayaran tidak boleh digunakan sembarangan dalam pengujian.  
7. Integrasi eksternal menggunakan mode pengujian atau data simulasi jika tersedia.  
8. Data pengujian harus dapat disiapkan ulang agar hasil pengujian dapat direproduksi.

Transaksi pembayaran, refund, dan perubahan stok yang bersifat nyata tidak boleh digunakan sebagai percobaan tanpa prosedur yang telah disetujui.

## **20\. Release Readiness**

Sebelum fitur atau versi baru dirilis ke production, dilakukan pemeriksaan kesiapan.

Kriteria minimum:

* Fitur sesuai kebutuhan dan business rules.  
* Tidak ada bug Critical yang belum diselesaikan.  
* Tidak ada bug High yang belum diselesaikan pada alur kritis.  
* Checkout dan pembayaran telah diuji.  
* Konsistensi stok dan order telah diuji.  
* Hak akses dan keamanan telah diuji.  
* Halaman utama dapat diakses pada perangkat yang didukung.  
* Integrasi penting telah diuji.  
* Tidak ada perubahan database yang belum dipersiapkan dengan benar.  
* Backup tersedia dan prosedur pemulihan diketahui.  
* SEO teknis dasar telah diperiksa.  
* Operasional admin telah melalui UAT.  
* Prosedur rollback atau pemulihan jika deployment gagal telah dipersiapkan.

Pengecualian terhadap kriteria rilis harus dicatat beserta alasan, dampak, dan pihak yang menyetujui.

## **21\. Tools dan Automation**

Tools pengujian dipilih berdasarkan kebutuhan, kompatibilitas dengan CodeIgniter 4, kemudahan penggunaan, dan biaya.

Kandidat tools:

| Kebutuhan | Kandidat |
| :---- | :---- |
| Unit testing dan integration testing | PHPUnit |
| Testing framework CodeIgniter 4 | Fasilitas testing bawaan CI4 |
| Browser automation / end-to-end testing | Playwright |
| REST API testing | Postman atau Bruno |
| Performance dan SEO audit | Lighthouse |
| SEO monitoring | Google Search Console |
| Structured data testing | Google Rich Results Test |
| Accessibility testing | axe |
| Database testing | PHPUnit dengan database testing terpisah |

Daftar tersebut merupakan kandidat, bukan kewajiban untuk langsung menggunakan semuanya.

### **21.1 Automation Strategy**

Otomatisasi dilakukan secara bertahap:

1. Memulai dengan pengujian manual untuk memvalidasi kebutuhan dan alur.  
2. Mengotomatisasi fungsi yang sering digunakan dan memiliki risiko tinggi.  
3. Menambahkan automated regression test untuk bug yang pernah terjadi.  
4. Mengotomatisasi alur end-to-end yang stabil.  
5. Menjalankan pengujian otomatis sebelum perubahan penting digabungkan atau dirilis, jika pipeline sudah tersedia.

Prioritas otomatisasi:

* Perhitungan harga dan diskon.  
* Validasi stok.  
* Checkout.  
* Pembayaran.  
* Preorder.  
* Pembatalan dan refund.  
* Permission dan autentikasi.

## **22\. Testing dalam Vibe Coding Workflow**

Karena pengembangan dapat menggunakan AI coding assistant, setiap perubahan kode harus tetap melalui proses verifikasi.

Ketentuan:

1. Setiap fitur baru harus memiliki skenario pengujian.  
2. AI coding assistant harus menjelaskan bagian yang diubah dan pengujian yang relevan.  
3. AI tidak boleh menyatakan pengujian berhasil apabila pengujian belum dijalankan.  
4. Jika pengujian tidak dapat dijalankan, alasan dan keterbatasannya harus disebutkan.  
5. Perubahan pada modul penting harus diikuti regression testing.  
6. Perbaikan bug harus diuji menggunakan skenario yang sebelumnya menghasilkan bug.  
7. Pengujian harus mencakup kondisi berhasil, gagal, batas nilai, dan akses tidak sah.  
8. Perubahan database harus diuji menggunakan migration dan struktur database yang sesuai.  
9. Perubahan pada business rules harus dibandingkan dengan dokumen sumber yang berlaku.  
10. Hasil pengujian harus dilaporkan secara jujur, termasuk error yang masih ditemukan.

AI coding assistant dapat membantu membuat test case, menulis automated test, menganalisis error, dan menyarankan perbaikan. Namun, hasil akhir tetap harus diverifikasi melalui pengujian yang benar-benar dijalankan.

## **23\. Pemeliharaan Dokumen QA**

Dokumen ini dapat diperbarui mengikuti perkembangan proyek, perubahan arsitektur, penambahan modul, dan pengalaman pengujian selama development.

Setiap perubahan penting harus mempertahankan konsistensi dengan dokumen lain, terutama:

* 00 — General Overview.  
* 01 — Database and Relationships.  
* 02 — Security.  
* 03 — UI/UX General.  
* 04 — Business Rules and Workflows.  
* System Architecture.  
* 06 — Integrations and Third-Party Services.

Jika terdapat perubahan business rules, skenario pengujian terkait harus diperbarui agar tidak menguji aturan yang sudah tidak berlaku.

Detail teknis seperti tools, konfigurasi, target performa, dan tingkat otomatisasi dapat ditentukan lebih lanjut ketika implementasi sudah berjalan.

&nbsp;