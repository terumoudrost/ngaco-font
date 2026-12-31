# **Database and Relationships**

**Tanggal Revisi:** 2026-12-19  
&nbsp;**Database:** MySQL  
&nbsp;**Fokus:** Normalisasi, tabel, kolom, tipe data, relasi, constraint, keamanan data, dan migrasi data legacy.

Nama tabel dan kolom di bawah merupakan rancangan awal. Tipe dan panjang final perlu divalidasi saat implementasi dan mengikuti versi MySQL yang dipilih.

## **1\. Prinsip Desain Database**

* Gunakan BIGINT UNSIGNED untuk seluruh primary key dan foreign key, termasuk tabel master dan referensi.  
* Gunakan foreign key untuk relasi antartabel.  
* Tabel relasi many-to-many dapat menggunakan composite primary key apabila tidak memerlukan ID tersendiri.  
* Pisahkan data master, transaksi, stok, harga, pengguna, dan log.  
* Hindari menyimpan data bibliografi berulang pada setiap SKU.  
* Hindari menyimpan saldo stok sebagai satu-satunya catatan; gunakan ledger movement.  
* Simpan snapshot harga dan atribut transaksi yang diperlukan pada order item.  
* Data transaksi dan audit tidak dihapus secara cascade.  
* Gunakan DECIMAL untuk nominal uang dan kuantitas pecahan bila memang diperlukan; jangan gunakan floating point untuk uang.  
* Simpan waktu transaksi secara konsisten, disarankan UTC pada database dan konversi ke zona waktu tampilan.  
* Kode, enum, dan nama field menggunakan English; label UI menggunakan terjemahan.  
* Penamaan kolom dan tabel menggunakan pemisah underscore, misalnya created\_at.  
* Sistem saat ini menggunakan satu gudang milik toko. Stok fisik dan alokasi stok tidak memerlukan pemisahan berdasarkan gudang.  
* Product Master menyimpan identitas dan informasi bibliografi buku, sedangkan SKU menyimpan unit jual yang memiliki kombinasi variant dan spesifikasi fisik.  
* Variant digunakan untuk menentukan pilihan atau kombinasi yang membedakan SKU. Spesifikasi fisik SKU tidak otomatis menjadi variant.  
* Hindari menyimpan satu informasi yang sama pada dua tempat berbeda apabila tidak diperlukan.  
* Data autentikasi, kredensial, dan informasi keamanan akun harus dipisahkan secara logis dari profil pengguna.  
* Password dan recovery codes disimpan dalam bentuk hash yang aman. Secret TOTP dan kredensial pemulihan darurat harus dilindungi menggunakan mekanisme enkripsi atau penyimpanan secret yang sesuai.  
* Data autentikasi dan audit tidak boleh dihapus secara cascade ketika akun dinonaktifkan atau diarsipkan.  
* Data sensitif hanya boleh diakses oleh proses backend dan role yang memiliki izin sesuai kebutuhan.

## **2\. Tabel Master Katalog**

### **2.1 publishing\_groups**

Menyimpan grup penerbit.

Kolom:

* id BIGINT UNSIGNED PK.  
* name VARCHAR(191) NOT NULL.  
* description TEXT NULL.  
* created\_at.  
* updated\_at.

### **2.2 publishers**

Menyimpan institusi atau perusahaan penerbit.

Kolom:

* id BIGINT UNSIGNED PK.  
* publishing\_group\_id BIGINT UNSIGNED FK NOT NULL.  
* name VARCHAR(191) NOT NULL.  
* isbn\_publisher VARCHAR(100) NULL.  
* website VARCHAR(255) NULL.  
* description TEXT NULL.  
* created\_at.  
* updated\_at.

Satu publisher berada di bawah satu publishing group. Satu publishing group memiliki banyak publisher.

### **2.3 brands**

Menyimpan brand yang tampil pada produk atau cover.

Kolom:

* id BIGINT UNSIGNED PK.  
* publisher\_id BIGINT UNSIGNED FK NOT NULL.  
* code VARCHAR(3) NOT NULL UNIQUE.  
* name VARCHAR(191) NOT NULL.  
* logo\_media\_id BIGINT UNSIGNED FK NULL.  
* created\_at.  
* updated\_at.

Satu brand dimiliki satu publisher. Nama brand dapat memiliki unique constraint dalam lingkup publisher bila diperlukan.

### **2.4 products**

Product Master atau bibliografi judul.

Kolom:

* id BIGINT UNSIGNED PK.  
* brand\_id BIGINT UNSIGNED FK NOT NULL.  
* title VARCHAR(255) NOT NULL.  
* subtitle VARCHAR(255) NULL.  
* original\_title VARCHAR(255) NULL.  
* is\_translation BOOLEAN NULL.  
* volume\_number VARCHAR(20) NULL.  
* volume\_name VARCHAR(191) NULL.  
* synopsis TEXT NULL.  
* publication\_year SMALLINT UNSIGNED NULL.  
* classification VARCHAR(20) NULL.  
* reading\_level\_code VARCHAR(2) NULL.  
* age\_min SMALLINT UNSIGNED NULL.  
* age\_max SMALLINT UNSIGNED NULL.  
* illustration\_style VARCHAR(20) NULL.  
* is\_active BOOLEAN NOT NULL DEFAULT TRUE.  
* created\_at.  
* updated\_at.  
* deleted\_at.

Keterangan:

* volume\_number dan volume\_name menyimpan jilid buku itu sendiri, bukan nomor atau nama volume dalam sebuah series.  
* is\_translation: TRUE berarti diketahui merupakan terjemahan, FALSE berarti diketahui bukan terjemahan, NULL berarti belum diketahui.  
* original\_title dapat NULL meskipun is\_translation bernilai TRUE apabila judul aslinya belum diketahui.  
* volume\_number menggunakan VARCHAR karena dapat berisi angka seperti 1, 2, 1.1, atau label seperti Special.  
* age\_min merupakan usia rekomendasi minimum. age\_max opsional.  
* Age Group tidak disimpan sebagai kolom.  
* Publisher dapat diperoleh melalui Brand. Jangan menyimpan publisher\_id duplikat di products kecuali ada kebutuhan performa yang terukur dan konsistensi dapat dijamin.  
* book\_type tidak disimpan sebagai kolom langsung. Klasifikasi jenis buku menggunakan taxonomy dengan type book\_type melalui product\_taxonomies.  
* reading\_level\_code menggunakan kode terkontrol A, B1, B2, B3, C, D, dan E. Validasi dilakukan pada backend.  
* illustration\_style menggunakan nilai terkontrol neckless, faceless, dan full\_face.  
* physical\_format tidak disimpan pada Product Master karena merupakan atribut variant yang dapat berbeda antar-SKU.  
* Spesifikasi fisik seperti bahan cover, isi, binding, jumlah halaman, dimensi, dan berat disimpan pada tingkat SKU.

### **2.5 Kontributor Produk**

Untuk menghindari banyak kolom kontributor yang berulang, gunakan tabel berikut.

**contributors:**

* id BIGINT UNSIGNED PK.  
* name VARCHAR(191) NOT NULL.  
* created\_at.  
* updated\_at.

**contributor\_roles:**

* id BIGINT UNSIGNED PK.  
* name VARCHAR(100) UNIQUE NOT NULL.  
* display\_order SMALLINT UNSIGNED NOT NULL DEFAULT 0\.  
* created\_at.  
* updated\_at.

**product\_contributors:**

* product\_id BIGINT UNSIGNED FK.  
* contributor\_id BIGINT UNSIGNED FK.  
* contributor\_role\_id BIGINT UNSIGNED FK.

Gunakan composite primary key atau unique constraint pada kombinasi product\_id, contributor\_id, dan contributor\_role\_id.

Peran dapat mencakup author, illustrator, translator, editor, reviewer, proofreader, dan layout designer. Nama peran mengikuti istilah yang digunakan penerbit apabila diperlukan.

Contoh, apabila penerbit menggunakan istilah Pemurajaah, simpan nama peran tersebut sesuai istilah penerbit. Jangan otomatis menggantinya dengan istilah lain.

display\_order berada pada contributor\_roles untuk mengatur urutan tampilan peran secara global.

Apabila beberapa kontributor memiliki peran yang sama pada produk yang sama, urutan kontributor dapat menggunakan urutan tambahan seperti nama atau ID. Pengaturan urutan khusus per produk dapat ditambahkan apabila memang dibutuhkan.

### **2.6 Series**

**series:**

* id BIGINT UNSIGNED PK.  
* name VARCHAR(191) NOT NULL.  
* created\_at.  
* updated\_at.

**product\_series:**

* product\_id BIGINT UNSIGNED FK.  
* series\_id BIGINT UNSIGNED FK.  
* volume\_number VARCHAR(20) NULL.  
* volume\_name VARCHAR(191) NULL.

Gunakan composite primary key (product\_id, series\_id).

Keterangan:

* volume\_number dan volume\_name di sini adalah nomor dan nama volume dalam series.  
* Keduanya berbeda dari products.volume\_number dan products.volume\_name, yang menyimpan jilid buku itu sendiri.  
* Satu produk dapat terhubung ke beberapa series jika diperlukan.  
* Nomor volume dapat berupa label seperti 1, 2, atau 1.1.  
* Penyimpanan volume series pada product\_series dipilih untuk mempertahankan struktur sederhana tanpa tabel series\_volumes tersendiri.  
* Konsekuensinya, informasi volume yang sama dapat tersimpan pada beberapa baris produk dalam series tersebut. Perubahan nama volume perlu diperbarui pada baris terkait.

### **2.7 Languages**

**languages:**

* id BIGINT UNSIGNED PK.  
* code VARCHAR(3) NOT NULL UNIQUE.  
* name VARCHAR(100) NOT NULL.  
* created\_at.  
* updated\_at.

**product\_languages:**

* product\_id BIGINT UNSIGNED FK.  
* language\_id BIGINT UNSIGNED FK.

Composite primary key (product\_id, language\_id).

Bahasa disimpan pada tingkat Product Master, bukan SKU. Satu buku dapat memiliki lebih dari satu bahasa, misalnya Indonesia (id), Inggris (en), dan Arab (ar).&nbsp;

## **3\. Tabel SKU dan Paket**

### **3.1 skus**

Menyimpan unit jual.

Kolom:

* id BIGINT UNSIGNED PK.  
* product\_id BIGINT UNSIGNED FK NOT NULL.  
* sku\_code VARCHAR(100) UNIQUE NOT NULL.  
* qrcbn VARCHAR(32) NULL.  
* gtin VARCHAR(32) NULL.  
* package\_type\_id BIGINT UNSIGNED FK NULL.  
* package\_quantity SMALLINT UNSIGNED NULL.  
* package\_inventory\_mode VARCHAR(30) NULL.  
* book\_height\_cm DECIMAL(8,2) NULL.  
* book\_width\_cm DECIMAL(8,2) NULL.  
* book\_thickness\_cm DECIMAL(8,2) NULL.  
* weight\_gram DECIMAL(10,2) NULL.  
* cover VARCHAR(100) NULL.  
* cover\_gsm SMALLINT UNSIGNED NULL.  
* cover\_finishing VARCHAR(100) NULL.  
* contents VARCHAR(100) NULL.  
* contents\_gsm SMALLINT UNSIGNED NULL.  
* binding VARCHAR(100) NULL.  
* pages\_roman SMALLINT UNSIGNED NULL.  
* pages SMALLINT UNSIGNED NULL.  
* book\_shape VARCHAR(20) NULL.  
* orientation VARCHAR(20) NULL.  
* is\_active BOOLEAN NOT NULL DEFAULT TRUE.  
* created\_at.  
* updated\_at.  
* deleted\_at.

Keterangan:

* ISBN/GTIN hanya unique bila aturan bisnis dan sumber data mengizinkan. Jangan memaksa ISBN selalu unik sebelum kasus multi-format dan kualitas data diverifikasi.  
* package\_type\_id mengacu pada referensi tipe paket seperti SET, BOX, dan BDL.  
* package\_quantity menyimpan jumlah total unit buku atau komponen dalam satu paket apabila diketahui.  
* package\_inventory\_mode membedakan COMPONENT\_BASED dan PREASSEMBLED.  
* Tipe paket dan mode inventori merupakan dua konsep berbeda.  
* physical\_format tidak disimpan sebagai kolom langsung di skus. Format fisik merupakan variant yang dihubungkan melalui sku\_variant\_values.  
* book\_height\_cm, book\_width\_cm, dan book\_thickness\_cm menyimpan ukuran fisik buku dalam sentimeter.  
* weight\_gram menyimpan berat fisik SKU dalam gram.  
* cover menyimpan bahan cover, misalnya Art Paper, Art Carton, Ivory, Duplex, Kraft, atau Greyboard.  
* cover\_gsm menyimpan ketebalan atau gramatur bahan cover dalam GSM.  
* cover\_finishing menyimpan jenis finishing cover, misalnya Glossy, Doff, Spot UV, Emboss, Deboss, Laminasi Glossy, atau Laminasi Doff.  
* contents menyimpan bahan halaman isi, misalnya HVS, Book Paper, Art Paper, Matte Paper, Creamy Paper, atau Newsprint.  
* contents\_gsm menyimpan gramatur bahan halaman isi dalam GSM.  
* binding menyimpan jenis penjilidan, misalnya Perfect Binding, Saddle Stitch, Hardcover Binding, Spiral Binding, Wire-O Binding, Board Book Binding, atau Loose Leaf.  
* pages\_roman menyimpan jumlah halaman bernomor Romawi.  
* pages menyimpan jumlah halaman bernomor Arab.  
* pages\_roman bernilai 0 apabila diketahui tidak ada halaman Romawi. NULL berarti belum diketahui.  
* book\_shape menyimpan bentuk potongan buku dengan pilihan standard, rounded, atau die\_cut.  
* orientation menyimpan orientasi buku dengan pilihan portrait atau landscape. Buku berbentuk persegi diperlakukan sebagai portrait.  
* book\_shape dan orientation merupakan spesifikasi fisik SKU, bukan variant secara default.  
* Nilai spesifikasi dapat berbeda antar-SKU apabila format atau karakteristik fisiknya berbeda.  
* Jika dua SKU memiliki spesifikasi yang sama, nilai spesifikasi tersebut dapat tersimpan sama pada masing-masing baris SKU.

Contoh perbedaan spesifikasi berdasarkan format:

| Spesifikasi | Paperback | Board Book |
| :---- | :---- | :---- |
| Physical Format | Paperback | Board Book |
| Cover | Art Paper | Greyboard |
| Cover GSM | 260 | 1200 |
| Cover Finishing | Glossy | Doff |
| Contents | Book Paper | Art Paper |
| Contents GSM | 70 | 300 |
| Binding | Perfect Binding | Board Book Binding |

Physical Format pada contoh di atas diperoleh melalui tabel variant, bukan kolom langsung pada skus.

&nbsp;

### **3.1.1. Prinsip Umum SKU Code**

SKU Code merupakan kode unik untuk mengidentifikasi setiap SKU. Sistem menyediakan fitur pembentukan kode SKU otomatis berdasarkan data Brand, Series, Product, Variant, Package, dan Physical Format.

Kode yang dihasilkan sistem bersifat **usulan (suggested SKU code)**. Kode tidak langsung disimpan atau ditetapkan secara otomatis. Admin tetap dapat mengubah kode usulan dan harus menyetujui kode akhir sebelum disimpan.

Setiap SKU harus memiliki kode yang unik dan tidak boleh menggunakan kode SKU yang sudah terdaftar.

### **3.1.2. Struktur SKU Code**

Susunan segmen kode SKU mengikuti pola berikut:

`BRAND_CODE-SERIES_CODE-SERIES_NUMBER-TITLE_CODE-VARIANT_CODE-VOLUME-PACKAGE_TYPE-PACKAGE_QUANTITY-PHYSICAL_FORMAT_CODE`

Tidak semua segmen wajib digunakan. Segmen yang tidak relevan atau tidak memiliki nilai akan dihilangkan.

Keterangan:

| Segmen | Keterangan |
| :---- | :---- |
| `BRAND_CODE` | Kode Brand penerbit buku. |
| `SERIES_CODE` | Kode Series jika produk tergabung dalam suatu seri. |
| `SERIES_NUMBER` | Nomor volume dalam seri, menggunakan format `SERI{nomor}`. |
| `TITLE_CODE` | Kode singkat yang dibentuk dari judul buku. |
| `VARIANT_CODE` | Kode pembeda varian jika diperlukan untuk menghindari duplikasi SKU. |
| `VOLUME` | Informasi volume buku jika relevan dan berbeda dari nomor urut seri. |
| `PACKAGE_TYPE` | Jenis paket, yaitu `BOX`, `BDL`, atau `SET`. |
| `PACKAGE_QUANTITY` | Jumlah isi dalam paket, bukan nomor urut paket. |
| `PHYSICAL_FORMAT_CODE` | Kode format fisik buku, misalnya `PB`, `HB`, atau `BB`. Diletakkan pada bagian paling belakang. |

Contoh kode:

* `TSM-SAPE-SERI1-AMNM-PB`  
* `TSM-SAPE-SERI1-AMNM-BB`  
* `TSM-AMNM-PB`

Contoh tersebut hanya ilustrasi susunan segmen. Segmen yang digunakan mengikuti data dan kebutuhan masing-masing SKU.

### **3.1.3. Algoritma Pembentukan Kode**

#### **3.1.3.1. Pembentukan Kode Singkat**

