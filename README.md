# Student Management - Java Swing + JDBC MySQL

**NIM :** F1D02510003
**Nama :** Arni Kumara Dewi

## Deskripsi

Aplikasi desktop sederhana untuk mengelola data mahasiswa (ID, Nama, Umur). Antarmuka dibuat dengan Java Swing dan data disimpan di database MySQL menggunakan JDBC. Fitur yang tersedia:

- **Add**: menambah data mahasiswa baru (dengan validasi input).
- **Delete**: menghapus data mahasiswa yang dipilih pada tabel.
- **Refresh**: memuat ulang data dari database.

## Komponen Utama GUI yang Digunakan

### 1. Top-Level Container

| Class | Fungsi |
|-------|--------|
| `JFrame` | Jendela utama aplikasi. Class `StudentGUI` meng-extend `JFrame`. |

### 2. Intermediate Container

| Class | Fungsi |
|-------|--------|
| `JPanel` | `inputPanel` untuk form Name dan Age, `buttonPanel` untuk tombol Add, Delete, Refresh. |
| `JScrollPane` | Membungkus `JTable` agar tabel dapat di-scroll. |

### 3. Atomic Component

| Class | Fungsi |
|-------|--------|
| `JLabel` | Label "Name:" dan "Age:". |
| `JTextField` | Input nama dan umur mahasiswa. |
| `JButton` | Tombol Add, Delete, dan Refresh. |
| `JTable` | Menampilkan data mahasiswa dari database (dibantu `DefaultTableModel`). |
| `JOptionPane` | Menampilkan pesan peringatan, sukses, atau error. |

### 4. Layout Classes

| Class | Dipakai pada |
|-------|--------------|
| `BorderLayout` | Susunan utama `JFrame`: form di NORTH, tabel di CENTER, tombol di SOUTH. |
| `GridLayout` | `inputPanel` (2 baris x 2 kolom: label dan input). |
| `FlowLayout` | `buttonPanel` (layout bawaan `JPanel`) untuk menata tombol berjajar. |

### 5. Event Listener

| Class / Interface | Method yang di-override | Fungsi |
|-------------------|-------------------------|--------|
| `ActionListener` (interface, ditulis dengan lambda) | `actionPerformed()` | Tombol Add memanggil `addStudent()`, Delete memanggil `deleteStudent()`, dan Refresh memanggil `loadStudents()`. |

## Komponen JDBC yang Digunakan

| Class / Interface | Fungsi |
|-------------------|--------|
| `DriverManager` | Membuat koneksi ke database MySQL. |
| `Connection` | Koneksi aktif ke database `akademik`. |
| `Statement` | Menjalankan query `SELECT` untuk memuat data. |
| `PreparedStatement` | Menjalankan `INSERT` dan `DELETE` dengan parameter. |
| `ResultSet` | Membaca hasil query. |
| `SQLException` | Menangani error database. |

## Struktur Repositori

```
.
├── README.md
├── StudentGUI.java
├── mysql-connector-j-xx.x.x.jar
├── tampilan_awal.png
└── setelah_tambah.png
```

