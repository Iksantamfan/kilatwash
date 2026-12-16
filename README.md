# KilatWash

Demo portofolio aplikasi kasir laundry multi cabang, dibangun dari PRD UI/UX KilatWash SaaS v1.0.

Ini demo, bukan SaaS beneran. Data contoh tersimpan di localStorage browser pengunjung, tanpa login, tanpa database, tanpa layanan berbayar. Notifikasi WhatsApp berupa tombol kirim pesan dengan teks nota lengkap, cetak struk memakai dialog print browser khusus area struk 58mm.

## Fitur

- Kasir split screen, katalog layanan 65 persen dan panel tiket 35 persen di desktop, bertumpuk rapi di HP dengan bar tiket melayang.
- Navigasi adaptif, slim icon rail 72px di desktop dan tablet, bottom navigation 4 menu di HP.
- Outlet switcher 3 cabang contoh, ganti cabang menyaring antrean, pelanggan, dan laporan.
- Layanan kiloan dengan modal berat desimal, preset cepat, pilihan parfum, subtotal real time.
- Layanan satuan sekali klik, qty bertambah tanpa baris duplikat.
- Promo dan catatan tersembunyi di balik tombol tambah, kode HEMAT10 memotong 10 persen.
- Pembayaran lunas tunai, QRIS, transfer, atau bayar nanti, lengkap dengan hitung kembalian.
- Struk thermal 58mm dengan QR pelacakan yang membuka halaman cek status order.
- Antrean produksi dengan filter status, progress bar 4 tahap, lanjut status satu klik, tombol lunasi.
- Pelanggan dengan tier Reguler, Gold, VIP, dan tombol buat order langsung.
- Laporan 4 kartu KPI, grafik tren omzet 7 hari, pengaturan SaaS tersimpan lokal, tes cetak, reset data demo.
- Cek status cucian dari kode nota atau QR, tanpa login.

## Teknologi

Satu file HTML, CSS, dan JavaScript vanilla. Font Plus Jakarta Sans. QR code dibuat lokal di browser dengan pustaka qrcode-generator yang ditanam di file.

## Cara coba

Buka file index.html di browser, atau kunjungi versi live-nya. Data contoh 36 order di 3 cabang langsung tersedia, tombol reset ada di menu Laporan.

Dibuat oleh Iksan Maulana sebagai portofolio.
