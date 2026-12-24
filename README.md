# UsahaKalku — PWA lokal untuk iPhone

UsahaKalku adalah aplikasi kalkulator HPP dan harga jual untuk usaha kuliner. Versi 1.3 ini merupakan **PWA statis tanpa backend dan tanpa akun**. Data bahan, menu, resep, pengaturan, serta bundling disimpan di IndexedDB pada browser/perangkat yang digunakan.

## Fitur
- Dashboard ringkasan usaha
- Tambah, edit, dan hapus bahan baku
- Tambah, edit, dan hapus menu serta komposisi resep
- Kalkulasi HPP bahan, kemasan, overhead, profit, margin, dan harga rekomendasi
- Simulasi harga GoFood, GrabFood, dan ShopeeFood dengan persentase fee yang bisa diubah
- Bundling dan simulasi diskon
- Ekspor laporan CSV
- Ekspor dan pemulihan cadangan data JSON
- Logo SVG tampil di sidebar dan ikon PWA untuk Home Screen, service worker, dan app shell offline setelah kunjungan pertama

## Memasang di iPhone
1. Ekstrak ZIP, lalu unggah **isi folder `usahakalku-pwa`** (file `index.html`, `app.js`, `styles.css`, `sw.js`, `manifest.webmanifest`, dan folder `icons`) ke layanan static hosting yang menyediakan HTTPS. File `index.html` harus berada di direktori utama folder proyek (misalnya `/arel/`). Seluruh aset menggunakan path relatif agar cocok dengan GitHub Pages project site seperti `https://kikifaqih.github.io/arel/`. Aplikasi PWA membutuhkan HTTPS agar service worker dapat bekerja.
2. Buka URL situs tersebut melalui **Safari** di iPhone.
3. Tunggu halaman selesai dimuat sekali dengan koneksi internet.
4. Tekan tombol **Bagikan** di Safari.
5. Pilih **Tambahkan ke Layar Utama** (*Add to Home Screen*), lalu tekan **Tambah**.
6. Jalankan UsahaKalku melalui ikon yang muncul di Home Screen.

Setelah kunjungan pertama berhasil dan service worker selesai terpasang, app shell dapat dibuka tanpa internet. Data tersimpan di perangkat yang sama.

## Penyimpanan data dan cadangan
- Data tidak dikirim ke server dan tidak disinkronkan ke perangkat lain.
- Data disimpan pada IndexedDB milik browser/origin situs ini.
- Gunakan menu **Pengaturan → Cadangkan & pulihkan data → Unduh cadangan JSON** secara berkala.
- Untuk memulihkan, buka aplikasi pada perangkat/origin yang sama, pilih **Pulihkan dari file**, lalu pilih file JSON cadangan.
- Jangan menghapus data situs di Safari atau menghapus instalasi web app sebelum membuat cadangan. Penghapusan data browser dapat menghapus database lokal.

## Catatan
- Tidak diperlukan Node.js, database server, login, atau koneksi internet untuk kegiatan kalkulasi sehari-hari setelah PWA terpasang dan app shell tercache.
- Persentase fee marketplace adalah asumsi yang dapat diedit, bukan tarif resmi yang dijamin selalu berlaku.
- Aplikasi ini menyertakan beberapa bahan dan menu contoh. Silakan edit atau hapus sesuai usaha sendiri.
