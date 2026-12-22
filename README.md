# PROJECT CAPsMAN MIKROTIK 
🧠 Implementasi CAPsMAN dengan Seamless Roaming untuk Optimalisasi Jaringan Wi-Fi

📁 Penggunaan jaringan nirkabel (Wi-Fi) saat ini sudah menjadi kebutuhan utama di berbagai lingkungan seperti perkantoran, kampus, sekolah, gedung bertingkat, maupun area publik. Seiring bertambahnya jumlah pengguna dan luasnya cakupan area yang harus dilayani, satu titik akses (Access Point) saja sering kali tidak mencukupi. Diperlukan banyak AP yang bekerja secara terkoordinasi untuk menjamin cakupan sinyal yang merata di seluruh area.

Masalah yang sering muncul saat menggunakan banyak AP secara terpisah antara lain pengguna harus berpindah jaringan secara manual saat bergerak antar area, terjadi putus koneksi saat berpindah dari satu AP ke AP lain, pengaturan setiap AP harus dilakukan satu per satu sehingga tidak efisien, serta kemungkinan terjadinya interferensi antar AP yang berdampingan.
 
Teknologi CAPsMAN (Controlled Access Point System Manager) yang dikembangkan oleh MikroTik memungkinkan manajemen terpusat terhadap banyak Access Point sekaligus. Ditambah dengan fitur Seamless Roaming, pengguna dapat berpindah dari satu AP ke AP lain tanpa putus koneksi, seolah-olah terhubung ke satu jaringan Wi-Fi yang sama. Proyek ini bertujuan untuk merancang dan mengimplementasikan jaringan Wi-Fi terpusat tersebut agar layanan internet menjadi stabil, efisien, dan nyaman digunakan di area yang luas.

⌨️ Topologi


📂 Perangkat Keras yang Digunakan:

- Router Utama: MikroTik dengan fitur CAPsMAN, contoh RB750Gr3 atau hEX.

- Access Point: Perangkat MikroTik yang mendukung mode CAP, seperti cAP, wAP, atau mAP.

- Switch: Switch Ethernet untuk menghubungkan CAPsMAN Manager dengan setiap CAP.

- Kabel UTP: Kabel jaringan untuk menghubungkan setiap perangkat.

- Perangkat Klien: Smartphone, laptop, dan tablet.

🛠️ Teknologi yang Digunakan:

- CAPsMAN (Controlled Access Point System Manager)

- CAP (Controlled Access Point)

- Seamless Roaming
 
- WPAA-PSK

- DHCP Server

'Pengujian Konektivitas dan Cakupan Sinyal'
 
Tujuannya adalah memastikan setiap area mendapatkan sinyal dan terhubung ke jaringan.
 
Langkah:
 
1. Hubungkan perangkat ke SSID WIFI-KAMPUS.
​
2. Berjalan dari Lobi ke Ruang Kerja, kemudian ke Halaman.
​
3. Perhatikan kekuatan sinyal.
 
Hasil yang diharapkan:
 
- Sinyal terdeteksi di seluruh area.
​
- Perangkat tetap terhubung ke SSID yang sama.
​
- Perangkat mendapatkan alamat IP secara otomatis.
 
'Pengujian Seamless Roaming'
 
Tujuannya adalah memverifikasi koneksi saat berpindah dari satu CAP ke CAP lain.
 
Langkah:
 
1. Lakukan ping terus-menerus pada laptop atau HP.
​
2. Berjalan dari CAP 1 menuju CAP 3.
​
3. Amati apakah koneksi terputus atau waktu respons meningkat.

Kondisi	Tanpa CAPsMAN	Dengan CAPsMAN + 802.11r
Berpindah antar AP	Terputus dan koneksi ulang	Tetap terhubung
Waktu pemulihan	5–15 detik	Sangat singkat
Aplikasi	Terhenti sejenak	Berjalan stabil

Dengan aktifnya 802.11r, proses otentikasi tidak diulang dari awal sehingga perpindahan antar AP berlangsung lebih cepat.
 
'Pengujian Manajemen Terpusat'
 
Pengujian ini dilakukan dengan mengubah SSID atau kata sandi pada CAPsMAN Manager. Perubahan tersebut kemudian diperiksa apakah diterapkan oleh seluruh CAP.
 
Hasil yang diharapkan:
 
- Perubahan diterapkan secara otomatis.
​
- Tidak perlu mengatur setiap AP satu per satu.
​
- Status dan jumlah klien dapat dipantau dari Manager.

Analisis Hasil:
 
Berdasarkan pengujian, sistem CAPsMAN dapat mempermudah pengelolaan jaringan Wi-Fi pada area yang luas. Pengguna tidak perlu terhubung ulang saat berpindah karena seluruh AP menggunakan konfigurasi yang sama. Fitur Seamless Roaming juga membantu menjaga koneksi tetap stabil saat pengguna bergerak.

📕 DAFTAR PUSTAKA
 
1. MikroTik. (2024). CAPsMAN — Controlled Access Point System Manager. Diakses dari https://help.mikrotik.com
​

2. MikroTik. (2024). Wireless CAPsMAN Overview. Diakses dari https://help.mikrotik.com
​

3. MikroTik. (2024). RouterOS Wireless Configuration. Diakses dari https://help.mikrotik.com
​

4. MikroTik. (2024). DHCP Server Configuration. Diakses dari https://help.mikrotik.com
​

5. IEEE. (2016). IEEE Standard for Information Technology—Telecommunications and Information Exchange Between Systems—Local and Metropolitan Area Networks—Specific Requirements—Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications Amendment 2: Fast BSS Transition. IEEE
​

6. Sidik, I. (2023). Jaringan Nirkabel dan Konfigurasi MikroTik. Bandung: Pustaka Teknologi Informasi
​

7. Kurniawan, A. (2022). Panduan Lengkap Administrasi Jaringan dengan MikroTik. Jakarta: Penerbit Informatika
​

8. Prasetyo, B. (2021). Konsep Jaringan Komputer dan Nirkabel. Yogyakarta: Andi Offset
​

9. Sari, R., & Wijaya, D. (2023). Implementasi Seamless Roaming Menggunakan CAPsMAN pada Jaringan Wi-Fi. Jurnal Teknologi dan Jaringan Komputer, 7(2), 45–58
​

10. Tanenbaum, A. S., & Wetherall, D. J. (2021). Computer Networks. (6th ed.). Boston: Pearson










