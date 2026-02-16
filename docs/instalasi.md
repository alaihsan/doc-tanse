sidebar_position: 2

Instalasi & Setup

Bagian ini ditujukan untuk tim IT atau administrator yang akan memasang aplikasi ini di server atau komputer lokal. Jika Anda adalah pengguna biasa, silakan lewati halaman ini.

Persyaratan Sistem

Sebelum memulai, pastikan komputer Anda sudah terinstal:

Python 3.8 atau lebih baru.

Git (Opsional, untuk clone repository).

Langkah Instalasi

Ikuti langkah-langkah berikut di Terminal atau Command Prompt:

1. Persiapan Folder

Masuk ke folder proyek aplikasi.

2. Buat Lingkungan Virtual (Virtual Environment)

Sangat disarankan menggunakan virtual environment agar sistem Python komputer Anda tetap bersih.

# Untuk Windows
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Untuk MacOS / Linux
python3 -m venv .venv
source .venv/bin/activate


3. Install Dependensi

Install semua library yang dibutuhkan aplikasi.

pip install -r my_app/requirements.txt


4. Setup Database & Admin

Jalankan script untuk membuat database dan akun Super Admin pertama kali.

python create_super_admin.py


:::info
Script ini akan membuat user Super Admin default dengan:

Username: superadmin

Password: super123
:::

5. Menjalankan Aplikasi

Jalankan aplikasi Flask.

python my_app/app.py


Buka browser Anda dan akses alamat: http://127.0.0.1:5000/

Akun Demo

Secara default, instalasi juga membuat akun sekolah demo:

Username: admin_demo

Password: admin123