Kode singkat untuk Brand, Series, Title, Variant, dan Author dibentuk berdasarkan algoritma berikut:

1. Mengambil huruf pertama dari setiap kata.  
2. Jika hasilnya lebih dari lima karakter, kata penghubung (*connector words*) dihilangkan terlebih dahulu.  
3. Jika hasilnya masih lebih dari lima karakter, kode dibatasi menjadi maksimal lima karakter.  
4. Jika hasilnya kurang dari empat karakter, kode diperpanjang menggunakan huruf dari kata terakhir.  
5. Kode yang sudah unik dan memiliki kurang dari empat karakter dapat dipertahankan.  
6. Jika terjadi benturan kode, sistem mencoba memperpanjang kode menggunakan huruf berikutnya dari kata terakhir hingga maksimal lima karakter.  
7. Jika benturan tetap tidak dapat diselesaikan, sistem menandai data terkait untuk pemeriksaan manual.

Sistem juga dapat menggunakan daftar kode khusus (*code override*) untuk nama atau judul tertentu yang membutuhkan kode tetap.

#### **3.1.3.2. Pembentukan Title Code**

Title Code selalu dibentuk berdasarkan judul Product, bukan berdasarkan Variant atau Physical Format.

Satu Product yang memiliki beberapa SKU dengan format fisik berbeda tetap menggunakan Title Code yang sama.

#### **3.1.3.3. Penanganan Duplikasi SKU**

Sistem memeriksa kemungkinan duplikasi setelah membentuk kode dasar.

Jika terdapat SKU yang menghasilkan kode sama, sistem mencoba menambahkan pembeda dengan urutan:

1. Variant Code.  
2. Author Code.  
3. Language Code.

Pembeda hanya ditambahkan jika diperlukan. Physical Format tetap menjadi segmen tersendiri dan tidak digunakan sebagai pengganti Variant Code.

Jika kode tetap bentrok setelah seluruh upaya tersebut, sistem tidak memaksakan penyimpanan dan meminta pemeriksaan manual oleh Admin.

### **3.1.4. Package Code**

SKU yang merupakan paket menggunakan segmen Package Type dan Package Quantity sesuai jenis paketnya.

Pemetaan Package Type:

| Package Type | Code |
| :---- | :---- |
| `box` | `BOX` |
| `bdl` | `BDL` |
| `set` | `SET` |

Package Quantity menunjukkan jumlah komponen atau unit dalam paket, bukan nomor urut paket.

Contohnya, paket berisi tiga buku menggunakan informasi kuantitas `3`, bukan kode urut seperti `0001`.

### **3.1.5. Physical Format Code**

Physical Format Code ditempatkan pada segmen paling belakang dalam SKU Code.

Pemetaan kode format fisik:

| Physical Format | Code |
| :---- | :---- |
| Board Book | `BB` |
| Soft Book | `SB` |
| Paperback / Softcover | `PB` |
| Hardback / Hardcover | `HB` |

Physical Format merupakan informasi tersendiri dan tidak menggantikan Variant Code.

### **3.1.6. Proses Persetujuan dan Penyimpanan**

Proses pembentukan dan penyimpanan SKU Code:

1. Admin meminta sistem membentuk usulan SKU Code berdasarkan data SKU.  
2. Sistem membentuk kode dan memeriksa kemungkinan duplikasi.  
3. Sistem menampilkan hasil usulan kepada Admin.  
4. Admin dapat menerima atau mengubah kode usulan.  
5. Sistem memvalidasi kembali format dan keunikan kode akhir.  
6. Admin menyetujui dan menyimpan SKU Code.  
7. Sistem menyimpan kode hanya jika valid dan belum digunakan oleh SKU lain.

SKU Code yang sudah tersimpan tidak boleh ditimpa secara otomatis oleh proses pembentukan kode berikutnya.

### **3.1.7. Validasi dan Integritas Data**

* SKU Code harus unik.  
* SKU Code harus mengikuti format dan aturan penamaan yang berlaku.  
* Sistem tidak boleh menimpa SKU Code yang sudah terdaftar.  
* Sistem harus memeriksa kembali keunikan kode ketika Admin menyimpan hasil akhir.  
* Kegagalan menyelesaikan duplikasi harus menghasilkan penanda pemeriksaan manual.  
* Pembentukan kode tidak boleh mengubah data bibliografi Product secara otomatis.  
* Perubahan data sumber tidak boleh secara otomatis mengubah SKU Code yang sudah disimpan.

### **3.1.8. Catatan Implementasi**

Algoritma pembentukan SKU Code mengacu pada prototipe generator yang telah dibuat menggunakan Python di Google Colab. Implementasi pada aplikasi CodeIgniter 4 perlu menyesuaikan nama kolom dan relasi dengan struktur database terbaru tanpa menghilangkan prinsip algoritma yang telah ditetapkan.

Kode Brand dan kode referensi lainnya sebaiknya diambil dari data konfigurasi atau master data database, bukan menggunakan nilai tetap (*hardcoded*) di dalam proses generator.

&nbsp;

### **3.2 Variasi Produk**

Sistem variant digunakan untuk menentukan pilihan atau kombinasi SKU yang benar-benar dijual.

Variant dapat mencakup:

* Warna cover.  
* Motif cover.  
* Physical Format, misalnya Paperback, Hardback, Board Book, dan format lainnya.  
* Atribut lain yang memang menjadi pilihan atau pembeda unit jual.

Struktur tabel:

**variant\_attributes:**

* id BIGINT UNSIGNED PK.  
* name VARCHAR(100) NOT NULL UNIQUE.  
* created\_at.  
* updated\_at.

**variant\_attribute\_values:**

* id BIGINT UNSIGNED PK.  
* variant\_attribute\_id BIGINT UNSIGNED FK.  
* value VARCHAR(100) NOT NULL.  
* created\_at.  
* updated\_at.  
* UNIQUE (variant\_attribute\_id, value).

**product\_variant\_attributes:**

* product\_id BIGINT UNSIGNED FK.  
* variant\_attribute\_id BIGINT UNSIGNED FK.  
* display\_order SMALLINT UNSIGNED NOT NULL DEFAULT 0\.  
* Composite primary key (product\_id, variant\_attribute\_id).

**sku\_variant\_values:**

* sku\_id BIGINT UNSIGNED FK.  
* variant\_attribute\_value\_id BIGINT UNSIGNED FK.  
* Composite primary key (sku\_id, variant\_attribute\_value\_id).

Keterangan:

* Product Master menentukan atribut variant yang tersedia untuk produk tersebut.  
* variant\_attributes menyimpan jenis atribut variant.  
* variant\_attribute\_values menyimpan pilihan nilai dari setiap atribut.  
* product\_variant\_attributes menghubungkan Product Master dengan atribut variant yang digunakan.  
* SKU menyimpan kombinasi nilai variant yang benar-benar dijual melalui sku\_variant\_values.  
* Satu SKU dapat memiliki beberapa nilai variant sekaligus, selama setiap nilai berasal dari atribut yang berbeda.  
* Tidak semua kombinasi atribut harus memiliki SKU.  
* SKU hanya dibuat untuk kombinasi yang benar-benar tersedia atau dijual.  
* Variant tidak harus selalu memiliki spesifikasi fisik yang berbeda. Dua SKU dengan warna berbeda dapat memiliki spesifikasi fisik yang sama.  
* Spesifikasi fisik tetap disimpan pada skus dan tidak otomatis menjadi variant.

Validasi:

* Satu SKU tidak boleh memiliki lebih dari satu nilai untuk atribut yang sama.  
* Nilai variant yang dipilih harus berasal dari atribut yang ditetapkan pada Product Master.  
* Kombinasi nilai variant untuk satu produk tidak boleh menghasilkan SKU duplikat.  
* SKU hanya boleh memiliki satu nilai untuk atribut Warna, tetapi dapat memiliki satu nilai Warna dan satu nilai Physical Format sekaligus.  
* Backend harus memvalidasi kombinasi variant sebelum SKU disimpan.  
* Constraint lintas tabel yang diperlukan dapat diperkuat menggunakan composite foreign key atau validasi service transaction.

### **3.3 Paket dan Komponennya**

**sku\_components:**

* id BIGINT UNSIGNED PK.  
* package\_sku\_id BIGINT UNSIGNED FK.  
* component\_sku\_id BIGINT UNSIGNED FK.  
* quantity DECIMAL(12,3) NOT NULL.  
* created\_at.  
* updated\_at.

Validasi:

* quantity harus lebih besar dari nol.  
* Hindari relasi komponen yang membentuk circular dependency.  
* Komponen tidak boleh dihitung ganda dengan stok paket.  
* Perubahan komponen dan movement harus atomik.  
* quantity adalah jumlah SKU komponen tertentu dalam satu paket, bukan jumlah total komponen dalam paket.  
* Satu SKU komponen dapat memiliki quantity lebih dari satu.  
* Pembelian banyak unit SKU biasa tidak otomatis menjadi paket. Paket hanya dibuat ketika memang dijual sebagai SKU paket tersendiri.

Contoh:

* Box set berisi 10 buku tetapi judul setiap buku tidak diketahui: package\_type \= BOX, package\_quantity \= 10, tanpa baris sku\_components.  
* Bundle berisi tiga judul berbeda: package\_type \= BDL, package\_quantity \= 3, dengan tiga baris komponen.  
* Paket berisi dua unit SKU A, satu unit SKU B, dan satu unit SKU C: package\_quantity \= 4, dengan tiga baris sku\_components dan quantity masing-masing 2, 1, dan 1\.  
* Paket berisi lima eksemplar SKU yang sama: satu baris sku\_components dengan quantity \= 5\.  
* Pembelian 20 unit SKU biasa tetap menggunakan quantity 20 pada item transaksi, bukan membuat SKU paket baru.

## **4\. Tabel Taksonomi**

Gunakan struktur kategori bertingkat agar tidak perlu menambah kolom ketika kategori bertambah.

**taxonomies:**

* id BIGINT UNSIGNED PK.  
* type VARCHAR(50) NOT NULL.  
* parent\_id BIGINT UNSIGNED FK NULL.  
* code VARCHAR(100) NOT NULL.  
* is\_active BOOLEAN NOT NULL DEFAULT TRUE.  
* sort\_order INT NOT NULL DEFAULT 0\.  
* created\_at.  
* updated\_at.

**taxonomy\_translations:**

* id BIGINT UNSIGNED PK.  
* taxonomy\_id BIGINT UNSIGNED FK.  
* language\_code VARCHAR(10) NOT NULL.  
* label VARCHAR(191) NOT NULL.  
* UNIQUE (taxonomy\_id, language\_code).

**product\_taxonomies:**

* product\_id BIGINT UNSIGNED FK.  
* taxonomy\_id BIGINT UNSIGNED FK.  
* is\_primary BOOLEAN NOT NULL DEFAULT FALSE.  
* Composite primary key (product\_id, taxonomy\_id).

Jenis taxonomy dapat mencakup:

* Theme.  
* Book Type.  
* Interactive Feature.  
* Islamic Content.

Physical Format dan Book Shape tidak menggunakan taxonomy karena keduanya memiliki penyimpanan masing-masing:

* Physical Format menggunakan variant\_attributes dan variant\_attribute\_values.  
* Book Shape menggunakan kolom skus.book\_shape.

Book Type merupakan klasifikasi produk dan menggunakan taxonomy melalui product\_taxonomies. Contoh nilai:

* Story Book.  
* Activity Book.  
* Colouring Book.  
* Picture Book.  
* Educational Book.  
* Workbook.  
* Comic Book.  
* Board Book.

Board Book sebagai Book Type merupakan klasifikasi jenis buku. Board Book sebagai Physical Format merupakan format fisik. Keduanya dapat memiliki label yang sama, tetapi konsep dan penggunaannya berbeda.

Reading Level menggunakan products.reading\_level\_code, bukan taxonomy, agar tidak ada dua sumber data untuk atribut yang sama.

Classification fiction dan nonfiction dapat menggunakan kolom terkontrol atau taxonomy terpisah. Pilih satu pendekatan secara konsisten.

### **4.1 Usia**

Usia disimpan di products.age\_min dan products.age\_max.

Tidak dibuat tabel Age Range atau Age Group. Filter Age Group dihitung dari nilai numerik usia dan tidak disimpan sebagai relasi produk.

### **4.2 Reading Level**

Reading Level menggunakan kode A, B1, B2, B3, C, D, dan E.

### **Reading Level Reference**

| Kode | Kategori Pembaca | Sasaran Usia | Simbol Buku | Karakteristik Utama |
| :---- | :---- | :---- | :---- | :---- |
| A | Pembaca Dini | 0–7 tahun | Bintang merah A | Baru mengenal buku dan membutuhkan pendampingan intensif (*scaffolding*). Maksimal 5 kata per kalimat dan 3 kalimat per halaman. |
| B1 | Pembaca Awal | 6–8 tahun | Lingkaran ungu B1–B3 | Masih membutuhkan pendampingan. Mampu membaca kata/frasa hingga paragraf sederhana (25–200 kosakata). |
| B2 | Pembaca Awal | 7–9 tahun | Lingkaran ungu B1–B3 | Masih membutuhkan pendampingan. Mampu membaca kata/frasa hingga paragraf sederhana (25–200 kosakata). |
| B3 | Pembaca Awal | 8–10 tahun | Lingkaran ungu B1–B3 | Masih membutuhkan pendampingan. Mampu membaca kata/frasa hingga paragraf sederhana (25–200 kosakata). |
| C | Pembaca Semenjana | 10–13 tahun | Lingkaran biru C | Mampu membaca teks secara lancar berbentuk variasi paragraf dalam satu wacana (lebih dari 300 kosakata). |
| D | Pembaca Madya | 13–15 tahun | Segitiga hijau D | Mampu memahami beragam teks dengan tingkat kesulitan menengah dan kalimat majemuk bertingkat (lebih dari 600 kosakata). |
| E | Pembaca Mahir | Di atas 16 tahun | Segi empat kuning E | Mampu membaca secara analitis dan kritis dari berbagai sumber bacaan (lebih dari 900 kosakata). |

**Catatan:**

* Rentang usia merupakan sasaran usia referensi kategori pembaca, bukan pengganti rekomendasi usia penerbit (`age_min` dan `age_max`).

### **4.3 Islamic Content**

Gunakan taxonomy bertingkat dengan tipe islamic\_content.

Produk dapat memiliki banyak topik melalui product\_taxonomies.

Tidak dibuat kolom terpisah islamic\_values.

### **4.4 Illustration Style**

Illustration Style disimpan pada products.illustration\_style.

Pilihan:

* neckless.  
* faceless.  
* full\_face.

Validasi dilakukan pada backend.

## **5\. Media**

**media:**

* id BIGINT UNSIGNED PK.  
* storage\_path VARCHAR(500) NOT NULL.  
* mime\_type VARCHAR(100) NOT NULL.  
* file\_size BIGINT UNSIGNED NOT NULL.  
* width\_px INT UNSIGNED NULL.  
* height\_px INT UNSIGNED NULL.  
* created\_at.

**product\_media:**

* id BIGINT UNSIGNED PK.  
* product\_id BIGINT UNSIGNED FK NOT NULL.  
* media\_id BIGINT UNSIGNED FK NOT NULL.  
* media\_role VARCHAR(40) NOT NULL.  
* is\_primary BOOLEAN NOT NULL DEFAULT FALSE.  
* sort\_order INT UNSIGNED NOT NULL DEFAULT 0\.  
* created\_at.

**sku\_media:**

* id BIGINT UNSIGNED PK.  
* sku\_id BIGINT UNSIGNED FK NOT NULL UNIQUE.  
* media\_id BIGINT UNSIGNED FK NOT NULL.  
* created\_at.

Keterangan:

* media menyimpan metadata file.  
* product\_media menyimpan gallery gambar pada tingkat Product Master.  
* sku\_media menyimpan foto khusus untuk SKU tertentu.  
* width\_px dan height\_px menyimpan dimensi gambar dalam pixel. Nilai dapat NULL untuk file yang bukan gambar atau apabila dimensinya belum tersedia.  
* file\_size menggunakan satuan byte.  
* media\_role dapat mencakup cover, gallery, back\_cover, interior, dan packaging.  
* sort\_order menentukan urutan tampilan gallery.  
* is\_primary menentukan gambar utama pada gallery produk.  
* Satu SKU maksimal memiliki satu foto khusus pada rancangan ini.

Aturan tampilan:

* File master disimpan di luar hosting; hosting menyimpan aset optimasi.  
* Saat pelanggan membuka halaman produk, tampilkan gallery dari product\_media.  
* Saat pelanggan memilih variasi, gunakan foto dari sku\_media jika tersedia.  
* Jika SKU belum memiliki foto khusus, gunakan foto utama dari gallery produk sebagai fallback.  
* Foto khusus SKU tidak menggantikan gallery Product Master.

## **6\. Tabel Harga dan Promo**

Bagian ini memisahkan harga referensi, harga normal per channel, campaign, harga bertahap Preorder, dan diskon berdasarkan kuantitas.

### **6.1 sku\_price\_references**

Menyimpan referensi harga yang bukan merupakan harga jual aktif.

Kolom:

* sku\_id BIGINT UNSIGNED PK/FK.  
* price\_min DECIMAL(15,2) NULL.  
* price\_max DECIMAL(15,2) NULL.  
* price\_ref DECIMAL(15,2) NULL.  
* updated\_at.

Tabel ini bersifat opsional dan digunakan apabila referensi harga perlu dipisahkan dari data SKU.

Referensi harga tidak otomatis menjadi harga jual.

