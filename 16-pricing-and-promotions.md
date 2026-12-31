# **Modul Pricing & Promotions**

**Nama File:** `modules/16-pricing-and-promotions.md`  
&nbsp;**Status Dokumen:** Draft konsolidasi  
&nbsp;**Platform:** Admin Platform dan Customer Platform  
&nbsp;**Fokus:** Pengelolaan harga jual, HPP, harga Marketplace, biaya operasional internal, campaign, promo, harga Preorder, dan quantity discount.

## **1\. Tujuan Modul**

Modul Pricing & Promotions bertujuan mengelola seluruh kebijakan harga dan promosi Jajan Buku Jogja secara terpusat.

Modul ini bertanggung jawab untuk:

1. Mengelola harga referensi dan HPP per SKU.  
2. Mengelola harga jual normal Web.  
3. Menghitung dan mengelola harga jual Marketplace.  
4. Mengelola biaya operasional internal sebagai indikator perhitungan harga.  
5. Mengelola campaign dan promo berdasarkan channel.  
6. Mengelola quantity discount untuk Ready Stock dan Preorder.  
7. Mengelola harga Preorder berdasarkan tahap harga.  
8. Menyediakan preview sebelum perubahan harga diterapkan.  
9. Menyimpan audit perubahan campaign dan promo.  
10. Menyediakan harga yang berlaku untuk digunakan oleh Catalog, Cart, Preorder, dan Checkout.

Pengaturan harga dilakukan melalui Admin Platform, sedangkan Customer Platform hanya menampilkan dan menerapkan harga serta promo yang berlaku.

## **2\. Ruang Lingkup**

### **2.1 Price Management**

* Harga referensi penerbit.  
* HPP rata-rata tertimbang.  
* Harga jual normal Web.  
* Harga jual normal Marketplace.  
* Harga promo per channel.  
* Harga Preorder.

### **2.2 Marketplace Pricing**

* Konfigurasi biaya marketplace.  
* Perhitungan harga berdasarkan biaya marketplace.  
* Harga Marketplace bersama.  
* Recalculation harga setelah perubahan konfigurasi biaya.  
* Preview perubahan harga.

### **2.3 Campaign & Promotions**

* Pembuatan campaign.  
* Penjadwalan campaign.  
* Pemilihan channel.  
* Pemilihan SKU.  
* Pengaturan diskon per SKU.  
* Bulk update.  
* Copy/Duplicate campaign.  
* Validasi konflik campaign.  
* Pembatalan campaign.  
* Audit perubahan campaign.

### **2.4 Quantity Discount**

* Quantity discount Ready Stock.  
* Quantity discount Preorder.  
* Pengaturan tier berdasarkan jumlah unit.  
* Perhitungan diskon setelah diskon campaign.  
* Pemisahan kelompok perhitungan berdasarkan gudang dan event Preorder.

### **2.5 Preorder Pricing**

* Super Early Bird.  
* Early Bird.  
* Reguler.  
* Periode setiap tahap.  
* Penguncian harga berdasarkan waktu reservasi.  
* Integrasi harga dengan Cart dan Checkout.

### **2.6 Integrasi dengan Modul Lain**

* Catalog and Books.  
* Procurement and Sourcing.  
* Inventory and Stock.  
* Cart.  
* Preorder.  
* Checkout and Orders.  
* Security and Permissions.  
* Admin Dashboard.

## **3\. Business Rules**

### **3.1 Prinsip Pengelolaan Harga**

**Status: Disepakati.**

1. Harga dikelola per SKU, bukan hanya per Product Master.  
2. Setiap SKU dapat memiliki harga jual dan referensi biaya yang berbeda.  
3. Harga transaksi disimpan sebagai snapshot pada Order Item.  
4. Perubahan harga setelah Order terbentuk tidak boleh mengubah harga transaksi lama.  
5. Harga normal, harga promo, dan harga Preorder harus dapat dibedakan.  
6. Harga setiap channel dikelola secara terpisah.  
7. Harga Marketplace tidak otomatis mengikuti harga promo Web.  
8. Harga yang digunakan pada Checkout harus sudah melalui validasi aturan harga yang berlaku.

Jenis harga yang dikelola:

* `price_min`: harga jual minimum dari penerbit jika tersedia.  
* `price_max`: HET atau harga jual maksimum dari penerbit jika tersedia.  
* `price_ref`: HPP rata-rata tertimbang per SKU.  
* Harga jual normal Web.  
* Harga jual normal Marketplace.  
* Harga promo per channel.  
* Harga Preorder per tahap.

### **3.2 Harga Referensi dan HPP**

**Status: Disepakati.**

Field harga referensi:

| Field | Makna |
| :---- | :---- |
| `price_min` | Harga jual minimum yang ditetapkan penerbit jika tersedia. |
| `price_max` | HET dari penerbit jika tersedia. |
| `price_ref` | HPP rata-rata tertimbang per SKU. |

Ketentuan:

1. `price_min` dan `price_max` bersifat opsional.  
2. `price_ref` boleh NULL ketika SKU baru dibuat.  
3. `price_ref` harus tersedia sebelum harga jual final ditetapkan.  
4. HPP memperhitungkan biaya perolehan yang relevan.  
5. Biaya perolehan harus memperhitungkan diskon pembelian dan biaya tambahan yang dialokasikan sesuai aturan Procurement.  
6. Stok supplier atau penerbit yang belum diterima secara fisik oleh toko tidak dihitung sebagai stok milik toko.

#### **3.2.1 Perhitungan HPP Rata-rata Tertimbang**

Rumus:

`new_price_ref = ((old_price_ref × old_stock) + (new_procurement_HPP × new_stock)) / (old_stock + new_stock)`

Contoh:

* Stok lama: 10 unit × Rp50.000.  
* Stok masuk: 20 unit × Rp60.000.  
* HPP baru: Rp56.666,67 per unit.

Jika stok lama nol, HPP pengadaan terbaru digunakan sebagai dasar HPP baru.

Ketentuan tambahan:

* HPP pengadaan harus berasal dari biaya perolehan aktual yang relevan.  
* Biaya umum yang tidak termasuk biaya perolehan tidak otomatis dimasukkan ke HPP.  
* Perubahan HPP harus terhubung dengan data pengadaan dan penerimaan barang.  
* HPP digunakan sebagai referensi perhitungan harga jual, bukan sebagai harga transaksi Customer.

