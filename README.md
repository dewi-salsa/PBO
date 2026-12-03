<div align="center">

  <!-- Header Banner -->
  <img src="[URL_BANNER_CAPSULE_RENDER]" alt="Banner PBO" />

  <p>
    <img src="[URL_BADGE_LANGUAGE]" alt="Language" />
    <img src="[URL_BADGE_MODUL]" alt="Modul" />
    <img src="[URL_BADGE_KONSEP_OOP]" alt="Konsep OOP" />
  </p>

</div>

# Project Mandiri — Sistem Kafe & Manajemen Pasokan (PBO Java)

Repositori ini berisi kumpulan kode sumber (*source code*) proyek mandiri mata kuliah **Pemrograman Berorientasi Objek (PBO)** yang dikembangkan secara bertahap dari **Pertemuan 1 hingga Pertemuan 9**. Studi kasus yang diangkat adalah **Sistem Kasir, Reservasi Meja, dan Manajemen Pasokan Kafe** (pengelolaan stok bahan baku, pemesanan menu makanan/minuman, serta sistem *booking* meja).

## Identitas Mahasiswa
* **Nama:** Dewi Salsabila Noviana
* **NIM:** 20250801231
* **Kelas:** CR001 *(sesuaikan jika berbeda)*
* **Mata Kuliah:** Pemrograman Berorientasi Objek (Java)

## Struktur Direktori & Evolusi Materi

Setiap folder di dalam repositori ini merupakan proyek mandiri yang berdiri sendiri sesuai capaian materi pada tiap pertemuan praktikum:

| Folder Pertemuan | Topik Materi | Daftar File | Konsep Utama yang Diimplementasikan |
| :--- | :--- | :--- | :--- |
| [Pertemuan_01_Pengenalan_OOP](./Pertemuan_01_Pengenalan_OOP) | Pengenalan PBO | Main.java | Struktur dasar class, method main(), dan tampilan output katalog menu & stok awal kafe. |
| [Pertemuan_02_TipeData_Variabel_Method_Ekspresi](./Pertemuan_02_TipeData_Variabel_Method_Ekspresi) | Tipe Data, Variabel, Method & Ekspresi | Main.java | Deklarasi variabel (String, int, double, boolean), operasi aritmatika subtotal/pajak, dan method dasar. |
| [Pertemuan_03_Control_Statement](./Pertemuan_03_Control_Statement) | Control Statement | Main.java | Input pengguna (Scanner), percabangan switch-case untuk menu utama, dan validasi stok/diskon dengan if-else. |
| [Pertemuan_04_Function_dan_Parameter](./Pertemuan_04_Function_dan_Parameter) | Function & Parameter | Main.java | Pemisahan fungsi returning value (hitungSubtotal, hitungDiskon) dan fungsi void (tampilkanMenu, cetakStruk). |
| [Pertemuan_05_Encapsulation_Concept](./Pertemuan_05_Encapsulation_Concept) | Encapsulation (Concept) | MenuItem.java, BahanBaku.java, Main.java | Pemisahan class model dengan atribut private serta pintu akses *Getter & Setter* untuk menjaga keamanan data stok dan harga. |
| [Pertemuan_06_Encapsulation_Case_Study](./Pertemuan_06_Encapsulation_Case_Study) | Encapsulation (Case Study) | MenuItem.java, BahanBaku.java, Meja.java, InputKafe.java, Main.java | Pemisahan arsitektur multi-class (Model, Input Handler, Main), pengelolaan array standar, serta pengiriman parameter berbasis objek. |
| [Pertemuan_07_Memory_Management](./Pertemuan_07_Memory_Management) | Memory Management | MenuItem.java, BahanBaku.java, Meja.java, InputKafe.java, Main.java | Penggunaan static variable/method untuk nomor transaksi global, pelacakan Call Stack, Simple Variables Frame, dan Reference Variables Frame. |
| [Pertemuan_08_09_Inheritance](./Pertemuan_08_09_Inheritance) | Inheritance (Basic & Details) | MenuItem.java, Minuman.java, Makanan.java, BahanBaku.java, Meja.java, InputKafe.java, Main.java | Penerapan *Hierarchical Inheritance* (extends, protected, super(...), @Override, dan operator instanceof). |


## Fitur Utama Program (Versi Final Sesi 8 & 9)
1. **Hierarki Menu Berbasis Subclass:** Pemisahan kategori menu menjadi kelas induk `MenuItem` dan kelas turunan (`Minuman` dan `Makanan`), lengkap dengan atribut serta perilaku spesifik di tiap turunan.
2. **Manajemen Pasokan & Validasi Stok Otomatis:** Memantau ketersediaan stok bahan baku/menu secara *real-time* dan menolak pesanan apabila jumlah melebihi sisa stok yang tersedia.
3. **Sistem Reservasi Meja (*Table Booking*):** Mengelola status ketersediaan meja kafe (tersedia atau terisi) beserta kapasitas pelanggan.
4. **Perhitungan Diskon & Pajak Otomatis:** Menghitung potongan harga secara otomatis berdasarkan syarat promo/kategori item tertentu serta menampilkan rincian total pembayaran pada struk.
5. **Pelacakan Memori & Transaksi Static:** Mencatat total transaksi secara global menggunakan variabel `static` dan memverifikasi hubungan pewarisan objek secara *runtime* menggunakan `instanceof`.

## Cara Menjalankan Program
1. Buka salah satu folder pertemuan (misalnya `Sesi_08_09_Inheritance`) ke dalam proyek Java di **Apache NetBeans IDE** atau editor Java lainnya.
2. Pastikan seluruh file `.java` di dalam folder sesi tersebut berada dalam satu *package* yang sama.
3. Jalankan file **`Main.java`** (*Run File* / `Shift + F6`), lalu pilih fitur kasir, reservasi meja, atau manajemen pasokan melalui konsol.

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=FFFFFF&height=60&section=footer&text=dewi-salsa%20%E2%80%A2%20PBO%20Java&fontSize=14&fontColor=EC4899" width="100%" />
</div>