### **6.2 sku\_channel\_prices**

Menyimpan harga normal SKU untuk setiap channel penjualan.

Kolom:

* id BIGINT UNSIGNED PK.  
* sku\_id BIGINT UNSIGNED FK NOT NULL.  
* channel\_code VARCHAR(50) NOT NULL.  
* normal\_price DECIMAL(15,2) NOT NULL.  
* updated\_at.

Constraint:

* UNIQUE (sku\_id, channel\_code).  
* Index pada channel\_code.

Harga normal merupakan dasar perhitungan harga reguler sebelum campaign atau diskon lainnya diterapkan.

### **6.3 price\_campaigns**

Menyimpan campaign harga atau promosi.

Kolom:

* id BIGINT UNSIGNED PK.  
* name VARCHAR(191) NOT NULL.  
* channel\_code VARCHAR(50) NOT NULL.  
* starts\_at DATETIME NOT NULL.  
* ends\_at DATETIME NOT NULL.  
* status VARCHAR(30) NOT NULL.  
* created\_by BIGINT UNSIGNED FK.  
* created\_at.  
* updated\_at.

### **6.4 price\_campaign\_items**

Menyimpan SKU yang mengikuti campaign.

Kolom:

* id BIGINT UNSIGNED PK.  
* campaign\_id BIGINT UNSIGNED FK NOT NULL.  
* sku\_id BIGINT UNSIGNED FK NOT NULL.  
* discount\_amount DECIMAL(15,2) NOT NULL.

Constraint:

* UNIQUE (campaign\_id, sku\_id).  
* discount\_amount tidak boleh negatif.  
* Diskon tidak boleh membuat harga jual menjadi negatif.

Campaign reguler berlaku berdasarkan channel dan periode campaign.

Pencegahan overlap SKU, channel, dan periode harus dilakukan pada service transaction karena unique index biasa tidak cukup untuk menjamin interval waktu tidak tumpang tindih.

### **6.5 preorder\_price\_tiers**

Menyimpan harga SKU berdasarkan tahap atau periode harga dalam suatu Preorder event.

Kolom:

* id BIGINT UNSIGNED PK.  
* preorder\_event\_id BIGINT UNSIGNED FK NOT NULL.  
* sku\_id BIGINT UNSIGNED FK NOT NULL.  
* tier\_code VARCHAR(40) NOT NULL.  
* price DECIMAL(15,2) NOT NULL.  
* starts\_at DATETIME NOT NULL.  
* ends\_at DATETIME NOT NULL.  
* created\_at.  
* updated\_at.

Constraint:

* Index (preorder\_event\_id, sku\_id, starts\_at, ends\_at).  
* Harga tidak boleh negatif.  
* ends\_at harus lebih besar dari starts\_at.  
* Pencegahan overlap tier harga untuk SKU dan event yang sama dilakukan pada service transaction.

Tahap harga dapat mencakup Super Early Bird, Early Bird, dan Reguler.

Harga yang berlaku saat pelanggan mengonfirmasi Preorder harus disimpan sebagai snapshot pada preorder\_items. Perubahan harga tier setelah Preorder dikonfirmasi tidak boleh mengubah harga yang sudah dikunci.

### **6.6 quantity\_discount\_rules**

Menyimpan aturan diskon berdasarkan jumlah pembelian.

Kolom:

* id BIGINT UNSIGNED PK.  
* name VARCHAR(191) NOT NULL.  
* discount\_scope VARCHAR(30) NOT NULL.  
* preorder\_event\_id BIGINT UNSIGNED FK NULL.  
* starts\_at DATETIME NULL.  
* ends\_at DATETIME NULL.  
* is\_active BOOLEAN NOT NULL DEFAULT TRUE.  
* created\_at.  
* updated\_at.

Nilai discount\_scope:

* regular: diskon kuantitas pembelian reguler.  
* preorder\_event: diskon kuantitas untuk satu Preorder event.

Ketentuan:

* Jika discount\_scope bernilai regular, preorder\_event\_id harus NULL.  
* Jika discount\_scope bernilai preorder\_event, preorder\_event\_id wajib diisi.  
* Satu aturan hanya berlaku untuk satu cakupan pembelian.  
* Kuantitas dari beberapa Preorder event tidak boleh digabung untuk menentukan tier.

### **6.7 quantity\_discount\_items**

Menghubungkan aturan diskon dengan SKU yang termasuk dalam perhitungan kuantitas.

Kolom:

* id BIGINT UNSIGNED PK.  
* quantity\_discount\_rule\_id BIGINT UNSIGNED FK NOT NULL.  
* sku\_id BIGINT UNSIGNED FK NOT NULL.

Constraint:

* UNIQUE (quantity\_discount\_rule\_id, sku\_id).

Kuantitas seluruh SKU yang terhubung ke satu aturan dijumlahkan untuk menentukan tier diskon.

### **6.8 quantity\_discount\_tiers**

Menyimpan tingkatan diskon.

Kolom:

* id BIGINT UNSIGNED PK.  
* quantity\_discount\_rule\_id BIGINT UNSIGNED FK NOT NULL.  
* min\_quantity INT UNSIGNED NOT NULL.  
* max\_quantity INT UNSIGNED NULL.  
* discount\_type VARCHAR(20) NOT NULL.  
* discount\_value DECIMAL(15,2) NOT NULL.

Nilai discount\_type:

* percentage.  
* fixed\_amount.

Ketentuan:

* min\_quantity harus lebih besar dari nol.  
* Jika max\_quantity diisi, nilainya harus lebih besar atau sama dengan min\_quantity.  
* Tier dalam satu aturan tidak boleh saling overlap.  
* Hanya satu tier yang berlaku untuk satu perhitungan kuantitas.  
* Nilai diskon tidak boleh negatif.  
* Backend harus memastikan diskon tidak melebihi nilai transaksi yang memenuhi syarat.  
* Interpretasi fixed\_amount, apakah potongan total atau potongan per unit, masih perlu ditetapkan sebelum implementasi.

### **6.9 Aturan Perhitungan Harga dan Diskon**

Terdapat dua jalur transaksi yang berbeda.

**Pembelian reguler:**

* Menggunakan harga normal pada sku\_channel\_prices.  
* Dapat mengikuti campaign reguler.  
* Dapat mengikuti quantity discount dengan discount\_scope \= regular.  
* Kuantitas dihitung dari item reguler yang termasuk dalam aturan diskon.

**Preorder:**

* Menggunakan harga dari preorder\_price\_tiers apabila event menggunakan harga bertahap.  
* Dapat mengikuti quantity discount dengan discount\_scope \= preorder\_event.  
* Kuantitas dihitung dari item Preorder dalam event yang sama.  
* Harga dan diskon disimpan sebagai snapshot ketika Preorder dikonfirmasi.  
* Harga Preorder yang sudah dikunci tidak dihitung ulang saat barang tiba dan pelanggan melakukan checkout.  
* Diskon kuantitas Preorder tidak diterapkan kembali pada checkout pembelian final.

SKU yang sama boleh mengikuti aturan diskon reguler dan aturan diskon Preorder sekaligus.

Namun:

* Kuantitas reguler dan Preorder tidak digabung untuk menentukan tier.  
* Harga reguler dan harga Preorder tidak saling menggantikan.  
* SKU yang mengikuti campaign reguler tidak otomatis dilarang mengikuti event Preorder.  
* Perhitungan harga harus berdasarkan jalur transaksi yang dipilih.  
* Urutan penerapan campaign, harga tier, dan diskon kuantitas harus ditentukan secara eksplisit pada service pricing agar tidak terjadi diskon ganda yang tidak disengaja.

## **7\. Gudang dan Inventori**

Jajan Buku Jogja menggunakan satu gudang milik toko. Sistem tidak memerlukan tabel `warehouses` maupun kolom `warehouse_id` pada tabel inventori.

Stok fisik hanya mencakup barang yang sudah diterima secara fisik dan berada dalam penguasaan toko. Stok publisher, supplier, reseller, dan kapasitas virtual Preorder tidak termasuk stok fisik.

### **7.1 inventory\_stocks**

Menyimpan saldo stok fisik per SKU. Setiap SKU memiliki satu baris saldo dengan pemisahan kondisi Good Condition dan Defect melalui kolom.

Kolom:

* `id` BIGINT UNSIGNED PK  
* `sku_id` BIGINT UNSIGNED FK UNIQUE  
* `good_on_hand` DECIMAL(12,3) DEFAULT 0  
* `good_reserved_preorder` DECIMAL(12,3) DEFAULT 0  
* `good_reserved_checkout` DECIMAL(12,3) DEFAULT 0  
* `defect_on_hand` DECIMAL(12,3) DEFAULT 0  
* `defect_reserved_preorder` DECIMAL(12,3) DEFAULT 0  
* `defect_reserved_checkout` DECIMAL(12,3) DEFAULT 0  
* `updated_at` TIMESTAMP

Ketentuan:

1. Satu SKU hanya memiliki satu baris pada `inventory_stocks`.  
2. Saldo Good Condition dan Defect disimpan dalam kolom terpisah.  
3. Total Reserved Good Condition merupakan penjumlahan `good_reserved_preorder` dan `good_reserved_checkout`.  
4. Total Reserved Defect merupakan penjumlahan `defect_reserved_preorder` dan `defect_reserved_checkout`.  
5. Available Good Condition dihitung dari `good_on_hand` dikurangi Total Reserved Good Condition.  
6. Available Defect dihitung dari `defect_on_hand` dikurangi Total Reserved Defect.  
7. Nilai Available tidak disimpan sebagai kolom.  
8. Reserved tidak boleh melebihi On Hand pada masing-masing kondisi.  
9. Saldo tidak boleh negatif.  
10. Perubahan saldo hanya boleh dilakukan melalui proses yang menghasilkan `inventory_movements`.  
11. Tidak menggunakan `warehouse_id`.

### **7.2 inventory\_movements**

Mencatat seluruh pergerakan stok fisik sebagai ledger inventori.

Kolom:

* `id` BIGINT UNSIGNED PK  
* `sku_id` BIGINT UNSIGNED FK  
* `movement_type` VARCHAR  
* `stock_condition` ENUM('good', 'defect')  
* `quantity` DECIMAL(12,3)  
* `transaction_date` DATE  
* `reference_type` VARCHAR NULL  
* `reference_id` BIGINT UNSIGNED NULL  
* `movement_group_id` BIGINT UNSIGNED NULL  
* `reason` TEXT NULL  
* `created_by` BIGINT UNSIGNED FK  
* `created_at` TIMESTAMP

Jenis movement konseptual:

Incoming:

* `receipt`  
* `return`  
* `adjustment_in`  
* `assembly_in`  
* `breakdown_in`

Outgoing:

* `sale`  
* `damage`  
* `adjustment_out`  
* `lost`  
* `internal_use`  
* `owner_use`  
* `gift_promotion`  
* `assembly_out`  
* `breakdown_out`

Allocation:

* `allocation`  
* `release_allocation`

Ketentuan:

1. Setiap movement harus mencatat SKU, jenis movement, kondisi stok, kuantitas, dan tanggal transaksi.  
2. `transaction_date` merupakan tanggal kejadian transaksi stok yang sebenarnya.  
3. `created_at` merupakan waktu data dicatat ke sistem dan tidak boleh dimundurkan.  
4. Tanggal transaksi boleh hari ini atau tanggal sebelumnya, tetapi tidak boleh tanggal mendatang.  
5. Kuantitas harus lebih besar dari nol.  
6. Movement harus memiliki alasan atau referensi sesuai jenis transaksi.  
7. Movement yang sudah tercatat tidak boleh diedit atau dihapus sembarangan. Koreksi dilakukan melalui movement baru.  
8. Perubahan saldo dan pencatatan movement harus dilakukan dalam satu database transaction.  
9. `movement_group_id` digunakan untuk menghubungkan beberapa movement yang merupakan bagian dari satu transaksi, misalnya Assembly, Breakdown, atau perubahan kondisi stok.  
10. Movement untuk perubahan kondisi dari Good Condition menjadi Defect dapat dicatat sebagai dua movement berpasangan: pengurangan Good Condition dan penambahan Defect. Keduanya harus dilakukan secara atomik.  
11. FIFO diterapkan secara operasional ketika stok dikeluarkan, tetapi sistem tidak perlu menyimpan identitas batch atau `goods_receipt_item_id` yang dikeluarkan untuk setiap penjualan Ready Stock.

### **7.3 stock\_allocations**

Mencatat alokasi stok fisik untuk Preorder dan Checkout.

Kolom:

* `id` BIGINT UNSIGNED PK  
* `sku_id` BIGINT UNSIGNED FK  
* `stock_condition` ENUM('good', 'defect')  
* `preorder_item_id` BIGINT UNSIGNED FK NULL  
* `order_item_id` BIGINT UNSIGNED FK NULL  
* `goods_receipt_item_id` BIGINT UNSIGNED FK NULL  
* `quantity` DECIMAL(12,3)  
* `status` VARCHAR  
* `allocated_at` TIMESTAMP  
* `released_at` TIMESTAMP NULL  
* `created_at` TIMESTAMP  
* `updated_at` TIMESTAMP

Ketentuan:

1. Setiap alokasi harus memiliki tepat satu sumber:  
   1. `preorder_item_id` untuk alokasi Preorder; atau  
   2. `order_item_id` untuk alokasi Checkout.  
2. Alokasi Preorder wajib memiliki `goods_receipt_item_id` untuk menelusuri barang yang diterima secara fisik.  
3. Alokasi Checkout tidak perlu memiliki `goods_receipt_item_id`.  
4. `stock_condition` menunjukkan kondisi stok yang dialokasikan.  
5. Satu `preorder_item` dapat dipenuhi oleh beberapa alokasi dari penerimaan berbeda.  
6. Satu `goods_receipt_item` dapat dialokasikan kepada beberapa `preorder_item`.  
7. Total alokasi aktif dari satu `goods_receipt_item` tidak boleh melebihi kuantitas barang yang diterima.  
8. Total alokasi aktif untuk satu kebutuhan Preorder tidak boleh melebihi kuantitas yang masih harus dipenuhi.  
9. Alokasi aktif tidak boleh membuat Available menjadi negatif.  
10. Alokasi aktif dihitung sebagai Reserved pada `inventory_stocks` sesuai sumber dan kondisi stoknya.  
11. Alokasi yang sudah selesai, dilepaskan, kedaluwarsa, atau dibatalkan tidak lagi dihitung sebagai Reserved.  
12. Validasi sumber alokasi harus memastikan `preorder_item_id` dan `order_item_id` tidak terisi bersamaan atau sama-sama kosong.

### **7.4 Stock Opname**

Diperlukan tabel untuk menyimpan sesi Stock Opname dan hasil penghitungan fisik.

#### **stocktakes**

Menyimpan informasi sesi Stock Opname.

Kolom konseptual:

* `id` BIGINT UNSIGNED PK  
* `stocktake_number` VARCHAR UNIQUE  
* `scope_type` ENUM('all', 'selected')  
* `status` VARCHAR  
* `started_by` BIGINT UNSIGNED FK  
* `started_at` TIMESTAMP  
* `counting_started_at` TIMESTAMP NULL  
* `submitted_at` TIMESTAMP NULL  
* `closed_by` BIGINT UNSIGNED FK NULL  
* `closed_at` TIMESTAMP NULL  
* `cancelled_by` BIGINT UNSIGNED FK NULL  
* `cancelled_at` TIMESTAMP NULL  
* `cancellation_reason` TEXT NULL  
* `notes` TEXT NULL  
* `created_at` TIMESTAMP  
* `updated_at` TIMESTAMP

#### **stocktake\_items**

Menyimpan snapshot dan hasil penghitungan per SKU dan kondisi.

Kolom konseptual:

* `id` BIGINT UNSIGNED PK  
* `stocktake_id` BIGINT UNSIGNED FK  
* `sku_id` BIGINT UNSIGNED FK  
* `stock_condition` ENUM('good', 'defect')  
* `snapshot_on_hand` DECIMAL(12,3)  
* `snapshot_reserved_preorder` DECIMAL(12,3)  
* `snapshot_reserved_checkout` DECIMAL(12,3)  
* `counted_quantity` DECIMAL(12,3) NULL  
* `variance_quantity` DECIMAL(12,3) NULL  
* `count_status` VARCHAR  
* `counted_by` BIGINT UNSIGNED FK NULL  
* `counted_at` TIMESTAMP NULL  
* `notes` TEXT NULL  
* `created_at` TIMESTAMP  
* `updated_at` TIMESTAMP

Ketentuan:

1. Stock Opname langsung dimulai melalui aktivasi Stock Opname Mode oleh Owner. Tidak diperlukan Draft Session.  
2. Sistem memblokir aktivitas baru yang mengubah stok atau kuota setelah mode aktif.  
3. Order yang sudah berjalan harus diselesaikan atau dibatalkan sebelum penghitungan fisik dimulai.  
4. Snapshot saldo dibuat ketika penghitungan fisik dimulai, setelah penyelesaian Order.  
5. Snapshot harus menyimpan saldo per SKU dan kondisi stok.  
6. Penghitungan dapat dilakukan secara bertahap.  
7. Status penghitungan per SKU dan kondisi dapat berupa `not_counted`, `counted`, dan `recount_required`.  
8. Hasil penghitungan yang sudah disubmit dikunci.  
9. Penghitungan ulang harus memiliki alasan dan dicatat dalam Audit Log.  
10. Sesi dapat dibatalkan oleh Owner dengan alasan.  
11. Sesi yang sudah selesai ditutup secara manual oleh Owner.  
12. Stock Opname Mode tetap aktif sampai Owner menonaktifkannya secara manual setelah sesi ditutup.

