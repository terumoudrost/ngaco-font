# **Modul Search and Discovery**

**Status:** Draft  
&nbsp;**File:** `docs/modules/03-search-and-discovery.md`

## **1\. Tujuan Modul**

Modul Search and Discovery bertanggung jawab membantu Customer menemukan, mencari, dan menjelajahi buku yang tersedia di Jajan Buku Jogja.

Modul ini menyediakan fitur pencarian, autocomplete, filter, sorting, dan navigasi katalog agar Customer dapat menemukan buku berdasarkan informasi maupun preferensi tertentu.

Modul menggunakan data Product dan SKU dari Catalog and Books sebagai sumber informasi, serta data harga dan ketersediaan dari modul terkait jika diperlukan untuk pencarian dan filter.

## **2\. Ruang Lingkup**

### **2.1. Search**

Menyediakan pencarian buku berdasarkan:

* Judul buku.  
* ISBN.  
* SKU Code.  
* Author.  
* Illustrator.  
* Publisher.  
* Series.  
* Synopsis.  
* Theme.  
* Tags dan keywords.

Pencarian mendukung variasi penulisan dan kesalahan ketik agar Customer tetap dapat menemukan buku yang dimaksud.

### **2.2. Autocomplete**

Menyediakan saran pencarian ketika Customer mengetik pada kolom pencarian.

Saran dapat berupa:

* Judul buku.  
* Nama Author.  
* Nama Series.  
* Kata kunci pencarian.  
* Hasil buku yang relevan.

### **2.3. Search Results**

Menampilkan daftar Product yang sesuai dengan kata kunci pencarian.

Informasi hasil pencarian ditampilkan menggunakan Product Card dari Catalog and Books.

### **2.4. Catalog Browsing and Discovery**

Menyediakan fitur penjelajahan katalog melalui:

* Navigasi Theme.  
* Pengelompokan buku berdasarkan atribut.  
* Filter.  
* Sorting.  
* Pagination.  
* Filter chips sebagai ringkasan filter aktif.

### **2.5. Filtering**

Filter dapat menggunakan atribut Product dan informasi lain yang relevan, seperti:

* Theme.  
* Book Type.  
* Recommended Age / Age Group.  
* Reading Level.  
* Physical Format.  
* Ketersediaan buku.  
* Rentang harga jika diterapkan.

Filter hanya menampilkan pilihan yang relevan dengan data katalog.

### **2.6. Sorting**

Menyediakan pengurutan hasil berdasarkan:

* Terbaru.  
* Harga terendah.  
* Harga tertinggi.

Pengurutan dapat diterapkan pada hasil pencarian maupun halaman penjelajahan katalog yang mendukung sorting.

### **2.7. Search Analytics**

Mencatat aktivitas pencarian untuk membantu evaluasi kualitas pencarian dan memahami kebutuhan Customer.

Informasi yang dapat dicatat:

* Kata kunci pencarian.  
* Waktu pencarian.  
* Jumlah hasil.  
* Pencarian tanpa hasil.  
* Interaksi Customer terhadap hasil pencarian jika diperlukan.

### **2.8. Di Luar Ruang Lingkup**

| Fitur | Modul Pemilik |
| :---- | :---- |
| Pengelolaan Product dan SKU | Catalog and Books |
| Pengelolaan taxonomy dan atribut buku | Catalog and Books |
| Pengelolaan harga dan promosi | Pricing |
| Pengelolaan stok dan ketersediaan | Inventory and Stock |
| Wishlist | Wishlist |
| Keranjang belanja | Cart |
| Proses Preorder | Preorder |
| Transaksi dan checkout | Checkout and Orders |

Search and Discovery hanya menggunakan data dari modul terkait dan tidak menjadi sumber utama data Product, harga, atau stok.

## **3\. Business Rules**

### **3.1. General Search Rules**

