# **Modul Catalog and Books**

**Status:** Draft  
&nbsp;**File:** `docs/modules/02-catalog-and-books.md`

## **1\. Tujuan Modul**

Modul Catalog and Books bertanggung jawab mengelola data buku dan SKU sebagai dasar katalog produk Jajan Buku Jogja.

Modul ini mencakup dua area utama:

1. **Admin:** Mengelola data bibliografi buku, SKU, atribut buku, variasi, paket, dan media.  
2. **Customer:** Menampilkan informasi buku melalui katalog, Product Card, dan halaman Product Detail.

Modul ini menjadi sumber data utama untuk informasi buku yang digunakan oleh modul lain, seperti Search and Discovery, Wishlist, Cart, Pricing, Inventory, dan Preorder.

## **2\. Ruang Lingkup**

### **2.1. Product Master**

Product Master menyimpan informasi bibliografi sebuah judul buku.

Informasi yang dikelola meliputi:

* Judul, subtitle, dan judul asli.  
* Brand.  
* Author dan contributors lainnya.  
* Series dan informasi volume.  
* Synopsis.  
* Bahasa.  
* Tahun terbit.  
* Classification.  
* Book Type dan Sub Book Type.  
* Theme.  
* Recommended Age.  
* Reading Level.  
* Islamic Content.  
* Illustration Style.  
* Interactive Features.  
* Informasi bibliografi lainnya.

Satu Product dapat memiliki beberapa SKU.

### **2.2. SKU Management**

SKU merupakan unit produk yang dapat dijual.

Setiap SKU memiliki identitas dan informasi tersendiri, termasuk:

* SKU Code.  
* Product yang terkait.  
* Variant.  
* Physical Format.  
* Berat dan dimensi fisik.  
* Package Type dan Package Quantity jika berupa paket.  
* Package Contents jika berupa paket.  
* SKU Media jika diperlukan.

Satu Product dapat memiliki beberapa SKU tanpa menduplikasi data bibliografinya.

### **2.3. Publishing Structure**

Struktur penerbitan:

`Publishing Group → Publisher → Brand → Product`

Ketentuan:

* Satu Publishing Group dapat memiliki beberapa Publisher.  
* Satu Publisher berada di bawah satu Publishing Group.  
* Satu Publisher dapat memiliki beberapa Brand.  
* Satu Brand hanya terhubung dengan satu Publisher.  
* Satu Brand dapat digunakan oleh banyak Product.  
* Tidak menggunakan tabel Imprint terpisah. Konsep imprint direpresentasikan melalui Brand.  
* Supplier merupakan entitas berbeda dari Publisher.

### **2.4. Series and Contributors**

Modul mengelola informasi Series dan Contributors.

Contributors dapat memiliki peran yang dapat dikustomisasi, misalnya:

* Author.  
* Illustrator.  
* Translator.  
* Editor.  
* Reviewer.  
* Proofreader.  
* Layout Designer.  
* Murajaah.  
* Peran lain sesuai kebutuhan.

Peran Contributor tidak dibatasi pada daftar peran tetap.

### **2.5. Taxonomy and Book Attributes**

Modul mengelola taxonomy dan atribut buku, termasuk:

* Classification.  
* Theme.  
* Book Type.  
* Sub Book Type.  
* Islamic Content.  
* Illustration Style.  
* Interactive Features.  
* Language.

### **2.6. Product and SKU Media**

Modul mengelola media yang berhubungan dengan Product maupun SKU, seperti:

* Cover.  
* Back Cover.  
* Interior.  
* Product Image.  
* Product Video.  
* Promotional Video.

### **2.7. Customer Catalog Presentation**

Modul menyediakan informasi buku untuk ditampilkan pada:

* Product Card.  
* Product Detail.  
* Pilihan SKU dan Physical Format.  
* Informasi bibliografi.  
* Media buku.  
* Harga dan ketersediaan yang bersumber dari modul terkait.

### **2.8. Di Luar Ruang Lingkup**

Hal-hal berikut dikelola oleh modul lain:

| Fitur | Modul Pemilik |
| :---- | :---- |
| Pencarian, autocomplete, filter, sorting, dan hasil pencarian | Search and Discovery |
| Wishlist | Wishlist |
| Pengelolaan harga dan promosi | Pricing |
| Pengelolaan stok dan ketersediaan aktual | Inventory and Stock |
| Proses Preorder | Preorder |
| Keranjang belanja | Cart |
| Checkout dan transaksi | Checkout and Orders |
| Pengadaan buku dari supplier | Procurement and Sourcing |

Catalog and Books hanya menyediakan data buku dan menampilkan informasi dari modul-modul tersebut.

## **3\. Business Rules**

### **3.1. Product Master dan SKU**

1. Product Master menyimpan informasi bibliografi buku.  
2. SKU merupakan unit produk yang dapat dijual.  
3. Satu Product dapat memiliki satu atau lebih SKU.  
4. Satu Product dapat memiliki beberapa SKU dengan Physical Format atau Variant berbeda.  
5. Data bibliografi disimpan pada Product dan tidak diduplikasi ke setiap SKU.  
6. Informasi fisik yang berbeda antar-SKU disimpan pada masing-masing SKU.  
7. Harga dan stok tidak dikelola langsung oleh Catalog and Books.

