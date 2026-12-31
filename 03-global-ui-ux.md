# 03 --- Global UI/UX

**Proyek:** Bookstore E-Commerce Platform --- Jajan Buku Jogja\
**Status:** Draft --- perlu ditinjau\
**Tanggal pembaruan:** 30 Desember 2026\
**Basis revisi:** Prototipe homepage `bootstrap-homepage-v5.html`

------------------------------------------------------------------------

## 1. Tujuan dan Ruang Lingkup

Dokumen ini menjadi pedoman desain dan pengalaman pengguna (UI/UX)
global untuk seluruh platform Jajan Buku Jogja.

Cakupan: - Design principles dan visual identity. - Sistem warna dan
design tokens. - Tipografi dan sistem ikon. - Layout serta navigasi
Customer Platform dan Admin Dashboard. - Komponen antarmuka reusable. -
Pola interaksi dan perilaku komponen. - Responsive design dan PWA. -
Loading, empty, error, dan feedback states. - Semantic HTML,
accessibility, dan performance. - Pedoman implementasi menggunakan
CodeIgniter 4, Bootstrap, HTML, CSS, dan vanilla JavaScript.

Dokumen ini mengatur standar global. Detail tampilan dan interaksi
khusus setiap modul dijelaskan dalam dokumen modul masing-masing.

**Catatan status:** prototipe homepage merupakan referensi implementasi
UI terkini, bukan bukti bahwa seluruh perilaku sudah terhubung ke
backend. Interaksi yang masih dummy harus diintegrasikan dan divalidasi
di server sebelum produksi.

## 2. Prinsip Desain

### 2.1 Mobile-first

-   Perancangan dimulai dari layar ponsel.
-   Tampilan desktop merupakan pengembangan layout mobile.
-   Navigasi dan tindakan utama mudah dijangkau pada layar kecil.
-   Hindari elemen yang menutupi konten atau mengganggu interaksi.
-   Perhatikan safe area perangkat untuk navigasi fixed.

### 2.2 Sederhana dan mudah dipahami

-   Utamakan tampilan bersih, minimal, dan tidak ramai.
-   Hindari dekorasi yang tidak membantu pengguna.
-   Gunakan label yang jelas dan bahasa yang mudah dipahami.
-   Tindakan penting harus mudah ditemukan.
-   Jangan mengandalkan ikon atau warna saja untuk menyampaikan
    informasi penting.

### 2.3 Konsisten

-   Komponen dengan fungsi sama harus memiliki tampilan dan perilaku
    konsisten.
-   Gunakan design tokens, Bootstrap utilities, dan reusable components.
-   Hindari variasi komponen baru apabila komponen yang tersedia masih
    memenuhi kebutuhan.
-   Perubahan pada komponen global harus diterapkan konsisten di seluruh
    halaman.

### 2.4 Berorientasi pada katalog buku

-   Sampul buku merupakan elemen visual utama.
-   Warna sampul dapat beragam; antarmuka di sekitarnya relatif netral.
-   Judul, format, harga, diskon, dan status ketersediaan mudah
    dibedakan.
-   Judul panjang dibatasi maksimal dua baris pada Product Card.

### 2.5 Accessibility

-   Pastikan kontras teks dan latar memadai.
-   Sediakan accessible name untuk tombol ikon dan label untuk input.
-   Pastikan navigasi dapat digunakan dengan keyboard.
-   Gunakan focus indicator yang terlihat.
-   Sediakan area sentuh yang nyaman.
-   Status tidak boleh disampaikan hanya melalui warna.
-   Gunakan struktur heading dan landmark HTML yang logis.

## 3. Referensi Visual

Arah desain mengacu pada karakteristik: - **Gramedia:** struktur katalog
dan pengalaman berbelanja buku. - **PUMA:** kebersihan visual dan
penataan elemen. - **ruparupa:** pendekatan e-commerce yang sederhana
dan terorganisasi.

Referensi bukan untuk menyalin desain secara langsung, melainkan sebagai
inspirasi struktur dan pengalaman pengguna.

## 4. Sistem Warna

### 4.1 Prinsip penggunaan warna

Warna dibedakan berdasarkan fungsi dan makna, bukan sekadar nama warna.
Setiap fungsi mempunyai semantic token tersendiri. Dua fungsi boleh
menggunakan HEX yang sama, tetapi token dan class-nya tetap dibedakan.

### 4.2 Warna utama

  Token       HEX         Fungsi
  ----------- ----------- ----------------------------------------------
  primary     `#FFC824`   Identitas utama dan tindakan utama
  secondary   `#FFF6DC`   Latar pendukung dan highlight lembut
  success     `#18921D`   Berhasil, disetujui, atau kondisi positif
  warning     `#FF9518`   Peringatan dan perhatian
  danger      `#E60023`   Kesalahan, penolakan, dan tindakan berbahaya
  info        `#1650D2`   Informasi dan bantuan
  light       `#F3F3F3`   Latar belakang terang
  dark        `#252525`   Teks utama dan elemen gelap
  white       `#FFFFFF`   Latar putih
  border      `#E5E5E5`   Garis pembatas dan border

### 4.3 Warna berdasarkan fungsi khusus

  Token      HEX         Fungsi
  ---------- ----------- ----------------------------------
  discount   `#E60023`   Penanda diskon dan harga promosi
  preorder   `#A8328D`   Penanda prapesan
  whatsapp   `#25D366`   Komponen komunikasi WhatsApp

Warna WhatsApp merupakan warna khusus komponen komunikasi, bukan warna
status transaksi.

### 4.4 Aturan penggunaan

-   Gunakan primary untuk tindakan utama yang paling penting.
-   Gunakan success, warning, danger, dan info sesuai makna status.
-   Gunakan discount khusus untuk penanda diskon, bukan untuk seluruh
    pesan error.
-   Gunakan preorder untuk membedakan prapesan dari produk ready stock.
-   Jangan menggunakan warning sebagai pengganti warna preorder.
-   Jangan menggunakan terlalu banyak warna dalam satu tampilan.
-   Pastikan kontras warna memenuhi kebutuhan aksesibilitas.

### 4.5 Semantic CSS tokens

Warna dikelola melalui CSS custom properties. Token global harus menjadi
sumber nilai warna yang konsisten. Prototipe v5 saat ini masih memakai
sebagian token sementara dengan prefix `--jb-`; token final perlu
diselaraskan saat stylesheet global disusun.

Contoh struktur token:

``` css
:root {
  --color-primary: #FFC824;
  --color-secondary: #FFF6DC;

  --color-success: #18921D;
  --color-warning: #FF9518;
  --color-danger: #E60023;
  --color-info: #1650D2;

  --color-discount: #E60023;
  --color-preorder: #A8328D;
  --color-whatsapp: #25D366;

  --color-light: #F3F3F3;
  --color-dark: #252525;
  --color-white: #FFFFFF;
  --color-border: #E5E5E5;
}
```

Token `discount` dan `danger` tetap terpisah walaupun nilainya sama.
Prototipe v5 juga memiliki `--jb-primary-darker: #E0A700` untuk
teks/elemen turunan warna primary; token ini perlu dievaluasi dan
dipertahankan sebagai token turunan apabila kontrasnya memenuhi standar.

## 5. Tipografi

### 5.1 Font utama

  Penggunaan                             Font      Fallback
  -------------------------------------- --------- ------------
  Logo/brand text dan heading H1--H6     Ngaco     sans-serif
  Body text dan seluruh teks antarmuka   Figtree   sans-serif

**Pembaruan dari draft sebelumnya:** Open Sans tidak lagi menjadi font
body pada prototipe homepage v5. Figtree digunakan untuk body text,
sedangkan Ngaco digunakan untuk heading.

### 5.2 Aturan penggunaan

**Ngaco** - Heading H1 sampai H6. - Judul section. - Judul produk. -
Heading kampanye dan konten promosi. - Brand text atau elemen identitas
toko yang memang menggunakan display style.

**Figtree** - Paragraf dan deskripsi. - Informasi produk dan format. -
Harga. - Form dan input. - Tombol dan navigasi. - Tabel serta informasi
administratif.

Gunakan `@font-face` apabila font disimpan atau disediakan sebagai aset
proyek. Gunakan `font-display: swap` agar teks tetap tampil selama font
dimuat. Fallback harus berupa `sans-serif`, bukan `serif`.

### 5.3 Prinsip hierarki

-   Heading memiliki perbedaan ukuran dan bobot yang jelas dari body
    text.
-   Harga jual mudah ditemukan.
-   Informasi sekunder tidak lebih menonjol daripada informasi utama.
-   Hindari terlalu banyak variasi ukuran font.
-   Judul produk pada Product Card maksimal dua baris dengan
    truncation/clamping.

## 6. Sistem Ikon

### 6.1 Keputusan utama

Platform menggunakan **Phosphor Icons** sebagai satu-satunya library
ikon.\
Sumber resmi: https://phosphoricons.com/

Prototipe v5 memuat stylesheet Phosphor Regular, Bold, Fill, dan
Duotone. Jangan menambahkan library ikon lain tanpa evaluasi dan
keputusan eksplisit.

### 6.2 Gaya ikon

-   **Regular:** gaya default untuk ikon umum.
-   **Bold:** digunakan bila diperlukan untuk penekanan visual, termasuk
    beberapa ikon pada header.
-   **Fill:** digunakan untuk kondisi aktif atau terpilih, misalnya
    navigasi aktif dan wishlist aktif.
-   **Duotone:** dapat digunakan untuk ikon eksplorasi kategori/theme
    pada homepage sesuai rancangan prototipe; bukan gaya default untuk
    seluruh antarmuka.

Contoh wishlist: - Belum disimpan: `heart` Regular. - Sudah disimpan:
`heart` Fill dengan warna aktif yang ditetapkan pada komponen.

### 6.3 Aturan penggunaan

-   Ikon harus konsisten ukuran, ketebalan, warna, dan jaraknya.
-   Gunakan ikon sesuai makna dan konteks.
-   Hindari ikon dekoratif berlebihan.
-   Tindakan penting tetap mempunyai label teks.
-   Tombol ikon wajib mempunyai accessible name.
-   Ikon aktif dan nonaktif harus dapat dibedakan.
-   Ikon dekoratif yang didampingi teks harus disembunyikan dari screen
    reader menggunakan `aria-hidden="true"`.
-   Jangan mengambil ikon dari library lain hanya karena nama ikon belum
    ada dalam daftar; evaluasi ikon Phosphor yang paling sesuai.

### 6.4 Pemetaan ikon

#### A. Tema buku

  Tema                       Ikon
  -------------------------- -----------------------
  Adventure & Exploration    compass
  Animals & Nature           plant
  Arts & Creativity          palette
  Daily Life & Life Skills   sun
  Emotions & Relationships   masks
  Fantasy & Folklore         castle-turret
  Geography & Culture        globe-hemisphere-east
  People & Community         users
  Language & Literacy        book-open-text
  Mathematics                math-operations
  Music                      music-note
  Religion                   mosque
  School & Education         graduation-cap
  Science & Technology       atom
  Transportation             car

#### B. Navigasi utama

  Fungsi             Ikon
  ------------------ ----------------------
  Beranda            house
  Pencarian          magnifying-glass
  Keranjang          shopping-cart-simple
  Akun               user
  Wishlist           heart
  Notifikasi         bell
  Menu               list
  Bagikan            share-fat
  Kembali            arrow-left
  Tautan eksternal   arrow-square-out
  Tutup              x
  Bantuan            question
  Lainnya            dots-three-outline

#### C. Katalog dan detail produk

  Fungsi              Ikon
  ------------------- -----------------------
  Filter              sliders-horizontal
  Urutkan             arrows-down-up
  Grid                grid-four
  List                list-bullets
  Label produk        tag
  Tersedia            check-circle
  Kosong              x-circle
  Produk baru         sparkle
  Best seller         trophy
  Trending            trend-up
  Diskon              seal-percent
  Voucher             ticket
  Prapesan            calendar
  Galeri              images
  Perbesar gambar     magnifying-glass-plus
  Buku                books
  Pilihan paket       stack
  Ulasan              star
  Penulis             pen
  Ilustrator          paint-brush
  Penerbit            buildings
  Bahasa              translate
  Usia                baby
  Ukuran              ruler
  Tambah kuantitas    plus
  Kurangi kuantitas   minus

#### D. Transaksi dan pengiriman

  Fungsi                Ikon
  --------------------- -----------------
  Checkout              clipboard-text
  Invoice               receipt
  Transfer bank         bank
  Paket                 package
  Pengiriman            truck
  Alamat                map-pin
  Tracking              path
  Menunggu pembayaran   clock-countdown
  Selesai               check-circle

#### E. Akun dan profil

  Fungsi              Ikon
  ------------------- -----------------
  Akun                user
  Profil              user-circle
  Edit profil         pencil-simple
  Alamat              map-pin
  Keamanan/password   lock-key
  Keluar              sign-out
  Masuk               sign-in
  Daftar              user-plus
  Email               envelope-simple
  Telepon             phone
  Google Sign-In      google-logo

