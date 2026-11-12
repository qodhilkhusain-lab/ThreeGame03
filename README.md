# ThreeGame03

## Fitur kasir

- Menu dapat dipilih saat rental dimulai atau ditambahkan saat sesi berjalan. Menu yang belum dibayar dapat dipilih dan dibayar kemudian dari rincian sesi berjalan.
- Rincian checkout memisahkan biaya rental dan biaya menu, dengan harga satuan dikali jumlah untuk tiap menu.
- Jumlah menu saat memulai sesi atau menambah menu diatur dengan tombol tambah/kurang, bukan diketik manual.
- Pembayaran menu berjalan memungkinkan petugas mengatur jumlah tiap menu dengan tombol tambah/kurang; jumlah yang dibayar tidak bisa melebihi item yang belum lunas dan total diperbarui otomatis.
- Biaya rental paket PS dapat ditandai lunas saat memulai sesi; mode LOSS tetap tidak menerima pembayaran di muka.
- Rincian sesi berjalan memisahkan menu dan rental yang sudah dibayar dari yang belum; pembayaran rental paket dapat dicatat di muka, sedangkan rental mode LOSS dibayar saat checkout.
- Total pada rincian sesi berjalan hanya menghitung saldo yang belum dibayar.
- Saat checkout, aplikasi menampilkan jumlah yang sudah dibayar dan sisa yang harus dibayar; pelunasan sisa dicatat otomatis tanpa memasukkan nominal manual. Jika masih ada tagihan pada transaksi yang sudah ditutup, pelunasan dapat dicatat dari tabel Riwayat & Keuangan.
- Durasi paket yang dipilih pada sesi LOSS dihitung sejak awal sesi, sehingga waktu yang sudah berjalan mengurangi sisa durasi paket. Durasi paket yang sedang berjalan dapat diperpanjang atau diubah ke mode LOSS tanpa mengubah waktu mulai; pada mode LOSS, tarif dihitung proporsional dari seluruh waktu sesi.
- Sesi berjalan dapat dipindahkan ke TV kosong yang dipilih dari rincian sesi. Waktu mulai, tarif, pesanan, dan pembayaran sesi tetap dibawa ke TV tujuan.
- Rekap Excel/Word tetap memuat total transaksi, pembayaran diterima, dan rincian omzet per kategori.
- Ringkasan Riwayat & Keuangan menampilkan biaya rental dan biaya menu/snack secara terpisah. Riwayat tetap memuat jumlah dibayar dan sisa tagihan untuk penagihan; rekap Excel juga memisahkan rincian penerimaan.
- Panel Admin dipisah menjadi Unit & Tarif, Barang & Stok, serta Riwayat & Shift.

Transaksi lama tetap ditampilkan dan dianggap lunas sesuai data riwayat sebelumnya. Pencatatan pembayaran bertahap berlaku untuk sesi dan pembayaran yang dibuat setelah fitur ini tersedia.