### **3.2. Publishing Structure**

1. Product terhubung dengan Brand.  
2. Brand terhubung dengan Publisher.  
3. Publisher dapat terhubung dengan Publishing Group.  
4. Publisher dan Supplier merupakan entitas berbeda.  
5. Imprint tidak dibuat sebagai entitas tersendiri.

### **3.3. Series**

1. Product dapat tergabung dalam Series.  
2. Satu Series dapat memiliki beberapa Product.  
3. Informasi volume menggunakan `volume_number` dan `volume_name`.  
4. Series Number pada SKU Code merepresentasikan nomor volume dalam sebuah Series.

### **3.4. Contributors**

1. Product dapat memiliki beberapa Contributors.  
2. Satu Contributor dapat terhubung dengan beberapa Product.  
3. Satu Contributor dapat memiliki peran berbeda pada Product yang berbeda.  
4. Nama peran Contributor dapat dikustomisasi.  
5. Urutan penampilan Contributors dapat diatur melalui `display_order`.

### **3.5. Classification**

Classification membedakan jenis konten buku menjadi:

* Fiction.  
* Nonfiction.

### **3.6. Theme**

1. Theme menggunakan taxonomy hierarkis dengan relasi parent dan child.  
2. Product memiliki satu Main Theme.  
3. Product dapat memiliki beberapa Additional Themes.  
4. Parent Theme dapat dipilih sebagai klasifikasi apabila sesuai.  
5. Sinonim dan tema yang memiliki makna sama perlu dikelola agar tidak terjadi duplikasi taxonomy.  
6. Struktur taxonomy tidak perlu dibuat terlalu dalam.  
7. Nilai yang belum dikelompokkan tidak disimpan sebagai taxonomy khusus. Sistem dapat menampilkan kelompok virtual "Belum dikelompokkan" untuk data yang belum memiliki nilai.

### **3.7. Book Type dan Sub Book Type**

Book Type menggunakan struktur hierarkis antara kategori utama dan subkategori.

Struktur yang digunakan:

| Book Type | Sub Book Type |
| :---- | :---- |
| Picture Book | Wordless Picture Book |
|  | Concept Book |
|  | Illustrated Book |
|  | Storybook |
| Reference Book | Encyclopedia |
|  | Atlas |
|  | Dictionary / Picture Dictionary |
| Activity Book | — |
| Workbook | — |
| Literary Book | Poetry Book |
|  | Song Book |
|  | Drama / Play Script |

Ketentuan:

1. Product dapat memilih Sub Book Type yang sesuai.  
2. Jika tidak ada Sub Book Type yang sesuai, Product dapat langsung menggunakan Book Type utama.  
3. Activity Book dan Workbook merupakan kategori berbeda.  
4. Coloring Book dan Sticker Book tidak menjadi Book Type tersendiri. Keduanya dapat direpresentasikan melalui atribut atau karakteristik buku yang sesuai.  
5. Struktur Book Type dapat dikembangkan melalui pengelolaan taxonomy.

### **3.8. Recommended Age**

1. Recommended Age merupakan rekomendasi usia dari penerbit.  
2. Data usia menggunakan `age_min` dan `age_max`.  
3. `age_min` menyimpan usia minimum yang direkomendasikan.  
4. `age_max` bersifat opsional.  
5. Age Group merupakan pengelompokan untuk kebutuhan filter Customer, bukan taxonomy yang disimpan pada Product.  
6. Rentang Age Group:  
   1. 0–3 tahun.  
   2. 4–6 tahun.  
   3. 7–9 tahun.  
   4. 10–12 tahun.  
   5. 13–15 tahun.  
   6. 16 tahun ke atas.  
7. Produk yang belum memiliki rekomendasi usia dapat dikelompokkan secara virtual sebagai "Belum dikelompokkan".

### **3.9. Reading Level**

Reading Level menggunakan kode:

A – Pembaca Dini – 0-7 tahun – PAUD, SD awal

B1 – Pembaca Awal 1 – 6-8 tahun – SD Kelas 1-2

B2 – Pembaca Awal 2 – 7-9 tahun – SD Kelas 2-3

B3 – Pembaca Awal 3 – 8-10 tahun – SD Kelas 3-4

C – Pembaca Semenjana – 10-12 tahun – SD Kelas 5-6

D – Pembaca Madya – 13-15 tahun – SMP

E – Pembaca Mahir – 16+ tahun – SMA

&nbsp;

### **3.10. Islamic Content**

1. Islamic Content menggunakan taxonomy hierarkis.  
2. Islamic Content dan Islamic Values digabung menjadi satu taxonomy.  
3. Satu Product dapat memiliki beberapa topik Islamic Content.  
4. Tidak menggunakan taxonomy `islamic_values` terpisah.  
5. Topik dapat mencakup Rukun Iman, Rukun Islam, Al-Qur'an dan Hadis, Ibadah dan Fiqih, Akhlak dan Adab, Sejarah dan Peradaban Islam, serta Hari dan Peristiwa Islam.

### **3.11. Illustration Style**

Pilihan Illustration Style:

