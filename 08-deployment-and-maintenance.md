# **08 — Deployment and Maintenance**

**Project:** Bookstore E-Commerce Platform — Jajan Buku Jogja  
&nbsp;**Status:** Draft  
&nbsp;**Last Updated:** 19 December 2026

---

## **1\. Tujuan dan Ruang Lingkup**

Dokumen ini menjelaskan standar dan prosedur deployment, pemeliharaan, pembaruan, serta pemulihan sistem Jajan Buku Jogja.

Tujuannya adalah memastikan aplikasi dapat dirilis dan diperbarui secara terkontrol tanpa mengganggu operasional toko, merusak data transaksi, atau menurunkan keamanan sistem.

Ruang lingkup meliputi:

* Lingkungan development, testing/staging, dan production.  
* Persiapan server dan hosting.  
* Deployment aplikasi.  
* Konfigurasi environment.  
* Pengelolaan database dan migration.  
* Pengelolaan file dan media.  
* Domain dan SSL/TLS.  
* Backup dan restore.  
* Monitoring dan logging.  
* Pemeliharaan rutin.  
* Pembaruan aplikasi dan dependency.  
* Penanganan gangguan.  
* Rollback dan disaster recovery.  
* Pengelolaan akses server.

Dokumen ini melengkapi dokumen System Architecture dan 07 — Testing and Quality Assurance.

## **2\. Prinsip Deployment**

Deployment harus mengikuti prinsip berikut:

1. **Controlled deployment:** perubahan production harus melalui proses yang terencana.  
2. **Environment separation:** development, staging, dan production harus dipisahkan.  
3. **Data protection:** data transaksi dan data pelanggan harus dilindungi selama deployment.  
4. **Minimal downtime:** proses deployment diusahakan tidak mengganggu akses pelanggan.  
5. **Reversible changes:** perubahan harus memiliki rencana pemulihan jika deployment gagal.  
6. **Secure configuration:** credential dan konfigurasi sensitif tidak boleh disimpan sembarangan di source code.  
7. **Tested release:** perubahan harus melalui pengujian sebelum dirilis.  
8. **Documented changes:** deployment dan perubahan penting harus memiliki catatan.  
9. **Least privilege:** akses server dan deployment hanya diberikan kepada pihak yang membutuhkan.

## **3\. Deployment Environments**

Sistem menggunakan lingkungan terpisah sesuai kebutuhan pengembangan.

### **3.1 Development**

Digunakan untuk:

* Pengembangan fitur.  
* Eksperimen dan perubahan kode.  
* Pengujian awal.  
* Debugging.  
* Pengujian migration.  
* Integrasi awal dengan layanan eksternal.

Development tidak boleh menggunakan database production secara langsung.

### **3.2 Testing / Staging**

Digunakan untuk:

* Pengujian integrasi.  
* Regression testing.  
* UAT.  
* Pengujian sebelum release.  
* Pemeriksaan konfigurasi production.  
* Pengujian migration dan proses deployment.

Lingkungan staging sebaiknya dibuat semirip mungkin dengan production dalam aspek versi software, konfigurasi, dan struktur database.

Staging tidak boleh dapat diakses publik secara bebas apabila berisi data atau fitur internal.

### **3.3 Production**

Digunakan untuk operasional sebenarnya.

Ketentuan:

* Hanya berisi versi aplikasi yang telah dinyatakan siap rilis.  
* Menggunakan konfigurasi dan credential khusus production.  
* Menggunakan database production.  
* Debugging tidak boleh menampilkan informasi sensitif kepada pengunjung.  
* Akses administrasi server dibatasi.  
* Backup dan monitoring harus aktif.  
* Perubahan langsung di production harus dihindari.

## **4\. Hosting dan Server Infrastructure**

Penyedia hosting dan spesifikasi server akan ditentukan kemudian berdasarkan kebutuhan aplikasi, anggaran, performa, dan kemampuan pengelolaan.

Infrastruktur harus mendukung kebutuhan berikut:

