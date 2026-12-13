# ABD NET

Portal awal ABD NET untuk manajemen layanan internet multi-cabang.

## Hosting

- Frontend statis: GitHub Pages.
- Backend aplikasi: Google Apps Script (belum dipindahkan ke GitHub Pages).
- Database: Google Sheets.
- Penyimpanan dokumen: Google Drive.

## GitHub Pages

Aktifkan melalui **Settings → Pages**:
- Source: Deploy from a branch
- Branch: `main`
- Folder: `/(root)`

Alamat situs:
https://alhifny3-cpu.github.io/abd-net/

## Status saat ini

Repository ini baru berisi halaman awal statis (`index.html`). Halaman ini belum menjadi aplikasi operasional dan belum terhubung ke database atau backend.

Frontend aplikasi yang tersedia sebelumnya menggunakan `google.script.run`, yang hanya tersedia di halaman HTML Service Apps Script. Karena itu, frontend tersebut tidak dapat dipindahkan begitu saja ke GitHub Pages.

## Arsitektur integrasi yang harus diselesaikan

Sebelum dipakai untuk data nyata, diperlukan lapisan API yang aman antara GitHub Pages dan backend. Implementasi harus mencakup:
- autentikasi dan sesi/token yang aman;
- otorisasi role dan pembatasan data per cabang di sisi server;
- validasi input dan perlindungan request lintas-origin;
- endpoint API untuk dashboard, pelanggan, tagihan, transaksi, invoice, voucher, dan router;
- pengujian login, isolasi 10 cabang, transaksi, dan audit keamanan.

Jangan menyimpan password, token, ID database privat, kredensial MikroTik, atau kunci payment gateway di repository publik.

## Catatan

Jangan masukkan data pelanggan atau transaksi produksi sampai integrasi API dan pengujian keamanan selesai.