### **3.3 Harga Jual Web**

**Status: Disepakati.**

Aturan harga jual normal Web:

1. Harga jual harus lebih tinggi daripada `price_ref`.  
2. Jika `price_min` tersedia, harga jual harus lebih tinggi daripada `price_min`.  
3. Jika `price_max` tersedia, harga jual Web tidak boleh melebihi `price_max`.  
4. Harga jual tidak boleh negatif atau nol.  
5. SKU tanpa HPP tidak dapat ditetapkan sebagai harga jual final.

Harga referensi dan HET penerbit menjadi dasar pemeriksaan harga.

Pengecualian dapat diberikan untuk kondisi tertentu seperti clearance atau pengosongan stok.

Jika harga melanggar batas normal:

* Sistem menampilkan peringatan.  
* Admin dapat melanjutkan apabila memiliki permission yang sesuai.  
* Alasan pengecualian wajib dicatat.  
* Pengecualian dapat ditelusuri melalui aktivitas Admin.

### **3.4 Harga Marketplace**

**Status: Disepakati.**

Harga Marketplace dihitung berdasarkan harga dasar dan biaya masing-masing marketplace.

Rumus:

`marketplace_price = (base_price + fixed_fee) / (1 - total_percentage_cut)`

Contoh konfigurasi awal yang pernah dipertimbangkan:

| Marketplace | Persentase Biaya | Fixed Fee |
| :---- | :---- | :---- |
| Lazada | 16% | Rp1.250 |
| Shopee | 18,5% | Rp1.250 |
| Tokopedia | 18% | Rp6.250 |
| Blibli | 11,5% | Rp0 |

Angka tersebut merupakan konfigurasi awal, bukan tarif permanen.

Ketentuan:

1. Admin dapat mengubah konfigurasi biaya setiap marketplace.  
2. Harga hasil perhitungan dibulatkan ke rupiah terdekat.  
3. Harga Marketplace bersama menggunakan hasil tertinggi dari marketplace yang dikonfigurasi.  
4. Harga Marketplace boleh melebihi `price_max`.  
5. Harga Marketplace tetap harus lebih tinggi daripada `price_ref`.  
6. Jika `price_min` tersedia, harga Marketplace juga harus lebih tinggi daripada `price_min`.  
7. Harga Preorder hanya berlaku di Web dan tidak digunakan untuk Marketplace.  
8. Perubahan konfigurasi biaya Marketplace tidak otomatis mengubah harga SKU.  
9. Recalculation dilakukan secara manual oleh Admin dan harus melalui preview sebelum diterapkan.

Harga Marketplace bersama merupakan harga acuan yang dapat digunakan untuk beberapa marketplace, sedangkan harga khusus marketplace tetap dapat dikelola secara independen.

### **3.5 Biaya Operasional Internal**

**Status: Disepakati.**

Biaya operasional internal dimasukkan manual satu kali secara global melalui pengaturan sistem.

Contoh komponen yang pernah dipertimbangkan:

| Komponen | Nilai Contoh |
| :---- | :---- |
| Gas | Rp3.000 |
| Tape | Rp1.000 |
| Bubble wrap | Rp1.500 |
| Corrugated box | Rp2.000 |
| **Total** | **Rp7.500** |

Sistem tidak menghitung nominal global secara otomatis dari komponen tersebut. Admin memasukkan satu nominal total.

Ketentuan:

1. Berlaku sama untuk seluruh SKU dan channel.  
2. Tidak ada konfigurasi per SKU atau per channel.  
3. Sistem menyimpan nilai terbaru saja, tanpa riwayat perubahan khusus.  
4. Digunakan sebagai indikator estimasi:

`estimated_cost = price_ref + global_operational_cost`

5. Tidak menjadi batas wajib atau pemblokir harga jual.  
6. Tidak otomatis dimasukkan ke HPP.  
7. Untuk Preorder, indikator minimum internal ini tidak diberlakukan.

### **3.6 Campaign dan Promo**

**Status: Disepakati.**

Diskon promo disimpan sebagai program terjadwal, bukan dengan mengubah harga normal SKU.

Struktur konsep:

* Campaign atau price schedule.  
* Campaign items.  
* Channel.  
* Tanggal mulai dan selesai.  
* Nominal diskon per SKU.  
* Status campaign.

Ketentuan:

1. Satu campaign hanya untuk satu channel.  
2. Jika campaign yang sama ingin digunakan pada beberapa channel, Admin menggunakan Copy/Duplicate untuk membuat jadwal terpisah.  
3. Copy/Duplicate menyalin daftar SKU, nominal diskon, dan tanggal.  
4. Campaign hasil salinan dapat diedit secara independen.  
5. Campaign tidak mengubah harga normal SKU.  
6. Transaksi yang sudah Checkout tetap menggunakan snapshot harga pada saat Checkout.

### **3.7 Diskon Nominal**

**Status: Disepakati.**

Database menyimpan nominal diskon (`discount_amount`), bukan persentase.

Admin dapat memasukkan:

* Persentase diskon, lalu sistem menghitung nominalnya.  
* Nominal diskon, lalu sistem menampilkan persentasenya.

Ketentuan:

1. Jika harga normal berubah, nominal diskon tetap.  
2. Harga promo dihitung ulang dari harga normal terbaru.  
3. Satu campaign dapat memiliki banyak SKU dengan nominal diskon berbeda.  
4. Nominal diskon tidak boleh menghasilkan harga akhir negatif.  
5. Sistem menampilkan harga normal, nominal diskon, persentase diskon, dan harga promo.

### **3.8 Konflik Campaign**

**Status: Disepakati.**

1. Satu SKU pada satu channel hanya boleh berada dalam satu program promo pada periode yang sama.  
2. SKU yang sudah terdaftar pada campaign lain dengan periode bertabrakan tidak dapat dipilih untuk campaign baru.  
3. UI harus menjelaskan bahwa SKU sudah digunakan pada campaign lain.  
4. Perubahan tanggal campaign yang menyebabkan konflik harus ditolak.  
5. Tidak ada stacking promo.  
6. Tidak ada pemilihan otomatis diskon tertinggi.  
7. Jika campaign dibatalkan, SKU langsung bebas untuk dimasukkan ke campaign lain.  
8. Campaign aktif dapat diedit selama perubahan tidak menimbulkan konflik.

