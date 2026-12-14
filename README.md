# Spring Catalog API

Aplikasi latihan untuk mengelola katalog produk. Backend menyediakan REST API berbasis Spring Boot, sedangkan folder `frontend/` berisi antarmuka sederhana untuk login dan mengelola produk.

## Fitur

- Melihat daftar produk dan detail produk.
- Menambah, mengubah, dan menghapus produk.
- Validasi nama, ID, dan harga produk.
- Login demo yang menghasilkan JWT.
- Endpoint produk dilindungi token JWT.
- Antarmuka web untuk login dan mengelola katalog.

## Teknologi dan prasyarat

- Java 21
- MySQL
- Maven Wrapper (`./mvnw`)
- Spring Boot, Spring Security, Spring Data JPA, dan JWT

## Menjalankan aplikasi

1. Pastikan MySQL berjalan. Konfigurasi bawaan memakai database `catalog_db` pada `localhost:3306`, username `root`, dan password kosong. Sesuaikan `src/main/resources/application.properties` dengan konfigurasi MySQL lokal Anda bila berbeda.
2. Siapkan secret JWT melalui environment variable. Gunakan nilai acak yang kuat untuk lingkungan pengembangan:

   ```bash
   export JWT_SECRET='ganti-dengan-secret-panjang-dan-acak'
   ```

   Di Windows Command Prompt, gunakan `set JWT_SECRET=ganti-dengan-secret-panjang-dan-acak`.
3. Jalankan backend dari direktori proyek:

   ```bash
   ./mvnw spring-boot:run
   ```

   Di Windows, gunakan `mvnw.cmd spring-boot:run`.
4. Backend berjalan pada `http://localhost:8081`.

## Menjalankan frontend

Dengan backend aktif, jalankan server file statis dari direktori proyek:

```bash
python -m http.server 5500 --directory frontend
```

Buka `http://localhost:5500/login.html` di browser. Login demo yang tertanam di kode adalah username `admin` dan password `password123`; kredensial ini hanya untuk latihan dan tidak aman untuk penggunaan produksi.

## Endpoint API

Semua endpoint berikut menggunakan base URL `http://localhost:8081`.

| Metode | Endpoint | Keterangan |
| --- | --- | --- |
| `POST` | `/api/auth/login` | Login dan menerima JWT; tidak memerlukan token. |
| `GET` | `/api/products` | Mengambil semua produk; memerlukan token. |
| `GET` | `/api/products/{id}` | Mengambil satu produk; memerlukan token. |
| `POST` | `/api/products` | Menambahkan produk; memerlukan token. |
| `PUT` | `/api/products/{id}` | Mengubah nama dan harga produk; memerlukan token. |
| `DELETE` | `/api/products/{id}` | Menghapus produk; memerlukan token. |

Contoh body untuk login:

```json
{
  "username": "admin",
  "password": "password123"
}
```

Gunakan nilai `token` dari respons login pada header `Authorization` untuk endpoint produk:

```text
Authorization: Bearer <token>
```

Contoh body untuk menambahkan produk:

```json
{
  "id": "P001",
  "name": "Contoh Produk",
  "price": 25000
}
```

Harga minimum yang diterima adalah `1000`. Untuk mengubah produk, kirim `name` dan `price`; ID produk ditentukan dari URL.

## Menjalankan pengujian

```bash
./mvnw test
```
