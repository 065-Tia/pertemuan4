# LAPORAN PRAKTIKUM 04
## IMPLEMENTASI BACKEND DAN DATABASE MYSQL

### 1. Tujuan Praktikum

Praktikum ini bertujuan untuk memahami proses implementasi backend yang terhubung dengan database MySQL. Mahasiswa mempelajari persiapan project backend, instalasi package, menjalankan database, serta penggunaan Prisma ORM untuk mengelola data.

### 2. Persiapan Praktikum

| No. | Perangkat | Kegunaan |
|---|---|---|
| 1 | Visual Studio Code | Mengelola source code |
| 2 | Node.js | Menjalankan backend |
| 3 | npm | Mengelola package |
| 4 | MySQL | Menyimpan data aplikasi |
| 5 | Prisma ORM | Menghubungkan backend dengan database |
| 6 | PowerShell | Menjalankan perintah |

### 3. Langkah-Langkah Pengerjaan

#### 3.1 Membuka Project Backend
Project backend disiapkan menggunakan Visual Studio Code. Terminal digunakan untuk menjalankan perintah pada direktori project.

#### 3.2 Instalasi Package
Instalasi package dilakukan menggunakan perintah:

`npm install`

#### 3.3 Menjalankan Database MySQL
Database MySQL disiapkan sebagai tempat penyimpanan data aplikasi.

#### 3.4 Menjalankan Prisma Generate
Prisma Client dibuat berdasarkan konfigurasi Prisma menggunakan perintah:

`npm run generate`

#### 3.5 Migrasi Database
Migrasi digunakan untuk menerapkan struktur tabel ke dalam database menggunakan perintah:

`npm run db:deploy`

#### 3.6 Memasukkan Data Awal Menggunakan Seed
Seed digunakan untuk memasukkan data awal ke database menggunakan perintah:

`npm run db:seed`

#### 3.7 Menjalankan Backend
Backend dijalankan menggunakan perintah:

`npm run dev`

#### 3.8 Melakukan Health Check
Pemeriksaan API dilakukan menggunakan:

`curl -i http://localhost:3000/api/v1/health`

### 4. Penjelasan Source Code

- `schema.prisma`: Mendefinisikan struktur database.
- `seed.js`: Menjalankan proses pengisian data awal.
- `seed-data.js`: Mengatur proses penyimpanan data contoh.
- `fixtures.json`: Menyimpan data contoh.
- `db.js`: Mengatur koneksi Prisma Client.
- `server.js`: Menjalankan server backend.

### 5. Perubahan Kode

Bagian ini menjelaskan perubahan konfigurasi atau source code yang benar-benar dilakukan selama praktikum.

### 6. Hasil Pengujian

#### 6.1 Pengujian Berhasil
Menjelaskan hasil pengujian ketika aplikasi berhasil memproses permintaan.

#### 6.2 Pengujian Gagal
Menjelaskan hasil pengujian ketika aplikasi menolak permintaan yang tidak sesuai.

#### 6.3 Ringkasan Hasil Pengujian
Hasil pengujian akan dicatat berdasarkan praktik yang benar-benar dilakukan.

### 7. Jawaban Pertanyaan Praktikum

#### 7.1 Dari mana input fitur berasal dan di file mana input tersebut diperiksa?
Input berasal dari pengguna melalui permintaan API dan diperiksa melalui proses validasi backend.

#### 7.2 Fungsi apa yang mengubah data atau state, dan kapan respons ditampilkan kepada pengguna?
Perubahan data dilakukan melalui fungsi pengolahan data dan Prisma Client. Respons diberikan setelah backend selesai memproses permintaan.

#### 7.3 Apa yang terjadi jika request gagal sebelum dan sesudah penyimpanan?
Jika gagal sebelum penyimpanan, data belum masuk ke database. Jika gagal setelah penyimpanan, perlu diperiksa apakah transaksi sudah selesai atau dibatalkan.

### 8. Kesimpulan

Praktikum ini memberikan pemahaman mengenai implementasi backend, penggunaan database MySQL, Prisma ORM, migrasi database, dan seed. Seluruh proses tersebut membantu mahasiswa memahami bagaimana aplikasi mengelola dan menyimpan data.