### **3.9 Alur Pembuatan Campaign**

**Status: Disepakati.**

1. Admin membuat campaign.  
2. Admin menentukan channel.  
3. Admin menentukan periode.  
4. Admin memilih SKU.  
5. Admin menetapkan nominal diskon, satu per satu atau secara bulk.  
6. Sistem memeriksa konflik campaign.  
7. Sistem menampilkan preview harga lama, harga baru, dan selisih.  
8. Admin memeriksa hasil perubahan.  
9. Admin mengonfirmasi penerapan campaign.

Perubahan harga melalui import atau perubahan konfigurasi biaya Marketplace juga harus melalui preview sebelum diterapkan.

### **3.10 Peringatan Harga Promo**

**Status: Disepakati.**

Jika harga promo:

* Di bawah `price_ref`, sistem menampilkan peringatan.  
* Di bawah `price_min` penerbit, sistem menampilkan peringatan.

Admin tetap dapat melanjutkan setelah memahami peringatan, misalnya untuk clearance atau pengosongan stok.

Peringatan tidak boleh dihilangkan hanya karena Admin memasukkan harga secara bulk.

### **3.11 Promo Marketplace**

**Status: Disepakati.**

Diskon Marketplace dikelola secara independen untuk setiap marketplace:

* Shopee.  
* Tokopedia.  
* Blibli.  
* Lazada.

Ketentuan:

1. Diskon Marketplace tidak otomatis mengikuti diskon Web.  
2. Masing-masing marketplace dapat memiliki campaign dan periode sendiri.  
3. Diskon dapat dimasukkan sebagai persentase atau nominal.  
4. Database menyimpan nominal diskon.  
5. Bulk update diperbolehkan.  
6. Konflik SKU pada channel yang sama mengikuti aturan satu campaign aktif per periode.  
7. Harga promo Marketplace tidak mengubah harga promo Web.

### **3.12 Harga Preorder**

**Status: Disepakati.**

Preorder hanya tersedia di Web.

Setiap event Preorder dapat memiliki tiga tahap harga:

1. Super Early Bird.  
2. Early Bird.  
3. Reguler.

Field konsep:

* `super_early_bird_price`  
* `early_bird_price`  
* `preorder_regular_price`

Setiap tahap memiliki harga dan periode masing-masing.

Ketentuan:

1. Harga yang berlaku ditentukan berdasarkan waktu Customer melakukan reservasi Preorder (`reserved_at`), bukan waktu Checkout akhir atau waktu pembayaran DP.  
2. Customer tidak melakukan pembayaran pada tahap reservasi Preorder.  
3. Harga yang diperoleh Customer dikunci pada `preorder_items`.  
4. Harga dan tahap Preorder disimpan sebagai snapshot.  
5. Harga tetap melekat pada masing-masing reservasi meskipun harga event berubah.  
6. Reservasi berbeda untuk SKU yang sama tidak digabung apabila waktu dan harga reservasinya berbeda.  
7. Ketika barang telah diterima secara fisik dan dialokasikan untuk Customer, harga reservasi digunakan saat Customer melanjutkan ke Cart Reguler dan Checkout.  
8. Harga Preorder tidak mengikuti indikator minimum internal dari biaya operasional global.  
9. Harga Preorder tidak digunakan sebagai harga Marketplace.

### **3.13 Quantity Discount**

**Status: Disepakati.**

Quantity discount merupakan program terpisah dari campaign.

Dasar perhitungan adalah jumlah eksemplar, bukan jumlah judul unik atau jumlah SKU unik.

Ketentuan:

#### **A. Ready Stock**

1. Perhitungan dilakukan per gudang.  
2. SKU atau judul berbeda dapat digabung selama berada dalam kelompok perhitungan yang sama.  
3. Setiap gudang dapat memiliki tier quantity discount sendiri.

#### **B. Preorder**

1. Perhitungan dilakukan per event Preorder.  
2. SKU atau judul berbeda dapat digabung selama berada dalam event yang sama.  
3. Setiap event Preorder dapat memiliki tier sendiri atau tidak menggunakan quantity discount.  
4. Preorder Event A dan Event B tidak boleh digabung.

#### **C. Ketentuan Umum**

1. Ready Stock dan Preorder tidak digabung.  
2. Quantity discount dihitung setelah diskon campaign atau diskon periode.  
3. Quantity discount tidak mengubah harga normal SKU.  
4. Tier dihitung berdasarkan total jumlah unit yang memenuhi kelompok perhitungan.  
5. Sistem harus menampilkan dasar perhitungan dan tier yang diterapkan.  
6. Quantity discount tidak boleh diterapkan dua kali pada unit yang sama.

Contoh:

* Harga normal: Rp50.000.  
* Harga promo: Rp45.000.  
* Quantity discount: 5%.  
* Harga setelah kedua diskon: Rp42.750.

### **3.14 Quantity Discount dan Pembatalan**

**Status: Disepakati sebagian; detail operasional mengikuti kebijakan pembatalan.**

Jika pembatalan terjadi karena kegagalan toko atau supplier, quantity discount yang berlaku pada item tersisa tetap dipertahankan sesuai aturan bisnis yang telah disepakati.

Jika pembatalan merupakan permintaan Customer yang disetujui Admin, perhitungan dapat mengikuti aturan pembatalan yang berlaku.

Keputusan operasional harus mempertimbangkan penyebab pembatalan dan persetujuan Customer.

Sistem perlu menyimpan informasi kelompok perhitungan dan diskon yang telah diterapkan agar perubahan jumlah unit tidak mengubah transaksi lama secara sembarangan.

### **3.15 Perubahan Harga dan Audit**

**Status: Disepakati.**

Perubahan harga Web maupun Marketplace harus menampilkan preview sebelum diterapkan.

Jika konfigurasi fee Marketplace berubah:

1. Harga SKU tidak diperbarui otomatis.  
2. Admin menjalankan recalculation secara manual.  
3. Sistem menampilkan harga lama, harga baru, dan delta.  
4. Admin mengonfirmasi sebelum perubahan diterapkan.

