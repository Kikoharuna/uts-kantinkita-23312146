# Kebutuhan Nonfungsional KantinKita

Kebutuhan nonfungsional menjelaskan standar kualitas, keamanan, kinerja, dan batasan operasional yang harus dipenuhi oleh sistem KantinKita.

## 1. Kinerja Sistem

Sistem harus mampu menampilkan hasil dari permintaan umum, seperti melihat daftar menu dan status pesanan, dalam waktu maksimal 3 detik untuk sekurang-kurangnya 95% permintaan ketika koneksi jaringan stabil.

## 2. Keamanan Sistem

Sistem harus menerapkan autentikasi pengguna dan pembatasan hak akses berdasarkan peran. Password pengguna tidak boleh disimpan dalam bentuk teks biasa, melainkan harus menggunakan metode hashing yang sesuai.

## 3. Ketersediaan Sistem

Sistem ditargetkan memiliki tingkat ketersediaan minimal 99% selama jam operasional kantin dalam periode satu bulan.

## 4. Responsivitas Antarmuka

Antarmuka KantinKita harus dapat digunakan melalui komputer dan perangkat mobile dengan lebar layar minimal 360 piksel tanpa menyebabkan komponen utama saling bertumpuk.

## 5. Keandalan Data

Sistem harus mencegah terjadinya pencatatan transaksi ganda ketika pengguna mengirim ulang permintaan akibat gangguan koneksi. Pengujian dilakukan dengan memastikan satu permintaan transaksi yang sama tidak menghasilkan lebih dari satu transaksi.