1. Pencarian dilakukan terhadap Product yang berstatus Active.  
2. Product Nonactive tidak ditampilkan pada hasil pencarian maupun katalog Customer.  
3. Pencarian harus mencakup judul, ISBN, SKU Code, Author, Illustrator, Publisher, Series, Synopsis, Theme, Tags, dan Keywords.  
4. Pencarian tidak boleh membatasi hasil hanya berdasarkan judul buku.  
5. Sistem harus mendukung pencarian dengan variasi penulisan yang wajar.  
6. Sistem harus mengutamakan hasil yang paling relevan.  
7. Hasil pencarian ditampilkan dalam bentuk Product Card.  
8. Satu Product tidak boleh muncul berulang kali hanya karena memiliki beberapa SKU.  
9. SKU yang berbeda tetap dapat ditampilkan sebagai pilihan di dalam Product Detail.  
10. Pencarian harus mempertimbangkan perubahan data Product dan SKU.

### **3.2. Search Matching**

Sistem mendukung:

* Pencocokan kata secara normal.  
* Pencarian sebagian kata (*partial matching* atau prefix matching).  
* Toleransi kesalahan ketik (*typo tolerance*).  
* Pencarian berdasarkan sinonim.  
* Normalisasi huruf besar dan kecil.  
* Pencarian berdasarkan beberapa kata dalam satu query.

Pencarian harus tetap mempertahankan relevansi. Toleransi kesalahan ketik tidak boleh menghasilkan terlalu banyak hasil yang tidak berhubungan.

### **3.3. Search Relevance**

Hasil pencarian diurutkan berdasarkan relevansi terhadap query Customer.

Prioritas pencocokan mempertimbangkan:

1. Kecocokan judul.  
2. Kecocokan ISBN dan SKU Code.  
3. Kecocokan Author, Illustrator, dan Publisher.  
4. Kecocokan Series.  
5. Kecocokan Theme, Tags, Keywords, dan Synopsis.

Urutan dan bobot relevansi dapat disesuaikan berdasarkan hasil pengujian pencarian.

Kecocokan yang lebih tepat harus diutamakan daripada kecocokan yang hanya mendekati kata kunci.

### **3.4. Autocomplete Rules**

1. Autocomplete menampilkan saran berdasarkan teks yang sedang diketik.  
2. Saran harus relevan dengan query.  
3. Saran dapat berupa nama buku maupun istilah yang dapat membantu pencarian.  
4. Customer dapat memilih salah satu saran untuk menjalankan pencarian.  
5. Customer tetap dapat menekan Enter untuk mencari menggunakan teks yang diketik.  
6. Autocomplete tidak boleh menghalangi Customer menyelesaikan pengetikan.  
7. Saran tidak boleh menampilkan Product Nonactive.

### **3.5. Filter Rules**

1. Filter hanya menggunakan atribut yang tersedia pada Product atau data dari modul terkait.  
2. Customer dapat menggunakan lebih dari satu filter secara bersamaan.  
3. Filter yang dipilih harus diterapkan secara konsisten pada hasil pencarian.  
4. Customer dapat menghapus satu filter atau menghapus seluruh filter.  
5. Filter yang sedang aktif ditampilkan sebagai filter chips.  
6. Jumlah hasil harus diperbarui setelah filter diterapkan.  
7. Sistem dapat menampilkan pilihan filter berdasarkan data yang tersedia.  
8. Nilai atribut yang belum dikelompokkan tidak boleh dianggap sebagai kategori baru di database.

#### **3.5.1. Age Group Filter**

Filter usia menggunakan kelompok:

* 0–3 tahun.  
* 4–6 tahun.  
* 7–9 tahun.  
* 10–12 tahun.  
* 13–15 tahun.  
* 16 tahun ke atas.  
* Belum dikelompokkan.

Age Group merupakan pengelompokan untuk kebutuhan filter, bukan nilai yang disimpan sebagai taxonomy pada Product.

Pencocokan menggunakan `age_min` dan `age_max` sesuai aturan Recommended Age pada Catalog and Books.

#### **3.5.2. Reading Level Filter**

Filter Reading Level menggunakan kode:

* A — Pembaca Dini.  
* B1, B2, B3 — Pembaca Awal.  
* C — Pembaca Semenjana.  
* D — Pembaca Madya.  
* E — Pembaca Mahir.  
* Belum dikelompokkan.

Nama kategori pembaca dapat ditampilkan bersama kode agar Customer lebih mudah memahami pilihan filter.

Reading Level tidak boleh disamakan dengan Recommended Age.

### **3.6. Sorting Rules**

Pilihan sorting:

| Sorting | Aturan |
| :---- | :---- |
| Terbaru | Product dengan tanggal publikasi atau pencatatan terbaru sesuai definisi yang ditetapkan. |
| Harga Terendah | Harga terendah ditampilkan lebih dahulu. |
| Harga Tertinggi | Harga tertinggi ditampilkan lebih dahulu. |

Harga diambil dari Pricing dan tidak disimpan sebagai sumber utama di Search and Discovery.

Jika Product memiliki beberapa SKU dengan harga berbeda, penentuan harga representatif untuk sorting harus mengikuti aturan Pricing.

### **3.7. Pagination Rules**

1. Hasil pencarian menggunakan pagination.  
2. Tidak menggunakan infinite scroll.  
3. Customer dapat berpindah halaman.  
4. Query, filter, dan sorting harus tetap dipertahankan ketika Customer berpindah halaman.  
5. Sistem menampilkan informasi jumlah hasil jika tersedia.  
6. Perubahan query atau filter mengembalikan tampilan ke halaman pertama.

### **3.8. Search Index Rules**

1. MySQL tetap menjadi database utama.  
2. Mesin pencarian digunakan sebagai index pencarian, bukan pengganti database utama.  
3. Perubahan data Product dan SKU harus diteruskan ke search index.  
4. Perubahan harga atau ketersediaan yang digunakan untuk pencarian atau filter juga harus memperbarui data index terkait.  
5. Product Nonactive harus dikeluarkan dari hasil pencarian Customer.  
6. Proses sinkronisasi index harus dapat menangani kegagalan dan pengulangan proses.  
7. Data index harus dapat dibangun ulang dari database utama.

## **4\. User Flow**

### **4.1. Customer — Melakukan Pencarian**

1. Customer membuka halaman website.  
2. Customer mengetik kata kunci pada kolom pencarian.  
3. Sistem menampilkan autocomplete jika tersedia.  
4. Customer memilih saran atau menekan Enter.  
5. Sistem menjalankan pencarian.  
6. Sistem menampilkan Search Results.  
7. Customer dapat membuka Product Detail dari hasil pencarian.

### **4.2. Customer — Menggunakan Autocomplete**

1. Customer mulai mengetik pada kolom pencarian.  
2. Sistem mengambil saran yang relevan.  
3. Sistem menampilkan daftar saran.  
4. Customer memilih salah satu saran.  
5. Sistem menjalankan pencarian atau membuka Product yang dipilih sesuai jenis saran.

### **4.3. Customer — Menjelajahi Katalog**

1. Customer membuka halaman Katalog atau navigasi Theme.  
2. Sistem menampilkan daftar Product.  
3. Customer dapat memilih Theme atau kategori penjelajahan.  
4. Customer dapat menerapkan filter.  
5. Sistem memperbarui hasil.  
6. Customer dapat mengubah sorting.  
7. Customer dapat membuka Product Detail.

### **4.4. Customer — Menggunakan Filter**

1. Customer membuka panel filter.  
2. Customer memilih satu atau beberapa filter.  
3. Customer menerapkan filter.  
4. Sistem memperbarui hasil pencarian atau katalog.  
5. Sistem menampilkan filter aktif sebagai filter chips.  
6. Customer dapat menghapus filter tertentu atau seluruh filter.

### **4.5. Customer — Mengubah Sorting**

1. Customer membuka pilihan sorting.  
2. Customer memilih Terbaru, Harga Terendah, atau Harga Tertinggi.  
3. Sistem mengurutkan hasil.  
4. Query dan filter yang sedang aktif tetap dipertahankan.