#### **Audit Campaign**

Audit campaign bersifat permanen dan mencatat:

* Admin yang melakukan perubahan.  
* Timestamp.  
* Nilai lama dan baru.  
* SKU yang ditambahkan atau dihapus.  
* Perubahan tanggal mulai dan selesai.  
* Pembatalan campaign.  
* Alasan pembatalan.

Alasan wajib diisi saat campaign dibatalkan.

Perubahan harga normal tidak memerlukan audit khusus harga. Cukup menggunakan `updated_at`, dengan ringkasan aktivitas yang tetap dapat tercatat pada User Activity Log.

### **3.16 Kode Unik Pembayaran**

**Status: Disepakati.**

Kode unik pembayaran Rp001–Rp999 tidak digunakan untuk saat ini.

Nilainya diabaikan dan tidak ditampilkan kepada Customer.

Fitur dapat dipertimbangkan kembali jika volume transaksi meningkat.

## **4\. User Flow**

### **4.1 Pengelolaan Harga SKU**

1. Admin membuka menu Pricing & Promotions.  
2. Admin memilih Harga SKU.  
3. Admin mencari SKU.  
4. Sistem menampilkan `price_min`, `price_max`, `price_ref`, dan harga jual yang berlaku.  
5. Admin memasukkan atau memperbarui harga jual.  
6. Sistem memvalidasi aturan harga.  
7. Sistem menampilkan peringatan jika harga berada di luar batas normal.  
8. Admin mengonfirmasi perubahan.  
9. Sistem menyimpan harga baru.  
10. Harga baru digunakan oleh Customer Platform sesuai channel dan waktu berlakunya.

### **4.2 Pengelolaan Harga Marketplace**

1. Admin membuka Harga Marketplace.  
2. Admin memilih marketplace atau harga Marketplace bersama.  
3. Admin melihat konfigurasi biaya.  
4. Admin mengubah konfigurasi biaya atau memilih SKU untuk recalculation.  
5. Sistem menghitung harga baru.  
6. Sistem menampilkan preview harga lama, harga baru, dan delta.  
7. Admin memeriksa hasil.  
8. Admin mengonfirmasi penerapan.  
9. Sistem memperbarui harga SKU yang dipilih.

### **4.3 Pengelolaan Campaign**

1. Admin membuka Campaign & Promo.  
2. Admin membuat campaign.  
3. Admin memilih channel dan periode.  
4. Admin memilih SKU.  
5. Admin memasukkan diskon.  
6. Sistem memeriksa konflik dan validasi harga.  
7. Sistem menampilkan preview.  
8. Admin mengonfirmasi campaign.  
9. Campaign berjalan sesuai jadwal.

### **4.4 Copy/Duplicate Campaign**

1. Admin memilih campaign yang sudah ada.  
2. Admin menekan Copy/Duplicate.  
3. Sistem menyalin channel, periode, SKU, dan nominal diskon.  
4. Admin dapat mengganti channel atau mengedit informasi lain.  
5. Sistem memvalidasi konflik.  
6. Admin mengonfirmasi campaign baru.

### **4.5 Quantity Discount**

1. Admin membuka Quantity Discount.  
2. Admin memilih Ready Stock atau Preorder.  
3. Admin memilih gudang atau event Preorder.  
4. Admin menentukan tier jumlah unit dan diskon.  
5. Sistem memvalidasi urutan dan batas tier.  
6. Admin menyimpan pengaturan.  
7. Sistem menggunakan aturan tersebut pada Cart sesuai kelompok perhitungan.

### **4.6 Harga Preorder**

1. Admin membuka pengaturan event Preorder.  
2. Admin menentukan periode setiap tahap.  
3. Admin memasukkan harga Super Early Bird, Early Bird, dan Reguler.  
4. Sistem memvalidasi periode agar tidak bertabrakan atau ambigu.  
5. Admin menyimpan konfigurasi.  
6. Ketika Customer melakukan reservasi, sistem menentukan tahap berdasarkan waktu reservasi.  
7. Sistem mengunci harga pada Preorder Item.

## **5\. UI/UX**

### **5.1 Halaman**

Menu utama Admin:

**Pricing & Promotions**

Submenu:

1. Harga SKU.  
2. Harga Marketplace.  
3. Pengaturan Biaya Operasional.  
4. Campaign & Promo.  
5. Quantity Discount.  
6. Harga Preorder.  
7. Riwayat Aktivitas Harga & Promo.

Halaman pendukung:

* Detail Harga SKU.  
* Form Harga SKU.  
* Konfigurasi Marketplace.  
* Preview Recalculation.  
* Form Campaign.  
* Detail Campaign.  
* Copy/Duplicate Campaign.  
* Form Quantity Discount.  
* Pengaturan Tahap Harga Preorder.  
* Audit Campaign.

### **5.2 Layout**

**Harga SKU**

Menggunakan tabel yang mendukung pencarian, filter, sorting, dan bulk update.

Kolom yang disarankan:

* SKU.  
* Nama Produk.  
* HPP.  
* Price Min.  
* Price Max.  
* Harga Web.  
* Harga Marketplace.  
* Harga Promo Aktif.  
* Status Validasi.

**Harga Marketplace**

Menampilkan konfigurasi biaya setiap marketplace dan tabel perbandingan harga hasil kalkulasi.

**Campaign & Promo**

Menampilkan daftar campaign dengan:

* Nama campaign.  
* Channel.  
* Periode.  
* Jumlah SKU.  
* Status.  
* Aksi Edit, Duplicate, dan Cancel.

**Quantity Discount**

Menampilkan daftar tier berdasarkan kelompok Ready Stock atau event Preorder.

**Harga Preorder**

Menampilkan event dan tiga tahap harga beserta periode masing-masing.

### **5.3 Komponen**

* Searchable SKU Table.  
* Bulk Edit Table.  
* Price Input.  
* Percentage Input.  
* Discount Amount Input.  
* Marketplace Selector.  
* Channel Selector.  
* Date Range Picker.  
* Campaign Status Badge.  
* Price Preview.  
* Price Delta Indicator.  
* Validation Warning.  
* Quantity Tier Table.  
* Duplicate Campaign Action.  
* Audit History Table.