* PHP dengan versi yang kompatibel dengan CodeIgniter 4\.  
* MySQL dengan versi yang kompatibel.  
* Web server yang mendukung aplikasi CI4.  
* HTTPS.  
* Penyimpanan file dan media.  
* Cron job atau scheduler untuk proses terjadwal.  
* Akses pengelolaan database.  
* Backup database dan file.  
* Logging dan monitoring.  
* Pengelolaan environment variables.  
* Deployment dan pembaruan aplikasi.

### **4.1 Server Configuration**

Konfigurasi server harus mengikuti prinsip keamanan dan performa.

Ketentuan:

* Web root diarahkan ke direktori `public` CodeIgniter 4\.  
* File konfigurasi internal aplikasi tidak boleh dapat diakses langsung dari publik.  
* File `.env`, source code sensitif, backup, dan file sementara tidak boleh terekspos.  
* Directory permission harus dibatasi sesuai kebutuhan aplikasi.  
* PHP extension yang diperlukan harus tersedia.  
* PHP dan MySQL menggunakan versi yang masih mendapatkan dukungan keamanan.  
* Error detail tidak ditampilkan kepada pengunjung production.  
* Timezone dan konfigurasi waktu sistem harus konsisten dengan standar aplikasi.  
* Kapasitas server dipantau dan dapat ditingkatkan ketika kebutuhan bertambah.

### **4.2 Server Scaling**

Skalabilitas ditentukan berdasarkan kebutuhan nyata.

Pengembangan kapasitas dapat dilakukan melalui:

* Peningkatan resource server.  
* Optimasi query dan database.  
* Optimasi cache.  
* Optimasi penyimpanan media.  
* Pemisahan layanan jika diperlukan.  
* Penambahan kapasitas sesuai pertumbuhan trafik.

Tidak perlu menerapkan arsitektur server yang kompleks sejak awal apabila satu server masih mencukupi.

## **5\. Domain dan HTTPS**

Domain utama digunakan sebagai alamat publik platform.

Customer Platform dan Admin Dashboard dapat dipisahkan menggunakan subdomain di bawah domain yang sama sesuai keputusan arsitektur.

Ketentuan:

* Seluruh halaman publik menggunakan HTTPS.  
* HTTP diarahkan ke HTTPS.  
* Sertifikat SSL/TLS harus valid dan diperpanjang sebelum kedaluwarsa.  
* Cookie autentikasi menggunakan pengaturan keamanan yang sesuai.  
* Konfigurasi domain dan subdomain harus terdokumentasi.  
* URL production tidak boleh tercampur dengan URL development atau staging.  
* Perubahan domain harus mempertimbangkan canonical URL, redirect, sitemap, dan konfigurasi integrasi.

## **6\. Source Code dan Version Control**

Source code harus dikelola menggunakan version control agar perubahan dapat ditelusuri dan dipulihkan.

Git direkomendasikan sebagai sistem version control.

Ketentuan:

1. Source code disimpan dalam repository.  
2. Perubahan penting harus memiliki commit yang jelas.  
3. Perubahan fitur sebaiknya dikembangkan melalui branch terpisah.  
4. Perubahan yang sudah diuji dapat digabungkan ke branch release atau branch utama sesuai workflow yang ditetapkan.  
5. Versi production harus dapat diidentifikasi melalui commit atau release tag.  
6. File credential dan konfigurasi sensitif tidak boleh dimasukkan ke repository.  
7. File hasil build, cache, log, dan file sementara tidak boleh disimpan sebagai source code apabila tidak diperlukan.  
8. Perubahan langsung pada source code production harus dihindari.

### **6.1 Repository Structure**

Struktur repository harus mengikuti struktur aplikasi CI4 dan memisahkan konfigurasi environment dari source code.

File dan direktori sensitif, termasuk `.env`, harus dikecualikan dari version control.

Dokumentasi teknis, migration, automated test, dan konfigurasi deployment sebaiknya dikelola bersama source code agar perubahan dapat ditelusuri.

## **7\. Environment Configuration dan Secrets**

Setiap environment harus memiliki konfigurasi masing-masing.

Contoh konfigurasi:

* Database connection.  
* Base URL.  
* Environment mode.  
* Application encryption key.  
* Google OAuth credentials.  
* RajaOngkir API key.  
* FCM credentials jika digunakan.  
* Email configuration jika nantinya dibutuhkan.  
* File storage configuration.  
* Cache configuration.  
* Logging configuration.