#### F. Admin dan operasional

  Fungsi                 Ikon
  ---------------------- -------------------------
  Dashboard              gauge
  Produk                 books
  Kategori               shapes
  Penerbit dan imprint   buildings
  Gudang                 warehouse
  Persediaan             archive
  Pergerakan stok        arrows-left-right
  Pengadaan              basket
  Pesanan                clipboard-text
  Pelanggan              users
  Harga                  currency-circle-dollar
  Promosi                megaphone
  Laporan                chart-line
  Pengaturan             gear
  Hak akses              shield-check
  Riwayat aktivitas      clock-counter-clockwise

Menu Reseller khusus tidak digunakan dalam navigasi admin.

#### G. Status dan informasi

  Fungsi               Ikon
  -------------------- ----------------
  Berhasil/disetujui   check-circle
  Gagal/ditolak        x-circle
  Peringatan biasa     warning-circle
  Informasi            info
  Notifikasi           bell
  Bantuan              question
  WhatsApp             whatsapp-logo
  Peringatan serius    warning

#### H. Keuangan dan pembayaran

  Fungsi            Ikon
  ----------------- --------------
  Saldo/keuangan    wallet
  Transfer bank     bank
  Tunai             money
  Bukti transaksi   receipt
  Kalkulator        calculator
  Persentase        percent
  Diskon            seal-percent
  Voucher           ticket
  Keuntungan        coins
  DP/pelunasan      hand-coins

#### I. Media sosial dan komunikasi

  Fungsi      Ikon
  ----------- -----------------
  WhatsApp    whatsapp-logo
  Instagram   instagram-logo
  Facebook    facebook-logo
  YouTube     youtube-logo
  TikTok      tiktok-logo
  Email       envelope-simple
  Telepon     phone
  Bagikan     share-fat
  Website     globe

Ikon media sosial hanya ditampilkan apabila toko memiliki akun terkait
yang aktif.

#### J. Konten dan dokumen

  Fungsi            Ikon
  ----------------- -----------------
  PDF               file-pdf
  Unduh             download-simple
  Unggah            upload-simple
  Gambar            image
  Galeri            images
  Video             video
  Artikel/dokumen   file-text
  Cetak             printer
  Pratinjau         eye
  Hapus             trash

#### K. Utilitas dan navigasi data

  Fungsi            Ikon
  ----------------- ------------------
  Kalender          calendar
  Waktu             clock
  Favorit/simpan    bookmark-simple
  Bandingkan        scales
  Filter            funnel
  Muat ulang        arrows-clockwise
  Tambah            plus
  Kurangi           minus
  Layar penuh       arrows-out
  Sebelumnya        caret-left
  Berikutnya        caret-right
  Tutup dropdown    caret-up
  Buka dropdown     caret-down
  Menu aksi         dots-three
  Daftar bernomor   list-numbers
  Pilih beberapa    check-square
  Salin             copy-simple

#### L. Informasi khusus prapesan

  Fungsi            Ikon
  ----------------- ---------------
  ETA gudang        calendar-dots
  Close Order       lock
  Proses produksi   puzzle-piece

Ikon `puzzle-piece` menggunakan gaya Regular untuk status Dalam Proses
Produksi.

## 7. Bentuk dan Radius

Gunakan bentuk sederhana dan konsisten. - Sampul buku tidak diberi
radius agar proporsinya tetap alami. - Card dapat menggunakan radius
ringan; prototipe homepage saat ini banyak menggunakan card tanpa radius
(`rounded-0`) sehingga radius tidak boleh ditambahkan secara otomatis
ketika tidak sesuai desain. - Tombol dan input menggunakan radius
konsisten. - Modal dan drawer menggunakan radius sesuai konteks. -
Hindari bentuk dekoratif berlebihan.

Nilai radius akhir dikelola melalui design tokens dan dapat disesuaikan
setelah implementasi visual.

## 8. Design Tokens dan Bootstrap

### 8.1 Prinsip

-   Bootstrap menjadi dasar layout, grid, utility, dan komponen
    interaktif umum.
-   Gunakan CSS custom properties untuk warna dan nilai desain proyek.
-   Bootstrap variables dapat disesuaikan melalui Sass jika dibutuhkan.
-   Hindari menimpa style Bootstrap secara acak di banyak tempat.
-   Komponen khusus toko menggunakan class dan token proyek.
-   Utamakan Bootstrap murni; custom CSS/JS ditambahkan hanya jika
    kebutuhan tidak dapat dipenuhi dengan baik oleh Bootstrap.

### 8.2 Penamaan class

Gunakan nama class yang menjelaskan fungsi komponen, misalnya:

``` css
.badge-discount { }
.badge-preorder { }
.badge-status-success { }
.badge-status-warning { }
.btn-primary-custom { }
.whatsapp-contact-button { }
```

Jangan menggunakan `.badge-danger` untuk penanda diskon hanya karena
warna diskonnya merah. Fungsi diskon dan status bahaya tetap berbeda.

Prototipe dapat menggunakan prefix `jb-` untuk class khusus proyek,
misalnya `jb-primary`, `jb-bg-primary`, `jb-product-cover`,
`jb-cart-badge`, dan `jb-image-wrapper`. Gunakan penamaan konsisten dan
jangan membuat alias yang tidak diperlukan.

### 8.3 Pengelolaan style

-   Global tokens disimpan di satu tempat.
-   Style komponen dipisahkan berdasarkan fungsi.
-   Hindari menaruh seluruh CSS proyek dalam satu file besar.
-   Hindari inline style untuk aturan desain yang berulang.
-   Gunakan Bootstrap utilities apabila sudah memenuhi kebutuhan.
-   Custom CSS dibatasi pada kebutuhan spesifik seperti line clamping
    judul buku, skeleton image, focus state, atau penyesuaian komponen
    proyek yang belum tersedia di Bootstrap.

## 9. Layout dan Navigasi Customer Platform

### 9.1 Header

Header menggunakan latar primary pada prototipe homepage terbaru.

Elemen yang tampak pada prototipe: - Logo toko pada ukuran layar tablet
ke atas. - Tautan Catalogue pada ukuran layar tablet ke atas. - Kolom
pencarian. - Keranjang dengan badge jumlah item. - Pemilih bahasa. -
Sign In pada ukuran layar tablet ke atas.