### **5.4 Interaksi**

* Admin dapat mencari SKU berdasarkan judul, SKU, ISBN, atau GTIN.  
* Admin dapat memperbarui harga satuan atau secara bulk.  
* Sistem menampilkan preview sebelum perubahan harga diterapkan.  
* Admin dapat memasukkan diskon dalam persentase atau nominal.  
* Sistem mengubah nilai persentase menjadi nominal diskon untuk penyimpanan.  
* Admin dapat menyalin campaign.  
* Sistem memberi peringatan jika SKU sudah terdaftar dalam campaign yang bertabrakan.  
* Admin dapat melihat alasan SKU tidak dapat dipilih.  
* Admin dapat membatalkan campaign dengan mengisi alasan.  
* Admin dapat melihat riwayat aktivitas campaign.

### **5.5 Responsive Behavior**

* Halaman Admin dioptimalkan untuk desktop karena banyak pengelolaan tabel dan bulk edit.  
* Tablet tetap mendukung pengelolaan harga dan campaign.  
* Mobile mendukung tindakan dasar seperti melihat harga, memeriksa campaign, dan melakukan perubahan sederhana.  
* Tabel menggunakan horizontal scrolling atau layout alternatif.  
* Form dibuat satu kolom pada layar kecil.  
* Preview perubahan harga harus tetap mudah dibaca pada mobile.

Customer Platform tidak menampilkan halaman pengaturan Pricing & Promotions. Customer hanya melihat harga yang berlaku pada halaman produk dan Cart.

## **6\. Backend Logic**

### **6.1 Proses**

#### **A. Perhitungan HPP**

1. Sistem menerima data penerimaan barang dari Procurement.  
2. Sistem mengambil HPP pengadaan beserta biaya perolehan yang relevan.  
3. Sistem mengambil HPP rata-rata dan jumlah stok lama.  
4. Sistem menghitung HPP rata-rata tertimbang.  
5. Sistem memperbarui `price_ref`.  
6. Sistem menyimpan keterkaitan dengan transaksi pengadaan dan penerimaan.

#### **B. Perhitungan Harga Marketplace**

1. Sistem mengambil harga dasar.  
2. Sistem mengambil konfigurasi biaya marketplace.  
3. Sistem menghitung harga berdasarkan rumus.  
4. Sistem membulatkan hasil ke rupiah terdekat.  
5. Sistem memeriksa batas harga.  
6. Sistem menampilkan preview.  
7. Setelah konfirmasi Admin, sistem memperbarui harga.

#### **C. Perhitungan Harga Promo**

1. Sistem mengambil harga normal SKU.  
2. Sistem mengambil nominal diskon campaign.  
3. Sistem menghitung harga promo.  
4. Sistem memeriksa validitas periode campaign.  
5. Sistem memeriksa konflik campaign.  
6. Sistem menyimpan hasil konfigurasi.  
7. Customer Platform menampilkan harga promo ketika campaign aktif.

#### **D. Perhitungan Quantity Discount**

1. Sistem mengambil item Cart yang memenuhi syarat.  
2. Sistem mengelompokkan item berdasarkan jenis stok.  
3. Ready Stock dikelompokkan berdasarkan gudang.  
4. Preorder dikelompokkan berdasarkan event Preorder.  
5. Sistem menjumlahkan jumlah unit.  
6. Sistem menentukan tier yang berlaku.  
7. Sistem menghitung diskon kuantitas setelah diskon campaign.  
8. Sistem menampilkan hasil perhitungan pada Cart.  
9. Checkout memvalidasi ulang hasil perhitungan sebelum membuat Order.

#### **E. Penentuan Harga Preorder**

1. Sistem menerima permintaan reservasi Customer.  
2. Sistem membaca waktu reservasi dari server.  
3. Sistem menentukan tahap harga yang berlaku.  
4. Sistem menyimpan harga dan tahap sebagai snapshot pada Preorder Item.  
5. Perubahan harga event berikutnya tidak mengubah reservasi lama.

### **6.2 Validasi**

**Harga SKU:**

* Harga jual harus lebih besar dari nol.  
* `price_ref` harus tersedia sebelum harga jual final.  
* Harga Web harus lebih tinggi dari `price_ref`.  
* Jika tersedia, harga Web harus lebih tinggi dari `price_min`.  
* Harga Web tidak boleh melebihi `price_max`.  
* Harga Marketplace harus memenuhi batas minimum.  
* Harga Marketplace boleh melebihi `price_max`.

**Marketplace:**

* Persentase biaya harus valid.  
* Total percentage cut harus lebih kecil dari 100%.  
* Fixed fee tidak boleh negatif.  
* Hasil perhitungan tidak boleh negatif.  
* Perubahan biaya harus melalui preview dan konfirmasi.

**Campaign:**

* Channel wajib dipilih.  
* Periode wajib valid.  
* SKU wajib tersedia.  
* Diskon tidak boleh negatif.  
* Harga promo tidak boleh negatif.  
* SKU tidak boleh memiliki campaign bertabrakan pada channel yang sama.  
* Campaign yang dibatalkan wajib memiliki alasan.

**Quantity Discount:**

* Jumlah unit minimum setiap tier harus valid.  
* Diskon tidak boleh negatif.  
* Tier tidak boleh saling tumpang tindih secara ambigu.  
* Setiap tier harus memiliki batas jumlah yang jelas.  
* Kelompok perhitungan tidak boleh mencampurkan Ready Stock dan Preorder.

**Preorder:**

* Tahap harga harus memiliki periode yang jelas.  
* Periode tahap tidak boleh ambigu.  
* Harga harus valid.  
* Harga yang sudah dikunci pada Preorder Item tidak boleh berubah akibat pembaruan event.

### **6.3 Status dan Transisi**

#### **Campaign Status**

* Draft.  
* Scheduled.  
* Active.  
* Completed.  
* Cancelled.

Transisi status:

* Draft → Scheduled.  
* Draft → Cancelled.  
* Scheduled → Active.  
* Scheduled → Cancelled.  
* Active → Completed.  
* Active → Cancelled.

Campaign hanya dapat aktif dalam periode yang ditetapkan.

#### **Harga SKU**