### **4.6. Customer — Berpindah Halaman**

1. Customer melihat hasil pencarian atau katalog.  
2. Customer memilih nomor halaman atau navigasi berikutnya.  
3. Sistem menampilkan hasil pada halaman yang dipilih.  
4. Query, filter, dan sorting tetap dipertahankan.

## **5\. UI/UX**

### **5.1. Halaman**

Halaman yang menjadi bagian modul:

1. Search Results.  
2. Catalog Browsing.  
3. Theme Browsing atau Theme Landing.  
4. Autocomplete pada kolom pencarian.  
5. Filter dan Sorting pada halaman katalog maupun hasil pencarian.

Product Card dan Product Detail menggunakan komponen serta halaman yang dikelola oleh Catalog and Books.

### **5.2. Layout**

#### **5.2.1. Search Results**

Menampilkan:

* Kata kunci pencarian.  
* Jumlah hasil jika tersedia.  
* Product Card.  
* Sorting.  
* Filter.  
* Pagination.  
* Informasi jika tidak ada hasil.

#### **5.2.2. Catalog Browsing**

Menampilkan:

* Navigasi atau pilihan Theme.  
* Product Card.  
* Filter.  
* Sorting.  
* Pagination.

#### **5.2.3. Autocomplete**

Autocomplete ditampilkan di bawah kolom pencarian.

Saran ditampilkan secara ringkas dan tidak memenuhi seluruh layar.

#### **5.2.4. Filter Layout**

Desktop:

* Filter menggunakan sidebar.  
* Daftar Product ditampilkan di area utama.  
* Filter dapat dikelompokkan berdasarkan atribut.

Mobile:

* Filter menggunakan drawer atau panel yang dapat dibuka.  
* Customer dapat memilih beberapa filter sebelum menerapkannya.  
* Filter aktif ditampilkan sebagai chips.  
* Panel filter tidak boleh menutupi seluruh konteks navigasi secara permanen.

### **5.3. Komponen**

Komponen utama:

* Search Input.  
* Autocomplete Dropdown.  
* Search Suggestion.  
* Search Result Header.  
* Product Card.  
* Filter Sidebar.  
* Filter Drawer.  
* Filter Group.  
* Filter Checkbox.  
* Filter Chips.  
* Sorting Selector.  
* Pagination.  
* Empty Search State.  
* Loading State.  
* Search Error State.

Komponen Product Card mengikuti spesifikasi Catalog and Books dan Global UI/UX.

### **5.4. Interaksi**

* Customer dapat mengetik kata kunci.  
* Sistem menampilkan autocomplete.  
* Customer dapat memilih saran pencarian.  
* Customer dapat menjalankan pencarian dengan Enter.  
* Customer dapat memilih Theme.  
* Customer dapat menerapkan beberapa filter.  
* Customer dapat menghapus filter melalui chips.  
* Customer dapat mengubah sorting.  
* Customer dapat berpindah halaman.  
* Customer dapat membuka Product Detail dari Product Card.  
* Sistem menampilkan loading state selama pencarian berlangsung.  
* Sistem menampilkan empty state jika tidak ada hasil.

### **5.5. Responsive Behavior**

Desktop:

* Filter menggunakan sidebar.  
* Product Card ditampilkan dalam grid.  
* Sorting ditempatkan di area atas daftar hasil.  
* Pagination ditampilkan setelah daftar hasil.

Mobile:

* Filter menggunakan drawer.  
* Product Card menggunakan grid responsif.  
* Search Input tetap mudah dijangkau.  
* Autocomplete menyesuaikan lebar layar.  
* Filter chips dapat digulir secara horizontal jika diperlukan.  
* Pagination tetap mudah digunakan dengan sentuhan.

## **6\. Backend Logic**

### **6.1. Proses**

Backend bertanggung jawab untuk:

1. Menerima query pencarian.  
2. Melakukan pencarian terhadap search index.  
3. Mengambil saran autocomplete.  
4. Menerapkan filter.  
5. Menerapkan sorting.  
6. Mengelola pagination.  
7. Mengembalikan hasil pencarian beserta informasi yang dibutuhkan frontend.  
8. Mencatat aktivitas pencarian sesuai kebijakan Search Analytics.  
9. Memperbarui search index ketika data sumber berubah.  
10. Menangani sinkronisasi dan pembangunan ulang index.

### **6.2. Validasi**

* Query pencarian harus diproses secara aman.  
* Filter hanya menerima atribut yang diizinkan.  
* Sorting hanya menerima pilihan yang didukung.  
* Nomor halaman dan jumlah item per halaman harus divalidasi.  
* Query kosong tidak boleh menyebabkan proses pencarian yang tidak diperlukan.  
* Hasil pencarian harus mengecualikan Product Nonactive.  
* Data harga dan ketersediaan harus mengikuti sumber modul terkait.

### **6.3. Status dan Transisi**

Search and Discovery tidak memiliki status transaksi atau status bisnis Product sendiri.

Status yang berkaitan dengan proses pencarian:

* Loading.  
* Success.  
* Empty Result.  
* Error.

Status tersebut merupakan kondisi tampilan dan proses pencarian, bukan status yang disimpan sebagai status Product.

### **6.4. Error Handling**

Sistem harus menangani:

* Query tidak menghasilkan hasil.  
* Search index tidak dapat diakses.  
* Search index belum tersinkronisasi.  
* Autocomplete gagal dimuat.  
* Filter tidak valid.  
* Sorting tidak valid.  
* Pagination tidak valid.  
* Koneksi ke search engine gagal.  
* Proses pembaruan index gagal.

Jika search engine tidak dapat digunakan, sistem perlu menyediakan penanganan kegagalan yang sesuai dan tidak menampilkan hasil yang diketahui sudah tidak valid.

## **7\. Database Interaction**

### **7.1. Database Utama**

MySQL merupakan sumber data utama.

Search and Discovery mengambil data dari kelompok tabel yang dikelola modul lain, terutama:

* `products`  
* `skus`  
* `brands`  
* `publishers`  
* `series`  
* Tabel Contributors dan relasinya.  
* Tabel taxonomy.  
* Tabel relasi Product dengan Theme.  
* Tabel relasi Product dengan Languages.  
* Tabel Product Media jika diperlukan untuk hasil pencarian.

Harga dan ketersediaan berasal dari modul Pricing dan Inventory and Stock.

### **7.2. Search Index**

Search index menyimpan representasi data yang diperlukan untuk pencarian dan penemuan buku.

Index bukan sumber data utama dan dapat dibangun ulang dari MySQL.

Data yang dapat dimasukkan ke index meliputi:

* Product ID.  
* Judul dan subtitle.  
* ISBN.  
* SKU Code.  
* Brand.  
* Publisher.  
* Author dan Contributors.  
* Series.  
* Synopsis.  
* Theme.  
* Book Type dan Sub Book Type.  
* Recommended Age.  
* Reading Level.  
* Physical Format.  
* Tags dan Keywords.  
* Status Product.  
* Informasi harga atau ketersediaan jika diperlukan untuk filter dan sorting.

Struktur dokumen index mengikuti kebutuhan mesin pencarian dan tidak harus sama dengan struktur tabel MySQL.

### **7.3. Search Analytics**

Jika Search Analytics diaktifkan, sistem dapat menyimpan:

* Search query.  
* Waktu pencarian.  
* Jumlah hasil.  
* Informasi pencarian tanpa hasil.  
* Informasi interaksi terhadap hasil pencarian jika diperlukan.

Pencatatan tidak boleh menyimpan data pribadi yang tidak diperlukan.

### **7.4. Index Synchronization**

Perubahan pada data berikut perlu memicu pembaruan index:

* Product dibuat atau diubah.  
* Product berubah status.  
* SKU dibuat atau diubah.  
* Brand atau Publisher berubah.  
* Contributors berubah.  
* Series berubah.  
* Theme dan atribut pencarian berubah.  
* Harga berubah jika digunakan untuk sorting atau filter.  
* Ketersediaan berubah jika digunakan untuk filter.