Ketentuan: - Pencarian harus mudah ditemukan. - Keranjang tetap berada
di header, bukan bottom navigation. - Header harus nyaman digunakan pada
layar kecil. - Badge keranjang menampilkan jumlah item; tampilan ringkas
`9+` digunakan ketika jumlah melebihi 9. - Badge dapat disembunyikan
ketika jumlah item nol jika sesuai rancangan final. - Header fixed harus
diperhitungkan agar tidak menutupi konten halaman.

### 9.2 Bottom navigation

Bottom navigation bersifat fixed pada bagian bawah layar mobile.
Prototipe saat ini menampilkan:

  Menu                    Ikon
  ----------------------- ----------------------
  Home/Beranda            house atau logo toko
  Catalogue/Katalog       squares-four
  Reservation/Pre-order   calendar-check
  Account/Akun            user

Ketentuan: - Wishlist tidak menjadi menu bottom navigation; wishlist
berada di dalam Akun. - Keranjang tetap berada di header. - Ikon menu
aktif menggunakan Fill apabila tersedia dan sesuai. - Menu aktif
mempunyai indikator visual dan `aria-current="page"` pada tautan halaman
aktif. - Perhatikan safe area perangkat. - Berikan ruang bawah pada
konten agar tidak tertutup bottom navigation.

### 9.3 Footer

Footer pada prototipe menggunakan latar primary. Struktur dan konten
final mengikuti keputusan footer proyek: - **Store Information:** logo,
deskripsi, lokasi Sentolo, Kulon Progo, Yogyakarta, dan WhatsApp. -
**Information:** Shipping & Delivery, Terms & Conditions, Privacy
Policy, dan Refund & Return. - **Customer Service:** FAQ, How to
Register, How to Shop, How to Pay, dan Contact Us.

Tautan hanya ditampilkan sebagai tujuan navigasi aktif ketika halaman
tujuannya tersedia. Footer tidak menggantikan navigasi utama.

## 10. Layout dan Navigasi Admin Dashboard

Admin Dashboard memiliki struktur berbeda dari Customer Platform. -
Gunakan sidebar navigation pada desktop. - Pada layar kecil, sidebar
dapat berubah menjadi offcanvas atau drawer. - Header admin menampung
identitas halaman dan tindakan global yang diperlukan. - Konten
operasional menggunakan struktur rapi dan mudah dipindai. - Tabel nyaman
digunakan pada layar kecil. - Aksi berisiko harus memiliki konfirmasi
yang sesuai. - Menu dan tindakan mengikuti hak akses pengguna.

Pemetaan ikon admin mengikuti bagian 6.4.F.

## 11. Penggunaan Bootstrap dan Komponen Khusus Proyek

Bootstrap digunakan sebagai fondasi utama Customer Platform dan Admin
Dashboard. Gunakan komponen bawaan Bootstrap secara langsung apabila
telah memenuhi kebutuhan.

### 11.1 Bootstrap CSS dan JavaScript

-   Versi produksi yang ditetapkan proyek adalah Bootstrap 5; versi dan
    dependency harus dikunci secara eksplisit.
-   Prototipe homepage v5 saat ini menggunakan Bootstrap `6.0.0-alpha.2`
    melalui CDN sebagai eksperimen prototipe. Ini **bukan keputusan
    untuk menggunakan Bootstrap 6 alpha pada produksi**.
-   Untuk produksi, Bootstrap disimpan secara lokal sebagai dependency
    di project CI4, bukan bergantung pada CDN eksternal.
-   Gunakan versi yang sama untuk CSS dan JavaScript.
-   Gunakan `bootstrap.bundle.min.js` yang sudah menyertakan Popper.
-   File Bootstrap diletakkan pada direktori aset publik, misalnya
    `public/assets/vendor/bootstrap/`.
-   Pemanggilan CSS dan JavaScript dilakukan melalui layout utama CI4.
-   Jangan mengedit file vendor langsung.
-   Penyesuaian tampilan dilakukan melalui Sass variables, CSS custom
    properties, dan stylesheet proyek.
-   Jika Bootstrap diperbarui, uji halaman dan seluruh komponen terkait.

### 11.2 Komponen Bootstrap yang Digunakan

  -----------------------------------------------------------------------
  Komponen                            Penggunaan
  ----------------------------------- -----------------------------------
  Buttons                             Tombol tindakan

  Badges                              Label dan penanda

  Forms                               Input, textarea, select, dan
                                      kontrol formulir

  Modal                               Dialog

  Offcanvas                           Panel samping atau drawer mobile

  Dropdown                            Menu pilihan

  Collapse / Accordion                Konten buka-tutup

  Tooltip                             Keterangan tambahan

  Popover                             Informasi tambahan

  Toast                               Notifikasi singkat

  Tabs                                Navigasi antarbagian

  Carousel                            Banner, galeri, atau konten geser

  Alert                               Informasi dan peringatan

  Pagination                          Navigasi halaman

  Navbar                              Struktur navigasi jika sesuai

  Grid dan Utilities                  Layout, spacing, display, dan
                                      responsive behavior
  -----------------------------------------------------------------------

Tampilan komponen disesuaikan dengan design tokens dan identitas visual
Jajan Buku Jogja.

### 11.3 Komponen Khusus Proyek

Komponen yang memiliki struktur atau perilaku khusus dapat dibuat
sebagai reusable View partial CI4.

  Komponen                  Fungsi
  ------------------------- ---------------------------------
  Customer Header           Header utama pelanggan
  Bottom Navigation         Navigasi utama mobile
  Product Card              Kartu produk buku
  Product Gallery           Galeri media produk
  Wishlist Button           Tombol simpan favorit
  Quantity Selector         Pengatur kuantitas produk
  Cart Badge                Indikator jumlah item keranjang
  Price Display             Tampilan harga dan diskon
  Stock Indicator           Penanda ketersediaan stok
  Preorder Badge            Penanda prapesan
  Voucher Display           Informasi voucher
  WhatsApp Contact Button   Tombol komunikasi WhatsApp
  Admin Header              Header admin
  Sidebar Navigation        Navigasi admin
  Dashboard Summary         Ringkasan data dashboard
  Data Table                Tabel data operasional

Daftar tersebut merupakan contoh. Buat partial tersendiri jika struktur
atau perilaku memang digunakan berulang dan abstraksi tersebut membantu
pemeliharaan.

### 11.4 Penggunaan JavaScript

-   Utamakan JavaScript bawaan Bootstrap untuk interaksi umum yang sudah
    tersedia.
-   Jangan membuat ulang fungsi yang sudah disediakan Bootstrap.
-   Gunakan vanilla JavaScript untuk perilaku khusus yang tidak
    disediakan Bootstrap.