Ketentuan:

* Credential tidak boleh ditulis langsung di source code.  
* Credential production tidak boleh digunakan di development atau staging.  
* File `.env` tidak boleh diakses publik.  
* Secret tidak boleh dimasukkan ke Git.  
* Credential harus dapat diperbarui tanpa mengubah logika aplikasi.  
* Akses terhadap secret dibatasi.  
* Credential yang bocor harus segera diganti.

## **8\. Deployment Process**

Deployment dilakukan melalui tahapan yang konsisten.

### **8.1 Pre-deployment**

Sebelum deployment:

1. Pastikan perubahan sudah masuk ke repository.  
2. Periksa perubahan source code dan konfigurasi.  
3. Pastikan pengujian yang relevan telah dijalankan.  
4. Pastikan tidak ada bug Critical atau High yang belum diselesaikan pada fitur kritis.  
5. Periksa migration database.  
6. Pastikan kompatibilitas dengan versi aplikasi sebelumnya jika diperlukan.  
7. Periksa dependency.  
8. Pastikan backup terbaru tersedia.  
9. Siapkan rencana rollback.  
10. Tentukan waktu deployment jika berpotensi mengganggu operasional.

### **8.2 Deployment**

Tahapan deployment secara umum:

1. Siapkan versi aplikasi yang akan dirilis.  
2. Perbarui source code pada server.  
3. Instal atau perbarui dependency yang diperlukan.  
4. Terapkan konfigurasi environment.  
5. Jalankan migration database yang diperlukan.  
6. Perbarui cache aplikasi jika diperlukan.  
7. Periksa permission file dan direktori.  
8. Pastikan layanan pendukung berjalan.  
9. Jalankan pemeriksaan aplikasi.  
10. Aktifkan versi baru untuk digunakan.

Detail teknis pelaksanaan dapat menyesuaikan metode deployment dan kemampuan hosting yang dipilih.

### **8.3 Post-deployment**

Setelah deployment:

* Periksa homepage dan halaman penting.  
* Periksa login customer dan admin.  
* Periksa koneksi database.  
* Periksa katalog dan pencarian.  
* Periksa akses media.  
* Periksa fungsi checkout menggunakan skenario pengujian yang aman.  
* Periksa integrasi eksternal yang terdampak.  
* Periksa log error.  
* Pastikan tidak ada masalah pada proses terjadwal.  
* Pastikan aplikasi berjalan normal.

Jika ditemukan masalah kritis, lakukan penanganan atau rollback sesuai prosedur.

## **9\. Database Migration dan Schema Changes**

Perubahan struktur database harus dikelola melalui migration CodeIgniter 4\.

Ketentuan:

1. Perubahan struktur database harus memiliki migration.  
2. Migration harus diuji pada development dan staging sebelum production.  
3. Migration harus mempertimbangkan data yang sudah tersimpan.  
4. Perubahan yang berpotensi menghilangkan data harus mendapat perhatian khusus.  
5. Migration production harus dilakukan dengan backup yang memadai.  
6. Migration tidak boleh dijalankan sembarangan secara manual tanpa dokumentasi.  
7. Perubahan database harus kompatibel dengan versi aplikasi yang sedang digunakan selama proses deployment.

### **9.1 Backward Compatibility**

Untuk perubahan database yang berisiko, gunakan pendekatan bertahap apabila diperlukan.

Contoh:

1. Menambahkan kolom atau tabel baru.  
2. Memperbarui aplikasi agar mendukung struktur baru.  
3. Memindahkan atau menyesuaikan data.  
4. Memastikan aplikasi berjalan normal.  
5. Menghapus struktur lama setelah tidak lagi digunakan dan aman untuk dihapus.

### **9.2 Rollback Migration**

Migration yang memiliki perubahan destruktif harus direncanakan secara khusus.

Rollback migration tidak boleh dianggap sebagai pengganti backup database.

Jika rollback dapat menghilangkan atau merusak data transaksi, pemulihan harus dilakukan melalui prosedur yang lebih aman dan terencana.

