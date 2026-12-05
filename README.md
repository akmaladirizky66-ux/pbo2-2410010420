# P10 - Class Diagram dan Struktur Proyek MVC

## 1. Deskripsi Tugas

Praktikum 10 merupakan tugas mata kuliah Pemrograman Berbasis Objek 2 (PBO 2) dengan materi Class Diagram dan Struktur Proyek MVC.

Pada praktikum ini dibuat aplikasi **SiPerpus (Sistem Informasi Perpustakaan)** untuk mengelola data buku menggunakan bahasa pemrograman Java dengan konsep Model-View-Controller (MVC).

Tujuan praktikum:
- Memahami class diagram, atribut, method, relasi, dan multiplicity.
- Menerapkan konsep interface dan DAO (Data Access Object).
- Memisahkan kode program menggunakan pola MVC.
- Membuat aplikasi Java Swing menggunakan Apache NetBeans.
- Mengelola data buku melalui fitur tambah, ubah, hapus, dan pencarian.

## 2. Teknologi yang Digunakan

- Java JDK 21 atau lebih baru.
- Apache NetBeans.
- Maven.
- Java Swing.
- FlatLaf 3.5.4.
- Git dan GitHub.

## 3. Struktur Proyek

Struktur paket aplikasi:

```text
p10-mvc-siperpus/
├── src/
│   └── main/
│       └── java/
│           └── id/ac/uniska/pbo2/siperpus/
│               ├── model/
│               │   └── Buku.java
│               ├── dao/
│               │   ├── BukuDao.java
│               │   └── memori/
│               │       └── BukuDaoMemori.java
│               ├── view/
│               │   ├── PanelBuku.java
│               │   ├── DialogBuku.java
│               │   ├── JendelaBuku.java
│               │   └── BukuTableModel.java
│               ├── controller/
│               │   └── BukuController.java
│               └── AplikasiBuku.java
└── pom.xml
```

## 4. Jawaban Eksperimen Praktikum 6

### 1. Mengganti BukuDaoMemori.denganContoh() menjadi new BukuDaoMemori()

**Jawaban:**

Jika kode diganti menjadi `new BukuDaoMemori()`, aplikasi akan menampilkan tabel buku yang kosong karena objek DAO dibuat tanpa data contoh.

Kelas yang perlu diubah hanya `AplikasiBuku.java`, tepatnya pada bagian pembuatan objek DAO.

### 2. Menambahkan buku dengan kode PBO-001

**Jawaban:**

Jika menambahkan buku dengan kode PBO-001 yang sudah digunakan, aplikasi akan menampilkan pesan kesalahan karena kode buku tidak boleh sama.

Setelah pesan kesalahan muncul, dialog akan dibuka kembali dengan isian sebelumnya sehingga pengguna tidak perlu mengetik ulang seluruh data buku.

### 3. Memindahkan pemanggilan dao.hapus ke dalam PanelBuku

**Jawaban:**

Jika pemanggilan `dao.hapus()` dipindahkan ke dalam `PanelBuku`, kelas tersebut harus mengenal dan menggunakan interface `BukuDao`.

Hal ini melanggar pola MVC karena View seharusnya hanya bertugas menampilkan komponen dan data, bukan mengakses DAO secara langsung.

Penghapusan data seharusnya ditangani oleh `BukuController`, kemudian Controller memanggil DAO untuk menghapus data.

### 4. Menambahkan method stokHabis() pada interface BukuDao

**Jawaban:**

Kelas `BukuDaoMemori` akan mengalami kesalahan kompilasi karena belum mengimplementasikan method `stokHabis()` yang baru ditambahkan pada interface `BukuDao`.

Setiap kelas yang mengimplementasikan interface tersebut wajib menyediakan implementasi method yang dideklarasikan, kecuali kelas tersebut bersifat abstract.

### 5. Menambahkan tombol Cetak pada PanelBuku tanpa membuat event

**Jawaban:**

Kelas yang perlu diubah adalah `BukuController` karena Controller bertanggung jawab mengatur aksi atau event dari tombol yang terdapat pada View.

`PanelBuku` hanya bertugas menyediakan tampilan tombol dan getter agar tombol dapat diakses oleh Controller. Dengan demikian, logika ketika tombol Cetak ditekan tetap berada di Controller, bukan di View.

## 5. Cara Menjalankan Aplikasi

1. Clone repository ke komputer.
2. Buka Apache NetBeans.
3. Pilih Open Project dan buka folder `p10-mvc-siperpus`.
4. Tunggu hingga dependency Maven selesai dimuat.
5. Klik kanan proyek, kemudian pilih Clean and Build.
6. Jalankan kelas `AplikasiBuku.java`.
7. Aplikasi SiPerpus akan terbuka dan menampilkan halaman pengelolaan data buku.

## 6. Deklarasi Penggunaan AI

Dalam pengerjaan tugas Praktikum PBO 2 Pertemuan 10 ini, saya menggunakan bantuan AI ChatGPT sebagai alat bantu untuk:

- Membantu memahami materi Class Diagram dan pola MVC.
- Membantu menyusun kalimat jawaban eksperimen Praktikum 6.
- Membantu menyusun dan merapikan dokumentasi README.md agar sesuai format.