-   Contoh: wishlist, tambah ke keranjang, pemilihan SKU, quantity
    selector, autocomplete, filter dinamis, dan interaksi API/backend.
-   Gunakan event delegation apabila sesuai, terutama untuk daftar
    Product Card yang berulang.
-   Hindari library JavaScript tambahan tanpa kebutuhan jelas.
-   Validasi penting tetap dilakukan di backend.

### 11.5 Spreadsheet-like Data Editor

Admin Dashboard menyediakan Spreadsheet-like Data Editor untuk mengedit
banyak data langsung dalam tabel interaktif menyerupai Google Sheets.

Fitur yang diharapkan: - Inline cell editing. - Navigasi antarsel dengan
keyboard. - Copy-paste banyak sel dari/ke Excel atau Google Sheets. -
Memilih beberapa sel atau baris. - Bulk editing. - Indikator perubahan
yang belum disimpan. - Penyimpanan kolektif. - Membatalkan perubahan
yang belum disimpan. - Validasi dan penandaan sel yang salah. - Pesan
keberhasilan atau kegagalan penyimpanan.

Komponen digunakan pada katalog produk, SKU dan variasi, harga,
persediaan, serta data operasional lain yang sesuai.

Ketentuan: - Perubahan yang belum disimpan harus dibedakan secara
visual. - Kesalahan harus ditandai pada sel/baris dengan penjelasan yang
dapat dipahami. - Perubahan divalidasi dan diproses melalui backend
CI4. - Penyimpanan menggunakan mekanisme batch terkontrol. - Hak akses
berlaku untuk setiap data yang diubah. - Data yang belum disimpan tidak
boleh dianggap sudah tersimpan. - Kegagalan penyimpanan tidak boleh
menghilangkan perubahan yang belum berhasil disimpan. - Pertimbangkan
konflik ketika data diubah pengguna lain. - Evaluasi library data
grid/spreadsheet yang sesuai; jangan membangun seluruh kemampuan dari
nol apabila ada library yang memenuhi kebutuhan.

### 11.6 Prinsip Implementasi

-   Gunakan Bootstrap langsung selama sudah memenuhi kebutuhan.
-   Buat reusable View partial hanya untuk struktur atau perilaku khusus
    yang berulang.
-   Hindari abstraksi yang tidak diperlukan.
-   Hindari duplikasi markup dan JavaScript.
-   Pisahkan CSS dan JavaScript berdasarkan fungsi.
-   Library tambahan harus sepadan dengan manfaat, kompleksitas,
    lisensi, dan biaya pemeliharaannya.
-   Detail struktur file dijelaskan dalam dokumen arsitektur.

## 12. Sistem Tombol dan Kontrol Form

### 12.1 Jenis tombol

-   **Primary:** tindakan utama.
-   **Secondary:** tindakan pendukung.
-   **Outline/Ghost:** tindakan alternatif.
-   **Danger:** tindakan berisiko atau destruktif.
-   **Icon Button:** tindakan ringkas menggunakan ikon.

### 12.2 Aturan penggunaan

-   Hindari terlalu banyak tombol primary dalam satu area.
-   Gunakan label tindakan yang jelas.
-   Tombol disabled harus terlihat berbeda dan tidak dapat menjalankan
    aksi.
-   Tombol yang sedang memproses tindakan menampilkan loading state.
-   Tindakan destruktif menggunakan warna dan konfirmasi yang sesuai.
-   Area sentuh harus nyaman.
-   Setiap tombol harus mempunyai `type` yang sesuai (`button` atau
    `submit`).

### 12.3 Focus, caret, dan disabled state

-   Gunakan `:focus-visible` untuk focus indicator keyboard yang jelas.
-   Pada prototipe, outline fokus menggunakan warna primary `#FFC824`
    dengan offset yang terlihat.
-   Input dan select memiliki focus border serta focus ring yang
    konsisten dengan primary.
-   Text caret dapat menggunakan warna primary melalui `caret-color`.
-   Jangan menghilangkan outline tanpa menyediakan pengganti yang jelas.
-   Kontrol disabled harus memakai atribut HTML `disabled` jika memang
    tidak dapat digunakan, bukan hanya mengubah opacity.
-   Cursor `not-allowed` dapat digunakan sebagai petunjuk tambahan untuk
    kontrol disabled; cursor bukan pengganti atribut disabled.

### 12.4 Quantity Selector

Quantity Selector digunakan pada Product Card dan halaman detail
produk. - Menggunakan kontrol minus, input kuantitas, dan plus. - Nilai
minimum default adalah `0` pada Product Card. - Tombol minus disabled
ketika kuantitas `0` atau nilai input tidak valid. - Tombol plus
menambah satu unit. - Tombol minus mengurangi satu unit dan tidak boleh
menghasilkan nilai negatif. - Pengguna dapat mengetik nilai langsung
apabila desain mengizinkan. - Input harus divalidasi dan
dinormalisasi. - Gunakan `type="number"`, `min="0"`, dan `step="1"`
untuk input kuantitas yang dapat diedit. - Sembunyikan spinner bawaan
browser jika mengganggu desain, tanpa menghilangkan kemampuan input. -
Batas maksimum harus mengikuti stok/aturan transaksi dari backend;
jangan menganggap validasi frontend sebagai pengaman stok. - Pada produk
habis, kontrol kuantitas dan Add to Cart dinonaktifkan.

## 13. WhatsApp Contact Button

### 13.1 Tujuan

WhatsApp digunakan sebagai saluran komunikasi dan bantuan pelanggan.

### 13.2 Bentuk komponen

-   Menggunakan ikon Phosphor `whatsapp-logo`.
-   Menggunakan warna khusus WhatsApp `#25D366`.
-   Bentuk dapat berupa tombol ikon atau tombol dengan label sesuai
    konteks.
-   Tombol ikon harus memiliki accessible name.

### 13.3 Penempatan

Tidak menggunakan floating button global yang selalu muncul di seluruh
halaman. Penempatan kontekstual: - Footer sebagai kontak resmi toko. -
Halaman bantuan atau kontak. - Detail produk untuk pertanyaan tentang
buku. - Halaman transaksi untuk bantuan terkait transaksi.

### 13.4 Perilaku

-   Mengarah ke nomor WhatsApp resmi toko, bukan nomor pribadi staf.
-   Dapat menyertakan pesan otomatis sesuai konteks.
-   Pada halaman produk, pesan dapat memuat judul buku atau SKU terkait.
-   Jangan menyertakan informasi sensitif pelanggan di pesan otomatis.

## 14. Product Card

Product Card digunakan pada homepage, katalog, hasil pencarian, dan
koleksi produk.