* `neckless` — Tanpa leher.  
* `faceless` — Tanpa wajah.  
* `full_face` — Wajah lengkap.

### **3.12. Interactive Features**

Interactive Features dapat mencakup:

* Accordion / Concertina.  
* Bath Book.  
* Crinkle.  
* Die-cut / Window.  
* Lift-the-flap.  
* Light & Reveal.  
* Magnetic.  
* Sound & Music.  
* Pop-up.  
* Pull-tab / Pull-out.  
* Puzzle.  
* Sticker.  
* Search & Find.  
* Touch-and-feel.  
* Teether.  
* Tracing.  
* Wipe-and-clean.  
* Wheel / Spinner.

Satu Product dapat memiliki beberapa Interactive Features.

### **3.13. Language**

1. Product dapat memiliki lebih dari satu bahasa.  
2. Bahasa menggunakan kode yang konsisten.  
3. Bahasa awal yang digunakan meliputi `id`, `en`, dan `ar`.  
4. Daftar bahasa dapat dikembangkan sesuai kebutuhan.

### **3.14. SKU Variant dan Physical Format**

1. Variant merepresentasikan variasi SKU yang relevan.  
2. Physical Format merupakan atribut tersendiri.  
3. SKU dengan Physical Format berbeda tetap dapat menggunakan Product Master yang sama.  
4. Perbedaan Physical Format tidak menyebabkan duplikasi data bibliografi.  
5. Data fisik seperti berat dan dimensi disimpan pada SKU.

Physical Format Code:

| Physical Format | Code |
| :---- | :---- |
| Board Book | `BB` |
| Soft Book | `SB` |
| Paperback / Softcover | `PB` |
| Hardback / Hardcover | `HB` |

### **3.15. Package dan Package Contents**

Package merupakan SKU yang terdiri dari beberapa komponen atau unit.

Package Type:

| Package Type | Code |
| :---- | :---- |
| `box` | `BOX` |
| `bdl` | `BDL` |
| `set` | `SET` |

Ketentuan:

1. Package merupakan SKU tersendiri.  
2. Package Quantity menunjukkan jumlah isi paket, bukan nomor urut paket.  
3. Package Contents mencatat SKU yang menjadi komponen paket.  
4. Komposisi paket tidak boleh diubah setelah SKU dibuat.  
5. Jika komposisi komponen berbeda, harus dibuat SKU baru.  
6. Bundle di dalam bundle tidak diperbolehkan.  
7. Komponen paket harus berasal dari satu gudang yang sama.  
8. Inventory Mode dapat berupa:  
   1. `preassembled`: paket telah dirakit sebagai satu unit fisik.  
   2. `component_based`: stok paket dihitung berdasarkan ketersediaan komponen.  
9. Perhitungan stok paket dikelola oleh Inventory and Stock.

### **3.16. SKU Code Generation**

#### **3.16.1. Prinsip Umum**

SKU Code merupakan kode unik untuk mengidentifikasi setiap SKU.

Sistem menyediakan generator yang menghasilkan kode usulan (*suggested SKU code*). Kode tidak langsung disimpan atau ditetapkan secara otomatis.

Admin dapat mengubah kode usulan dan harus menyetujui kode akhir sebelum disimpan.

#### **3.16.2. Struktur SKU Code**

Susunan segmen mengikuti pola:

`BRAND_CODE-SERIES_CODE-SERIES_NUMBER-TITLE_CODE-VARIANT_CODE-VOLUME-PACKAGE_TYPE-PACKAGE_QUANTITY-PHYSICAL_FORMAT_CODE`

Tidak semua segmen wajib digunakan. Segmen yang tidak relevan atau tidak memiliki nilai akan dihilangkan.

| Segmen | Keterangan |
| :---- | :---- |
| `BRAND_CODE` | Kode Brand. |
| `SERIES_CODE` | Kode Series jika ada. |
| `SERIES_NUMBER` | Nomor volume dalam Series, menggunakan format `SERI{nomor}`. |
| `TITLE_CODE` | Kode singkat dari judul Product. |
| `VARIANT_CODE` | Kode pembeda Variant jika diperlukan. |
| `VOLUME` | Informasi volume jika relevan dan berbeda dari Series Number. |
| `PACKAGE_TYPE` | Jenis paket: `BOX`, `BDL`, atau `SET`. |
| `PACKAGE_QUANTITY` | Jumlah isi paket. |
| `PHYSICAL_FORMAT_CODE` | Kode Physical Format yang ditempatkan paling belakang. |

Contoh ilustrasi:

* `TSM-SAPE-SERI1-AMNM-PB`  
* `TSM-SAPE-SERI1-AMNM-BB`  
* `TSM-AMNM-PB`

#### **3.16.3. Algoritma Pembentukan Kode Singkat**

Kode singkat untuk Brand, Series, Title, Variant, dan Author dibentuk berdasarkan algoritma:

