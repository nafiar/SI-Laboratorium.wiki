# Instalasi Project di Lokal
## Clone Repositori
### Git
sebelum clone repositori pastikan anda sudah menginstall git. anda dapat download dan install git pada [https://git-scm.com/downloads](https://git-scm.com/downloads) 

### Clone repositori
Masuk ke folder tempat ada ingin memasang project ini. Klik kanan pada folder tempat anda ingin menginstal aplikasi misal C:\Users\lenovo\Desktop\Website > Pilih Git Bash here. Masukkan command berikut :

`git clone https://github.com/nafiar/SI-Laboratorium.git`

Masukkan username dan password bila diminta saat cloning repositori.

## Instalasi Laravel
Project yang kami buat menggunakan laravel untuk mempermudah routing dan penggunaan blade pada setiap halaman prototype. Untuk menginstal Laravel dibutuhkan sedikit configurasi sebagai berikut.

### Composer 
Composer merupakan PHP package management, seperti apt-get di Linux. Untuk menginstal Laravel anda harus menginstall compoer terlebih dahulu. Anda dapat download dan install composer pada link berikut [https://getcomposer.org/download/](https://getcomposer.org/download/) klik Composer-Setup.exe untuk download installer kemudian jalankan setup dan ikuti prosedur instalasi.

## Configurasi Laravel
Pastikan composer sudah terinstal. 

### instalasi Vendor Laravel

Semua library yang digunakan Laravel terdapat di folder /vendor. Namun, folder ini tidak disertakan direpositori sehingga harus diunduh. Daftar apa saja yang harus diunduh ada di file /composer.json. Cara mengunduh library tersebut ada dua cara.

Dengan perintah composer install / composer update dari Command Prompt pada root directory project. Jadi, buka CMD di C:\Users\lenovo\Desktop\Website\SI-Laboratorium, kemudian jalankan composer install. Bila anda masih belum menutup git bash setelah proses clone anda harus masuk ke direktori project terlebih dahulu, masukkan perintah 

`cd SI-Laboratorium` 

Kemudian anda dapat menjalankan perintah berikut : 

`composer dump-autoload`

`composer update`

Karena project ini menggunakan Laravel maka harus setting environtmen. Setting environment sudah tersedia pada file /.env.example, untuk setting environtment and cukup menjalankan command berikut pada root direktori project. Jadi, buka CMD di C:\Users\lenovo\Desktop\Website\SI-Laboratorium, bila anda masih belum menutup git bash setelah proses di atas anda dapat menjalankan perintah berikut : 

`cp .env.example .env`

`php artisan key:generate`

Untuk dapat menjalankan project pada localhost jalankan perintah berikut pada root direktori : 

`php artisan serve`

akan muncul hasil seperti berikut : "Laravel development server started: <http://127.0.0.1:8000>". Bila sudah muncul seperti ini web sudah bisa di akses di localhost pada port 8000

## Akses Web pada browser
Buka browser dan akses ke alamat http://localhost:8000 atau http://127.0.0.1:8000 maka akan muncul halaman landing page web SI-Laboratorium