### 14.1 Struktur

1.  Area sampul buku.
2.  Badge promosi atau prapesan jika relevan.
3.  Tombol wishlist.
4.  Judul buku.
5.  Informasi format.
6.  Harga.
7.  Quantity Selector.
8.  Tombol Add to Cart.

### 14.2 Tampilan

-   Area sampul menggunakan rasio 1:1.
-   Sampul menggunakan `object-fit: contain` agar seluruh sampul
    terlihat.
-   Sampul tidak menggunakan radius berlebihan.
-   Badge berada di kiri atas dan wishlist di kanan atas.
-   Wishlist menggunakan tombol ikon dengan latar yang kontras terhadap
    sampul.
-   Wishlist nonaktif menggunakan ikon Regular; aktif menggunakan ikon
    Fill dan warna aktif yang jelas.
-   Judul maksimal dua baris.
-   Informasi penulis tidak ditampilkan pada Product Card.
-   Format fisik ditampilkan jika relevan.
-   Harga normal dicoret apabila ada diskon.
-   Harga jual lebih menonjol.
-   Persentase diskon dapat ditampilkan.
-   Rating dan jumlah penjualan tidak ditampilkan.
-   Quantity Selector dan Add to Cart berada di area bawah kartu.

### 14.3 Quantity dan Add to Cart

-   Setiap kartu memiliki quantity selector sendiri.
-   Kuantitas awal prototipe dapat berupa `1`, sedangkan pola kontrol
    juga mendukung nilai `0`; perilaku awal final perlu diseragamkan
    pada implementasi modul.
-   Tombol minus dinonaktifkan ketika nilai mencapai nol.
-   Add to Cart menambahkan kuantitas yang dipilih, bukan selalu satu
    item.
-   Setelah berhasil, badge keranjang diperbarui.
-   Badge menampilkan angka sampai 9 dan `9+` untuk total di atas 9.
-   Angka badge merupakan jumlah unit/item sesuai definisi cart yang
    ditetapkan pada modul Cart; jangan mencampur jumlah baris produk
    dengan total unit.
-   Perubahan keranjang harus disimpan ke backend. Update tampilan
    optimistis hanya boleh dilakukan dengan penanganan kegagalan dan
    sinkronisasi ulang.
-   Klik Add to Cart pada produk habis tidak diperbolehkan.

### 14.4 Wishlist

-   Tombol wishlist dapat berpindah antara active dan non-active.
-   Gunakan `aria-pressed` untuk menyampaikan status toggle.
-   Accessible label berubah sesuai aksi, misalnya "Add to wishlist" dan
    "Remove from wishlist".
-   Status harus disimpan ke backend untuk pengguna yang login; perilaku
    pengguna guest ditentukan pada modul Wishlist.
-   Status wishlist tidak boleh hanya disimpan sebagai perubahan visual
    sementara.

### 14.5 Status produk

Status ketersediaan publik hanya: - Tersedia. - Habis.

Jumlah stok internal tidak ditampilkan kepada pelanggan. Informasi
prapesan harus dibedakan secara visual dari ready stock.

## 15. Homepage

Homepage memudahkan pelanggan menemukan buku dan koleksi yang relevan.
Urutan yang tercermin pada prototipe v5: 1. Header. 2. Promotional
banner/carousel. 3. Browse book categories. 4. Browse books by age
group. 5. Koleksi Pre-order. 6. Best Deals. 7. Our Publishing Partners.
8. Ready Stock. 9. People are also looking for. 10. Catalogue Full. 11.
Find Us on Marketplace. 12. Footer.

Urutan dan keberadaan section dapat berubah mengikuti kebutuhan
kampanye, tetapi perubahan harus konsisten dengan struktur navigasi dan
SEO.

### 15.1 Kategori dan theme

-   Homepage menampilkan theme sebagai cara eksplorasi katalog.
-   Kategori/theme dapat menggunakan ikon Phosphor.
-   Navigasi kategori dapat menggunakan grid atau horizontal scroll
    sesuai breakpoint.
-   Kumpulan kategori merupakan navigasi/kelompok tautan, bukan section
    konten editorial tersendiri; gunakan `<aside>` apabila menjadi
    konten pendukung terhadap katalog utama.
-   Setiap item tautan mempunyai tujuan yang valid ketika implementasi
    selesai.

### 15.2 Kelompok usia

Label antarmuka: - 0--3 tahun. - 4--6 tahun. - 7--9 tahun. - 10--12
tahun. - 13--15 tahun. - 16+ tahun.

Label tersebut merupakan pengelompokan antarmuka dan filter, bukan tabel
kelompok usia tersendiri dalam database.

Kelompok usia ditampilkan sebagai navigasi pendukung menggunakan
`<aside>`. Angka rentang usia ditampilkan lebih besar seperti elemen
visual utama, sedangkan kata "tahun" menjadi label lebih kecil di
bawahnya. Seluruh area item dapat diklik dan harus memiliki accessible
name yang jelas.

### 15.3 People are also looking for

-   Ditampilkan sebagai kumpulan tautan pencarian terkait.
-   Gunakan `<aside>` sebagai konten pendukung.
-   Tautan harus mengarah ke hasil pencarian yang sesuai.
-   Jangan gunakan section semata-mata untuk membungkus kelompok tautan
    pendukung.

## 16. Product Detail

Halaman detail produk menampilkan informasi bibliografi, pilihan SKU,
harga, dan ketersediaan.

### 16.1 Struktur informasi

-   Galeri foto dan video.
-   Harga dan diskon.
-   Wishlist dan bagikan.
-   Informasi seri.
-   Judul dan subjudul.
-   Pilihan format atau variasi SKU.
-   Voucher yang dapat disalin.
-   Informasi ketersediaan.
-   Pengatur jumlah.
-   Tombol tambah ke keranjang.
-   Tombol tanya ke WhatsApp.
-   Sinopsis.
-   Rekomendasi usia.
-   Informasi bibliografi.
-   Spesifikasi fisik.
-   Informasi prapesan jika berlaku.
-   Video atau testimonial tambahan jika tersedia.

### 16.2 Informasi produk dan SKU

-   Informasi bibliografi berasal dari Product Master.
-   Informasi fisik dan variasi penjualan berasal dari SKU.
-   Jika SKU mempunyai gambar khusus, gunakan gambar tersebut.
-   Jika tidak mempunyai gambar khusus, gunakan gambar produk.
-   Galeri dapat memuat beberapa gambar dan video.
-   Setiap SKU maksimal mempunyai satu gambar khusus variasi.

### 16.3 Informasi stok