Sinkronisasi harus menggunakan mekanisme yang dapat menangani kegagalan dan percobaan ulang.

## **8\. Authorization**

| Aktor | Hak Akses |
| :---- | :---- |
| Customer | Melakukan pencarian, menggunakan autocomplete, filter, sorting, dan menjelajahi katalog. |
| Admin | Menggunakan fitur pencarian katalog sesuai kebutuhan pengelolaan data. |
| Owner | Mengakses fitur pencarian dan laporan analytics sesuai kewenangannya. |

Ketentuan:

1. Fitur pencarian Customer tersedia tanpa harus login.  
2. Customer tidak dapat mengubah konfigurasi mesin pencarian.  
3. Pengelolaan konfigurasi pencarian dan sinonim hanya dapat dilakukan oleh Admin atau Owner yang memiliki permission terkait.  
4. Akses Search Analytics mengikuti permission yang ditetapkan pada Security and Permissions.  
5. Hak akses harus mengikuti RBAC yang berlaku.

## **9\. API / Server Actions**

Modul menyediakan proses backend untuk:

### **9.1. Search**

* Menjalankan pencarian Product.  
* Mengembalikan hasil pencarian.  
* Mengembalikan jumlah hasil.  
* Mendukung pagination.

### **9.2. Autocomplete**

* Mengambil saran pencarian.  
* Mengambil saran Product.  
* Mengambil saran kata kunci jika tersedia.

### **9.3. Filter and Sorting**

* Mengambil pilihan filter yang tersedia.  
* Menerapkan filter.  
* Menghapus filter.  
* Mengurutkan hasil.  
* Mempertahankan parameter pencarian saat berpindah halaman.

### **9.4. Search Index Management**

* Memasukkan data Product ke index.  
* Memperbarui data Product pada index.  
* Menghapus atau mengecualikan Product Nonactive dari index pencarian Customer.  
* Memproses sinkronisasi ulang.  
* Membangun ulang index.

### **9.5. Search Analytics**

* Mencatat query.  
* Menghitung pencarian tanpa hasil.  
* Menyediakan ringkasan pencarian untuk Admin atau Owner sesuai permission.

Customer storefront tetap menggunakan server-side rendering (SSR) melalui CodeIgniter 4\. REST API atau server actions digunakan sesuai kebutuhan implementasi.

## **10\. Notification**

Search and Discovery tidak memerlukan notifikasi khusus kepada Customer.

Notifikasi internal dapat dipertimbangkan untuk:

* Kegagalan sinkronisasi search index.  
* Kegagalan pembangunan ulang index.  
* Gangguan mesin pencarian yang membutuhkan tindakan Admin.

Notifikasi mengikuti mekanisme Notification Module.

## **11\. Edge Cases**

1. Customer melakukan pencarian dengan query kosong.  
2. Customer melakukan pencarian menggunakan judul yang salah ketik.  
3. Customer mencari ISBN atau SKU Code.  
4. Customer mencari judul dengan beberapa kata.  
5. Customer mencari buku menggunakan sinonim.  
6. Customer mencari Product yang berstatus Nonactive.  
7. Customer menggunakan filter yang tidak menghasilkan data.  
8. Customer menggabungkan beberapa filter yang hasilnya kosong.  
9. Customer mengubah sorting ketika filter aktif.  
10. Customer berpindah halaman setelah mengubah filter.  
11. Product memiliki beberapa SKU.  
12. Product memiliki harga berbeda antar-SKU.  
13. Product tidak memiliki Recommended Age.  
14. Product tidak memiliki Reading Level.  
15. Product belum memiliki Theme.  
16. Harga atau ketersediaan belum tersinkronisasi dengan index.  
17. Search index mengalami keterlambatan pembaruan.  
18. Search engine tidak dapat diakses.  
19. Autocomplete gagal menampilkan saran.  
20. Pencarian menghasilkan terlalu banyak hasil yang tidak relevan akibat typo tolerance.  
21. Product diubah atau dinonaktifkan ketika Customer sedang membuka hasil pencarian.