1. Mengambil huruf pertama dari setiap kata.  
2. Jika hasilnya lebih dari lima karakter, kata penghubung (*connector words*) dihilangkan terlebih dahulu.  
3. Jika hasilnya masih lebih dari lima karakter, kode dibatasi menjadi maksimal lima karakter.  
4. Jika hasilnya kurang dari empat karakter, kode diperpanjang menggunakan huruf dari kata terakhir.  
5. Kode yang sudah unik dan memiliki kurang dari empat karakter dapat dipertahankan.  
6. Jika terjadi benturan kode, sistem mencoba memperpanjang kode menggunakan huruf berikutnya dari kata terakhir hingga maksimal lima karakter.  
7. Jika benturan tetap tidak dapat diselesaikan, data ditandai untuk pemeriksaan manual.

Sistem juga dapat menggunakan daftar kode khusus (*code override*) untuk nama atau judul tertentu yang membutuhkan kode tetap.

#### **3.16.4. Pembentukan Title Code**

1. Title Code selalu dibentuk berdasarkan judul Product.  
2. Title Code tidak dibentuk dari Variant atau Physical Format.  
3. Satu Product dengan beberapa SKU tetap menggunakan Title Code yang sama.

#### **3.16.5. Penanganan Duplikasi SKU**

Jika kode dasar menghasilkan duplikasi, sistem mencoba menambahkan pembeda secara berurutan:

1. Variant Code.  
2. Author Code.  
3. Language Code.

Pembeda hanya ditambahkan jika diperlukan.

Physical Format tetap menjadi segmen tersendiri dan tidak menggantikan Variant Code.

Jika benturan tetap tidak dapat diselesaikan, sistem tidak memaksakan penyimpanan dan menandai kode untuk pemeriksaan manual.

#### **3.16.6. Package Code**

Pemetaan Package Type:

| Package Type | Code |
| :---- | :---- |
| `box` | `BOX` |
| `bdl` | `BDL` |
| `set` | `SET` |

Package Quantity menunjukkan jumlah komponen atau unit dalam paket, bukan nomor urut paket.

#### **3.16.7. Proses Persetujuan dan Penyimpanan**

1. Admin meminta sistem membentuk usulan SKU Code.  
2. Sistem membentuk kode berdasarkan data SKU.  
3. Sistem memeriksa kemungkinan duplikasi.  
4. Sistem menampilkan kode usulan.  
5. Admin dapat menerima atau mengubah kode usulan.  
6. Sistem memvalidasi kembali format dan keunikan kode akhir.  
7. Admin menyetujui dan menyimpan SKU Code.  
8. Sistem hanya menyimpan kode jika valid dan belum digunakan oleh SKU lain.

SKU Code yang sudah tersimpan tidak boleh ditimpa secara otomatis oleh proses generator berikutnya.

#### **3.16.8. Integritas SKU Code**

* SKU Code harus unik.  
* SKU Code harus mengikuti format yang berlaku.  
* Sistem tidak boleh menimpa SKU Code yang sudah terdaftar.  
* Sistem harus memeriksa kembali keunikan kode ketika Admin menyimpan kode akhir.  
* Pembentukan kode tidak boleh mengubah data bibliografi Product secara otomatis.  
* Perubahan data sumber tidak boleh secara otomatis mengubah SKU Code yang sudah tersimpan.

Algoritma generator mengacu pada prototipe Python yang telah dibuat menggunakan Google Colab. Implementasi pada CodeIgniter 4 menyesuaikan nama kolom dan relasi dengan struktur database terbaru tanpa menghilangkan prinsip algoritma yang telah disepakati.

Kode Brand dan kode referensi lainnya sebaiknya diambil dari master data atau konfigurasi database, bukan menggunakan nilai tetap (*hardcoded*) di dalam generator.

### **3.17. Product Media dan SKU Media**

1. Media dapat terhubung dengan Product atau SKU.  
2. Product Media digunakan untuk media umum yang berlaku bagi seluruh SKU dalam Product.  
3. SKU Media digunakan untuk media yang khusus menggambarkan SKU atau variasi tertentu.  
4. Jika SKU tidak memiliki media khusus, tampilan dapat menggunakan Product Media sebagai fallback.  
5. Setiap media memiliki informasi tipe, lokasi file, urutan, dan penanda media utama jika diperlukan.  
6. File asli tidak disimpan pada hosting aplikasi.  
7. Hosting hanya menyimpan file hasil optimasi.  
8. File hasil optimasi yang digunakan secara publik juga perlu memiliki backup.

Jenis media:

* Cover.  
* Interior.  
* Back Cover.  
* Product Video.  
* Promotional Video.

Format yang digunakan:

| Format | Penggunaan |
| :---- | :---- |
| WebP | Format gambar default. |
| AVIF | Alternatif jika didukung. |
| JPEG | Gambar tanpa transparansi. |
| PNG | Gambar dengan transparansi. |
| SVG | Logo resmi dan aset vektor yang sesuai. |
| PDF | Katalog atau dokumen pendukung. |

Proses upload perlu mencakup validasi format dan ukuran file, pemeriksaan keamanan, resize, kompresi, serta pembuatan file hasil optimasi. Perlu dipertimbangkan juga penggunaan gambar yang lebih rendah resolusinys di layar yg kecil.

### **3.18. Product Dimensions and Weight**

Informasi fisik SKU dapat mencakup:

* `book_height_cm`.  
* `book_width_cm`.  
* `book_thickness_cm`.  
* `weight_gram`.

Ketentuan:

1. Dimensi buku menggunakan posisi buku berdiri.  
2. Berat buku dicatat sebelum dikemas untuk pengiriman.  
3. Dimensi paket pengiriman merupakan informasi berbeda dari dimensi fisik buku.  
4. Data berat dan dimensi dapat belum tersedia ketika Product atau SKU pertama kali dibuat.  
5. Jika data yang dibutuhkan untuk perhitungan pengiriman belum tersedia, Checkout harus memberikan peringatan atau membatasi pilihan pengiriman sesuai aturan Shipping and Delivery.

### **3.19. Product Status**

Product hanya memiliki dua status:

| Status | Makna | Tampilan Customer |
| :---- | :---- | :---- |
| Active | Produk aktif dan dapat ditampilkan pada katalog. | Tayang |
| Nonactive | Produk sudah diskontinu produksinya dan stoknya kosong. | Tidak tayang |

Ketentuan:

1. Product baru dapat ditampilkan kepada Customer jika berstatus Active.  
2. Product Nonactive tidak ditampilkan pada katalog Customer.  
3. Product Nonactive digunakan untuk buku yang sudah diskontinu produksinya dan stoknya kosong.  
4. Status Product berbeda dari ketersediaan stok.  
5. Product Active dapat memiliki ketersediaan stok kosong.  
6. Ketersediaan stok berasal dari Inventory and Stock, bukan dari status Product.  
7. Tidak menggunakan status Archive.

### **3.20. Data Deletion and Integrity**

1. Product atau SKU yang sudah memiliki relasi atau riwayat transaksi tidak boleh dihapus secara fisik.  
2. Penghapusan data harus mempertimbangkan relasi dan riwayat transaksi.  
3. Riwayat transaksi dan audit tidak boleh ikut terhapus akibat penghapusan data katalog.  
4. Penghapusan fisik hanya diperbolehkan jika data belum memiliki relasi atau riwayat yang perlu dipertahankan.  
5. Tidak menggunakan cascade delete untuk data transaksi dan audit.

## **4\. User Flow**

### **4.1. Admin — Mengelola Product**

1. Admin membuka halaman Book List.  
2. Sistem menampilkan daftar Product.  
3. Admin memilih tambah Product atau mengedit Product yang sudah ada.  
4. Admin mengisi informasi bibliografi.  
5. Admin memilih Brand, Contributors, Series, dan atribut buku.  
6. Admin menyimpan Product.  
7. Sistem memvalidasi data.  
8. Product tersimpan dan dapat dilanjutkan dengan pengelolaan SKU.

### **4.2. Admin — Mengelola SKU**

1. Admin membuka Product yang akan dikelola.  
2. Admin menambahkan SKU.  
3. Admin mengisi Variant, Physical Format, serta informasi fisik.  
4. Jika SKU merupakan paket, Admin menentukan Package Type, Package Quantity, dan Package Contents.  
5. Sistem membentuk usulan SKU Code.  
6. Admin memeriksa dan dapat mengubah kode usulan.  
7. Sistem memvalidasi kode.  
8. Admin menyetujui dan menyimpan SKU.  
9. Sistem menyimpan SKU beserta relasinya.

### **4.3. Admin — Mengelola Media**

1. Admin membuka Product atau SKU.  
2. Admin memilih media yang akan diunggah.  
3. Sistem memvalidasi file.  
4. Sistem memproses dan mengoptimalkan media.  
5. Sistem menyimpan metadata media dan lokasi file hasil optimasi.  
6. Media ditampilkan pada Product atau SKU yang sesuai.

### **4.4. Customer — Melihat Katalog**

1. Customer membuka halaman katalog atau hasil navigasi dari Search and Discovery.  
2. Sistem menampilkan Product Card.  
3. Customer memilih Product.  
4. Sistem membuka Product Detail.  
5. Customer melihat informasi buku, media, pilihan SKU, harga, dan ketersediaan.  
6. Customer dapat melanjutkan ke Wishlist atau Cart melalui modul terkait.

### **4.5. Customer — Melihat Product Detail**

1. Customer membuka Product Detail.  
2. Sistem menampilkan informasi bibliografi dan media.  
3. Sistem menampilkan pilihan SKU yang tersedia untuk Product tersebut.  
4. Customer memilih SKU.  
5. Sistem menampilkan informasi harga dan ketersediaan berdasarkan data dari modul Pricing dan Inventory.  
6. Customer dapat melanjutkan ke Cart atau Preorder sesuai ketentuan modul terkait.

## **5\. UI/UX**

### **5.1. Halaman**

#### **Admin**

Halaman utama modul:

* Book List.  
* Add Product.  
* Edit Product.  
* Product Detail / Management.  
* SKU Management.  
* Product Media Management.  
* SKU Media Management.

Pengelolaan SKU dan media dapat menjadi bagian dari halaman Product Detail atau Edit Product. Tidak harus dibuat sebagai halaman terpisah jika lebih sederhana dan mudah digunakan.

#### **Customer**

Halaman yang disediakan:

* Catalog Product Card.  
* Product Detail.

Pencarian, filter, sorting, dan navigasi penemuan buku dikelola oleh Search and Discovery.

### **5.2. Layout**

#### **Admin — Book List**

Menggunakan tabel atau daftar buku yang memudahkan Admin mengelola katalog.

