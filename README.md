# Runner Apps v1 — panduan
Demo PWA Android dan web. Tiada pelayan, akaun sebenar, GPS atau gerbang pembayaran. Jangan masukkan alamat peribadi sebenar untuk ujian.

## Komputer
Ekstrak ZIP. Buka index.html untuk demo asas. Untuk PWA, buka terminal dalam folder dan jalankan `python -m http.server 8000` (Python 3 diperlukan), kemudian buka http://localhost:8000.

## Android
Hos semua fail dalam folder ini pada hos laman statik HTTPS (contohnya GitHub Pages: buat repositori, muat naik semua fail, Settings > Pages > Deploy from a branch > main / root). Buka URL yang diberikan oleh hos menggunakan Chrome Android. Menu tiga titik > Tambahkan pada skrin utama / Pasang aplikasi jika ditawarkan. Ini PWA, bukan APK atau aplikasi Play Store.

## Ujian
Pelanggan: pilih servis, isi dua lokasi contoh dan jarak, pilih pembayaran, hantar. Runner: terima dan kemas kini tugasan sehingga selesai. Admin: lihat ringkasan. Kembali ke pelanggan untuk menyemak status. Data disimpan dalam localStorage pelayar yang sama, tidak dikongsi antara telefon. Semua peranan terbuka untuk demo. Caj RM5 + RM1/km ialah contoh, bukan kadar rasmi. Online ialah pilihan simulasi sahaja.

## Sebelum pelancaran
Tambah backend, akaun dan kawalan akses, pangkalan data bersama, pengiraan jarak peta, gerbang pembayaran berlesen, perlindungan data, dan ujian keselamatan. Jangan gunakan demo ini untuk operasi sebenar.