Harga SKU tidak memerlukan status workflow tersendiri. Harga yang berlaku ditentukan berdasarkan data harga yang tersimpan dan channel terkait.

#### **Quantity Discount**

Pengaturan tier mengikuti periode atau status konfigurasi yang ditetapkan. Perubahan pengaturan tidak boleh mengubah snapshot transaksi yang sudah terbentuk.

### **6.4 Error Handling**

* Jika HPP belum tersedia, sistem menolak penetapan harga jual final.  
* Jika konfigurasi marketplace tidak valid, sistem tidak menjalankan recalculation.  
* Jika terdapat konflik campaign, sistem menolak penyimpanan.  
* Jika preview gagal dihitung, perubahan tidak diterapkan.  
* Jika bulk update gagal sebagian, sistem harus menampilkan SKU yang berhasil dan gagal secara jelas.  
* Jika tahap Preorder tidak dapat ditentukan, sistem tidak boleh mengunci harga secara sembarang.  
* Jika konfigurasi quantity discount tidak valid, sistem tidak menerapkannya pada Cart.  
* Perubahan harga yang gagal tidak boleh meninggalkan data setengah terbarui.

## **7\. Database Interaction**

Seluruh primary key dan foreign key menggunakan `BIGINT UNSIGNED`. Nilai uang menggunakan `DECIMAL(15,2)`.

Nama tabel berikut merupakan usulan struktur database yang perlu dikonsolidasikan dengan dokumen Database and Relationships.

### **7.1 SKU Price References**

Tabel `sku_price_references` menyimpan harga referensi SKU.

| Kolom | Keterangan |
| :---- | :---- |
| sku\_id | PK/FK ke `skus.id`. |
| price\_min | Harga jual minimum penerbit, nullable. |
| price\_max | HET penerbit, nullable. |
| price\_ref | HPP rata-rata tertimbang, nullable. |
| updated\_at | Waktu pembaruan. |

### **7.2 SKU Channel Prices**

Tabel `sku_channel_prices` menyimpan harga normal per channel.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| sku\_id | FK ke `skus.id`. |
| channel | Web atau Marketplace. |
| marketplace\_id | FK atau identitas marketplace jika berlaku. |
| normal\_price | Harga normal. |
| updated\_at | Waktu pembaruan. |

Ketentuan:

* SKU dapat memiliki harga Web dan harga Marketplace.  
* Harga khusus marketplace dapat disimpan secara terpisah.  
* Kombinasi SKU dan channel harus unik sesuai kebutuhan.  
* Harga normal tidak boleh tertukar dengan harga promo.

### **7.3 Marketplace Fee Configurations**

Tabel `marketplace_fee_configurations` menyimpan konfigurasi biaya marketplace.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| marketplace\_name | Nama marketplace. |
| percentage\_fee | Total persentase biaya. |
| fixed\_fee | Biaya tetap. |
| is\_active | Status konfigurasi. |
| updated\_at | Waktu pembaruan. |

Konfigurasi menyimpan nilai terbaru yang digunakan untuk kalkulasi. Perubahan konfigurasi tidak otomatis memperbarui harga SKU.

### **7.4 Global Pricing Settings**

Tabel `global_pricing_settings` menyimpan pengaturan harga global.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| setting\_key | Nama pengaturan. |
| setting\_value | Nilai pengaturan. |
| updated\_by | Admin yang memperbarui. |
| updated\_at | Waktu pembaruan. |

Pengaturan awal mencakup `global_operational_cost`.

Nilai biaya operasional disimpan sebagai satu nominal global.

### **7.5 Campaigns**

Tabel `campaigns` menyimpan informasi campaign.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| campaign\_name | Nama campaign. |
| channel | Channel campaign. |
| marketplace\_id | Identitas marketplace jika berlaku. |
| start\_at | Waktu mulai. |
| end\_at | Waktu selesai. |
| status | Status campaign. |
| created\_by | Admin pembuat. |
| updated\_by | Admin terakhir yang memperbarui. |
| created\_at | Waktu pembuatan. |
| updated\_at | Waktu pembaruan. |
| cancelled\_at | Waktu pembatalan. |
| cancellation\_reason | Alasan pembatalan. |

Satu campaign hanya memiliki satu channel.

### **7.6 Campaign Items**

Tabel `campaign_items` menyimpan SKU dan diskon dalam campaign.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| campaign\_id | FK ke `campaigns.id`. |
| sku\_id | FK ke `skus.id`. |
| discount\_amount | Nominal diskon. |
| created\_at | Waktu pencatatan. |
| updated\_at | Waktu pembaruan. |

Kombinasi campaign dan SKU harus unik.

Validasi konflik periode dilakukan pada backend sebelum penyimpanan.

### **7.7 Campaign Audit Logs**

Tabel `campaign_audit_logs` menyimpan aktivitas campaign secara permanen.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| campaign\_id | FK ke `campaigns.id`. |
| actor\_id | Admin yang melakukan tindakan. |
| action | Jenis tindakan. |
| old\_values | Nilai sebelumnya. |
| new\_values | Nilai baru. |
| reason | Alasan perubahan atau pembatalan. |
| created\_at | Waktu aktivitas. |

Audit log tidak boleh diubah atau dihapus melalui antarmuka Admin biasa.

### **7.8 Quantity Discount Groups**

Tabel `quantity_discount_groups` menyimpan kelompok perhitungan quantity discount.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| group\_type | Ready Stock atau Preorder. |
| warehouse\_id | FK ke gudang jika Ready Stock. |
| preorder\_id | FK ke `preorders.id` jika Preorder. |
| group\_name | Nama kelompok. |
| is\_active | Status kelompok. |
| created\_at | Waktu pencatatan. |
| updated\_at | Waktu pembaruan. |

Ketentuan:

* Ready Stock menggunakan gudang sebagai kelompok perhitungan.  
* Preorder menggunakan event Preorder sebagai kelompok perhitungan.  
* Satu kelompok tidak boleh mencampur Ready Stock dan Preorder.

### **7.9 Quantity Discount Tiers**

Tabel `quantity_discount_tiers` menyimpan tier diskon.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| group\_id | FK ke `quantity_discount_groups.id`. |
| min\_quantity | Jumlah unit minimum. |
| max\_quantity | Jumlah unit maksimum, nullable jika tidak dibatasi. |
| discount\_type | Persentase atau nominal. |
| discount\_value | Nilai diskon. |
| created\_at | Waktu pencatatan. |
| updated\_at | Waktu pembaruan. |

