DOKUMEN SPESIFIKASI KEBUTUHAN PERANGKAT LUNAK

SI LABORATORY “Sistem Informasi Laboratorium”

untuk: 
Sistem Informasi Laboratorium di Teknik Informatika

Dipersiapkan oleh: Kelompok 11
Aviananda Dwi Rahma Juliarti 	(5114100085)
Nafiar Rahmansyah 		(5114100109)	
Rahmatin Nadia		        (5114100130)

Jurusan Teknik Informatika - Institut Teknologi Sepuluh Nopember
Kampus ITS Keputih Sukolilo Surabaya

1	Pendahuluan

1.1	Tujuan Penulisan Dokumen

Dokumen ini berupa SKPL(Spesifikasi Kebutuhan Perangkat Lunak) atau SRS (Software Requirements Specification) Tujuan penulisan dokumen ini adalah memberikan penjelasan mengenai rancangan perangkat lunak dalam menajemen system informasi laboratorium di Teknik Informatika ITS yang baik. Penjelasam yang akan di maksudkan dalam dokumen ini, berisi penjelasan umum, spesifikasi fungsi dan sebagainya secara detil. Dokumen ini akan digunakan sebagai pemandu dalam pengembangan perangkat lunak serta sebagai bahan evaluasi baik pada saat proses maupun akhir dalam pengembanganya. Diharapkan dengan di susunnya dokumen ini, pengembangan perangkat lunak akan lebih terarah dan terfokus sehingga hasil dari pengembangan perangkat lunak akan menghasil perangkat lunak yang lebih baik dan terhindar dari ambiguitas maupun kekurangan lainnya. 

1.2	Lingkup Masalah

Perangkat lunak yang dibangun adalah Sistem Informasi Laboratorium di Teknik Informatika ITS, yaitu merupakan perangkat lunak berupa sebuah sistem informasi yang melayani pengenalan tentang Laboratorium di Teknik Informatika ITS serta membantu proses reservasi dalam Laboratorium Teknik Informatika ITS tersebut . Sistem yang dibangun tersebut dapat melakukan hal-hal sebagai berikut:
1)	Menampung informasi Laboratorium Teknik Informatika ITS baik informasi tentang jenis laboratorium, fasilitas yang dimiliki, jadwal penggunaan laboratorium, dsb.
2)	Menjadi media yang membantu dalam proses reservasi laboratorium.
3)	Menjadi media informasi barang hilang di laboratorium yang bersangkutan.
Dengan adanya sistem informasi Laboratorium Teknik Informatika ITS ini diharapkan agar warga Teknik Informatika ITS (baik mahasiswa, dosen, dsb) dapat lebih mudah dalam mengetahui info laboratorium yang ada (jadwal penggunaan laboratorium, fasilitas, barang hilang, dsb.).

1.3	Definisi dan Istilah

Berikut adalah daftar definisi dan istilah penting yang digunakan dalam dokumen SKPL ini:
o	SRS	: Software Requirements Specification, atau SKPL	: Spesifikasi Kebutuhan Perangkat Lunak
		Dokumen hasil analisis yang berisi spesifikasi kebutuhan perangkat lunak.
o	IEEE	: Institute of Electrical and Electronics Engineering
		Standar internasional untuk pengembangan dan perancangan produk.
o	ANSI	: American National Standard Institute Lembaga Standardisasi Amerika.
o	TBD	: To Be Defined
o	LAN	: Local Area Network
o	SI Laboratory	: Sistem Informasi Laboratorium Teknik Informatika ITS

1.4	Aturan Penamaan dan Penomoran

Penulisan dokumen SKPL ini menggunakan berbagai macam aturan penamaan  dan penomoran yang berbeda-beda untuk beberapa bagian tertentu. Aturan penamaan dan penomoran yang digunakan berdasarkan hal/bagian tersebut adalah seperti yang tercantum pada Tabel 1 berikut ini.
![image](https://cloud.githubusercontent.com/assets/24291138/26333800/c34a2dc6-3f8a-11e7-9377-563ef47823a1.png)

1.5	Referensi

Dokumen-dokumen yang digunakan sebagai referensi dalam pembuatan SKPL ini adalah sebagai berikut :
1)	Dokumen Software Requirement Spesification (SRS) – IEEE tahun 1999 oleh Karl E. Wiegers.
2)	Panduan Penggunaan dan Pengisian Spesifikasi Perangkat Lunak (SKPL), Jurusan Teknik Informatika, Institut Teknologi Sepuluh November.
3)	Panduan Penggunaan dan Pengisian Spesifikasi Perangkat Lunak (SKPL), Jurusan Teknik Informatika, Institut Teknologi Bandung.