## **12\. Acceptance Criteria**

Modul dianggap selesai jika:

### **Search**

* Customer dapat mencari buku berdasarkan judul.  
* Customer dapat mencari berdasarkan ISBN dan SKU Code.  
* Customer dapat mencari berdasarkan Author, Illustrator, Publisher, Series, dan Synopsis.  
* Customer dapat mencari menggunakan Theme, Tags, dan Keywords.  
* Sistem mendukung pencarian sebagian kata.  
* Sistem mendukung toleransi kesalahan ketik.  
* Sistem dapat menggunakan sinonim.  
* Hasil pencarian diurutkan berdasarkan relevansi.  
* Product Nonactive tidak muncul pada hasil pencarian Customer.

### **Autocomplete**

* Saran pencarian muncul ketika Customer mengetik.  
* Saran relevan dengan query.  
* Customer dapat memilih saran.  
* Customer dapat menjalankan pencarian tanpa memilih saran.

### **Filter**

* Customer dapat menggunakan beberapa filter sekaligus.  
* Filter aktif ditampilkan sebagai filter chips.  
* Customer dapat menghapus satu filter.  
* Customer dapat menghapus seluruh filter.  
* Hasil diperbarui sesuai filter yang dipilih.  
* Filter Age Group menggunakan rentang usia yang telah ditentukan.  
* Filter Reading Level menggunakan kategori pembaca yang sesuai.

### **Sorting and Pagination**

* Customer dapat mengurutkan hasil berdasarkan Terbaru.  
* Customer dapat mengurutkan berdasarkan Harga Terendah.  
* Customer dapat mengurutkan berdasarkan Harga Tertinggi.  
* Hasil menggunakan pagination.  
* Sistem tidak menggunakan infinite scroll.  
* Query, filter, dan sorting tetap dipertahankan saat berpindah halaman.

### **Search Index**

* MySQL tetap menjadi sumber data utama.  
* Search index dapat diperbarui ketika data sumber berubah.  
* Search index dapat dibangun ulang.  
* Kegagalan sinkronisasi dapat ditangani.  
* Data Product Nonactive tidak ditampilkan pada pencarian Customer.

### **User Experience**

* Pencarian dapat digunakan pada desktop dan mobile.  
* Filter menggunakan sidebar pada desktop.  
* Filter menggunakan drawer pada mobile.  
* Sistem menyediakan loading, empty result, dan error state.  
* Hasil pencarian menggunakan Product Card dari Catalog and Books.

## **13\. Open Questions**

Hal-hal yang masih perlu dipastikan:

1. Apakah Theme menjadi navigasi utama penjelajahan katalog, atau perlu ada halaman kategori lain?  
2. Apakah filter harga akan diterapkan sejak versi awal?  
3. Jika Product memiliki beberapa SKU dengan harga berbeda, apakah sorting harga menggunakan harga SKU terendah, harga SKU yang dipilih, atau aturan lain dari Pricing?  
4. Apakah filter ketersediaan hanya membedakan tersedia dan kosong, atau perlu membedakan Ready Stock dan Preorder?  
5. Apakah pencarian perlu mendukung pencarian berdasarkan nama Contributor selain Author dan Illustrator?  
6. Apakah sinonim dikelola Admin melalui dashboard atau melalui konfigurasi sistem?  
7. Apakah pencarian populer dan pencarian terbaru perlu ditampilkan pada autocomplete?  
8. Apakah Search Analytics perlu menyediakan laporan kata kunci populer dan pencarian tanpa hasil pada versi awal?  
9. Apakah Meilisearch Community self-hosted tetap dipilih sebagai mesin pencarian setelah pengujian kebutuhan dan performa?  
10. Berapa jumlah Product Card per halaman yang paling sesuai untuk desktop dan mobile?  
11. Apakah pencarian wildcard atau pencarian karakter khusus diperlukan selain partial matching dan typo tolerance?

&nbsp;