Informasi yang dapat ditampilkan:

* Cover.  
* Judul.  
* Brand.  
* Series.  
* Jumlah SKU.  
* Status Product.  
* Aksi.

Admin dapat menambahkan Product, membuka detail, mengedit, dan mengubah status.

#### **Admin — Product Form**

Formulir dikelompokkan berdasarkan informasi:

* Basic Information.  
* Publishing Information.  
* Contributors.  
* Series.  
* Book Attributes.  
* Recommended Age and Reading Level.  
* Islamic Content.  
* Media.

#### **Admin — SKU Management**

Pengelolaan SKU berada di dalam konteks Product.

Informasi SKU meliputi:

* SKU Code.  
* Variant.  
* Physical Format.  
* Berat dan dimensi.  
* Package Type.  
* Package Quantity.  
* Package Contents.  
* SKU Media.

#### **Customer — Product Card**

Menampilkan informasi ringkas:

* Cover buku.  
* Judul.  
* Informasi pendukung yang relevan.  
* Harga dari Pricing.  
* Ketersediaan dari Inventory.  
* Aksi Wishlist dan Cart sesuai modul masing-masing.

#### **Customer — Product Detail**

Menampilkan:

* Galeri media.  
* Judul dan subtitle.  
* Brand.  
* Contributors.  
* Series dan volume.  
* Synopsis.  
* Atribut buku.  
* Pilihan SKU atau Physical Format.  
* Harga.  
* Ketersediaan.  
* Aksi pembelian sesuai status dan ketentuan modul terkait.

### **5.3. Komponen**

Komponen yang digunakan antara lain:

* Book List Table.  
* Product Form.  
* SKU Form.  
* SKU Code Generator Preview.  
* SKU Selector.  
* Product Card.  
* Product Media Gallery.  
* SKU Media Gallery.  
* Taxonomy Selector.  
* Contributor Selector.  
* Series Selector.  
* Status Indicator.  
* Confirmation Dialog.

Komponen yang dapat digunakan ulang mengikuti ketentuan Global UI/UX.

### **5.4. Interaksi**

* Admin dapat menambah dan mengedit Product.  
* Admin dapat menambah SKU pada Product.  
* Admin dapat meminta usulan SKU Code.  
* Admin dapat mengubah kode usulan sebelum menyimpan.  
* Sistem memvalidasi SKU Code sebelum penyimpanan.  
* Admin harus menyetujui SKU Code sebelum disimpan.  
* Admin tidak dapat mengubah komposisi paket setelah SKU dibuat.  
* Admin dapat mengunggah dan mengatur urutan media.  
* Customer dapat membuka Product Detail dari Product Card.  
* Customer dapat memilih SKU yang tersedia untuk Product tersebut.

### **5.5. Responsive Behavior**

#### **Admin**

* Antarmuka harus tetap dapat digunakan pada desktop, tablet, dan mobile.  
* Book List menggunakan tabel responsif atau daftar yang sesuai dengan ukuran layar.  
* Formulir dibagi menjadi kelompok informasi agar tidak terlalu panjang.  
* Pengelolaan SKU dan media harus tetap mudah digunakan pada layar kecil.

#### **Customer**

* Mobile-first.  
* Product Card menggunakan grid responsif.  
* Product Detail menyesuaikan layout dengan ukuran layar.  
* Galeri media dan pilihan SKU harus mudah digunakan pada perangkat mobile.

## **6\. Backend Logic**

### **6.1. Proses**

Backend bertanggung jawab untuk:

1. Membuat dan mengelola Product Master.  
2. Mengelola relasi Product dengan Brand, Series, Contributors, dan taxonomy.  
3. Membuat dan mengelola SKU.  
4. Membentuk usulan SKU Code.  
5. Memvalidasi dan menyimpan SKU Code setelah persetujuan Admin.  
6. Mengelola Package Contents.  
7. Mengelola Product Media dan SKU Media.  
8. Memproses dan mengoptimalkan file media.  
9. Menyediakan data katalog dan Product Detail untuk Customer.  
10. Mengambil informasi harga dan ketersediaan dari modul terkait.

### **6.2. Validasi**

Validasi Product:

* Judul Product harus tersedia sesuai ketentuan.  
* Brand harus merujuk pada data Brand yang valid.  
* Relasi Series dan Contributors harus valid.  
* Taxonomy harus sesuai struktur yang berlaku.  
* Nilai atribut harus sesuai tipe dan pilihan yang diizinkan.

Validasi SKU:

* SKU harus terhubung dengan Product.  
* SKU Code harus unik.  
* Physical Format dan Variant harus sesuai data yang berlaku.  
* Data fisik harus menggunakan satuan yang konsisten.  
* Package Contents harus sesuai aturan paket.  
* Komposisi paket tidak boleh berubah setelah SKU dibuat.

Validasi media:

* Format file harus diizinkan.  
* Ukuran file tidak boleh melebihi batas.  
* File harus melalui pemeriksaan keamanan.  
* Proses optimasi harus berhasil sebelum media dipublikasikan.

### **6.3. Status dan Transisi**

Product memiliki status:

* Active.  
* Nonactive.