1.6	Ikhtisar Dokumen

Dokumen ini secara garis besar terdiri dari tiga bab dengan perincian sebagai berikut:

●	Bab 1 Pendahuluan, merupakan pengantar dokumen SKPL ini yang berisi tujuan penulisan dokumen, lingkup masalah, juga memuat definisi dan istilah yang digunakan  serta deskripsi umum dokumen yang merupakan ikhtisar dokumen SKPL.

●	Bab 2 Deskripsi Global Perangkat Lunak, mendefinisikan perspektif produk perangkat lunak serta asumsi dan ketergantungan yang digunakan dalam pengembangan Sistem Informasi Laboratorium Teknik Informatika ITS.

●	Bab 3 Deskripsi Rinci Kebutuhan, mendeskripsikan kebutuhan khusus bagi Sistem Informasi Beasiswa, yang meliputi kebutuhan antarmuka eksternal, kebutuhan fungsionalitas, kebutuhan performansi, batasan perancangan, atribut sistem perangkat lunak, dan kebutuhan lain dari Sistem Informasi Teknik Informatika ITS. 

2	Deskripsi Umum Perangkat Lunak

2.1	Deskripsi Umum Sistem 

Sistem informasi laboratorium teknik informatika ITS merupakan sistem yang menampung informasi laboratorium yang berada dalam teknik informatika ITS dan menjadi media yang antarmukanya membantu setiap warga teknik informatika ITS maupun masyarakat umum dalam proses reservasi. SI ini berisi informasi tentang laboratorium teknik informatika termasuk deskripsi, harga, serta fasilitas yang dimiliki wisma tersebut. Dalam sistem ini terdapat 3 pengguna yang berhubungan dengan sistem ini, yaitu penyewa (termasuk mahasiswa, dosen dan non-pegawai lainya), staff beserta pemilik wisma. Penyewa memiliki hak untuk mengakses informasi tentang wisma, melakukan reservasi, membatalkan reservasi, dan melakukan pembayaran. Petugas bertugas memanajemen data penyewa, memanajemen data reservasi serta membuat laporan dan rekapitulasi.  Pemilik hanya bertujuan untuk melihat hasil laporan saja. Sistem informasi ini dapat di akses oleh semua orang.
Sistem perangkat lunak yang dibangun memiliki beberapa bagian utama berdasarkan pengguna, yaitu adalah sebagai berikut : 
1)	Dari sisi User, sistem menyediakan berbagai macam fasilitas untuk mempermudah penggunaan dan lebih cepat dalam mengakses informasi tentang laboratorium teknik informatika termasuk fasilitas yang dimiliki, peminjaman laboratorium, barang hilang di laboratorium yang bersangkutan. Selain itu juga untuk membantu proses reservasi laboratorium.
2)	Dari sisi admin, sistem dapat menangani beberapa proses pengelolaan jadwal peminjaman laboratorium, peminjaman fasilitas laboratorium, dan pengelolaan barang hilang.

2.2	Fungsi Produk

Perangkat Lunak SiHotMa  ini mempunyai beberapa fungsi utama, antara lain:
1.	(SKPL-F1) Dapat menampilkan informasi laboratorium di Teknik Informatika ITS.
2.	(SKPL-F2) Dapat melakukan reservasi laboratorium.
3.	(SKPL-F3) Dapat menampilkan barang hilang di laboratorium.
4.	(SKPL-F4) Dapat melakukan peminjaman fasilitas laboratorium.
5.	(SKPL-F5) Dapat mengonfirmasi reservasi laboratorium.
6.	(SKPL-F6) Dapat menambah data barang hilang.
7.	(SKPL-F7) Dapat mengubah data barang hilang.
8.	(SKPL-F8) Dapat mengonfirmasi peminjaman fasilitas.

2.3	Karakteristik Pengguna

Karakteristik pengguna dari Sistem Informasi Beasiswa ini dijabarkan dalam tabel sebagai berikut :