### **7.5 stock\_adjustments**

Menyimpan catatan penyesuaian saldo berdasarkan hasil Stock Opname atau alasan koreksi yang sah.

Kolom konseptual:

* `id` BIGINT UNSIGNED PK  
* `stocktake_id` BIGINT UNSIGNED FK NULL  
* `adjustment_number` VARCHAR UNIQUE  
* `status` VARCHAR  
* `reason` TEXT  
* `created_by` BIGINT UNSIGNED FK  
* `approved_by` BIGINT UNSIGNED FK NULL  
* `approved_at` TIMESTAMP NULL  
* `created_at` TIMESTAMP  
* `updated_at` TIMESTAMP

Rincian penyesuaian dapat disimpan pada tabel `stock_adjustment_items`:

Kolom konseptual:

* `id` BIGINT UNSIGNED PK  
* `stock_adjustment_id` BIGINT UNSIGNED FK  
* `sku_id` BIGINT UNSIGNED FK  
* `stock_condition` ENUM('good', 'defect')  
* `adjustment_type` ENUM('in', 'out')  
* `quantity` DECIMAL(12,3)  
* `reason` TEXT NULL  
* `inventory_movement_id` BIGINT UNSIGNED FK NULL  
* `created_at` TIMESTAMP

Ketentuan:

1. Stock Adjustment harus memiliki alasan.  
2. Adjustment harus menghasilkan Inventory Movement.  
3. Pada tahap awal Owner membuat dan langsung menyetujui Adjustment dalam satu tindakan.  
4. `approved_by` pada tahap awal berisi Owner yang menyetujui.  
5. Movement dibuat setelah proses persetujuan berhasil.  
6. Struktur dapat dikembangkan untuk mendukung Admin sebagai pengaju dan Owner sebagai penyetuju.  
7. Perubahan saldo, status Adjustment, dan pembuatan movement dilakukan secara atomik.

### **7.6 inventory\_operations**

Menyimpan identitas transaksi yang mengelompokkan beberapa Inventory Movement dalam satu operasi.

Kolom konseptual:

* `id` BIGINT UNSIGNED PK  
* `operation_type` ENUM('assembly', 'breakdown', 'condition\_change')  
* `operation_number` VARCHAR UNIQUE  
* `status` VARCHAR  
* `notes` TEXT NULL  
* `performed_by` BIGINT UNSIGNED FK  
* `performed_at` TIMESTAMP  
* `created_at` TIMESTAMP

Ketentuan:

1. Satu operasi dapat menghasilkan beberapa Inventory Movement.  
2. Seluruh movement dalam satu operasi menggunakan `movement_group_id` yang sama.  
3. Perubahan saldo dan seluruh movement dalam satu operasi harus atomik.  
4. Operasi yang gagal tidak boleh meninggalkan movement atau perubahan saldo parsial.  
5. Assembly dan Breakdown tidak memerlukan persetujuan Owner.

### **7.7 inventory\_operation\_items**

Menyimpan rincian SKU dan kuantitas yang terlibat dalam Assembly, Breakdown, atau perubahan kondisi.

Kolom konseptual:

* `id` BIGINT UNSIGNED PK  
* `inventory_operation_id` BIGINT UNSIGNED FK  
* `sku_id` BIGINT UNSIGNED FK  
* `stock_condition` ENUM('good', 'defect')  
* `movement_direction` ENUM('in', 'out')  
* `quantity` DECIMAL(12,3)  
* `inventory_movement_id` BIGINT UNSIGNED FK  
* `notes` TEXT NULL  
* `created_at` TIMESTAMP

Ketentuan:

1. Rincian harus dapat ditelusuri ke Inventory Movement yang dihasilkan.  
2. Breakdown dapat mencatat hasil pemeriksaan komponen dalam kondisi Good Condition, Defect, atau Damaged.  
3. Komponen Damaged tidak ditambahkan ke saldo stok jual.  
4. Nilai inventori dialihkan antara SKU komponen dan SKU paket tanpa tambahan biaya Assembly.

### **7.8 Stock Opname Mode**

Stock Opname Mode merupakan konfigurasi global sistem yang disimpan secara persisten.

Penyimpanan dapat menggunakan tabel konfigurasi sistem yang sudah tersedia, dengan data konseptual:

* `stocktake_mode_enabled`  
* `stocktake_mode_activated_by`  
* `stocktake_mode_activated_at`  
* `stocktake_mode_deactivated_by`  
* `stocktake_mode_deactivated_at`  
* `active_stocktake_id`

Ketentuan:

1. Aktivasi dan deaktivasi hanya dapat dilakukan Owner.  
2. Backend harus memeriksa konfigurasi ini pada setiap operasi yang dibatasi.  
3. Aktivasi dan deaktivasi dicatat dalam Audit Log.  
4. Tidak ada timeout otomatis.  
5. Stock Opname Mode tidak otomatis nonaktif ketika sesi ditutup. Owner menonaktifkannya secara manual.  
6. Pembatalan sesi oleh Owner menonaktifkan mode sebagai bagian dari proses pembatalan.

### **7.9 Ketentuan Integritas dan Transaksi**

1. Semua perubahan saldo harus dilakukan melalui Inventory Movement.  
2. Pembuatan movement dan pembaruan saldo harus menggunakan database transaction.  
3. Proses multi-SKU seperti Assembly, Breakdown, dan perubahan kondisi harus atomik.  
4. Penguncian data saldo harus mencegah double allocation dan overselling.  
5. Saldo Reserved harus konsisten dengan alokasi aktif.  
6. Movement tidak boleh dihapus secara cascade ketika transaksi sumber atau master data dihapus.  
7. Riwayat inventori harus tetap dapat ditelusuri.  
8. Data transaksi yang sudah digunakan sebagai referensi historis tidak boleh dihapus sembarangan.

&nbsp;

## **8\. Supplier dan Pengadaan**

### **8.1 suppliers**

Menyimpan data supplier.

Kolom:

* id BIGINT UNSIGNED PK.  
* name VARCHAR(191) NOT NULL.  
* supplier\_type VARCHAR(40) NOT NULL.  
* contact\_name VARCHAR(191) NULL.  
* phone VARCHAR(50) NULL.  
* email VARCHAR(191) NULL.  
* address TEXT NULL.  
* village VARCHAR(100) NULL.  
* district VARCHAR(100) NULL.  
* city VARCHAR(100) NOT NULL.  
* postal\_code VARCHAR(10) NULL.  
* province VARCHAR(100) NOT NULL.  
* website VARCHAR(255) NULL.  
* is\_active BOOLEAN NOT NULL DEFAULT TRUE.  
* created\_at.  
* updated\_at.

Supplier berbeda dari Publisher. Satu perusahaan dapat berperan sebagai publisher sekaligus supplier, tetapi hubungan bisnisnya tidak boleh diasumsikan otomatis sama.

Jika nanti menggunakan master wilayah, kolom wilayah dapat diubah menjadi foreign key ke tabel referensi terkait.

### **8.2 purchase\_orders**

Mencatat dokumen pengadaan barang kepada supplier.

Kolom:

* id BIGINT UNSIGNED PK.  
* purchase\_order\_number VARCHAR(50) NOT NULL UNIQUE.  
* supplier\_id BIGINT UNSIGNED FK NOT NULL.  
* status VARCHAR(30) NOT NULL.  
* ordered\_at DATETIME NOT NULL.  
* expected\_at DATETIME NULL.  
* notes TEXT NULL.  
* created\_by BIGINT UNSIGNED FK.  
* created\_at.  
* updated\_at.

### **8.3 purchase\_order\_items**

Mencatat rincian barang yang dipesan.

Kolom:

* id BIGINT UNSIGNED PK.  
* purchase\_order\_id BIGINT UNSIGNED FK NOT NULL.  
* sku\_id BIGINT UNSIGNED FK NOT NULL.  
* quantity\_ordered DECIMAL(12,3) NOT NULL.  
* unit\_cost DECIMAL(15,2) NOT NULL.  
* created\_at.  
* updated\_at.

Jumlah diterima tidak dijadikan satu-satunya sumber status pemesanan. Jumlah aktual diperoleh dari goods receipt.

### **8.4 goods\_receipts**

Mencatat penerimaan barang dari supplier.

Kolom:

* id BIGINT UNSIGNED PK.  
* receipt\_number VARCHAR(50) NOT NULL UNIQUE.  
* purchase\_order\_id BIGINT UNSIGNED FK NOT NULL.  
* received\_at DATETIME NOT NULL.  
* status VARCHAR(30) NOT NULL.  
* notes TEXT NULL.  
* received\_by BIGINT UNSIGNED FK.  
* created\_at.  
* updated\_at.

### **8.5 goods\_receipt\_items**

Mencatat rincian barang yang diterima.

Kolom:

* id BIGINT UNSIGNED PK.  
* goods\_receipt\_id BIGINT UNSIGNED FK NOT NULL.  
* purchase\_order\_item\_id BIGINT UNSIGNED FK NOT NULL.  
* sku\_id BIGINT UNSIGNED FK NOT NULL.  
* quantity\_received DECIMAL(12,3) NOT NULL.  
* unit\_cost DECIMAL(15,2) NOT NULL.  
* created\_at.  
* updated\_at.

Keterangan:

* Jumlah diterima dapat lebih kecil atau sama dengan jumlah yang dipesan sesuai kebijakan penerimaan.  
* Penerimaan sebagian diperbolehkan.  
* Barang yang telah diterima secara fisik dan berada dalam penguasaan toko dapat menambah inventory\_stocks.on\_hand.  
* Alokasi ke Preorder dilakukan setelah penerimaan tercatat.  
* unit\_cost menyimpan acquisition price aktual untuk penerimaan tersebut.

### **8.6 Hubungan Pengadaan dengan Preorder**

* Satu purchase order dapat digunakan untuk memenuhi beberapa Preorder pelanggan.  
* Satu item Preorder dapat dipenuhi melalui beberapa penerimaan barang apabila supplier mengirim secara bertahap.  
* Hubungan Preorder dengan penerimaan fisik dicatat melalui stock\_allocations, sehingga jumlah yang diterima dan dialokasikan dapat ditelusuri.  
* Pengajuan pengadaan tidak otomatis membuktikan barang sudah diterima atau menjadi stok fisik toko.

# **9\. Order, Pembayaran, dan Pengiriman**

## **9.1. Daftar Tabel**

Modul ini menggunakan tabel berikut:

| Tabel | Fungsi |
| :---- | :---- |
| `customers` | Profil Customer yang terhubung dengan akun pengguna. |
| `customer_addresses` | Daftar alamat pengiriman Customer. |
| `carts` | Keranjang belanja Customer. |
| `cart_items` | Detail produk dalam keranjang. |
| `wishlists` | Daftar wishlist Customer. |
| `wishlist_items` | Detail produk dalam wishlist. |
| `orders` | Data utama pesanan Customer. |
| `order_items` | Detail produk yang dipesan. |
| `invoices` | Tagihan resmi untuk pesanan. |
| `payments` | Catatan pembayaran barang maupun ongkir. |
| `refunds` | Data pengembalian dana. |
| `refund_items` | Detail item yang terkait dengan pengembalian dana. |
| `refund_bank_details` | Informasi rekening tujuan pengembalian dana. |
| `shipments` | Data pengiriman, alamat tujuan, ongkir, dan persetujuan Customer. |
| `shipment_items` | Detail barang dalam pengiriman. |
| `shipment_status_logs` | Riwayat perubahan status pengiriman. |

Seluruh primary key dan foreign key menggunakan `BIGINT UNSIGNED`, kecuali ditentukan lain.

## **9.2. Customers**

Tabel `customers` menyimpan profil Customer yang berhubungan dengan akun pada tabel `users`.

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `user_id` | BIGINT UNSIGNED | FK ke `users.id`, UNIQUE, NOT NULL |
| `full_name` | VARCHAR(150) | Nama lengkap Customer |
| `created_at` | DATETIME | Waktu dibuat |
| `updated_at` | DATETIME | Waktu diperbarui |

Ketentuan:

* Data autentikasi tetap berada di tabel `users`.  
* Email, nomor telepon, dan password tidak diduplikasi ke tabel `customers`.  
* Satu akun pengguna hanya memiliki satu profil Customer.

## **9.3. Customer Addresses**

Tabel `customer_addresses` menyimpan alamat-alamat yang dapat dipilih Customer ketika melakukan checkout.

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `customer_id` | BIGINT UNSIGNED | FK ke `customers.id` |
| `address_label` | VARCHAR(50) | Label alamat, misalnya Rumah atau Kantor |
| `recipient_name` | VARCHAR(150) | Nama penerima |
| `recipient_phone` | VARCHAR(30) | Nomor telepon penerima |
| `village_id` | BIGINT UNSIGNED | FK ke `villages.id` |
| `postal_code` | VARCHAR(5) | Kode pos |
| `address_line` | VARCHAR(500) | Detail alamat |
| `address_notes` | VARCHAR(500) NULL | Petunjuk tambahan alamat |
| `latitude` | DECIMAL(10,7) NULL | Koordinat lintang |
| `longitude` | DECIMAL(10,7) NULL | Koordinat bujur |
| `is_default` | BOOLEAN | Penanda alamat utama, default FALSE |
| `created_at` | DATETIME | Waktu dibuat |
| `updated_at` | DATETIME | Waktu diperbarui |

Ketentuan:

* Satu Customer dapat memiliki beberapa alamat.  
* Setiap Customer hanya boleh memiliki satu alamat default.  
* `village_id` menjadi referensi wilayah administratif. Data kecamatan, kabupaten/kota, dan provinsi diperoleh melalui relasi hierarki wilayah.  
* Kode pos disimpan sebagai string karena dapat memiliki angka nol di depan.  
* Satu kode pos dapat digunakan oleh beberapa desa/kelurahan. Kode pos tidak boleh dianggap unik.  
* Koordinat bersifat opsional.  
* Ketika pesanan dibuat, alamat yang dipilih harus disalin sebagai snapshot ke tabel `shipments`. Perubahan alamat Customer setelah pesanan dibuat tidak mengubah alamat pesanan yang sudah tercatat.

## **9.4. Carts dan Cart Items**

### **`carts`**

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `customer_id` | BIGINT UNSIGNED | FK ke `customers.id` |
| `created_at` | DATETIME | Waktu dibuat |
| `updated_at` | DATETIME | Waktu diperbarui |

### **`cart_items`**

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `cart_id` | BIGINT UNSIGNED | FK ke `carts.id` |
| `sku_id` | BIGINT UNSIGNED | FK ke `skus.id` |
| `preorder_item_id` | BIGINT UNSIGNED NULL | FK ke item preorder, NULL untuk pembelian reguler |
| `quantity` | INT UNSIGNED | Jumlah produk |
| `unit_price_snapshot` | DECIMAL(15,2) | Snapshot harga ketika dimasukkan ke keranjang |
| `created_at` | DATETIME | Waktu dibuat |
| `updated_at` | DATETIME | Waktu diperbarui |

Ketentuan:

* Satu keranjang dapat berisi item Reguler dan Preorder.  
* Item dengan SKU sama tetapi sumber pemenuhan berbeda harus menjadi baris terpisah.  
* `preorder_item_id` bernilai NULL untuk pembelian reguler.  
* Harga dalam keranjang merupakan informasi sementara dan harus divalidasi ulang saat checkout.  
* Keranjang tidak mengurangi atau mengalokasikan stok.  
* Penambahan produk ke keranjang tidak dianggap sebagai transaksi penjualan.

## **9.5. Wishlists dan Wishlist Items**

### **`wishlists`**

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `customer_id` | BIGINT UNSIGNED | FK ke `customers.id` |
| `created_at` | DATETIME | Waktu dibuat |
| `updated_at` | DATETIME | Waktu diperbarui |

### **`wishlist_items`**

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `wishlist_id` | BIGINT UNSIGNED | FK ke `wishlists.id` |
| `sku_id` | BIGINT UNSIGNED | FK ke `skus.id` |
| `created_at` | DATETIME | Waktu ditambahkan |

Ketentuan:

* Satu Customer memiliki satu wishlist.  
* SKU yang sama tidak boleh tercatat lebih dari satu kali dalam wishlist Customer yang sama.

## **9.6. Orders**

Tabel `orders` menyimpan data utama transaksi pesanan.

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `order_number` | VARCHAR(30) | Nomor pesanan, UNIQUE |
| `customer_id` | BIGINT UNSIGNED | FK ke `customers.id` |
| `order_status` | VARCHAR(30) | Status pesanan |
| `ordered_at` | DATETIME | Waktu pesanan dibuat |
| `expires_at` | DATETIME NULL | Batas waktu pembayaran barang |
| `subtotal` | DECIMAL(15,2) | Total harga barang sebelum diskon |
| `shipping_total` | DECIMAL(15,2) NULL | Biaya pengiriman yang telah disetujui |
| `discount_total` | DECIMAL(15,2) | Total diskon |
| `grand_total` | DECIMAL(15,2) NULL | Total akhir setelah ongkir disetujui |
| `created_at` | DATETIME | Waktu dibuat |
| `updated_at` | DATETIME | Waktu diperbarui |

Ketentuan:

* `shipping_total` dan `grand_total` boleh NULL sebelum Customer menyetujui biaya pengiriman.  
* Final invoice baru diterbitkan setelah persetujuan biaya pengiriman diterima.  
* Batas pembayaran barang selama 24 jam dimulai sejak final invoice diterbitkan, bukan sejak pesanan awal dibuat.  
* Apabila Customer menolak biaya pengiriman, pesanan dibatalkan.  
* Apabila Customer tidak memberikan respons sampai batas waktu persetujuan berakhir, pesanan mengikuti mekanisme kedaluwarsa persetujuan ongkir. Durasi batas waktu tersebut belum ditetapkan.

## **9.7. Order Items**

Tabel `order_items` menyimpan detail produk yang dipesan beserta snapshot informasi transaksi.

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `order_id` | BIGINT UNSIGNED | FK ke `orders.id` |
| `sku_id` | BIGINT UNSIGNED | FK ke `skus.id` |
| `preorder_item_id` | BIGINT UNSIGNED NULL | FK ke item preorder jika berasal dari preorder |
| `price_campaign_item_id` | BIGINT UNSIGNED NULL | Referensi kampanye harga jika berlaku |
| `quantity` | INT UNSIGNED | Jumlah produk |
| `product_title_snapshot` | VARCHAR(255) | Snapshot judul produk |
| `sku_code_snapshot` | VARCHAR(100) | Snapshot kode SKU |
| `normal_unit_price` | DECIMAL(15,2) | Harga normal satuan |
| `campaign_discount_amount` | DECIMAL(15,2) | Diskon kampanye |
| `quantity_discount_amount` | DECIMAL(15,2) | Diskon kuantitas |
| `final_unit_price` | DECIMAL(15,2) | Harga akhir satuan |
| `subtotal` | DECIMAL(15,2) | Total harga item |
| `fulfillment_source` | VARCHAR(30) | Sumber pemenuhan barang |
| `created_at` | DATETIME | Waktu dibuat |

Ketentuan:

* Harga, judul, dan kode SKU harus disimpan sebagai snapshot agar riwayat transaksi tidak berubah ketika data produk diperbarui.  
* Item Reguler memiliki `preorder_item_id` NULL.  
* Item yang berasal dari Preorder tetap menyimpan referensi `preorder_item_id`, termasuk ketika barang sudah tersedia secara fisik.  
* SKU yang sama tetapi berbeda sumber pemenuhan disimpan sebagai baris terpisah.  
* Alokasi stok dilakukan ketika Order dibuat, bukan ketika produk dimasukkan ke keranjang.  
* Relasi alokasi stok menggunakan `stock_allocations.order_item_id`.  
* Alokasi Checkout untuk barang Ready Stock tidak memerlukan `goods_receipt_item_id`.  
* Alokasi Checkout menyimpan kondisi barang yang dialokasikan, yaitu Good Condition atau Defect.  
* Barang yang berasal dari Preorder mengikuti mekanisme alokasi Preorder tersendiri.  
* Jika Order dibatalkan, alokasi Ready Stock dilepaskan sesuai aturan Inventory. Alokasi Preorder mengikuti aturan pelepasan Preorder.  
* Pengeluaran stok saat pengiriman dicatat melalui Inventory Movement dan penyelesaian alokasi terkait.  
* FIFO Ready Stock diterapkan secara operasional. Pelacakan batch atau nomor penerimaan barang tidak diwajibkan pada tahap awal.

## **9.8. Invoices**

Tabel `invoices` menyimpan tagihan resmi untuk Order.

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `order_id` | BIGINT UNSIGNED | FK ke `orders.id`, UNIQUE |
| `invoice_number` | VARCHAR(30) | Nomor invoice, UNIQUE |
| `issued_at` | DATETIME | Waktu invoice diterbitkan |
| `due_at` | DATETIME | Batas waktu pembayaran |
| `status` | VARCHAR(30) | Status invoice |
| `subtotal` | DECIMAL(15,2) | Total harga barang |
| `shipping_total` | DECIMAL(15,2) | Total ongkir |
| `discount_total` | DECIMAL(15,2) | Total diskon |
| `grand_total` | DECIMAL(15,2) | Total tagihan |
| `created_at` | DATETIME | Waktu dibuat |
| `updated_at` | DATETIME | Waktu diperbarui |

Ketentuan:

* Satu Order hanya memiliki satu Invoice.  
* Invoice final diterbitkan setelah Customer menyetujui biaya pengiriman.  
* `due_at` ditetapkan 24 jam setelah `issued_at`.  
* Invoice menjadi dasar tagihan pembayaran barang.  
* Ongkir tetap dicatat dan dibayarkan secara terpisah dari pembayaran barang.

## **9.9. Payments**

Tabel `payments` mencatat pembayaran barang dan ongkir secara terpisah.

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `order_id` | BIGINT UNSIGNED | FK ke `orders.id` |
| `payment_type` | VARCHAR(20) | `GOODS` atau `SHIPPING` |
| `payment_method` | VARCHAR(30) | Metode pembayaran |
| `payment_reference` | VARCHAR(100) NULL | Referensi transaksi |
| `amount` | DECIMAL(15,2) | Nominal pembayaran |
| `status` | VARCHAR(30) | Status pembayaran |
| `proof_file_path` | VARCHAR(500) NULL | Lokasi bukti transfer |
| `submitted_at` | DATETIME NULL | Waktu bukti pembayaran dikirim |
| `paid_at` | DATETIME NULL | Waktu pembayaran dinyatakan selesai |
| `verified_by` | BIGINT UNSIGNED NULL | FK ke `users.id`, Admin yang memverifikasi |
| `verified_at` | DATETIME NULL | Waktu verifikasi |
| `rejection_reason` | VARCHAR(500) NULL | Alasan penolakan bukti pembayaran |
| `created_at` | DATETIME | Waktu dibuat |
| `updated_at` | DATETIME | Waktu diperbarui |

### **Jenis pembayaran**

**Pembayaran barang (`GOODS`)**

* Metode awal: transfer manual BCA.  
* QRIS dapat digunakan sebagai pengecualian terbatas.  
* Batas pembayaran 24 jam sejak final invoice diterbitkan.  
* Customer dapat mengunggah bukti transfer.  
* Bukti transfer yang diunggah sebelum batas waktu tetap dapat diverifikasi meskipun waktu pembayaran telah lewat.  
* Admin memeriksa bukti pembayaran dan menetapkan hasil verifikasi.  
* Bukti yang ditolak ditangani secara manual oleh Admin.

**Pembayaran ongkir (`SHIPPING`)**

* Pembayaran dapat dilakukan melalui transfer ke rekening toko atau COD langsung kepada kurir.  
* Transfer ongkir memerlukan unggahan bukti dan verifikasi Admin.  
* COD berarti Customer membayar biaya pengiriman langsung kepada kurir ketika menerima paket. Dana tidak diterima oleh toko.

### **Status pembayaran**

Untuk pembayaran transfer:

* `PENDING`  
* `PROOF_SUBMITTED`  
* `VERIFIED`  
* `REJECTED`

Untuk pembayaran ongkir COD:

* `PENDING`  
* `PAID_TO_COURIER`

Ketentuan COD:

* Tidak memerlukan bukti transfer.  
* Tidak memerlukan verifikasi Admin.  
* Setelah Customer mengonfirmasi paket diterima dan ongkir telah dibayarkan kepada kurir, status pembayaran ongkir diperbarui menjadi `PAID_TO_COURIER`.  
* `verified_by` dan `verified_at` tidak digunakan untuk pembayaran COD.

Pembayaran barang dan ongkir harus tetap menjadi catatan terpisah meskipun keduanya terkait dengan Order yang sama.

## **9.10. Refunds**

### **`refunds`**

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `order_id` | BIGINT UNSIGNED | FK ke `orders.id` |
| `payment_id` | BIGINT UNSIGNED NULL | FK ke `payments.id` |
| `refund_number` | VARCHAR(30) | Nomor refund, UNIQUE |
| `amount` | DECIMAL(15,2) | Nominal pengembalian dana |
| `reason` | VARCHAR(500) | Alasan refund |
| `status` | VARCHAR(30) | Status refund |
| `processed_by` | BIGINT UNSIGNED NULL | FK ke `users.id` |
| `processed_at` | DATETIME NULL | Waktu diproses |
| `created_at` | DATETIME | Waktu dibuat |
| `updated_at` | DATETIME | Waktu diperbarui |

### **`refund_items`**

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `refund_id` | BIGINT UNSIGNED | FK ke `refunds.id` |
| `order_item_id` | BIGINT UNSIGNED | FK ke `order_items.id` |
| `quantity` | INT UNSIGNED | Jumlah item yang direfund |
| `amount` | DECIMAL(15,2) | Nominal refund item |

### **`refund_bank_details`**

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `refund_id` | BIGINT UNSIGNED | FK ke `refunds.id` |
| `bank_name` | VARCHAR(100) | Nama bank |
| `account_holder` | VARCHAR(150) | Nama pemilik rekening |
| `account_number` | VARCHAR(100) | Nomor rekening |
| `created_at` | DATETIME | Waktu dibuat |

Ketentuan:

* Riwayat pembayaran asli tidak boleh diubah atau dihapus karena terjadi refund.  
* Refund menjadi transaksi tersendiri yang merujuk ke pembayaran atau Order terkait.  
* Informasi rekening refund merupakan data sensitif dan hanya dapat diakses oleh pihak berwenang.  
* Proses refund dan penyesuaian nominal dicatat secara terpisah dari pembayaran awal.

## **9.11. Shipments**

Tabel `shipments` menyimpan informasi pengiriman, snapshot alamat, biaya pengiriman, persetujuan Customer, dan status pengiriman.

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `order_id` | BIGINT UNSIGNED | FK ke `orders.id`, UNIQUE |
| `shipment_number` | VARCHAR(30) | Nomor pengiriman, UNIQUE |
| `customer_address_id` | BIGINT UNSIGNED NULL | FK ke `customer_addresses.id` |
| `courier_code` | VARCHAR(50) NULL | Kode kurir |
| `service_code` | VARCHAR(50) NULL | Kode layanan |
| `tracking_number` | VARCHAR(100) NULL | Nomor resi |
| `shipping_cost` | DECIMAL(15,2) NULL | Biaya pengiriman yang ditawarkan Admin |
| `shipping_quote_status` | VARCHAR(30) | Status penawaran ongkir |
| `shipping_approval_status` | VARCHAR(30) | Status persetujuan Customer |
| `shipping_quoted_at` | DATETIME NULL | Waktu Admin memasukkan penawaran |
| `shipping_approved_at` | DATETIME NULL | Waktu biaya pengiriman disetujui |
| `shipping_approval_expires_at` | DATETIME NULL | Batas waktu persetujuan ongkir |
| `shipping_responded_at` | DATETIME NULL | Waktu keputusan Customer diterima/dicatat |
| `shipping_approval_recorded_by` | BIGINT UNSIGNED NULL | FK ke `users.id`, pihak yang mencatat keputusan |
| `recipient_name_snapshot` | VARCHAR(150) | Snapshot nama penerima |
| `recipient_phone_snapshot` | VARCHAR(30) | Snapshot nomor telepon penerima |
| `province_name_snapshot` | VARCHAR(100) | Snapshot provinsi |
| `regency_name_snapshot` | VARCHAR(100) | Snapshot kabupaten/kota |
| `district_name_snapshot` | VARCHAR(100) | Snapshot kecamatan |
| `village_name_snapshot` | VARCHAR(100) | Snapshot desa/kelurahan |
| `postal_code_snapshot` | VARCHAR(5) | Snapshot kode pos |
| `address_line_snapshot` | VARCHAR(500) | Snapshot detail alamat |
| `address_notes_snapshot` | VARCHAR(500) NULL | Snapshot petunjuk alamat |
| `latitude_snapshot` | DECIMAL(10,7) NULL | Snapshot koordinat lintang |
| `longitude_snapshot` | DECIMAL(10,7) NULL | Snapshot koordinat bujur |
| `package_weight_grams` | INT UNSIGNED NULL | Estimasi berat paket dalam gram |
| `package_length_cm` | DECIMAL(8,2) NULL | Estimasi panjang paket |
| `package_width_cm` | DECIMAL(8,2) NULL | Estimasi lebar paket |
| `package_height_cm` | DECIMAL(8,2) NULL | Estimasi tinggi paket |
| `shipment_status` | VARCHAR(30) | Status pengiriman |
| `shipped_at` | DATETIME NULL | Waktu paket diserahkan kepada kurir |
| `delivered_at` | DATETIME NULL | Waktu pengiriman dinyatakan terkirim |
| `created_at` | DATETIME | Waktu dibuat |
| `updated_at` | DATETIME | Waktu diperbarui |

### **Penawaran dan persetujuan biaya pengiriman**

Ketentuan:

* Pengecekan ongkir dilakukan secara manual oleh Admin.  
* Admin memilih kurir dan layanan, lalu memasukkan biaya pengiriman.  
* Integrasi API agregator atau ekspedisi tidak digunakan pada tahap awal.  
* Setelah Admin memasukkan penawaran ongkir, Customer harus menyetujui biaya tersebut sebelum final invoice diterbitkan.  
* Customer dapat menyetujui atau menolak biaya pengiriman melalui website.  
* Customer juga dapat menyampaikan keputusan melalui WhatsApp atau komunikasi di luar website. Dalam kondisi tersebut, Admin mencatat keputusan Customer ke sistem.  
* Admin tidak boleh menyetujui atau menolak biaya pengiriman atas inisiatif sendiri. Admin hanya mencatat keputusan yang benar-benar telah diberikan Customer.

### **Pencatatan keputusan Customer**

Kolom yang digunakan:

* `shipping_responded_at`: waktu keputusan Customer diterima atau dicatat ke sistem.  
* `shipping_approval_recorded_by`: ID user yang memasukkan keputusan ke sistem, dengan FK ke `users.id`.

Interpretasi:

* Jika `shipping_approval_recorded_by` merujuk kepada akun Customer, keputusan diberikan langsung oleh Customer melalui website.  
* Jika merujuk kepada akun Admin, keputusan Customer disampaikan di luar website, misalnya melalui WhatsApp, kemudian dicatat oleh Admin.  
* Identitas dan role user sudah cukup untuk mengetahui siapa yang mencatat keputusan. Tidak diperlukan kolom tambahan untuk source maupun channel.  
* Admin yang mencatat keputusan melalui WhatsApp tetap harus memastikan keputusan tersebut benar-benar berasal dari Customer.

### **Status penawaran ongkir**

`shipping_quote_status`:

* `PENDING`  
* `QUOTED`  
* `CONFIRMED`  
* `REJECTED`  
* `EXPIRED`

`shipping_approval_status`:

* `PENDING`  
* `APPROVED`  
* `REJECTED`  
* `EXPIRED`

Ketentuan:

* `PENDING`: menunggu penawaran atau keputusan sesuai tahap proses.  
* `QUOTED`: Admin telah memasukkan biaya pengiriman dan menunggu keputusan Customer.  
* `CONFIRMED` / `APPROVED`: Customer telah menyetujui biaya pengiriman.  
* `REJECTED`: Customer menolak biaya pengiriman sehingga Order dibatalkan.  
* `EXPIRED`: batas waktu persetujuan telah berakhir tanpa respons Customer.

Status penawaran dan persetujuan harus dijaga konsistensinya oleh Backend. Status persetujuan menjadi acuan apakah final invoice dapat diterbitkan.

### **Snapshot alamat**

* Informasi alamat penerima disalin dari `customer_addresses` ketika Order diproses.  
* Snapshot menjadi data alamat pengiriman yang otoritatif untuk transaksi tersebut.  
* Perubahan alamat Customer setelah transaksi tidak mengubah alamat pada Shipment yang sudah dibuat.

### **Estimasi berat dan dimensi paket**

Estimasi berat dan dimensi paket dihitung berdasarkan data SKU dan kuantitas barang.

**Berat produk:**

\[ W\_p \= \\sum (W\_{SKU} \\times Q) \]

**Dimensi paket:**

* Panjang paket \= panjang SKU terbesar \+ 1 cm.  
* Lebar paket \= lebar SKU terbesar \+ 1 cm.  
* Tinggi paket \= total tinggi seluruh SKU berdasarkan kuantitas \+ 1 cm.

Toleransi 1 cm digunakan untuk ruang tambahan dalam pengemasan.

**Estimasi berat bahan pengemasan:**

Pengemasan menggunakan kardus bekas mi instan yang tebal, bubble wrap sekitar 2–3 lapis, dan lakban.

Luas permukaan paket:

\[ A \= 2(PL \+ PT \+ LT) \]

Keterangan:

* (P) \= panjang paket dalam cm.  
* (L) \= lebar paket dalam cm.  
* (T) \= tinggi paket dalam cm.  
* (A) \= luas permukaan paket dalam cm².

Asumsi berat bahan:

* Kardus tebal: 0,06 gram/cm².  
* Bubble wrap: 0,02 gram/cm² per lapis.  
* Bubble wrap: 3 lapis.  
* Lakban dan bahan tambahan: 30 gram.

Berat bahan pengemasan:

\[ W\_k \= (A \\times 0{,}06) \+ (A \\times 0{,}02 \\times 3\) \+ 30 \]

Sehingga:

\[ W\_k \= (A \\times 0{,}12) \+ 30 \]

Total berat paket:

\[ W\_{total} \= W\_p \+ W\_k \]

Hasil estimasi disimpan sebagai snapshot pada Shipment. Nilai koefisien merupakan asumsi awal dan dapat dikalibrasi berdasarkan pengukuran paket aktual.

### **Status pengiriman**