Perubahan status dilakukan oleh Admin dengan validasi sesuai business rules.

Status ketersediaan stok tidak disimpan atau ditentukan oleh Catalog and Books. Informasi tersebut berasal dari Inventory and Stock.

Status transaksi dan Preorder juga tidak dikelola oleh modul ini.

### **6.4. Error Handling**

Sistem harus menangani:

* Product tidak ditemukan.  
* SKU tidak ditemukan.  
* SKU Code duplikat.  
* SKU Code tidak valid.  
* Relasi Brand, Series, atau Contributor tidak valid.  
* Package Contents tidak valid.  
* Komposisi paket telah dikunci.  
* Upload media gagal.  
* Format media tidak didukung.  
* Proses optimasi media gagal.  
* Data dari modul Pricing atau Inventory tidak tersedia.

Pesan kesalahan harus menjelaskan masalah dan tindakan yang dapat dilakukan Admin atau Customer.

## **7\. Database Interaction**

Modul menggunakan atau berinteraksi dengan kelompok tabel berikut. Nama tabel final mengikuti dokumen `01-database-and-relationships.md`.

### **7.1. Product and SKU**

* `products`  
* `skus`

### **7.2. Publishing Structure**

* `publishing_groups`  
* `publishers`  
* `brands`

### **7.3. Series**

* `series`  
* `product_series`

### **7.4. Contributors**

* `contributors`  
* Tabel relasi Product dan Contributors.  
* Tabel referensi Contributor Roles jika digunakan.

### **7.5. Taxonomy and Attributes**

* Tabel taxonomy.  
* Tabel relasi Product dan Theme.  
* Tabel relasi Product dan Islamic Content.  
* Tabel referensi Book Type dan atribut buku sesuai struktur taxonomy.  
* Tabel relasi Product dan Languages.

### **7.6. SKU Package and Components**

* Tabel Package Contents atau relasi SKU Components.  
* Tabel referensi Package Type jika digunakan.

Komposisi paket harus dipertahankan setelah SKU dibuat.

### **7.7. Media**

* Tabel Product Media.  
* Tabel SKU Media.

Database menyimpan metadata media dan lokasi file hasil optimasi. File fisik dikelola pada storage.

### **7.8. Database Rules**

1. Primary Key dan Foreign Key menggunakan `BIGINT UNSIGNED` secara konsisten.  
2. Nama tabel dan kolom menggunakan `lower_snake_case` dalam bahasa Inggris.  
3. Timestamp menggunakan UTC.  
4. Data transaksi dan audit harus dipertahankan.  
5. Relasi database harus mengikuti normalisasi yang ditetapkan pada dokumen database utama.  
6. Penghapusan Product atau SKU harus memperhatikan seluruh relasi dan riwayat transaksi.

## **8\. Authorization**

Hak akses modul mengikuti sistem Role-Based Access Control (RBAC) yang ditetapkan pada dokumen Security and Permissions.

Secara umum:

| Aktor | Hak Akses |
| :---- | :---- |
| Owner | Mengelola seluruh data katalog dan konfigurasi terkait sesuai kewenangannya. |
| Admin dengan permission katalog | Melihat, membuat, mengedit, dan mengelola Product serta SKU sesuai permission. |
| Customer | Melihat Product dan SKU yang ditampilkan pada katalog. |

Ketentuan:

1. Customer tidak dapat mengubah data Product atau SKU.  
2. Admin hanya dapat menjalankan tindakan sesuai permission.  
3. Proses penyimpanan SKU Code membutuhkan persetujuan Admin.  
4. Perubahan data katalog harus tercatat sesuai mekanisme audit yang berlaku.

## **9\. API / Server Actions**

Modul menyediakan proses backend untuk kebutuhan:

### **9.1. Admin**

* Mendapatkan daftar Product.  
* Mendapatkan detail Product.  
* Membuat Product.  
* Mengubah Product.  
* Mengubah status Product.  
* Mengelola Contributors dan relasi Product.  
* Mengelola Series dan relasi Product.  
* Mengelola atribut dan taxonomy Product.  
* Membuat dan mengubah SKU.  
* Membentuk usulan SKU Code.  
* Memvalidasi SKU Code.  
* Menyimpan SKU Code setelah persetujuan Admin.  
* Mengelola Package Contents.  
* Mengunggah dan mengelola Product Media.  
* Mengunggah dan mengelola SKU Media.

### **9.2. Customer**

* Mendapatkan data katalog.  
* Mendapatkan Product Card.  
* Mendapatkan Product Detail.  
* Mendapatkan daftar SKU untuk suatu Product.  
* Mendapatkan media Product dan SKU.

Customer storefront menggunakan server-side rendering (SSR) melalui CodeIgniter 4\. REST API digunakan sesuai kebutuhan backend, admin, dan pengujian.

Detail endpoint dan implementasi mengikuti rancangan System Architecture dan kebutuhan integrasi antarmodul.

## **10\. Notification**

Modul ini tidak memerlukan notifikasi khusus untuk Customer pada tahap awal.

Notifikasi internal untuk Admin dapat dipertimbangkan jika diperlukan, misalnya:

* Kegagalan pemrosesan media.  
* Konflik SKU Code yang membutuhkan pemeriksaan manual.