## **10\. File Storage dan Media Maintenance**

Platform menyimpan media produk dan file lain sesuai kebutuhan aplikasi.

Ketentuan:

* File media harus disimpan pada lokasi penyimpanan yang sesuai.  
* File asli yang tidak diperlukan tidak perlu disimpan jika kebijakan optimasi media telah menentukan hanya file hasil optimasi yang dipertahankan.  
* Database menyimpan referensi atau lokasi file, bukan isi file media.  
* File yang masih digunakan oleh produk atau transaksi tidak boleh dihapus sembarangan.  
* Penghapusan media harus mempertimbangkan relasi dan histori.  
* File upload harus melalui validasi tipe, ukuran, dan keamanan.  
* Akses file privat harus dibatasi.  
* Backup harus mencakup file penting yang tidak dapat dibuat ulang dengan mudah.

Pembersihan file sementara dan file tidak terpakai harus dilakukan secara terkontrol.

## **11\. Backup Strategy**

Backup merupakan bagian penting untuk melindungi data dan memastikan sistem dapat dipulihkan.

Cakupan backup:

* Database production.  
* File media produk.  
* File penting yang diunggah pengguna.  
* File konfigurasi yang diperlukan untuk pemulihan.  
* Source code dan versi release.  
* Konfigurasi deployment yang relevan.

Credential dan secret harus disimpan dengan perlindungan yang memadai, bukan disalin ke lokasi backup yang dapat diakses sembarang pihak.

### **11.1 Backup Schedule**

Frekuensi backup awal yang direkomendasikan:

* Database: backup otomatis harian.  
* File media dan dokumen penting: backup berkala sesuai perubahan data.  
* Backup tambahan sebelum deployment atau perubahan database berisiko tinggi.

Frekuensi dan retensi final ditentukan berdasarkan kapasitas penyimpanan, biaya, volume transaksi, dan risiko kehilangan data.

### **11.2 Backup Storage**

Ketentuan:

* Backup tidak hanya disimpan pada lokasi yang sama dengan server production.  
* Salinan backup penting disimpan di lokasi terpisah.  
* Akses backup dibatasi.  
* Backup harus dilindungi dari akses tidak sah.  
* Backup harus memiliki informasi waktu dan versi.  
* Backup yang sudah kedaluwarsa dapat dihapus mengikuti kebijakan retensi.

### **11.3 Backup Verification**

Backup tidak boleh dianggap berhasil hanya karena proses pembuatan file selesai.

Harus dilakukan pemeriksaan:

* File backup tersedia.  
* Ukuran file masuk akal.  
* File tidak rusak.  
* Database dapat dipulihkan.  
* File media dapat diakses setelah pemulihan.  
* Data hasil restore konsisten.

## **12\. Restore dan Disaster Recovery**

Restore dilakukan apabila terjadi kehilangan, kerusakan, atau ketidaktersediaan data dan layanan.

Kemungkinan kondisi:

* Database rusak.  
* Server mengalami kegagalan.  
* File media hilang.  
* Kesalahan deployment.  
* Kesalahan migration.  
* Serangan keamanan.  
* Kerusakan atau kehilangan perangkat penyimpanan.

### **12.1 Restore Procedure**

Prosedur umum:

1. Identifikasi penyebab dan cakupan gangguan.  
2. Amankan sistem agar kerusakan tidak bertambah.  
3. Tentukan backup yang akan digunakan.  
4. Siapkan lingkungan pemulihan.  
5. Pulihkan database.  
6. Pulihkan file dan konfigurasi yang diperlukan.  
7. Periksa integritas dan konsistensi data.  
8. Jalankan pengujian fungsi penting.  
9. Aktifkan kembali layanan.  
10. Dokumentasikan proses dan hasil pemulihan.

### **12.2 Recovery Objectives**

Target pemulihan perlu ditentukan setelah infrastruktur dan volume transaksi diketahui.

Dua parameter yang digunakan:

* **Recovery Point Objective (RPO):** batas kehilangan data yang masih dapat ditoleransi berdasarkan waktu backup terakhir.  
* **Recovery Time Objective (RTO):** target waktu maksimal untuk memulihkan layanan.