-   Status publik menggunakan Tersedia atau Habis.
-   Jumlah stok tidak ditampilkan.
-   Informasi lokasi hanya berupa teks kabupaten atau wilayah yang
    relevan.
-   Tidak perlu menampilkan peta lokasi gudang.

### 16.4 Informasi prapesan

Informasi prapesan dibedakan dari produk ready stock. Tampilkan estimasi
waktu jika tersedia, disertai penjelasan bahwa estimasi bukan jaminan
tanggal kedatangan.

## 17. Katalog dan Pencarian

### 17.1 Katalog

-   Desktop menggunakan sidebar filter di sebelah kiri.
-   Mobile menggunakan filter drawer.
-   Filter aktif ditampilkan sebagai Filter Chip.
-   Pengurutan menyediakan pilihan relevan, termasuk terbaru dan harga
    terendah/tertinggi.
-   Gunakan pagination, bukan infinite scroll.

### 17.2 Pencarian

-   Kolom pencarian mudah ditemukan melalui header.
-   Mendukung autocomplete.
-   Mendukung pencarian saat pengguna mengetik dengan mekanisme efisien.
-   Mendukung pencarian wildcard sesuai kebutuhan implementasi.
-   Pencarian mencakup judul dan sinopsis sesuai aturan search.
-   Hasil pencarian menggunakan struktur tampilan yang sama dengan
    katalog.

### 17.3 Filter

Filter dapat mencakup theme, usia, format, dan atribut katalog lain yang
ditentukan modul katalog. Jika atribut tidak mempunyai kelompok atau
nilai yang sesuai, antarmuka dapat menampilkan kelompok virtual **Belum
Dikelompokkan** sesuai aturan data katalog.

## 18. Responsive Design dan PWA

### 18.1 Responsive design

-   Gunakan Bootstrap grid dan breakpoint sebagai dasar.
-   Pastikan konten tidak melampaui lebar layar.
-   Tabel dan komponen kompleks mempunyai perilaku mobile yang sesuai.
-   Hindari horizontal scrolling pada seluruh halaman; horizontal scroll
    hanya digunakan pada komponen yang memang dirancang untuk itu.
-   Fixed header dan bottom navigation tidak boleh menutupi konten.
-   Pastikan area sentuh tetap nyaman pada layar kecil.

### 18.2 PWA

Customer Platform direncanakan mendukung Progressive Web App: - Web App
Manifest. - Ikon aplikasi. - Service Worker. - Pengaturan cache yang
sesuai. - Tampilan instalasi PWA jika didukung perangkat dan browser.

PWA tidak berarti seluruh fungsi harus berjalan offline. Fitur yang
membutuhkan data terbaru atau transaksi tetap memerlukan koneksi dan
validasi server.

## 19. Rendering, JavaScript, dan SEO

### 19.1 Customer Platform

Customer Platform menggunakan server-side rendering melalui CodeIgniter
4: - PHP dan CodeIgniter 4. - HTML. - CSS dan Bootstrap. - Vanilla
JavaScript.

Ketentuan: - Halaman utama dan katalog dirender oleh server. - Konten
utama dapat diakses tanpa JavaScript. - Gunakan progressive
enhancement. - JavaScript meningkatkan interaksi, bukan menggantikan
seluruh rendering halaman. - React atau Vue bukan kebutuhan awal
storefront.

### 19.2 Admin Dashboard

Admin dapat menggunakan SSR yang dilengkapi JavaScript dan REST API
sesuai kebutuhan. Pilihan pendekatan mempertimbangkan kompleksitas
modul, interaksi, dan kemudahan pemeliharaan.

### 19.3 Penggunaan Bootstrap JavaScript

Bootstrap JavaScript menjadi pilihan default untuk interaksi umum: -
Modal. - Offcanvas. - Dropdown. - Collapse dan Accordion. - Tooltip. -
Popover. - Toast. - Tabs. - Carousel. - Alert.

Gunakan vanilla JavaScript khusus apabila Bootstrap tidak menyediakan
kemampuan yang diperlukan atau diperlukan interaksi API/backend, state,
perhitungan, dan logika khusus.

Contoh: - Wishlist. - Add to Cart. - Pemilihan SKU. - Quantity
Selector. - Autocomplete. - Filter dinamis. - Interaksi data
transaksi. - Spreadsheet-like Data Editor.

### 19.4 Pengelolaan JavaScript

-   Pisahkan JavaScript berdasarkan fungsi atau modul.
-   Hindari JavaScript panjang langsung di file View.
-   Gunakan event delegation jika sesuai.
-   Hindari library tambahan yang tidak diperlukan.
-   Validasi penting tetap dilakukan di backend.
-   Tangani kegagalan request agar state UI tidak menampilkan
    keberhasilan palsu.

### 19.5 SEO dan semantic HTML

Customer Platform harus memperhatikan: - Page title dan meta
description. - URL yang mudah dibaca. - Canonical URL. - XML sitemap. -
Structured data sesuai jenis konten. - Semantic HTML. - Alt text gambar
informatif. - Tautan internal yang dapat diikuti crawler. - Konten utama
tersedia melalui server-side rendering.

Pedoman semantic HTML: - Gunakan satu H1 yang mewakili topik utama
halaman. - Gunakan H2 untuk heading bagian utama dan H3 untuk subbagian
atau judul Product Card sesuai hierarki. - Gunakan `<header>`, `<nav>`,
`<main>`, `<section>`, `<article>`, `<aside>`, dan `<footer>`
berdasarkan makna kontennya, bukan sekadar untuk styling. - Product Card
dapat menggunakan `<article>` karena setiap kartu mewakili satu item
produk yang berdiri sendiri. - Kumpulan kartu atau tautan berulang
sebaiknya menggunakan list `<ul>`/`<ol>` dengan item `<li>` bila secara
semantik merupakan daftar. - Kategori, kelompok usia, dan pencarian
terkait dapat menggunakan `<aside>` sebagai navigasi/konten pendukung,
bukan dipaksakan menjadi `<section>`. - Gunakan `<section>` untuk
kelompok konten tematik yang mempunyai heading. - Jangan membuat
landmark atau heading tersembunyi hanya untuk memenuhi hitungan; heading
tersembunyi hanya digunakan jika tetap diperlukan untuk struktur dan
benar-benar memberi nama bagian. - Setiap landmark navigasi mempunyai
accessible label yang membedakan fungsinya. - Gunakan `<button>` untuk
aksi dan `<a>` untuk navigasi. Hindari `href="#"` sebagai tujuan
final. - Gunakan `<data>` atau elemen semantik lain hanya jika nilai dan
maknanya benar-benar sesuai.