### **7.10 Preorder Price Stages**

Tabel `preorder_price_stages` menyimpan tahap harga setiap event Preorder.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| preorder\_id | FK ke `preorders.id`. |
| stage | Super Early Bird, Early Bird, atau Reguler. |
| start\_at | Waktu mulai. |
| end\_at | Waktu selesai. |
| created\_at | Waktu pencatatan. |
| updated\_at | Waktu pembaruan. |

Harga setiap SKU pada tahap tersebut dapat disimpan melalui tabel item tahap harga.

### **7.11 Preorder Price Stage Items**

Tabel `preorder_price_stage_items` menyimpan harga SKU untuk setiap tahap.

| Kolom | Keterangan |
| :---- | :---- |
| id | Primary key. |
| stage\_id | FK ke `preorder_price_stages.id`. |
| sku\_id | FK ke `skus.id`. |
| price | Harga Preorder. |
| created\_at | Waktu pencatatan. |
| updated\_at | Waktu pembaruan. |

Jika satu event memiliki harga yang sama untuk seluruh SKU, data tetap dapat disimpan per SKU agar fleksibel untuk perubahan berikutnya.

Harga yang benar-benar menjadi hak Customer tetap disimpan sebagai snapshot pada `preorder_items`.

### **7.12 Integrasi dengan Tabel Lain**

Modul ini berinteraksi dengan:

* `skus`  
* `purchase_invoice_items`  
* `purchase_receipt_items`  
* `inventory_stocks`  
* `preorders`  
* `preorder_items`  
* `cart_items`  
* `orders`  
* `order_items`  
* `users`  
* `audit_logs`

Harga transaksi dan diskon yang sudah digunakan harus disimpan pada snapshot Order Item sesuai struktur database Checkout.

Perhitungan HPP harus menggunakan data penerimaan dan biaya perolehan yang relevan, bukan stok supplier yang belum menjadi milik toko.

## **8\. Authorization**

### **8.1 Customer**

Customer tidak memiliki akses ke pengaturan Pricing & Promotions.

Customer hanya dapat:

* Melihat harga normal.  
* Melihat harga promo yang aktif.  
* Melihat harga Preorder yang berlaku.  
* Melihat informasi quantity discount.  
* Menggunakan harga yang berlaku di Cart dan Checkout.

### **8.2 Admin**

Admin dapat mengakses fitur Pricing & Promotions berdasarkan permission RBAC.

Permission yang dapat dipisahkan:

* `pricing.view`  
* `pricing.manage`  
* `pricing.marketplace.manage`  
* `pricing.operational_cost.manage`  
* `campaign.view`  
* `campaign.create`  
* `campaign.update`  
* `campaign.cancel`  
* `quantity_discount.manage`  
* `preorder_pricing.manage`  
* `pricing.audit.view`

### **8.3 Owner**

Owner memiliki akses penuh terhadap seluruh fitur Pricing & Promotions.

Owner juga dapat mengatur permission Admin melalui mekanisme RBAC yang berlaku.

## **9\. API / Server Actions**

Endpoint berikut merupakan usulan REST API `/api/v1`.

### **9.1 SKU Pricing**

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| GET | `/pricing/skus` | Mengambil daftar harga SKU. |
| GET | `/pricing/skus/{id}` | Melihat detail harga SKU. |
| PATCH | `/pricing/skus/{id}` | Memperbarui harga SKU. |
| POST | `/pricing/skus/bulk-preview` | Preview perubahan harga bulk. |
| POST | `/pricing/skus/bulk-update` | Menerapkan perubahan harga bulk. |

### **9.2 Marketplace Pricing**

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| GET | `/pricing/marketplaces` | Mengambil konfigurasi marketplace. |
| PATCH | `/pricing/marketplaces/{id}` | Memperbarui konfigurasi biaya. |
| POST | `/pricing/marketplaces/recalculate-preview` | Preview recalculation. |
| POST | `/pricing/marketplaces/recalculate` | Menerapkan recalculation. |

### **9.3 Campaign**

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| GET | `/pricing/campaigns` | Mengambil daftar campaign. |
| POST | `/pricing/campaigns` | Membuat campaign. |
| GET | `/pricing/campaigns/{id}` | Melihat detail campaign. |
| PATCH | `/pricing/campaigns/{id}` | Memperbarui campaign. |
| POST | `/pricing/campaigns/{id}/duplicate` | Menyalin campaign. |
| POST | `/pricing/campaigns/{id}/cancel` | Membatalkan campaign. |
| POST | `/pricing/campaigns/preview` | Preview harga promo. |

### **9.4 Quantity Discount**

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| GET | `/pricing/quantity-discounts` | Mengambil kelompok dan tier. |
| POST | `/pricing/quantity-discounts` | Membuat konfigurasi. |
| PATCH | `/pricing/quantity-discounts/{id}` | Memperbarui konfigurasi. |

### **9.5 Preorder Pricing**

| Method | Endpoint | Fungsi |
| :---- | :---- | :---- |
| GET | `/pricing/preorders/{id}/stages` | Mengambil tahap harga Preorder. |
| POST | `/pricing/preorders/{id}/stages` | Membuat tahap harga. |
| PATCH | `/pricing/preorder-stages/{id}` | Memperbarui tahap harga. |

Seluruh endpoint Admin harus memeriksa permission sebelum menjalankan perubahan.

## **10\. Notification**

### **10.1 Customer**

Customer dapat menerima notifikasi jika terdapat perubahan informasi promo yang memang relevan dengan transaksi atau aktivitasnya.

Notifikasi promo pemasaran massal belum menjadi kebutuhan awal.

Informasi harga dan promo aktif tetap dapat dilihat langsung pada Customer Platform.

### **10.2 Admin dan Owner**

Notifikasi internal dapat diberikan untuk:

* Campaign yang akan segera dimulai.  
* Campaign yang akan segera berakhir.  
* Campaign yang mengalami konflik ketika diedit.  
* Proses bulk update yang gagal.  
* Perubahan konfigurasi harga Marketplace yang membutuhkan recalculation.