![image](https://cloud.githubusercontent.com/assets/24291138/26333831/ff0310a8-3f8a-11e7-8e5d-41f6344f5df4.png)

2.4	Batasan

Pengembangan Sistem wisma ini memiliki keterbatasan-keterbatasan yaitu sebagai berikut  :
1.	Sistem Informasi Laboratorium Teknik Informatika ITS dibuat dengan menggunakan bahasa HTML, PHP.
2.	Antarmuka hanya berupa tampilan menu sederhana.
3.	Keterbatasan dari sisi perangkat keras yang digunakan, contohnya kapasitas storage yang terbatas, dan input hanya berupa text dan angka, serta beberapa karakter. 
4.	Software pendukung yang digunakan adalah DBMS SQL-Server, Visual Studio 2012, Notepad++ dan Sublime text 3. 

2.5	Lingkungan Operasi 

Aplikasi sistem informasi wisma di ITS ini akan berfungi dengan spesifikasi :
Platform sistem operasi	: Microsoft Windows
Versi sistem operasi	: Windows Server 2003/XP SP2/Vista/7/8/10
DBMS			: SQL-Server
Kerangka kerja		: HTML dan PHP

3	Deskripsi Umum Kebutuhan 

3.1	Kebutuhan antarmuka eksternal

3.1.1	Antarmuka pengguna

SI Laboratory menggunakan antarmuka yang indah dilihat. Pengguna dapat mengakses menggunakan semua web browser.

3.1.2	Antarmuka perangkat keras

Sistem SI Laboratory berjalan di komputer server. Semua computer yang terinstall SIBES harus saling terhubung dalam LAN.

3.1.3	Antarmuka perangkat lunak

SI Laboratory adalah program yang akan dibangun menggunakan bahasa HTML, PHP, SQL-Server dan akan berjalan pada semua web browser

3.1.4	Antarmuka komunikasi

SI Laboratory merupakan sistem yang terhubung di jaringan internet.

3.2	Deskripsi Fungsional

3.2.1	Use Case Diagram 

![image](https://cloud.githubusercontent.com/assets/24291138/26333860/3640cfec-3f8b-11e7-9818-b8d14faee410.png)

3.2.2	Fungsi 1: Melihat Jadwal Lab

3.2.2.1	Skenario: Melihat Jadwal Lab

![image](https://cloud.githubusercontent.com/assets/24291138/26333896/872bc844-3f8b-11e7-921c-1ae5477380cd.png)

3.2.3	Fungsi 2: Melihat Fasilitas Laboratorium

3.2.3.1	Skenario: Melihat Fasilitas Laboratorium

![image](https://cloud.githubusercontent.com/assets/24291138/26333915/a4dc65b0-3f8b-11e7-8db4-3b23e148710d.png)

3.2.4	Fungsi 3 : Melihat Barang Hilang

3.2.4.1	Skenario: Melihat Barang Hilang

![image](https://cloud.githubusercontent.com/assets/24291138/26333989/1395cf1e-3f8c-11e7-95b6-c301390446f4.png)

3.2.4.2	Fungsi 4 : Melakukan Reservasi

3.2.4.3	Skenario: Melakukan Reservasi

![image](https://cloud.githubusercontent.com/assets/24291138/26567486/e8b2756e-4525-11e7-863f-95c0a471a739.png)

3.2.5	Fungsi 5 : Meminjam Fasilitas Lab

3.2.5.1	Skenario: Meminjam Fasilitas Lab

![image](https://cloud.githubusercontent.com/assets/24291138/26334030/4f3d50d2-3f8c-11e7-9095-998649ecb7c0.png)

3.2.6	Fungsi 6 : Mengonfirmasi Peminjaman Fasilitas

3.2.6.1	Skenario: Mengonfirmasi Peminjaman Fasilitas

![image](https://cloud.githubusercontent.com/assets/24291138/26334053/703d60ec-3f8c-11e7-9bec-e807be7744a9.png)

3.2.7	Fungsi 7 : Mengonfirmasi Reservasi

3.2.7.1	Skenario: Mengonfirmasi Reservasi

![image](https://cloud.githubusercontent.com/assets/24291138/26567516/1094e8fa-4526-11e7-9f1d-91fcdd81ec4f.png)

3.2.8	Fungsi 8 : Menambahkan Barang Hilang

3.2.8.1	Skenario: Menambahkan Barang Hilang

![image](https://cloud.githubusercontent.com/assets/24291138/26334091/b5ee9412-3f8c-11e7-9d2a-c27a20b28115.png)

3.2.9	Fungsi 9 : Merubah Data Barang Hilang

3.2.9.1	Skenario: Merubah Data Barang Hilang

![image](https://cloud.githubusercontent.com/assets/24291138/26334104/cee62ff2-3f8c-11e7-8146-46eb169e5058.png)


dibawah ini kami sertakan link SKPL versi 2 kelompok kami
http://bit.ly/SKPL_SILAB_V2