Notifikasi mengikuti mekanisme Notification Module.

## **11\. Edge Cases**

1. Product dibuat tanpa SKU.  
2. Product memiliki beberapa SKU dengan Physical Format berbeda.  
3. Product memiliki beberapa SKU dengan Variant berbeda.  
4. Product belum memiliki Brand yang lengkap.  
5. Product belum memiliki Contributors.  
6. Product belum memiliki Series.  
7. Product belum memiliki Recommended Age.  
8. Product belum memiliki Reading Level.  
9. Product belum memiliki berat atau dimensi.  
10. SKU Code hasil generator mengalami duplikasi.  
11. SKU Code diubah Admin menjadi kode yang sudah digunakan.  
12. SKU Code yang sudah tersimpan tidak boleh berubah otomatis akibat perubahan data sumber.  
13. Product memiliki media tetapi SKU tidak memiliki media khusus.  
14. Upload media gagal atau file tidak lolos validasi.  
15. SKU paket memiliki komponen yang tidak valid.  
16. Admin mencoba mengubah komposisi paket setelah SKU dibuat.  
17. Product berstatus Active tetapi stok kosong.  
18. Product berstatus Nonactive masih memiliki relasi dengan SKU atau riwayat transaksi.  
19. Product atau SKU masih digunakan oleh transaksi yang sudah berjalan.  
20. Informasi harga atau ketersediaan dari modul terkait tidak dapat diakses.

## **12\. Acceptance Criteria**

Modul dianggap selesai jika:

### **Product Master**

* Admin dapat membuat, melihat, dan mengedit Product.  
* Data bibliografi tersimpan pada Product Master.  
* Product dapat terhubung dengan Brand, Series, Contributors, dan taxonomy.  
* Satu Product dapat memiliki beberapa SKU tanpa duplikasi data bibliografi.

### **SKU**

* Admin dapat membuat dan mengelola SKU.  
* SKU memiliki kode unik.  
* Sistem dapat menghasilkan usulan SKU Code.  
* Admin dapat mengubah usulan SKU Code.  
* Sistem memvalidasi keunikan kode sebelum penyimpanan.  
* SKU Code hanya disimpan setelah persetujuan Admin.  
* SKU yang sudah tersimpan tidak ditimpa otomatis oleh generator.

### **Package**

* Admin dapat membuat SKU paket.  
* Package Contents tersimpan dengan benar.  
* Komposisi paket tidak dapat diubah setelah SKU dibuat.  
* Perbedaan komposisi paket harus dibuat sebagai SKU baru.

### **Attributes and Taxonomy**

* Admin dapat mengelola atribut buku sesuai struktur yang ditentukan.  
* Book Type dan Sub Book Type mengikuti struktur hierarkis.  
* Reading Level menampilkan kategori pembaca dan referensi usianya.  
* Recommended Age tetap terpisah dari Reading Level.

### **Media**

* Admin dapat mengunggah Product Media dan SKU Media.  
* Sistem memvalidasi dan mengoptimalkan file.  
* Media dapat ditampilkan pada Product Detail.  
* SKU dapat menggunakan Product Media sebagai fallback jika tidak memiliki media khusus.

### **Product Status**

* Product Active dapat ditampilkan di katalog.  
* Product Nonactive tidak ditampilkan kepada Customer.  
* Ketersediaan stok ditampilkan berdasarkan Inventory, bukan status Product.

### **Customer Catalog**

* Customer dapat melihat Product Card.  
* Customer dapat membuka Product Detail.  
* Customer dapat melihat informasi bibliografi dan media.  
* Customer dapat melihat pilihan SKU.  
* Harga dan ketersediaan ditampilkan dari modul terkait.  
* Customer tidak dapat membeli SKU yang tidak memenuhi ketentuan modul transaksi terkait.

## **13\. Open Questions**

Hal-hal berikut masih perlu dipastikan sebelum implementasi final:

1. Apakah daftar Book Type dan Sub Book Type sudah sepenuhnya final, atau masih perlu penambahan kategori?  
2. Bagaimana aturan relasi Variant dengan SKU, khususnya ketika perbedaan hanya pada warna atau atribut nonfisik?  
3. Apakah `volume_number` dan `volume_name` sudah cukup untuk seluruh kebutuhan informasi Series dan SKU Code?  
4. Bagaimana aturan penamaan dan pengelolaan kode Brand, Series, Title, Variant, dan Author agar konsisten?  
5. Apakah seluruh daftar Interactive Features sudah final?  
6. Apakah daftar Islamic Content perlu diperinci kembali sebelum dimasukkan ke taxonomy final?  
7. Bagaimana aturan pengelolaan media utama Product dan SKU ketika terdapat beberapa media?  
8. Apakah Product yang belum memiliki SKU boleh disimpan sebagai draft atau tetap langsung menggunakan status Active/Nonactive?  
9. Bagaimana mekanisme penanganan SKU yang sudah pernah digunakan dalam transaksi ketika Product atau SKU tidak lagi aktif?  
10. Apakah pemetaan usia B1–B3 akan dipertahankan sebagai referensi operasional atau perlu dikonfirmasi terhadap referensi resmi?

&nbsp;

&nbsp;

&nbsp;