Notifikasi mengikuti mekanisme Notification Module dan permission masing-masing pengguna.

## **11\. Edge Cases**

1. **HPP belum tersedia:** SKU tidak dapat ditetapkan harga jual final.  
2. **Stok lama nol:** HPP menggunakan HPP pengadaan terbaru.  
3. **Biaya marketplace berubah:** Harga SKU tidak berubah otomatis.  
4. **Harga Marketplace bersama berubah:** Admin harus menjalankan recalculation dan menyetujui preview.  
5. **SKU sudah berada dalam campaign lain:** SKU tidak dapat dimasukkan ke campaign baru yang periodenya bertabrakan.  
6. **Tanggal campaign berubah:** Sistem memeriksa ulang konflik sebelum menyimpan.  
7. **Campaign dibatalkan:** SKU langsung bebas dari campaign tersebut.  
8. **Campaign disalin:** Campaign baru tidak terikat dengan perubahan campaign asal.  
9. **Harga normal berubah ketika campaign aktif:** Nominal diskon tetap dan harga promo dihitung ulang.  
10. **Harga promo di bawah HPP:** Sistem memberi peringatan dan meminta konfirmasi sesuai permission.  
11. **Harga promo di bawah price\_min:** Sistem memberi peringatan dan meminta konfirmasi sesuai permission.  
12. **Harga Marketplace di atas price\_max:** Diperbolehkan sesuai aturan harga Marketplace.  
13. **Customer Checkout ketika campaign berakhir:** Harga yang digunakan harus mengikuti validasi dan snapshot pada saat Order dibuat.  
14. **Perubahan harga setelah Order terbentuk:** Harga Order tidak berubah.  
15. **Quantity discount Ready Stock dan Preorder muncul bersamaan:** Sistem menghitung masing-masing secara terpisah.  
16. **SKU berbeda dalam satu event Preorder:** Jumlah unit dapat digabung untuk tier event tersebut.  
17. **SKU sama memiliki reservasi Preorder dengan harga berbeda:** Setiap reservasi tetap mempertahankan harga masing-masing.  
18. **Reservasi Preorder sudah dialokasikan:** Harga yang dikunci tetap digunakan ketika Customer melanjutkan ke Cart.  
19. **Jumlah unit berubah akibat pembatalan:** Sistem mengikuti aturan pembatalan dan mempertahankan ketentuan diskon yang sudah disepakati.  
20. **Bulk update sebagian gagal:** Sistem menampilkan hasil per SKU dan tidak menerapkan perubahan yang tidak lolos validasi.  
21. **Konfigurasi biaya marketplace tidak valid:** Recalculation ditolak.  
22. **Waktu server dan waktu lokal berbeda:** Penentuan periode campaign dan tahap Preorder menggunakan waktu server yang konsisten.

## **12\. Acceptance Criteria**

1. Admin dapat mengelola harga per SKU.  
2. Sistem dapat menyimpan `price_min`, `price_max`, dan `price_ref`.  
3. Sistem dapat menghitung HPP rata-rata tertimbang dari penerimaan barang.  
4. Sistem dapat mengelola harga normal Web.  
5. Sistem dapat menghitung harga Marketplace berdasarkan konfigurasi biaya.  
6. Sistem dapat mengelola harga Marketplace secara independen.  
7. Perubahan konfigurasi biaya Marketplace tidak otomatis mengubah harga SKU.  
8. Recalculation harus menampilkan preview sebelum diterapkan.  
9. Admin dapat mengelola biaya operasional internal melalui satu nominal global.  
10. Sistem dapat membuat campaign terjadwal berdasarkan channel.  
11. Sistem dapat menyimpan nominal diskon per SKU.  
12. Sistem dapat menerima input diskon persentase maupun nominal.  
13. Sistem dapat mencegah konflik campaign pada SKU dan channel yang sama.  
14. Admin dapat menyalin campaign dan mengedit hasil salinannya secara independen.  
15. Campaign dapat dibatalkan dengan alasan wajib.  
16. Sistem menyimpan audit perubahan campaign.  
17. Admin dapat mengelola promo Marketplace secara terpisah.  
18. Sistem dapat mengelola quantity discount berdasarkan kelompok Ready Stock dan Preorder.  
19. Quantity discount Ready Stock dihitung per gudang.  
20. Quantity discount Preorder dihitung per event.  
21. Quantity discount dihitung setelah diskon campaign.  
22. Sistem dapat mengelola tahap harga Preorder.  
23. Harga Preorder dikunci berdasarkan waktu reservasi.  
24. Harga Preorder tetap melekat pada masing-masing `preorder_item`.  
25. Customer Platform menampilkan harga yang berlaku sesuai channel dan periode.  
26. Harga Order Item tetap menggunakan snapshot harga saat transaksi dibuat.  
27. Pengelolaan Pricing & Promotions hanya dapat dilakukan oleh Admin yang memiliki permission atau Owner.  
28. Customer tidak dapat mengakses pengaturan Admin Pricing & Promotions.

## **13\. Open Questions**

1. Apakah perlu menyimpan riwayat HPP setiap kali terjadi penerimaan barang, di luar referensi transaksi Procurement dan Inventory?  
2. Apakah harga Marketplace bersama akan selalu menjadi harga dasar semua marketplace atau hanya menjadi referensi awal untuk harga masing-masing marketplace?  
3. Apakah konfigurasi quantity discount perlu memiliki tanggal mulai dan selesai tersendiri, atau cukup menggunakan status aktif/nonaktif?  
4. Bagaimana detail perhitungan quantity discount ketika item Customer dibatalkan setelah Checkout, khususnya jika pembatalan disebabkan oleh Customer?  
5. Apakah Admin dapat mengatur pengecualian harga di bawah HPP tanpa persetujuan Owner, atau perlu permission khusus?  
6. Bagaimana aturan pembulatan harga dan nominal diskon untuk seluruh channel jika terdapat hasil pecahan?  
7. Apakah perlu menyediakan riwayat konfigurasi fee Marketplace untuk keperluan analisis perubahan biaya di masa mendatang?

Pertanyaan yang belum diputuskan tidak boleh diasumsikan sebagai keputusan final pada implementasi.

&nbsp;