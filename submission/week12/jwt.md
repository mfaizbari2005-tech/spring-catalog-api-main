# Jawaban Pertanyaan Lab Week 12 - JWT Login & Proteksi API

### Question 1: Mengapa JWT lebih baik daripada session-based authentication?
Menurut pemahaman saya setelah mengimplementasikan JWT pada project ini, keunggulan utama JWT dibandingkan *session-based authentication* terletak pada sifatnya yang **stateless**. Pada *session-based authentication*, server harus menyimpan data sesi (*session ID*) setiap pengguna yang login di dalam memori atau database server. Semakin banyak pengguna yang aktif, beban memori server akan semakin berat dan aplikasi menjadi sulit untuk di-*scale* secara horizontal ke banyak server karena data sesi terikat pada satu server tertentu.

Sebaliknya, dengan JWT, server tidak perlu menyimpan state sesi apa pun karena seluruh informasi identitas pengguna (*claims*) dan masa berlakunya sudah dikemas di dalam token yang ditandatangani secara kriptografis oleh server. Server cukup memvalidasi *signature* token pada setiap request menggunakan *secret key* yang sama. Selain lebih ringan dan mudah diskalakan (*scalable*), pengiriman JWT lewat header HTTP (`Authorization: Bearer <token>`) juga jauh lebih fleksibel untuk REST API yang diakses oleh berbagai klien (seperti web frontend, aplikasi mobile, maupun Postman) serta terhindar dari ketergantungan pada *cookie* browser yang rentan terhadap serangan CSRF.

---

### Question 2: Mengapa secret key harus disimpan di environment variable, bukan di application.properties?
Karena file `application.properties` adalah bagian dari kode sumber project yang ikut dilacak oleh Git dan di-*push* ke repository GitHub. Jika saya menuliskan *secret key* secara langsung (*hardcoded*) di dalam `application.properties`, siapa pun yang memiliki akses atau melihat repository tersebut dapat membaca *secret key* tersebut. Apabila *secret key* bocor, pihak luar bisa membuat dan menandatangani token JWT palsu yang dianggap sah oleh backend sehingga seluruh proteksi endpoint API bisa ditembus.

Dengan menyimpannya di *environment variable* (`JWT_SECRET`) pada sistem operasi dan hanya memanggil referensinya melalui `${JWT_SECRET}` di `application.properties`, nilai kunci rahasia tetap tersimpan aman secara lokal maupun di server produksi tanpa pernah ikut ter-*commit* ke GitHub. Selain itu, cara ini memudahkan penggantian *secret key* sewaktu-waktu tanpa perlu mengubah atau mem-build ulang kode aplikasi.

---

### Question 3: Mengapa JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter?
Dalam arsitektur Spring Security, setiap HTTP request yang masuk akan diproses secara berurutan melalui rantai filter (*Security Filter Chain*). `UsernamePasswordAuthenticationFilter` merupakan filter bawaan Spring Security yang dirancang untuk memproses autentikasi berbasis form login tradisional yang mengirimkan username dan password.

Pada aplikasi REST API yang saya buat di lab ini, mekanisme sesi sudah diubah menjadi `STATELESS` dan `formLogin` dinonaktifkan. Klien tidak mengirimkan username dan password pada setiap request ke endpoint `/api/products/**`, melainkan mengirimkan token JWT melalui header `Authorization: Bearer <token>`. Oleh karena itu, `JwtAuthenticationFilter` harus ditempatkan **sebelum** `UsernamePasswordAuthenticationFilter` agar token JWT dapat dicegat, diekstrak, dan divalidasi terlebih dahulu. Jika token valid, filter ini akan langsung mendaftarkan objek `Authentication` pengguna ke dalam `SecurityContextHolder`, sehingga saat request diteruskan ke tahap pemeriksaan otorisasi berikutnya, Spring Security sudah mengenali bahwa request tersebut terautentikasi.

---

### Question 4: Mengapa endpoint `/api/auth/**` harus public, sedangkan `/api/products/**` harus authenticated?
Endpoint `/api/auth/**` (khususnya `POST /api/auth/login`) berfungsi sebagai gerbang awal bagi pengguna untuk memverifikasi kredensial dan mendapatkan token JWT. Sebelum melakukan login, pengguna belum memiliki token apa pun. Jika endpoint `/api/auth/**` ikut dikunci dengan aturan `authenticated()`, maka tidak akan ada pengguna yang bisa mengakses endpoint login untuk memperoleh token (terjadi *deadlock* autentikasi). Oleh karena itu, `/api/auth/**` harus diatur sebagai `permitAll()` (publik).

Sebaliknya, endpoint `/api/products/**` mengelola data utama aplikasi katalog produk, mulai dari membaca daftar produk (`GET`) hingga menambah, mengubah, dan menghapus data (`POST`, `PUT`, `DELETE`). Endpoint ini harus diatur sebagai `authenticated()` untuk melindungi data bisnis agar hanya pengguna yang sudah login dan menyertakan token JWT yang sah saja yang dapat mengakses atau memanipulasi data produk, sementara request tanpa token atau bertoken tidak valid otomatis ditolak dengan status `401 Unauthorized`.

---

### Question 5: Mengapa token yang sudah dikirim dari browser masih valid setelah logout di frontend?
Hal ini terjadi karena JWT bersifat **stateless** dan **self-contained**. Informasi identitas pengguna beserta waktu kedaluwarsanya (*expiration time*, yang pada lab ini diatur selama 24 jam) sudah tertanam langsung di dalam token tersebut dan ditandatangani oleh server. Backend tidak menyimpan daftar token aktif di memori maupun di database.

Ketika saya menekan tombol **Logout** di halaman frontend, kode JavaScript hanya menjalankan `localStorage.removeItem('jwtToken')` untuk menghapus token dari penyimpanan lokal browser dan mengarahkan tampilan kembali ke `login.html`. Proses logout di sisi frontend tersebut tidak mengirimkan sinyal pembatalan apa pun ke server. Akibatnya, selama masa berlaku 24 jam pada token tersebut belum habis dan *signature*-nya masih valid, apabila token lama tersebut disalin dan dikirim ulang secara manual (misalnya lewat Postman), backend tetap akan memvalidasi dan menerimanya sebagai token yang sah hingga waktu kedaluwarsanya berakhir.