## 20. Loading, Empty, Error, dan Feedback States

Setiap halaman atau komponen yang mengambil data mempunyai state yang
jelas.

### 20.1 Loading

-   Gunakan skeleton loading untuk konten yang sedang dimuat.
-   Skeleton menyerupai bentuk konten sebenarnya.
-   Hindari layar kosong tanpa penjelasan.
-   Untuk tindakan yang sedang diproses, tampilkan indikator loading
    pada tombol atau area terkait.
-   Skeleton gambar produk menggunakan wrapper dengan rasio yang sudah
    ditentukan agar layout tidak bergeser.
-   Hormati `prefers-reduced-motion`; animasi skeleton harus dapat
    dikurangi atau dihentikan.

### 20.2 Empty state

Contoh: - Keranjang kosong. - Wishlist belum memiliki buku. - Belum ada
pesanan. - Hasil pencarian tidak ditemukan.

Sertakan penjelasan singkat dan tindakan lanjutan jika relevan.

### 20.3 Error state

-   Gunakan pesan yang mudah dimengerti.
-   Jelaskan masalah secara ringkas.
-   Berikan tindakan pemulihan apabila memungkinkan.
-   Hindari menampilkan detail teknis atau informasi internal sistem
    kepada pelanggan.
-   Jika aksi Add to Cart atau Wishlist gagal disimpan, kembalikan atau
    sinkronkan state UI dan tampilkan feedback yang sesuai.

### 20.4 Feedback

Gunakan komponen yang sesuai: - Toast untuk informasi singkat. - Alert
untuk informasi yang perlu tetap terlihat. - Modal atau Confirmation
Dialog untuk tindakan yang membutuhkan keputusan. - Status Badge untuk
status data atau transaksi.

Jangan mengandalkan warna saja. Sertakan label atau ikon yang relevan.

## 21. Accessibility

Ketentuan minimum: - Setiap input mempunyai label atau accessible
name. - Tombol ikon mempunyai accessible name. - Gambar informatif
mempunyai alt text; gambar dekoratif menggunakan alt kosong. - Kontras
teks dan latar memadai. - Focus state terlihat dan dapat digunakan
dengan keyboard. - Navigasi dapat digunakan dengan keyboard. - Area
sentuh cukup besar. - Urutan heading logis. - Pesan error terhubung
dengan input bermasalah. - Informasi status tidak hanya mengandalkan
warna. - Modal dan drawer dapat digunakan dengan keyboard dan mempunyai
perilaku fokus yang sesuai. - Toggle seperti wishlist menggunakan
`aria-pressed` atau pola ARIA yang tepat. - Kontrol quantity mempunyai
label, batas minimum, dan status disabled yang benar. - Perubahan jumlah
cart disampaikan secara aksesibel tanpa membuat screen reader mengulang
informasi secara berlebihan. - Spreadsheet-like Data Editor mendukung
navigasi keyboard dan menyediakan alternatif interaksi yang dapat
diakses.

## 22. Performance

-   Optimalkan gambar produk berdasarkan ukuran dan format yang sesuai.
-   Simpan original image sebagai sumber, lalu hasilkan turunan gambar
    200×200, 400×400, dan 600×600 px untuk kebutuhan thumbnail, medium,
    dan besar.
-   Gunakan `srcset` dan `sizes` agar browser memilih sumber sesuai
    ukuran render dan kepadatan layar.
-   Product Card menggunakan thumbnail; halaman detail menggunakan
    ukuran sesuai kebutuhan.
-   Terapkan `loading="lazy"` pada gambar di bawah fold.
-   Jangan menerapkan lazy loading pada hero/LCP atau gambar yang
    langsung terlihat di layar.
-   Tetapkan `width`/`height` atau `aspect-ratio` untuk mencegah layout
    shift.
-   Gunakan skeleton loading secara proporsional; jangan menahan
    tampilan gambar yang sudah selesai dimuat.
-   Hindari memuat JavaScript yang tidak dibutuhkan halaman.
-   Hindari library tambahan tanpa alasan jelas.
-   Minimalkan request yang tidak diperlukan.
-   Gunakan `font-display: swap`.
-   Pertimbangkan cache untuk aset statis.
-   Pertahankan pengalaman baik pada koneksi seluler.
-   Library spreadsheet/data grid hanya dimuat pada halaman admin yang
    membutuhkannya.

## 23. Hal yang Belum Final

Hal berikut masih dapat ditinjau dan tidak boleh dianggap sebagai
keputusan final: 1. Detail desain masing-masing halaman dan modul
ditentukan dalam dokumen modul terkait. 2. Library JavaScript untuk
Spreadsheet-like Data Editor belum dipilih dan perlu dievaluasi
berdasarkan fitur, lisensi, performa, aksesibilitas, serta kemudahan
pemeliharaan. 3. Token warna final dan pemetaan token proyek
(`--color-*` atau prefix `--jb-*`) perlu disatukan pada stylesheet
global; prototipe v5 masih menggunakan token sementara. 4. Nilai awal
quantity selector perlu diseragamkan antara Product Card dan Product
Detail. Prototipe memiliki kontrol yang mendukung nilai nol, sementara
sebagian kontrol kartu masih berawal dari satu. 5. Perhitungan badge
cart perlu ditegaskan pada modul Cart: apakah yang ditampilkan adalah
total unit atau jumlah baris produk. Tampilan prototipe saat ini hanya
dummy. 6. Bootstrap 6 alpha yang digunakan pada prototipe tidak menjadi
versi produksi; versi produksi tetap mengikuti keputusan arsitektur
Bootstrap 5.

Keputusan yang sudah ditetapkan tidak boleh diubah diam-diam ketika
implementasi atau revisi dilakukan.

## 24. Pemeliharaan Dokumen

-   Dokumen ini menjadi acuan global UI/UX.
-   Perubahan design system diperbarui di sini.
-   Detail implementasi komponen reusable dapat dijelaskan dalam dokumen
    arsitektur dan struktur kode.
-   Detail tampilan dan interaksi khusus modul dijelaskan dalam dokumen
    modul.
-   Perubahan harus mempertahankan keputusan yang masih berlaku.
-   Jika keputusan diganti, perubahan harus jelas dan tidak
    menghilangkan konteks keputusan sebelumnya.
-   Bedakan keputusan yang sudah disepakati, usulan, dan hal yang masih
    perlu dibahas.
-   Prototipe menjadi referensi visual/implementasi, tetapi keputusan
    bisnis, keamanan, dan validasi backend tetap mengikuti dokumen
    terkait.
