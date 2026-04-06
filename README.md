<img width="1869" height="469" alt="Cuplikan layar 2026-04-06 143411" src="https://github.com/user-attachments/assets/1b01ac35-2f93-4ef9-97dc-d29b4d0f92bc" />
<img width="575" height="401" alt="Cuplikan layar 2026-04-06 143634" src="https://github.com/user-attachments/assets/724ca3a6-6791-48d0-9ff2-13afe8a69fa3" />

1. Struktur Database (Tabel User)
Untuk mengelola data login, dibuat tabel user dengan struktur sebagai berikut:

id: Primary key dengan fitur auto_increment.

username: Identitas nama pengguna.

useremail: Alamat email yang digunakan untuk login.

userpassword: Kata sandi pengguna (disimpan dalam format hash untuk keamanan).

2. Model User (UserModel.php)
Model ini berfungsi untuk menangani segala operasi basis data yang berkaitan dengan tabel user, termasuk pencarian data email saat proses validasi login.

3. Controller User & Fungsi Login
Controller ini mengatur logika masuk dan keluar sistem:

Sign In: Proses pencocokan email dan password yang diinput pengguna dengan data di database.

Session Management: Jika login berhasil, data pengguna akan disimpan ke dalam session agar sistem mengenali bahwa pengguna tersebut telah terautentikasi.

Logout: Menghancurkan session yang aktif dan mengarahkan kembali pengguna ke halaman login.

4. Filter Autentikasi (Auth.php)
Filter bertindak sebagai penjaga gerbang (middleware).

Fungsi: Memeriksa apakah pengguna sudah login sebelum mengakses menu admin.

Keamanan: Jika pengguna mencoba mengakses URL /admin tanpa login, filter akan secara otomatis menolak akses dan mengarahkan pengguna ke halaman login.

5. Konfigurasi Routes
Melakukan pengelompokan (grouping) pada rute admin. Semua rute di dalam grup admin diberikan filter auth untuk memastikan hanya pengguna yang sah yang dapat mengelola artikel.
