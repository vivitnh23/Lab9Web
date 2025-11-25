# Lab9Web
# Nama : Vivit Nurul Hidayah
# NIM : 312410110
# Kelas : TI.24.A.1
# Mata Kuliah : Pemrograman Web
# Dosen : Agung Nugroho S.Kom, M.Kom

#  README – Proyek Web Pembelian Ponsel (Modularisasi & Routing PHP)

Proyek ini dibuat sebagai implementasi **Konsep Modularisasi** dan **Routing** pada mata kuliah *Pemrograman Web*. Aplikasi ini merupakan **web sederhana pembelian ponsel** yang memiliki fitur login, dashboard, serta manajemen user.

README ini menjelaskan **struktur folder, fungsi setiap file, cara kerja routing, serta cara menjalankan aplikasi**.

---

##  Struktur Direktori Proyek

Struktur yang digunakan sesuai instruksi praktikum:

```
project/
│── index.php
│
│── config/
│   └── database.php
│
│── views/
│   ├── header.php
│   ├── footer.php
│   └── dashboard.php
│
│── modules/
│   ├── user/
│   │   ├── list.php
│   │   └── add.php
│   │
│   └── auth/
│       ├── login.php
│       └── logout.php
│
│── assets/
│   ├── css/
│   └── js/
```

---

##  Penjelasan Setiap Folder & File

### **1. index.php**

* Berfungsi sebagai file utama.
* Menangani **routing halaman** berdasarkan parameter `?page=`.
* Memanggil header, konten, dan footer secara modular.

### **2. config/database.php**

* Berisi koneksi ke database (MySQL/MariaDB).
* Digunakan di semua modul yang membutuhkan query.

### **3. views/**

Berisi template tampilan yang dipakai di semua halaman:

* **header.php** → Navbar + pembuka HTML
* **footer.php** → Penutup HTML
* **dashboard.php** → Halaman utama setelah login

### **4. modules/**

Folder berisi modul-modul aplikasi.

####  **modules/auth/**

* **login.php** → Form login + proses validasi user
* **logout.php** → Menghapus session dan mengarahkan kembali ke login

#### **modules/user/**

* **list.php** → Menampilkan data user dari database
* **add.php** → Form tambah user baru

### **5. assets/**

Folder berisi file pendukung:

* CSS
* JavaScript

---

## Routing (Sistem Arah Halaman)

Routing menggunakan parameter:

```
index.php?page=
```

Contoh:

| URL                       | Halaman                                |
| ------------------------- | -------------------------------------- |
| index.php?page=auth/login | Halaman Login                          |
| index.php?page=dashboard  | Dashboard                              |
| index.php?page=user/list  | List User                              |
| index.php?page=user/add   | Form Tambah User                       |
| index.php                 | Default → Dashboard (jika sudah login) |

Jika halaman tidak ditemukan, maka tampil pesan error.

---

## Cara Kerja Modularisasi

Semua halaman tidak ditulis secara terpisah sepenuhnya.
Struktur yang digunakan:

```php
include 'views/header.php';
include $pageContent;     // halaman dari routing
include 'views/footer.php';
```

Keuntungan:

* Tampilan seragam
* File lebih rapih
* Mudah dikembangkan

---

## Struktur Database (Singkat)

Tabel yang digunakan: **users**

Kolom:

* id
* username
* password
* role (admin/user)

Data login diambil dari tabel ini.

---

## Cara Menjalankan Proyek

1. Simpan folder ke dalam:

   ```
   htdocs/ (untuk XAMPP)
   ```
2. Jalankan **Apache** & **MySQL**.
3. Import database (file .sql jika ada).
4. Buka browser:

   ```
   http://localhost/project/
   ```
5. Login menggunakan akun dari tabel **users**.
6. Aplikasi siap digunakan.

---

## Teknologi yang Digunakan

* PHP 8
* MySQL/MariaDB
* HTML5
* CSS
* Modular PHP Routing

---

## Penutup

Proyek ini dirancang agar lebih terstruktur, mudah dikembangkan, dan sesuai dengan instruksi praktikum tentang **modularisasi** dan **routing**.

---