Status Shipment membedakan paket yang sudah dikirim, sudah sampai, dan telah dikonfirmasi diterima Customer.

Ketentuan:

* `Shipped` berarti paket telah diserahkan kepada kurir.  
* `Delivered` berarti Admin telah memperbarui status berdasarkan informasi pengiriman dari kurir.  
* Setelah status `Delivered`, Customer mendapatkan permintaan konfirmasi penerimaan paket.  
* Jika Customer mengonfirmasi penerimaan, Shipment dan Order menjadi `Completed`.  
* Jika Customer tidak memberikan konfirmasi, sistem akan menyelesaikan Order secara otomatis setelah masa tunggu yang nantinya ditetapkan.  
* Durasi masa tunggu otomatis belum diputuskan.

### **Tracking**

* Admin memasukkan nomor resi secara manual.  
* Customer dapat membuka tautan tracking resmi kurir.  
* Integrasi API tracking belum digunakan pada tahap awal.  
* Struktur data tetap disiapkan agar integrasi dapat ditambahkan kemudian.

## **9.12. Shipment Items**

Tabel `shipment_items` menyimpan daftar item yang dikirim.

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `shipment_id` | BIGINT UNSIGNED | FK ke `shipments.id` |
| `order_item_id` | BIGINT UNSIGNED | FK ke `order_items.id` |
| `quantity` | INT UNSIGNED | Jumlah yang dikirim |

Ketentuan:

* Satu Order hanya memiliki satu Shipment pada rancangan awal.  
* Tidak ada pengiriman parsial atau pemecahan Shipment untuk satu Order.  
* Jumlah item yang dikirim harus sesuai dengan jumlah item yang harus dipenuhi dalam Order.

## **9.13. Shipment Status Logs**

Tabel `shipment_status_logs` menyimpan riwayat perubahan status pengiriman.

| Kolom | Tipe Data | Keterangan |
| :---- | :---- | :---- |
| `id` | BIGINT UNSIGNED | PK |
| `shipment_id` | BIGINT UNSIGNED | FK ke `shipments.id` |
| `status` | VARCHAR(30) | Status yang dicatat |
| `description` | VARCHAR(500) NULL | Keterangan perubahan status |
| `created_by` | BIGINT UNSIGNED NULL | FK ke `users.id`; NULL jika perubahan oleh sistem |
| `created_at` | DATETIME | Waktu perubahan |

Ketentuan:

* Riwayat status bersifat append-only.  
* Log tidak boleh diedit atau dihapus untuk mengubah riwayat transaksi.  
* Perubahan otomatis oleh sistem menggunakan `created_by` NULL.  
* Perubahan oleh Admin atau Customer mencatat user yang melakukan tindakan.

## **9.14. Aturan Integritas dan Relasi**

1. Satu Order memiliki satu Invoice.  
2. Satu Order memiliki satu Shipment.  
3. Satu Order dapat memiliki beberapa catatan Payment karena pembayaran barang dan ongkir dipisahkan.  
4. Pembayaran barang dan ongkir memiliki status serta metode pembayaran masing-masing.  
5. Snapshot harga dan produk pada `order_items` tidak berubah ketika data katalog diperbarui.  
6. Snapshot alamat pada `shipments` tidak berubah ketika Customer mengubah alamat.  
7. Final invoice hanya dapat diterbitkan setelah persetujuan ongkir diterima.  
8. Penolakan ongkir oleh Customer membatalkan Order.  
9. Tidak ada partial fulfilment atau split shipment pada tahap awal.  
10. Semua nominal uang menggunakan `DECIMAL(15,2)`, bukan FLOAT atau DOUBLE.  
11. Nomor telepon dan kode pos disimpan sebagai string.  
12. Foreign key menggunakan tipe data yang sama dengan primary key yang dirujuk.  
13. Data pembayaran dan refund harus mempertahankan riwayat transaksi asli.

## **9.15. Keputusan dan Hal yang Belum Diputuskan**

### **Disepakati**

* Satu Order \= satu Invoice \= satu Shipment.  
* Final invoice diterbitkan setelah Customer menyetujui ongkir.  
* Customer dapat menyetujui atau menolak ongkir melalui website.  
* Admin dapat mencatat keputusan Customer yang disampaikan melalui WhatsApp atau komunikasi di luar website.  
* Admin tidak boleh mengambil keputusan persetujuan ongkir atas inisiatif sendiri.  
* Pencatatan persetujuan menggunakan `shipping_responded_at` dan `shipping_approval_recorded_by`, tanpa kolom source atau channel.  
* Pembayaran barang dan ongkir dicatat terpisah.  
* Pembayaran COD dilakukan langsung oleh Customer kepada kurir.  
* Status COD menjadi `PAID_TO_COURIER` setelah Customer mengonfirmasi penerimaan paket dan pembayaran ongkir kepada kurir.  
* Pembayaran transfer memerlukan bukti dan verifikasi Admin.  
* `Shipped`, `Delivered`, dan `Completed` merupakan status yang berbeda.  
* Snapshot alamat, harga, dan data produk dipertahankan untuk riwayat transaksi.  
* Estimasi berat dan dimensi paket menggunakan rumus yang telah ditetapkan.

### **Belum diputuskan**

* Durasi batas waktu Customer untuk menyetujui atau menolak penawaran ongkir.  
* Durasi masa tunggu sebelum Order otomatis menjadi `Completed` setelah status `Delivered`.  
* Detail final daftar status Order, Invoice, Payment, dan Shipment beserta seluruh transisinya.

&nbsp;

## **10\. Preorder**

Preorder menggunakan satu proses bisnis yang sama. Perbedaan sumber barang atau waktu pemenuhan memengaruhi estimasi, bukan membentuk workflow Preorder yang berbeda.

Istilah Preorder digunakan pada UI dan komunikasi bisnis. Nama tabel internal yang digunakan adalah `preorders` dan `preorder_items`.

### **10.1 preorder\_events**

Menyimpan program atau periode Preorder.

Kolom:

* id BIGINT UNSIGNED PK.  
* name VARCHAR(191) NOT NULL.  
* description TEXT NULL.  
* starts\_at DATETIME NOT NULL.  
* ends\_at DATETIME NOT NULL.  
* estimated\_fulfillment\_at DATETIME NULL.  
* preorder\_deadline DATETIME NULL.  
* status VARCHAR(30) NOT NULL.  
* created\_at.  
* updated\_at.

Tahap harga Preorder disimpan melalui preorder\_price\_tiers, bukan melalui kolom DP.

Tidak ada kewajiban pembayaran DP atau cicilan yang dikelola sebagai mekanisme pembayaran Preorder pada rancangan awal. Apabila pelanggan menitipkan pembayaran sebelum barang tiba, pencatatannya perlu dibedakan dari pembayaran order final dan ditangani melalui rancangan transaksi titipan yang terpisah.

### **10.2 preorder\_event\_items**

Menghubungkan SKU dengan Preorder event.

Kolom:

* id BIGINT UNSIGNED PK.  
* preorder\_event\_id BIGINT UNSIGNED FK NOT NULL.  
* sku\_id BIGINT UNSIGNED FK NOT NULL.  
* is\_active BOOLEAN NOT NULL DEFAULT TRUE.  
* created\_at.  
* updated\_at.

UNIQUE (preorder\_event\_id, sku\_id).

### **Kapasitas Virtual Preorder**

Tabel `preorder_event_items` menyimpan kapasitas Preorder per SKU dalam satu event.

Tambahan kolom:

* `quota_quantity` DECIMAL(12,3)

Ketentuan:

1. Kapasitas ditentukan oleh Owner untuk setiap SKU dalam Preorder event.  
2. Kapasitas tidak boleh melebihi kuota publisher apabila informasi tersebut tersedia.  
3. Kuota publisher hanya menjadi referensi batas pengadaan, bukan stok fisik toko.  
4. Kuantitas Preorder aktif menggunakan data `preorder_items` sebagai dasar perhitungan pemakaian kuota.  
5. Sisa kuota untuk menerima Preorder baru dihitung dari kapasitas yang ditetapkan dikurangi kuantitas Preorder aktif yang masih menggunakan kuota.  
6. Pembatalan Preorder yang memenuhi kebijakan dapat mengembalikan kapasitas kuota.  
7. Penerimaan dan alokasi fisik tidak otomatis mengembalikan kuota untuk menerima Preorder baru. Kuota tetap terpakai oleh Preorder yang masih aktif.  
8. Kebutuhan virtual yang belum dipenuhi secara fisik harus dihitung terpisah dari sisa kuota untuk menerima Preorder baru.  
9. Kuantitas yang sudah diterima dan dialokasikan secara fisik tidak lagi dihitung sebagai kebutuhan virtual yang belum terpenuhi.  
10. Kuantitas yang sudah diterima tetapi belum dialokasikan tetap harus dapat ditelusuri sebagai stok fisik yang belum dialokasikan.  
11. Penambahan kuota hanya dapat dilakukan oleh Owner.  
12. Perubahan kuota dan pemakaian kuota harus dapat ditelusuri melalui Audit Log.

### **Hubungan Preorder dengan Inventori Fisik**

1. Preorder pelanggan sebelum penerimaan barang hanya menggunakan kapasitas virtual.  
2. Preorder tidak menambah atau mengurangi `inventory_stocks`.  
3. Setelah barang diterima secara fisik melalui Goods Receipt, stok masuk ke `inventory_stocks` sesuai kondisi barang.  
4. Barang yang diterima kemudian dapat dialokasikan kepada `preorder_items` melalui `stock_allocations`.  
5. Alokasi fisik menambah Reserved Preorder pada kondisi stok yang sesuai.  
6. Alokasi Preorder harus memiliki referensi `preorder_item_id` dan `goods_receipt_item_id`.  
7. Kuantitas yang sudah dialokasikan tidak lagi dihitung sebagai kebutuhan virtual yang belum dipenuhi.  
8. Barang yang dialokasikan tidak boleh dijual sebagai Ready Stock reguler.  
9. Barang yang sudah siap tetap dimasukkan pelanggan ke Cart Reguler secara manual.  
10. Cart Item Preorder mempertahankan referensi `preorder_item_id` dan snapshot harga Preorder.

&nbsp;

### **10.3 preorders**

Menyimpan pengajuan Preorder pelanggan.

Kolom:

* id BIGINT UNSIGNED PK.  
* preorder\_number VARCHAR(50) NOT NULL UNIQUE.  
* customer\_id BIGINT UNSIGNED FK NOT NULL.  
* preorder\_event\_id BIGINT UNSIGNED FK NULL.  
* status VARCHAR(40) NOT NULL.  
* preordered\_at DATETIME NOT NULL.  
* expires\_at DATETIME NULL.  
* notes TEXT NULL.  
* created\_at.  
* updated\_at.

Keterangan:

* Data ini merepresentasikan pengajuan Preorder, bukan penjualan final.  
* Preorder tidak otomatis membuat order atau invoice.  
* preorder\_event\_id dapat NULL untuk Preorder reguler yang tidak terikat event khusus.  
* Status mengatur tahapan pengadaan, penerimaan, alokasi, dan kesiapan checkout.  
* Satu proses Preorder digunakan untuk berbagai sumber barang. Estimasi waktu pemenuhan dapat berbeda berdasarkan ketersediaan dan sumber pengadaan.

### **10.4 preorder\_items**

Menyimpan rincian item Preorder dan snapshot harga.

Kolom:

* id BIGINT UNSIGNED PK.  
* preorder\_id BIGINT UNSIGNED FK NOT NULL.  
* sku\_id BIGINT UNSIGNED FK NOT NULL.  
* quantity DECIMAL(12,3) NOT NULL.  
* normal\_unit\_price DECIMAL(15,2) NOT NULL.  
* price\_tier\_id BIGINT UNSIGNED FK NULL.  
* quantity\_discount\_rule\_id BIGINT UNSIGNED FK NULL.  
* discount\_type VARCHAR(20) NULL.  
* discount\_value DECIMAL(15,2) NOT NULL DEFAULT 0\.  
* final\_unit\_price DECIMAL(15,2) NOT NULL.  
* subtotal DECIMAL(15,2) NOT NULL.  
* fulfillment\_status VARCHAR(30) NOT NULL.  
* created\_at.  
* updated\_at.

Keterangan:

* Harga dan diskon disimpan sebagai snapshot saat Preorder dikonfirmasi.  
* Perubahan harga tier atau aturan diskon setelahnya tidak mengubah harga Preorder.  
* Jika diskon kuantitas dihitung berdasarkan gabungan beberapa SKU, hasil perhitungan dan alokasi diskon ke item harus disimpan secara konsisten.  
* Jika satu Preorder dipenuhi secara bertahap, status pemenuhan harus dapat mencerminkan jumlah yang sudah diterima dan dialokasikan.

### **10.5 preorder\_batches**

Mengelompokkan pengadaan barang untuk memenuhi kebutuhan Preorder.

Kolom:

* id BIGINT UNSIGNED PK.  
* batch\_number VARCHAR(50) NOT NULL UNIQUE.  
* preorder\_event\_id BIGINT UNSIGNED FK NULL.  
* supplier\_id BIGINT UNSIGNED FK NOT NULL.  
* status VARCHAR(30) NOT NULL.  
* submitted\_at DATETIME NULL.  
* expected\_at DATETIME NULL.  
* notes TEXT NULL.  
* created\_at.  
* updated\_at.

Batch dapat digunakan untuk mengelompokkan kebutuhan pengadaan berdasarkan supplier dan periode.

### **10.6 preorder\_batch\_items**

Mencatat SKU dan jumlah yang diajukan dalam batch.

Kolom:

* id BIGINT UNSIGNED PK.  
* preorder\_batch\_id BIGINT UNSIGNED FK NOT NULL.  
* sku\_id BIGINT UNSIGNED FK NOT NULL.  
* quantity\_requested DECIMAL(12,3) NOT NULL.  
* quantity\_confirmed DECIMAL(12,3) NULL.  
* created\_at.  
* updated\_at.

Pengajuan batch harus dapat ditelusuri ke kebutuhan Preorder pelanggan. Hubungan rinci antara batch item dan preorder item perlu menggunakan tabel penghubung apabila satu batch memenuhi banyak Preorder atau satu Preorder dipenuhi dari beberapa batch.

Constraint dan validasi service harus mencegah jumlah yang dialokasikan melebihi jumlah Preorder yang memenuhi syarat.

### **10.7 Hubungan Preorder dengan Pengadaan dan Inventori**

Alur konseptual:

1. Pelanggan mengajukan Preorder.  
2. Sistem menyimpan item, kuantitas, harga, dan diskon sebagai snapshot.  
3. Kapasitas stok virtual atau komitmen pengadaan diperbarui.  
4. Toko mengelompokkan kebutuhan ke dalam batch pengadaan.  
5. Pengadaan dilakukan kepada supplier.  
6. Barang diterima secara fisik dan dicatat melalui goods receipt.  
7. Stok fisik bertambah pada inventory\_stocks.on\_hand.  
8. Barang yang diterima dialokasikan untuk preorder item melalui stock\_allocations.  
9. inventory\_stocks.reserved bertambah sesuai jumlah alokasi aktif.  
10. Preorder yang telah siap diinformasikan kepada pelanggan.  
11. Pelanggan memasukkan item Preorder yang sudah siap ke keranjang pembelian dan melakukan checkout.  
12. Setelah checkout dan pembayaran berhasil sesuai aturan transaksi, stok fisik dan alokasi diperbarui serta order menjadi transaksi final.

Ketentuan:

* Barang yang dialokasikan tidak boleh dijual sebagai stok reguler.  
* Menambahkan barang Preorder ke keranjang pembelian tidak melepaskan alokasi stok.  
* Jika checkout tidak diselesaikan, alokasi tetap berlaku selama masa kesiapan dan kebijakan alokasi masih valid.  
* Pembatalan atau kedaluwarsa Preorder harus melepaskan alokasi sesuai kebijakan.  
* Penerimaan sebagian hanya mengubah pemenuhan untuk kuantitas yang benar-benar diterima dan dialokasikan.  
* Harga Preorder tidak dihitung ulang saat checkout.  
* Preorder yang belum tiba atau belum siap tidak dapat dimasukkan ke checkout pembelian final.

## **11\. Pengguna, Role, Permission, dan Autentikasi**

Bagian ini menyimpan identitas akun, kredensial autentikasi, pengaturan keamanan, hak akses, dan riwayat aktivitas.

Tabel inti:

* users  
* roles  
* permissions  
* user\_roles  
* role\_permissions  
* user\_authenticators  
* user\_recovery\_codes  
* owner\_emergency\_access\_credentials  
* login\_activity\_logs  
* user\_activity\_logs  
* audit\_logs

Semua primary key dan foreign key menggunakan BIGINT UNSIGNED.

### **11.1 users**

Menyimpan akun pelanggan, Admin, dan Owner.

Kolom konseptual:

* id BIGINT UNSIGNED PK.  
* name VARCHAR(191) NOT NULL.  
* email VARCHAR(191) NULL.  
* phone VARCHAR(50) NULL.  
* password VARCHAR(255) NULL.  
* google\_subject\_id VARCHAR(191) NULL.  
* email\_verified\_at DATETIME NULL.  
* phone\_verified\_at DATETIME NULL.  
* account\_status VARCHAR(30) NOT NULL.  
* last\_login\_at DATETIME NULL.  
* created\_at.  
* updated\_at.  
* deleted\_at NULL.

Ketentuan:

* Pengguna harus memiliki minimal satu identifier login: email atau nomor HP.  
* Email tidak wajib apabila pengguna sudah memiliki nomor HP.  
* Jika pengguna memiliki email dan nomor HP, keduanya dapat digunakan sebagai identifier login.  
* Email dan nomor HP harus dinormalisasi sebelum disimpan dan diperiksa keunikannya.  
* Email dan nomor HP yang terisi harus memiliki unique constraint sesuai aturan normalisasi yang diterapkan.  
* password menyimpan password hash, bukan password asli.  
* password dapat NULL untuk akun yang hanya menggunakan Google Sign-In, selama kebijakan autentikasi akun mengizinkan.  
* google\_subject\_id menyimpan identifier unik pengguna dari Google, bukan password atau access token.  
* Google Sign-In hanya digunakan untuk pelanggan. Admin dan Owner tidak menggunakan Google OAuth untuk login normal.  
* Email dan nomor HP tidak otomatis dianggap terverifikasi hanya karena tersimpan.  
* Mekanisme dan kebijakan verifikasi email/nomor HP ditetapkan pada implementasi autentikasi.  
* Status akun harus membedakan akun aktif, nonaktif, diblokir, atau status lain yang diperlukan.  
* Penghapusan akun tidak boleh menghapus riwayat transaksi dan audit yang masih wajib dipertahankan.  
* Apabila tabel profil pelanggan dan identitas akun perlu dipisahkan pada implementasi, hubungan tetap menggunakan users.id sebagai identitas akun utama.

### **11.2 roles**

Menyimpan daftar role.

Kolom:

* id BIGINT UNSIGNED PK.  
* name VARCHAR(100) NOT NULL UNIQUE.  
* description TEXT NULL.  
* created\_at.  
* updated\_at.

Contoh role:

* Owner.  
* Admin Invoice & Payment.  
* Admin Warehouse.  
* Customer.

### **11.3 permissions**

Menyimpan daftar permission secara granular.

Kolom:

* id BIGINT UNSIGNED PK.  
* name VARCHAR(150) NOT NULL UNIQUE.  
* description TEXT NULL.  
* created\_at.  
* updated\_at.

Permission digunakan untuk membatasi tindakan tertentu, bukan sekadar menyembunyikan menu pada UI.

### **11.4 user\_roles**

Menghubungkan pengguna dengan role.

Kolom:

* user\_id BIGINT UNSIGNED FK.  
* role\_id BIGINT UNSIGNED FK.

Gunakan composite primary key (user\_id, role\_id).

### **11.5 role\_permissions**

Menghubungkan role dengan permission.

Kolom:

* role\_id BIGINT UNSIGNED FK.  
* permission\_id BIGINT UNSIGNED FK.

Gunakan composite primary key (role\_id, permission\_id).

### **11.6 user\_authenticators**

Menyimpan metode autentikasi tambahan milik pengguna, terutama TOTP.

Kolom konseptual:

* id BIGINT UNSIGNED PK.  
* user\_id BIGINT UNSIGNED FK NOT NULL.  
* authenticator\_type VARCHAR(30) NOT NULL.  
* secret\_encrypted TEXT NULL.  
* is\_enabled BOOLEAN NOT NULL DEFAULT FALSE.  
* confirmed\_at DATETIME NULL.  
* last\_used\_at DATETIME NULL.  
* created\_at.  
* updated\_at.

Ketentuan:

* TOTP digunakan sebagai metode autentikasi dua faktor berbasis aplikasi authenticator.  
* Secret TOTP harus dienkripsi saat disimpan dan tidak boleh disimpan sebagai teks biasa.  
* Secret hanya boleh diproses oleh backend yang berwenang.  
* Secret tidak boleh ditampilkan kembali setelah proses pendaftaran authenticator selesai.  
* Proses aktivasi TOTP harus memvalidasi kode pertama sebelum status autentikator diaktifkan.  
* Admin dan Owner wajib menggunakan TOTP untuk login normal.  
* Pelanggan dapat mengaktifkan TOTP secara opsional dan sangat dianjurkan.  
* TOTP tidak memerlukan layanan pengiriman OTP melalui SMS, email, atau WhatsApp. Kode dibuat oleh aplikasi authenticator.  
* Penggantian atau penghapusan authenticator harus melalui proses verifikasi yang sesuai.  
* Apabila satu pengguna kelak mendukung beberapa perangkat authenticator, struktur tabel harus dapat mengakomodasinya tanpa mengubah identitas akun.

### **11.7 user\_recovery\_codes**

Menyimpan recovery codes untuk pemulihan akses TOTP.

Kolom konseptual:

* id BIGINT UNSIGNED PK.  
* user\_id BIGINT UNSIGNED FK NOT NULL.  
* code\_hash VARCHAR(255) NOT NULL.  
* used\_at DATETIME NULL.  
* created\_at.

Ketentuan:

* Recovery codes dibuat ketika pengguna mengaktifkan TOTP atau melakukan regenerasi.  
* Kode ditampilkan kepada pengguna hanya satu kali saat dibuat.  
* Sistem hanya menyimpan hash recovery code, bukan kode asli.  
* Setiap recovery code hanya dapat digunakan satu kali.  
* Kode yang sudah digunakan tidak dapat digunakan kembali.  
* Regenerasi recovery codes harus membatalkan kode lama yang belum digunakan.  
* Penggunaan recovery code harus tercatat dalam log keamanan.  
* Pengguna perlu diberi instruksi untuk menyimpan recovery codes di tempat aman dan terpisah dari perangkat authenticator.

### **11.8 owner\_emergency\_access\_credentials**

Menyimpan kredensial pemulihan darurat khusus Owner.

Kolom konseptual:

* id BIGINT UNSIGNED PK.  
* user\_id BIGINT UNSIGNED FK NOT NULL.  
* credential\_hash VARCHAR(255) NOT NULL.  
* is\_active BOOLEAN NOT NULL DEFAULT TRUE.  
* last\_used\_at DATETIME NULL.  
* rotated\_at DATETIME NULL.  
* created\_at.  
* updated\_at.

Ketentuan:

* Emergency Owner Access merupakan mekanisme pemulihan darurat khusus Owner apabila metode autentikasi normal tidak dapat digunakan, misalnya perangkat authenticator hilang atau rusak.  
* Mekanisme ini bukan jalur login sehari-hari dan bukan pengganti TOTP pada login normal.  
* Emergency Owner Access tidak menjadi bypass umum untuk seluruh akun Admin.  
* Nama atau identifier khusus dan detail akses darurat ditentukan secara privat oleh Owner. Nilai aktualnya tidak ditulis di dokumentasi publik maupun source code.  
* Kredensial rahasia disimpan dalam bentuk hash yang aman.  
* Secret tidak boleh disimpan dalam repository, source code, konfigurasi publik, atau log.  
* Jalur atau identifier khusus bukan satu-satunya pengamanan. Keamanan tetap harus bergantung pada kekuatan secret, pembatasan percobaan, pemantauan, dan audit.  
* Percobaan akses darurat harus dibatasi dengan rate limiting yang ketat dan dicatat.  
* Penggunaan Emergency Owner Access harus menghasilkan audit event khusus.  
* Setelah digunakan, kredensial harus dievaluasi untuk rotasi atau pencabutan sebelum mekanisme digunakan kembali.  
* Kredensial pemulihan harus disimpan secara aman dan terpisah dari perangkat utama.  
* Detail teknis final, termasuk mekanisme rotasi dan proses verifikasi, harus ditetapkan sebelum implementasi.

### **11.9 login\_activity\_logs**

Mencatat aktivitas autentikasi.

Kolom konseptual:

* id BIGINT UNSIGNED PK.  
* user\_id BIGINT UNSIGNED FK NULL.  
* identifier\_used VARCHAR(191) NULL.  
* login\_method VARCHAR(40) NOT NULL.  
* status VARCHAR(30) NOT NULL.  
* ip\_address VARCHAR(45) NULL.  
* user\_agent TEXT NULL.  
* failure\_reason VARCHAR(100) NULL.  
* created\_at.

Keterangan:

* Mencatat login berhasil dan gagal.  
* Mencatat metode login, misalnya password, Google Sign-In, TOTP, recovery code, atau Emergency Owner Access.  
* Percobaan login yang gagal sebelum identitas akun diketahui tetap dapat dicatat dengan user\_id \= NULL.  
* Hindari menyimpan password, kode TOTP, recovery code asli, atau secret autentikasi di log.  
* Informasi IP address dan user agent digunakan untuk kebutuhan keamanan dan investigasi dengan memperhatikan kebijakan privasi.  
* Log login tidak boleh diubah atau dihapus sembarangan.

### **11.10 user\_activity\_logs**

Mencatat aktivitas pengguna yang relevan dengan operasional aplikasi.

Kolom konseptual:

* id BIGINT UNSIGNED PK.  
* user\_id BIGINT UNSIGNED FK NULL.  
* action VARCHAR(100) NOT NULL.  
* entity\_type VARCHAR(100) NULL.  
* entity\_id BIGINT UNSIGNED NULL.  
* description TEXT NULL.  
* created\_at.

Aktivitas yang dapat dicatat meliputi perubahan profil, perubahan pengaturan keamanan, perubahan akun, dan tindakan operasional yang relevan.

### **11.11 audit\_logs**

Mencatat aktivitas penting yang membutuhkan jejak audit.

Kolom konseptual:

* id BIGINT UNSIGNED PK.  
* actor\_user\_id BIGINT UNSIGNED FK NULL.  
* action VARCHAR(100) NOT NULL.  
* entity\_type VARCHAR(100) NOT NULL.  
* entity\_id BIGINT UNSIGNED NULL.  
* before\_data JSON NULL.  
* after\_data JSON NULL.  
* ip\_address VARCHAR(45) NULL.  
* created\_at.

Aktivitas yang perlu diaudit mencakup:

* Perubahan stok.  
* Verifikasi pembayaran.  
* Pencatatan titipan pembayaran.  
* Refund.  
* Perubahan supplier.  
* Perubahan status order dan Preorder.  
* Perubahan harga dan data finansial.  
* Perubahan role dan permission.  
* Penonaktifan akun.  
* Reset atau perubahan autentikasi Admin.  
* Penggunaan recovery code.  
* Penggunaan Emergency Owner Access.  
* Perubahan konfigurasi keamanan.

Ketentuan:

* Log transaksi, stok, dan finansial bersifat permanen sesuai kebijakan retensi.  
* Log autentikasi dan aktivitas keamanan memiliki kebijakan retensi tersendiri.  
* Log tidak dihapus secara cascade.  
* Koreksi dilakukan melalui entri baru, bukan mengubah jejak lama.  
* Akses terhadap log dibatasi sesuai role dan dicatat.  
* Owner memiliki akses audit sesuai kewenangannya. Admin operasional tidak otomatis memiliki akses ke seluruh audit log.

### **Tambahan Aktivitas yang Dicatat dalam Audit Log**

Aktivitas inventori yang wajib dicatat:

* Perubahan saldo Good Condition dan Defect.  
* Manual Stock Movement, termasuk input historis.  
* Aktivasi dan deaktivasi Stock Opname Mode.  
* Pemilihan cakupan dan dimulainya Stock Opname.  
* Pengisian hasil penghitungan fisik.  
* Penghitungan ulang dan alasannya.  
* Submit, penutupan, dan pembatalan sesi Stock Opname.  
* Pembuatan dan persetujuan Stock Adjustment.  
* Assembly dan Breakdown.  
* Perubahan kondisi stok.  
* Pembuatan, penyelesaian, pembatalan, dan pelepasan alokasi stok.  
* Perubahan kapasitas virtual Preorder.

Audit Log harus menyimpan aktor, waktu tindakan, entitas yang terdampak, serta data sebelum dan sesudah perubahan apabila relevan.

&nbsp;

## **12\. Notifikasi, Review, dan Katalog PDF**

Tabel:

* notifications  
* notification\_recipients  
* notification\_segments bila segmentasi perlu disimpan.  
* product\_reviews  
* review\_moderation\_logs  
* catalog\_documents  
* catalog\_document\_items  
* catalog\_templates bila template dikelola dalam aplikasi.

Semua primary key dan foreign key menggunakan BIGINT UNSIGNED.

Katalog PDF menyimpan snapshot data dan media yang digunakan saat file dibuat.

Review harus dapat ditelusuri ke pelanggan dan produk yang relevan. Moderasi review dicatat dalam log tersendiri.

Notifikasi terkait keamanan akun dapat mencakup pemberitahuan perubahan kredensial, pengaktifan atau penonaktifan TOTP, penggunaan recovery code, dan aktivitas pemulihan darurat. Kanal pengiriman notifikasi mengikuti layanan yang tersedia dan tidak mengasumsikan adanya layanan SMS atau WhatsApp berbayar.

## **13\. Akuntansi, Pajak, dan Zakat**

Tabel konseptual:

* financial\_accounts  
* financial\_transactions  
* financial\_transaction\_lines  
* expense\_categories  
* tax\_profiles  
* tax\_periods  
* tax\_payments  
* tax\_withholding\_documents  
* tax\_documents  
* zakat\_settings  
* zakat\_valuations  
* zakat\_payments

Semua primary key dan foreign key menggunakan BIGINT UNSIGNED.

Detail operasional berada di 10-finance-tax-and-zakat.md.

Harga produk yang ditampilkan kepada pelanggan sudah termasuk pajak sesuai kebijakan harga. Tidak ada penambahan pajak lagi saat checkout hanya karena pajak sudah termasuk dalam harga. Pencatatan akuntansi dan pelaporan tetap mengikuti ketentuan yang berlaku.

## **14\. Constraint dan Indeks**

### **14.1 Indeks yang Perlu Dipertimbangkan**

* Unique untuk kode SKU dan nomor order.  
* Index pada seluruh foreign key.  
* Index pencarian judul, ISBN, SKU, dan relasi katalog sesuai kebutuhan.  
* Unique (sku\_id) pada inventory\_stocks.  
* Index inventory\_movements berdasarkan SKU dan waktu.  
* Composite index campaign (channel\_code, starts\_at, ends\_at, status).  
* Composite index harga tier (preorder\_event\_id, sku\_id, starts\_at, ends\_at).  
* Index quantity discount berdasarkan quantity\_discount\_rule\_id.  
* Index transaksi berdasarkan customer, tanggal, status, dan channel.  
* Index Preorder berdasarkan customer, event, dan status.  
* Index pengadaan berdasarkan supplier, status, dan tanggal.  
* Index penerimaan berdasarkan purchase order dan tanggal.  
* Index log berdasarkan waktu dan aktor.  
* Unique (variant\_attribute\_id, value) pada variant\_attribute\_values.  
* Index pada product\_variant\_attributes berdasarkan variant\_attribute\_id.  
* Index pada sku\_variant\_values berdasarkan variant\_attribute\_value\_id.  
* Index pada product\_series berdasarkan series\_id.  
* Index pada product\_languages berdasarkan language\_id.  
* Index media berdasarkan product\_id dan media\_id pada product\_media.  
* Unique untuk email dan nomor HP yang terisi setelah normalisasi.  
* Unique untuk google\_subject\_id apabila terisi.  
* Index user\_authenticators berdasarkan user\_id dan status.  
* Index user\_recovery\_codes berdasarkan user\_id dan status penggunaan.  
* Index login\_activity\_logs berdasarkan user\_id, status, dan waktu.  
* Index audit\_logs berdasarkan aktor, entitas, dan waktu.

### **14.2 Constraint Bisnis**

* Quantity harus positif untuk transaksi normal.  
* Harga dan nominal uang tidak negatif kecuali jenis transaksi secara eksplisit mengizinkan nilai koreksi.  
* Tanggal akhir harus lebih besar dari tanggal mulai.  
* SKU campaign tidak boleh overlap pada channel yang sama.  
* Tier harga Preorder untuk SKU dan event yang sama tidak boleh overlap.  
* Tier diskon dalam satu aturan tidak boleh overlap.  
* Satu checkout dapat menggabungkan item reguler dan item Preorder yang sudah siap.  
* Satu order item hanya memiliki satu sumber fulfillment aktif.  
* Item Preorder harus berasal dari Preorder yang valid dan siap checkout.  
* Stock reservation tidak boleh melebihi available stock.  
* Stok fisik tidak boleh negatif.  
* reserved tidak boleh melebihi on\_hand.  
* Penerimaan barang tidak boleh melebihi kuantitas yang dapat diterima sesuai kebijakan purchase order.  
* Alokasi stok tidak boleh melebihi jumlah barang yang diterima dan jumlah Preorder yang belum terpenuhi.  
* Publisher availability atau stok supplier tidak otomatis menjadi stok fisik toko.  
* Komponen bundle tidak boleh menghasilkan circular dependency.  
* Perubahan saldo stok dan ledger harus atomik.  
* Data transaksi dan audit tidak dihapus secara cascade.  
* Satu SKU tidak boleh memiliki lebih dari satu nilai variant untuk atribut yang sama.  
* Nilai variant SKU harus berasal dari atribut yang telah ditetapkan pada Product Master.  
* Kombinasi nilai variant dalam satu Product Master tidak boleh menghasilkan SKU duplikat.  
* Satu SKU dapat memiliki beberapa atribut variant sekaligus.  
* Spesifikasi fisik SKU tidak harus berbeda untuk setiap kombinasi variant.  
* Setiap akun harus memiliki minimal satu identifier login yang valid, yaitu email atau nomor HP.  
* Email dan nomor HP yang digunakan sebagai identifier login harus unik setelah normalisasi.  
* Password tidak boleh disimpan dalam bentuk teks biasa.  
* Secret TOTP tidak boleh disimpan tanpa perlindungan enkripsi.  
* Recovery code tidak boleh disimpan dalam bentuk teks biasa dan hanya dapat digunakan satu kali.  
* Admin dan Owner harus memiliki TOTP aktif untuk login normal.  
* Pelanggan boleh menggunakan TOTP secara opsional.  
* Emergency Owner Access hanya berlaku untuk pemulihan darurat Owner, bukan jalur login normal.  
* Penggunaan Emergency Owner Access harus dibatasi, dipantau, dan diaudit.  
* Reset autentikasi Admin harus melalui kewenangan Owner dan tercatat dalam audit.  
* Log autentikasi dan audit tidak boleh menyimpan password, secret TOTP, atau recovery code asli.  
* Constraint yang melibatkan interval waktu, jumlah lintas beberapa baris, kombinasi variant, status beberapa tabel, atau proses autentikasi harus dijamin melalui service transaction, locking, dan validasi backend yang sesuai, bukan hanya mengandalkan unique index.