Nilai RPO dan RTO belum ditetapkan pada tahap ini.

Untuk transaksi, pembayaran, stok, dan refund, pemulihan harus mengutamakan integritas data dan pencatatan keuangan.

## **13\. Monitoring dan Logging**

Production harus memiliki monitoring untuk membantu mendeteksi gangguan dan penurunan performa.

Hal yang perlu dipantau:

* Ketersediaan website.  
* Respons server.  
* Penggunaan CPU dan RAM.  
* Kapasitas penyimpanan.  
* Koneksi database.  
* Error aplikasi.  
* Error web server.  
* Kegagalan cron job atau proses terjadwal.  
* Kegagalan integrasi eksternal.  
* Status backup.  
* Masa berlaku SSL/TLS.

### **13.1 Application Logging**

Log aplikasi digunakan untuk membantu diagnosis masalah.

Ketentuan:

* Error penting harus tercatat.  
* Log harus memiliki informasi waktu dan konteks yang memadai.  
* Informasi sensitif tidak boleh dicatat secara sembarangan.  
* Log production tidak ditampilkan kepada pengunjung.  
* Log harus memiliki kebijakan rotasi dan retensi.  
* Akses log dibatasi sesuai kebutuhan.

Audit log transaksi dan aktivitas pengguna mengikuti ketentuan dokumen Security dan Business Rules, bukan digantikan oleh log teknis aplikasi.

### **13.2 Alerting**

Notifikasi gangguan dapat dikembangkan untuk kondisi penting, seperti:

* Website tidak dapat diakses.  
* Database tidak tersedia.  
* Backup gagal.  
* Kapasitas penyimpanan hampir penuh.  
* Error aplikasi meningkat.  
* Proses terjadwal gagal.

Media notifikasi dapat ditentukan kemudian berdasarkan kebutuhan operasional dan layanan yang tersedia.

## **14\. Scheduled Tasks dan Background Processes**

Proses terjadwal yang dibutuhkan aplikasi harus dikelola secara terkontrol.

Contoh:

* Pemeriksaan kedaluwarsa reservasi stok checkout.  
* Pembersihan file sementara.  
* Rotasi log.  
* Backup.  
* Pengiriman notifikasi terjadwal jika diterapkan.  
* Pemrosesan tugas sistem lainnya.

Ketentuan:

* Proses terjadwal tidak boleh berjalan ganda secara tidak terkendali.  
* Kegagalan harus dapat dicatat dan diperiksa.  
* Proses yang dijalankan ulang tidak boleh menyebabkan transaksi atau perubahan data ganda.  
* Waktu pelaksanaan harus mengikuti standar waktu aplikasi.  
* Proses yang memengaruhi stok atau transaksi harus memiliki mekanisme konsistensi data.

Mekanisme cron, scheduler, queue, atau worker akan ditentukan sesuai kemampuan hosting dan kebutuhan implementasi.

## **15\. Application Maintenance**

Pemeliharaan aplikasi dilakukan secara berkala untuk menjaga stabilitas dan kualitas.

Cakupan:

* Perbaikan bug.  
* Pembaruan fitur.  
* Optimasi performa.  
* Pemeriksaan keamanan.  
* Pemeriksaan database.  
* Pemeriksaan backup.  
* Pembersihan file sementara.  
* Pemeriksaan log.  
* Pembaruan dokumentasi.  
* Penyesuaian terhadap perubahan layanan eksternal.

Setiap perubahan yang memengaruhi fungsi harus melalui pengujian sesuai dokumen 07 — Testing and Quality Assurance.

## **16\. Dependency dan Security Updates**

Dependency aplikasi dan komponen server harus diperbarui secara berkala.

Cakupan:

* CodeIgniter 4\.  
* PHP.  
* Library dan package Composer.  
* Bootstrap.  
* JavaScript library.  
* MySQL.  
* Web server.  
* Sistem operasi dan komponen server.  
* Integrasi dan SDK pihak ketiga.

Ketentuan:

1. Gunakan versi yang masih mendapatkan dukungan keamanan.  
2. Periksa catatan rilis dan breaking changes.  
3. Periksa kompatibilitas dependency.  
4. Uji pembaruan di development dan staging.  
5. Buat backup sebelum pembaruan berisiko tinggi.  
6. Prioritaskan perbaikan kerentanan keamanan.  
7. Hindari pembaruan langsung di production tanpa pengujian.  
8. Dependency yang tidak digunakan sebaiknya dihapus.

Pembaruan keamanan kritis dapat memerlukan jadwal penanganan lebih cepat daripada pembaruan fitur biasa.

## **17\. Server dan Access Maintenance**

Akses server harus dikelola secara aman.

Ketentuan:

* Gunakan akun individual apabila didukung.  
* Hindari penggunaan akun bersama tanpa kontrol.  
* Batasi akses berdasarkan kebutuhan.  
* Gunakan autentikasi yang kuat.  
* Gunakan SSH key jika tersedia dan sesuai.  
* Nonaktifkan akses yang tidak lagi dibutuhkan.  
* Credential harus diganti jika diduga bocor.  
* Akses database production dibatasi.  
* Akses server dan tindakan administratif penting harus dapat ditelusuri jika fasilitas logging tersedia.

Akses server tidak otomatis diberikan kepada seluruh admin aplikasi. Hak akses admin dashboard berbeda dengan hak akses infrastruktur.

## **18\. Incident Handling**

Gangguan atau insiden harus ditangani secara terstruktur.

Contoh insiden:

* Website tidak dapat diakses.  
* Checkout mengalami kegagalan.  
* Data order tidak konsisten.  
* Stok tidak sesuai.  
* Pembayaran tercatat ganda.  
* Kebocoran data.  
* Credential bocor.  
* Server mengalami gangguan.  
* Integrasi eksternal tidak tersedia.

### **18.1 Incident Response**

Tahapan penanganan:

1. Identifikasi dan klasifikasi insiden.  
2. Tentukan dampak terhadap pelanggan dan operasional.  
3. Batasi dampak agar tidak meluas.  
4. Periksa log dan sumber masalah.  
5. Lakukan perbaikan atau pemulihan.  
6. Uji fungsi yang terdampak.  
7. Pulihkan operasional.  
8. Dokumentasikan penyebab, tindakan, dan hasil.  
9. Tentukan langkah pencegahan agar masalah tidak berulang.

Insiden yang berhubungan dengan transaksi keuangan, stok, dan data pelanggan harus mendapat prioritas penanganan tinggi.

### **18.2 Maintenance Mode**

Maintenance mode dapat digunakan ketika pembaruan atau pemulihan membutuhkan penghentian sementara layanan.

Ketentuan:

* Pengunjung mendapatkan informasi bahwa sistem sedang dalam pemeliharaan.  
* Halaman maintenance tidak menampilkan informasi teknis sensitif.  
* Akses admin yang diperlukan untuk pemulihan tetap dapat dilakukan secara aman.  
* Proses checkout dan perubahan transaksi tidak boleh berjalan dalam kondisi database atau aplikasi belum siap.  
* Setelah maintenance selesai, lakukan pemeriksaan fungsi utama.

## **19\. Rollback Strategy**

Rollback digunakan untuk mengembalikan aplikasi ke versi sebelumnya apabila deployment menyebabkan masalah.

Ketentuan:

* Setiap release harus dapat diidentifikasi.  
* Source code versi sebelumnya harus tersedia.  
* Perubahan konfigurasi harus dapat dikembalikan.  
* Backup harus tersedia untuk perubahan database yang berisiko.  
* Rollback harus mempertimbangkan kompatibilitas struktur database.  
* Data transaksi yang sudah terbentuk tidak boleh hilang akibat rollback aplikasi.

Rollback aplikasi tidak selalu berarti mengembalikan database ke kondisi sebelumnya.

Untuk perubahan database yang bersifat destruktif atau sudah memengaruhi transaksi, pemulihan harus menggunakan prosedur khusus agar data yang terbentuk setelah deployment tetap aman.

## **20\. Maintenance Schedule**

Jadwal pemeliharaan dapat disesuaikan berdasarkan kondisi operasional.

Rekomendasi awal:

| Frekuensi | Kegiatan |
| :---- | :---- |
| Harian | Memeriksa ketersediaan website, error penting, dan status backup. |
| Mingguan | Memeriksa kapasitas server, log, proses terjadwal, dan gangguan integrasi. |
| Bulanan | Memeriksa dependency, keamanan, performa, dan kebutuhan optimasi. |
| Berkala | Menguji restore backup, memeriksa prosedur pemulihan, dan mengevaluasi kapasitas infrastruktur. |
| Sebelum deployment | Backup, pengujian, pemeriksaan migration, dan persiapan rollback. |

Jadwal dapat disesuaikan berdasarkan tingkat risiko dan kemampuan infrastruktur.

## **21\. Deployment Documentation**

Setiap deployment penting harus memiliki catatan.

Informasi minimum:

* Nomor atau nama release.  
* Tanggal dan waktu deployment.  
* Versi atau commit source code.  
* Perubahan fitur.  
* Perbaikan bug.  
* Migration database yang dijalankan.  
* Perubahan konfigurasi.  
* Hasil pengujian.  
* Pelaksana deployment.  
* Hasil pemeriksaan setelah deployment.  
* Masalah yang ditemukan.  
* Tindakan rollback jika dilakukan.

Catatan deployment membantu proses troubleshooting dan penelusuran perubahan sistem.

## **22\. Deployment dalam Vibe Coding Workflow**

Pengembangan dengan AI coding assistant tetap harus mengikuti proses deployment yang terkontrol.

Ketentuan:

1. AI tidak boleh mengubah production secara langsung tanpa persetujuan dan prosedur yang sesuai.  
2. Setiap perubahan harus dapat ditelusuri melalui version control.  
3. Perubahan database harus memiliki migration.  
4. AI harus menjelaskan dampak perubahan terhadap konfigurasi dan dependency.  
5. AI harus mengidentifikasi risiko deployment dan kompatibilitas.  
6. AI tidak boleh menghapus data, file, atau konfigurasi production tanpa instruksi dan pemeriksaan yang jelas.  
7. Sebelum deployment, pengujian harus dijalankan sesuai tingkat risiko perubahan.  
8. Setelah deployment, hasil pemeriksaan harus benar-benar diverifikasi.  
9. Jika deployment gagal, AI harus membantu menganalisis masalah tanpa melakukan tindakan pemulihan yang berisiko secara sembarangan.  
10. Perubahan penting harus memperbarui dokumentasi terkait.

AI coding assistant dapat membantu menyiapkan migration, konfigurasi, script deployment, backup, dan dokumentasi. Namun, tindakan pada production harus tetap berada dalam kontrol pemilik sistem atau pihak yang diberi kewenangan.

## **23\. Keputusan Infrastruktur yang Ditunda**

Hal-hal berikut belum dikunci dan akan ditentukan ketika kebutuhan implementasi lebih jelas:

* Penyedia hosting.  
* Jenis hosting atau server.  
* Spesifikasi CPU, RAM, dan storage.  
* Web server.  
* Sistem deployment otomatis atau manual.  
* Platform repository.  
* Lokasi penyimpanan backup.  
* Frekuensi dan retensi backup final.  
* Target RPO dan RTO.  
* Monitoring dan alerting service.  
* Mekanisme queue dan background worker.  
* Strategi scaling.  
* Kebijakan jadwal maintenance.

Pemilihan harus mempertimbangkan kompatibilitas CodeIgniter 4, MySQL, keamanan, performa, biaya, kemudahan pemeliharaan, dan kemampuan operasional.

## **24\. Pemeliharaan Dokumen**

Dokumen ini dapat diperbarui mengikuti keputusan infrastruktur, perkembangan aplikasi, dan pengalaman operasional.

Perubahan deployment dan maintenance harus tetap konsisten dengan:

* 00 — General Overview.  
* 01 — Database and Relationships.  
* 02 — Security.  
* System Architecture.  
* 06 — Integrations and Third-Party Services.  
* 07 — Testing and Quality Assurance.

Keputusan teknis yang belum ditetapkan tidak boleh dianggap sebagai implementasi final sebelum disepakati dan didokumentasikan.

&nbsp;