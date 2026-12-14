# JWT Authentication - Week 12

## Question 1: Mengapa JWT lebih baik daripada session-based authentication?

JWT memiliki keunggulan karena autentikasi dapat dilakukan menggunakan token yang dikirim oleh client pada setiap request. Server dapat memvalidasi token menggunakan signature tanpa harus menyimpan session untuk setiap pengguna.

JWT juga cocok untuk REST API dan aplikasi yang memiliki frontend dan backend terpisah. Namun, JWT tidak selalu lebih baik daripada session-based authentication. Session memiliki keunggulan dalam hal pencabutan sesi secara langsung dan pengelolaan sesi di sisi server.

## Question 2: Mengapa secret key harus disimpan di environment variable, bukan di application.properties?

Secret key merupakan informasi sensitif yang digunakan untuk membuat dan memvalidasi signature JWT.

Jika secret key ditulis langsung di application.properties, ada risiko informasi tersebut ikut terunggah ke repository GitHub.

Dengan environment variable, secret key dapat disimpan di luar source code sehingga lebih aman dan memudahkan pengaturan konfigurasi pada lingkungan development maupun production.

## Question 3: Mengapa JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter?

JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter agar token JWT dapat diperiksa lebih dahulu dalam security filter chain.

Filter tersebut membaca header Authorization, memvalidasi token, dan mengambil identitas pengguna.

Jika token valid, informasi autentikasi dimasukkan ke SecurityContextHolder sehingga Spring Security dapat mengenali pengguna ketika memproses request ke endpoint yang dilindungi.

## Question 4: Mengapa endpoint /api/auth/** harus public, sedangkan /api/products/** harus authenticated?

Endpoint /api/auth/** harus public karena pengguna belum memiliki token ketika pertama kali melakukan login. Jika endpoint login membutuhkan autentikasi, pengguna tidak dapat memperoleh token untuk masuk ke aplikasi.

Sebaliknya, endpoint /api/products/** harus authenticated karena hanya pengguna yang sudah memiliki token JWT valid yang boleh mengakses data produk.

Dengan demikian, endpoint autentikasi dapat digunakan untuk memperoleh token, sedangkan endpoint produk dilindungi oleh autentikasi.

## Question 5: Mengapa token yang sudah dikirim dari browser masih valid setelah logout di frontend?

Logout pada frontend biasanya hanya menghapus token dari localStorage browser.

Penghapusan tersebut tidak otomatis menghapus atau membatalkan token yang sudah diterbitkan oleh server. Selama signature token valid dan token belum kedaluwarsa, server masih dapat menerimanya jika token tersebut dikirim kembali.

Untuk mencabut token sebelum kedaluwarsa, aplikasi memerlukan mekanisme tambahan seperti token blacklist atau mekanisme revocation.