## **15\. Calculated vs Stored**

### **15.1 Calculated**

* Available stock \= on\_hand \- reserved.  
* Age Group filter dari age\_min dan age\_max.  
* Persentase diskon dari nominal diskon dan harga normal.  
* Harga Marketplace dari harga dasar dan konfigurasi fee melalui backend function.  
* Berat volumetrik dari dimensi paket.  
* Estimasi biaya \= HPP \+ biaya operasional global.  
* Total kuantitas untuk menentukan quantity discount dari SKU yang termasuk dalam aturan yang sama.  
* Estimasi pemenuhan Preorder berdasarkan informasi pengadaan dan penerimaan.  
* Status apakah email atau nomor HP dapat digunakan sebagai identifier login berdasarkan data akun.  
* Validitas kode TOTP berdasarkan secret, waktu, dan kebijakan toleransi waktu.  
* Validitas recovery code berdasarkan hash dan status penggunaan.

### **15.2 Stored**

* HPP rata-rata tertimbang terkini.  
* Harga normal per channel.  
* Nominal diskon campaign.  
* Harga tier Preorder.  
* Aturan quantity discount.  
* Snapshot harga order.  
* Snapshot harga dan diskon Preorder.  
* Stok on\_hand dan reserved sebagai saldo operasional yang dijaga konsisten dengan ledger.  
* Acquisition price aktual per item pengadaan dan penerimaan.  
* Jumlah barang yang sudah dialokasikan untuk Preorder.  
* Status dan riwayat transaksi.  
* Spesifikasi fisik masing-masing SKU.  
* Kombinasi nilai variant masing-masing SKU.  
* Password dalam bentuk hash.  
* Secret TOTP dalam bentuk terenkripsi.  
* Recovery code dalam bentuk hash.  
* Kredensial Emergency Owner Access dalam bentuk hash.  
* Status aktivasi dan riwayat penggunaan metode autentikasi.  
* Riwayat login dan audit.

Marketplace fee dan estimasi biaya operasional dihitung menggunakan backend functions. Tidak dibuat tabel marketplace\_fee\_rules pada rancangan saat ini. Apabila hasil perhitungan diperlukan untuk transaksi atau laporan historis, nilai yang relevan disimpan sebagai snapshot.

## **16\. Migrasi Data Legacy**

Migrasi dilakukan bertahap:

1. Inventarisasi seluruh tabel dan kolom lama.  
2. Identifikasi arti setiap kolom.  
3. Tandai data master, SKU, transaksi, turunan, catatan, dan kolom yang tidak digunakan.  
4. Normalisasi publisher, brand, product, SKU, contributor, series, dan taxonomy.  
5. Validasi duplikasi ISBN/SKU.  
6. Validasi stok terhadap catatan transaksi.  
7. Migrasikan transaksi beserta snapshot yang tersedia.  
8. Simpan mapping ID lama ke ID baru.  
9. Jalankan rekonsiliasi jumlah record dan nilai penting.  
10. Uji laporan sebelum sistem lama dihentikan.

Tabel mapping migrasi yang disarankan:

**legacy\_id\_mappings:**

* id BIGINT UNSIGNED PK.  
* source\_table VARCHAR(100) NOT NULL.  
* legacy\_id VARCHAR(100) NOT NULL.  
* target\_table VARCHAR(100) NOT NULL.  
* target\_id BIGINT UNSIGNED NOT NULL.  
* migration\_status VARCHAR(30) NOT NULL.  
* notes TEXT NULL.  
* created\_at.  
* Unique (source\_table, legacy\_id, target\_table).

legacy\_id disimpan sebagai VARCHAR agar dapat menampung ID lama yang mungkin berupa angka maupun kode teks.

Migrasi variant perlu memperhatikan:

* Atribut format, warna, dan motif yang sebelumnya tersimpan sebagai kolom atau teks perlu dipetakan ke variant\_attributes dan variant\_attribute\_values.  
* Kombinasi nilai variant perlu dihubungkan ke SKU melalui sku\_variant\_values.  
* Physical Format tidak dimigrasikan sebagai taxonomy.  
* Spesifikasi fisik seperti cover, GSM, binding, halaman, bentuk, orientasi, dimensi, dan berat dipetakan ke kolom skus yang sesuai.  
* Data spesifikasi yang belum diketahui tetap NULL, bukan diisi dengan asumsi.

Migrasi akun dan autentikasi perlu memperhatikan:

* Email dan nomor HP lama dinormalisasi sebelum dimasukkan ke users.  
* Akun yang tidak memiliki email maupun nomor HP harus ditinjau dan diselesaikan sebelum dapat menggunakan autentikasi baru.  
* Password lama tidak boleh dipindahkan sebagai teks biasa.  
* Jika format hash lama tidak sesuai, pengguna harus melalui proses pengaturan ulang password yang aman.  
* Akun Google lama perlu dipetakan menggunakan identifier Google yang stabil, bukan hanya mengandalkan kecocokan nama.  
* Secret TOTP dan recovery codes tidak boleh dibuat dari data legacy yang tidak diketahui keamanannya.  
* Admin dan Owner harus menjalani proses aktivasi TOTP sebelum menggunakan login normal pada sistem baru.  
* Log lama dipertahankan sesuai kebutuhan audit dan kebijakan retensi.

## **17\. ERD Konseptual**

ERD berikut menggambarkan relasi domain utama. Ini bukan keseluruhan ERD final.

erDiagram

&nbsp;&nbsp;&nbsp;&nbsp;PUBLISHING\_GROUPS \|\|--o{ PUBLISHERS : contains

&nbsp;&nbsp;&nbsp;&nbsp;PUBLISHERS \|\|--o{ BRANDS : owns

&nbsp;&nbsp;&nbsp;&nbsp;BRANDS \|\|--o{ PRODUCTS : labels

&nbsp;&nbsp;&nbsp;&nbsp;PRODUCTS \|\|--o{ SKUS : has

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;PRODUCTS \|\|--o{ PRODUCT\_CONTRIBUTORS : credits

&nbsp;&nbsp;&nbsp;&nbsp;CONTRIBUTORS \|\|--o{ PRODUCT\_CONTRIBUTORS : participates

&nbsp;&nbsp;&nbsp;&nbsp;CONTRIBUTOR\_ROLES \|\|--o{ PRODUCT\_CONTRIBUTORS : defines

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;PRODUCTS \|\|--o{ PRODUCT\_SERIES : belongs

&nbsp;&nbsp;&nbsp;&nbsp;SERIES \|\|--o{ PRODUCT\_SERIES : contains

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;PRODUCTS \|\|--o{ PRODUCT\_LANGUAGES : uses

&nbsp;&nbsp;&nbsp;&nbsp;LANGUAGES \|\|--o{ PRODUCT\_LANGUAGES : identifies

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;PRODUCTS \|\|--o{ PRODUCT\_TAXONOMIES : classified

&nbsp;&nbsp;&nbsp;&nbsp;TAXONOMIES \|\|--o{ PRODUCT\_TAXONOMIES : assigns

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;PRODUCTS \|\|--o{ PRODUCT\_VARIANT\_ATTRIBUTES : uses

&nbsp;&nbsp;&nbsp;&nbsp;VARIANT\_ATTRIBUTES \|\|--o{ PRODUCT\_VARIANT\_ATTRIBUTES : assigned

&nbsp;&nbsp;&nbsp;&nbsp;VARIANT\_ATTRIBUTES \|\|--o{ VARIANT\_ATTRIBUTE\_VALUES : has

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ SKU\_VARIANT\_VALUES : selects

&nbsp;&nbsp;&nbsp;&nbsp;VARIANT\_ATTRIBUTE\_VALUES \|\|--o{ SKU\_VARIANT\_VALUES : selected

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;PRODUCTS \|\|--o{ PRODUCT\_MEDIA : displays

&nbsp;&nbsp;&nbsp;&nbsp;MEDIA \|\|--o{ PRODUCT\_MEDIA : stores

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o\| SKU\_MEDIA : displays

&nbsp;&nbsp;&nbsp;&nbsp;MEDIA \|\|--o{ SKU\_MEDIA : stores

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ SKU\_COMPONENTS : contains

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ SKU\_COMPONENTS : component

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ SKU\_CHANNEL\_PRICES : priced

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o\| SKU\_PRICE\_REFERENCES : references

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;PRICE\_CAMPAIGNS \|\|--o{ PRICE\_CAMPAIGN\_ITEMS : contains

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ PRICE\_CAMPAIGN\_ITEMS : discounted

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;PREORDER\_EVENTS \|\|--o{ PREORDER\_PRICE\_TIERS : defines

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ PREORDER\_PRICE\_TIERS : priced

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;QUANTITY\_DISCOUNT\_RULES \|\|--o{ QUANTITY\_DISCOUNT\_ITEMS : includes

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ QUANTITY\_DISCOUNT\_ITEMS : qualifies

&nbsp;&nbsp;&nbsp;&nbsp;QUANTITY\_DISCOUNT\_RULES \|\|--o{ QUANTITY\_DISCOUNT\_TIERS : defines

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o\| INVENTORY\_STOCKS : stocked

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ INVENTORY\_MOVEMENTS : moves

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;SUPPLIERS \|\|--o{ PURCHASE\_ORDERS : receives

&nbsp;&nbsp;&nbsp;&nbsp;PURCHASE\_ORDERS \|\|--o{ PURCHASE\_ORDER\_ITEMS : contains

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ PURCHASE\_ORDER\_ITEMS : purchased

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;PURCHASE\_ORDERS \|\|--o{ GOODS\_RECEIPTS : fulfilled

&nbsp;&nbsp;&nbsp;&nbsp;GOODS\_RECEIPTS \|\|--o{ GOODS\_RECEIPT\_ITEMS : contains

&nbsp;&nbsp;&nbsp;&nbsp;PURCHASE\_ORDER\_ITEMS \|\|--o{ GOODS\_RECEIPT\_ITEMS : received

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;CUSTOMERS \|\|--o{ PREORDERS : makes

&nbsp;&nbsp;&nbsp;&nbsp;PREORDERS \|\|--o{ PREORDER\_ITEMS : contains

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ PREORDER\_ITEMS : ordered

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;PREORDER\_EVENTS \|\|--o{ PREORDERS : organises

&nbsp;&nbsp;&nbsp;&nbsp;PREORDER\_EVENTS \|\|--o{ PREORDER\_EVENT\_ITEMS : offers

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ PREORDER\_EVENT\_ITEMS : included

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;PREORDER\_BATCHES \|\|--o{ PREORDER\_BATCH\_ITEMS : contains

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ PREORDER\_BATCH\_ITEMS : requested

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;PREORDER\_ITEMS \|\|--o{ STOCK\_ALLOCATIONS : allocated

&nbsp;&nbsp;&nbsp;&nbsp;GOODS\_RECEIPT\_ITEMS \|\|--o{ STOCK\_ALLOCATIONS : supplies

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;CUSTOMERS \|\|--o{ ORDERS : places

&nbsp;&nbsp;&nbsp;&nbsp;ORDERS \|\|--o{ ORDER\_ITEMS : contains

&nbsp;&nbsp;&nbsp;&nbsp;SKUS \|\|--o{ ORDER\_ITEMS : ordered

&nbsp;&nbsp;&nbsp;&nbsp;PREORDER\_ITEMS \|\|--o{ ORDER\_ITEMS : converts

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;ORDERS \|\|--o{ INVOICES : billed

&nbsp;&nbsp;&nbsp;&nbsp;ORDERS \|\|--o{ PAYMENTS : receives

&nbsp;&nbsp;&nbsp;&nbsp;ORDERS \|\|--o{ SHIPMENTS : ships

&nbsp;&nbsp;&nbsp;&nbsp;SHIPMENTS \|\|--o{ SHIPMENT\_ITEMS : contains

&nbsp;&nbsp;&nbsp;&nbsp;ORDER\_ITEMS \|\|--o{ SHIPMENT\_ITEMS : fulfils

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;USERS \|\|--o{ USER\_ROLES : assigned

&nbsp;&nbsp;&nbsp;&nbsp;ROLES \|\|--o{ USER\_ROLES : has

&nbsp;&nbsp;&nbsp;&nbsp;ROLES \|\|--o{ ROLE\_PERMISSIONS : grants

&nbsp;&nbsp;&nbsp;&nbsp;PERMISSIONS \|\|--o{ ROLE\_PERMISSIONS : defines

&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;USERS \|\|--o{ USER\_AUTHENTICATORS : secures

&nbsp;&nbsp;&nbsp;&nbsp;USERS \|\|--o{ USER\_RECOVERY\_CODES : recovers

&nbsp;&nbsp;&nbsp;&nbsp;USERS \|\|--o{ OWNER\_EMERGENCY\_ACCESS\_CREDENTIALS : emergency\_access

&nbsp;&nbsp;&nbsp;&nbsp;USERS \|\|--o{ LOGIN\_ACTIVITY\_LOGS : logs

&nbsp;&nbsp;&nbsp;&nbsp;USERS \|\|--o{ USER\_ACTIVITY\_LOGS : acts

&nbsp;&nbsp;&nbsp;&nbsp;USERS \|\|--o{ AUDIT\_LOGS : performs

&nbsp;

ERD ini merupakan gambaran domain, bukan keseluruhan ERD final. ERD rinci perlu dihasilkan setelah seluruh kolom dan foreign key disepakati.

## **18\. Hal yang Belum Diputuskan**

* Tipe dan panjang final seluruh kolom.  
* Strategi nomor bisnis untuk SKU, order, invoice, purchase order, receipt, Preorder, dan batch.  
* Apakah saldo stok disimpan langsung atau dibangun dari ledger dengan cache saldo. Rancangan saat ini menggunakan saldo operasional yang direkonsiliasi dengan ledger.  
* Detail struktur dan perhitungan kapasitas stok virtual Preorder.  
* Detail hubungan preorder batch item dengan preorder item.  
* Interpretasi fixed\_amount pada quantity discount: potongan total atau potongan per unit.  
* Urutan penerapan campaign, harga tier Preorder, dan quantity discount.  
* Detail pencatatan titipan pembayaran Preorder dan rekonsiliasinya dengan pembayaran order final.  
* Status transaksi lengkap dan transisi yang diizinkan.  
* Struktur refund dan rekonsiliasi pembayaran final.  
* Kebijakan pembatalan, kedaluwarsa Preorder, dan pelepasan alokasi stok.  
* Definisi kolom legacy yang ambigu.  
* Kebutuhan multi-currency, pajak per transaksi, dan pembulatan.  
* Apakah satu invoice selalu menghasilkan tepat satu shipment atau perlu mendukung pengiriman sebagian di masa mendatang.  
* Daftar final nilai Physical Format yang digunakan, termasuk apakah softcover perlu dibedakan dari paperback.  
* Apakah diperlukan urutan khusus kontributor dalam satu peran pada masing-masing produk.  
* Interpretasi dan sumber data final untuk sku\_price\_references.  
* Apakah spesifikasi fisik SKU memerlukan tabel atau mekanisme reuse tersendiri apabila jumlah SKU dengan spesifikasi identik semakin besar. Rancangan saat ini tetap menyimpan spesifikasi langsung pada skus.  
* Kebijakan final verifikasi email dan nomor HP, termasuk metode verifikasi yang akan digunakan.  
* Proses pemulihan akun pelanggan yang hanya memiliki nomor HP apabila tidak tersedia layanan SMS atau WhatsApp OTP.  
* Kebijakan apakah email yang belum terverifikasi boleh digunakan untuk login dan bagaimana perubahan email ditangani.  
* Detail kebijakan password, termasuk panjang minimum, pemeriksaan password umum/bocor, dan aturan perubahan password.  
* Detail masa berlaku session, idle timeout, absolute timeout, dan pencabutan session.  
* Proses aktivasi, penggantian perangkat, dan penonaktifan TOTP pelanggan.  
* Detail teknis recovery code, termasuk jumlah kode yang diterbitkan dan proses regenerasi.  
* Detail implementasi Emergency Owner Access, termasuk prosedur verifikasi, pembatasan percobaan, notifikasi, rotasi, dan pencabutan kredensial.  
* Struktur final penyimpanan secret TOTP dan kredensial darurat, termasuk mekanisme pengelolaan encryption key.  
* Kebijakan retensi login activity logs dan audit logs sesuai kebutuhan operasional, keamanan, dan ketentuan yang berlaku.  
* Kebutuhan penyimpanan histori session atau perangkat yang pernah digunakan untuk login.

&nbsp;