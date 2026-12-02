# Asset Kantorku

Aplikasi manajemen aset kantor: pengadaan, registrasi, serah terima, peminjaman, sampai penghapusan (disposal) aset, semuanya dengan approval manager dan audit trail.

Dokumen terkait:
- [docs/BUSINESS_PROCESS_AND_DESIGN.md](docs/BUSINESS_PROCESS_AND_DESIGN.md) — rancangan proses bisnis, flowchart, dan ERD.
- [docs/DEPLOY.md](docs/DEPLOY.md) dan [docs/DOCKER.md](docs/DOCKER.md) — cara instalasi dan deploy.

---

## Daftar Menu (Urut Berdasarkan Urutan Pengerjaan)

Kerjakan menu dari atas ke bawah. Menu di bawah membutuhkan data dari menu di atasnya.

| No | Menu | Sub-menu | Harus diisi dulu | Dikerjakan oleh |
|---|---|---|---|---|
| 1 | Master Data | Departemen | – | System/Asset Administrator |
| 2 | Master Data | Lokasi | – | System/Asset Administrator |
| 3 | Master Data | Kategori Aset | – | Asset Administrator |
| 4 | Master Data | Vendor | – | Asset Administrator |
| 5 | Master Data | Karyawan | Departemen, Lokasi | System Administrator |
| 6 | Role Based Access | Daftar Role, Matriks Otorisasi | – | System Administrator |
| 7 | Role Based Access | Pengguna & Multi Role | Karyawan, Role | System Administrator |
| 8 | Administrasi | Pengaturan | Karyawan (untuk approver eskalasi) | System Administrator |
| 9 | Pengadaan Aset | Ajukan Pengadaan, Daftar Pengadaan | Departemen, Kategori Aset, Vendor, Lokasi, Pengguna | Staff → Manager → Asset Administrator |
| 10 | Approval Inbox | – | Ada pengajuan berstatus menunggu approval | Manager |
| 11 | Asset Register | Katalog Aset, Registrasi Aset | Kategori Aset, Lokasi (atau hasil penerimaan Pengadaan) | Asset Administrator |
| 12 | Serah Terima Aset | Ajukan Serah Terima, Daftar Pengajuan, Aset Dipegang | Aset berstatus Tersedia, Karyawan, Lokasi | Staff/Admin → Manager → Asset Administrator |
| 13 | Peminjaman Aset | Ajukan Peminjaman, Daftar Pengajuan, Pinjaman Aktif | Aset berstatus Tersedia, Karyawan, Lokasi | Staff/Admin → Manager → Asset Administrator |
| 14 | Disposal Aset | Ajukan Penghapusan, Daftar Disposal | Aset tanpa serah terima/pinjaman aktif | Staff/Admin → Manager → Asset Administrator |
| 15 | Dashboard | – | Data transaksi | Semua role |
| 16 | Laporan | – | Data aset dan transaksi | Manager, Admin, Auditor |
| 17 | Administrasi | Audit Log | – | System Administrator, Auditor |

Menu **Notifikasi** (ikon lonceng) dan **Profil Saya** (menu pengguna) bisa dipakai kapan saja.

---

## Alur Pengerjaan Tiap Menu

### 1. Master Data › Departemen
- **Perlu ke menu:** tidak ada.
- **Langkah:** tambah departemen (kode, nama, status aktif).
- **Dipakai oleh:** Karyawan, Pengadaan Aset (cost center).

### 2. Master Data › Lokasi
- **Perlu ke menu:** tidak ada.
- **Langkah:** tambah lokasi kantor/ruangan.
- **Dipakai oleh:** Karyawan (lokasi kerja), Registrasi Aset, penerimaan Pengadaan, Serah Terima, Peminjaman.

### 3. Master Data › Kategori Aset
- **Perlu ke menu:** tidak ada.
- **Langkah:** tambah kategori beserta kodenya. Kode kategori menjadi prefix asset tag.
- **Dipakai oleh:** Pengadaan Aset (item), Registrasi Aset.

### 4. Master Data › Vendor
- **Perlu ke menu:** tidak ada.
- **Langkah:** tambah vendor/pemasok.
- **Dipakai oleh:** Pengadaan Aset saat Asset Administrator mencatat pemesanan (PO).

### 5. Master Data › Karyawan
- **Perlu ke menu:** Departemen, Lokasi.
- **Langkah:**
  1. Input karyawan level atas (manager) lebih dulu.
  2. Input karyawan lain dan isi **Atasan Langsung**. Kolom ini menentukan siapa yang menyetujui pengajuan karyawan tersebut.
  3. Pastikan status kerja **Aktif**. Karyawan nonaktif tidak bisa mengajukan atau menerima aset.
- **Dipakai oleh:** Pengguna, Pengaturan, semua pengajuan dan Approval Inbox.

### 6. Role Based Access › Daftar Role & Matriks Otorisasi
- **Perlu ke menu:** tidak ada.
- **Langkah:**
  1. Buat/cek role (Staff, Manager, Asset Administrator, System Administrator, Auditor).
  2. Atur hak akses tiap role di **Matriks Otorisasi**.
- **Dipakai oleh:** Pengguna & Multi Role.

### 7. Role Based Access › Pengguna & Multi Role
- **Perlu ke menu:** Karyawan, Daftar Role.
- **Langkah:**
  1. Buat akun login (nama, email, kata sandi).
  2. Tautkan ke **Karyawan Terkait**. Tanpa tautan ini, pengguna tidak bisa mengajukan permintaan atau menjadi approver.
  3. Pilih satu atau lebih role.
- **Catatan:** karyawan tanpa akun tetap bisa dipilih sebagai penerima atau peminjam aset.

### 8. Administrasi › Pengaturan
- **Perlu ke menu:** Karyawan.
- **Langkah:** isi nama perusahaan, **Approver Eskalasi** (dipakai jika atasan kosong/nonaktif atau sama dengan pemohon), durasi maksimal peminjaman, dan ukuran maksimal lampiran.

### 9. Pengadaan Aset
- **Perlu ke menu:** Departemen, Kategori Aset, Vendor, Lokasi, Pengguna (yang tertaut ke Karyawan).
- **Langkah:**
  1. **Staff** › *Ajukan Pengadaan*: isi judul, departemen, justifikasi, tanggal dibutuhkan, item (kategori, spesifikasi, jumlah, estimasi harga), lalu **Submit**.
  2. **Manager** › *Approval Inbox*: setujui atau tolak (alasan wajib saat menolak).
  3. **Asset Administrator** › *Daftar Pengadaan* › detail: **Catat Pemesanan** (vendor, nomor PO, tanggal pesan).
  4. **Asset Administrator** › detail › **Catat Penerimaan**: isi tanggal terima, no. surat jalan, jumlah diterima/ditolak, nomor seri, kondisi, harga, garansi, dan lokasi penempatan.
  5. Setiap unit yang diterima otomatis menjadi aset baru di **Asset Register** dengan status *Tersedia*.
  6. **Tutup Procurement** setelah semua item diterima atau selisihnya diselesaikan.
- **Lanjut ke menu:** Approval Inbox → Asset Register.

### 10. Approval Inbox
- **Perlu ke menu:** ada pengajuan dari Pengadaan, Serah Terima, Peminjaman (termasuk perpanjangan), atau Disposal.
- **Langkah:** manager membuka antrean, meninjau detail dan lampiran, lalu **Approve** atau **Reject** dengan komentar.
- **Lanjut ke menu:** Asset Administrator mengeksekusi pengajuan yang disetujui di menu asalnya.

### 11. Asset Register
- **Perlu ke menu:** Kategori Aset, Lokasi.
- **Langkah:**
  - *Registrasi Aset*: untuk aset lama yang belum tercatat (tanpa pengadaan). Isi nama, kategori, kondisi, merek, model, serial number, spesifikasi, dan lokasi. Asset tag dibuat otomatis.
  - *Katalog Aset*: cari/filter aset, lihat detail dan timeline, ubah data, ubah status (misal: perbaikan, hilang), atau ekspor.
- **Lanjut ke menu:** Serah Terima, Peminjaman, Disposal.

### 12. Serah Terima Aset (Assignment)
- **Perlu ke menu:** Asset Register (aset *Tersedia*), Karyawan, Lokasi.
- **Langkah:**
  1. **Staff/Admin** › *Ajukan Serah Terima*: pilih aset, karyawan penerima, lokasi penempatan, tujuan, tanggal mulai, lalu **Submit**.
  2. **Manager penerima** › *Approval Inbox*: setujui atau tolak.
  3. **Asset Administrator** › *Daftar Pengajuan* › detail: **Catat Serah-Terima** beserta kondisi aset. Status aset menjadi *Ditugaskan*.
  4. Pengembalian: **Asset Administrator** › *Aset Dipegang* › **Kembalikan**, isi tanggal dan kondisi. Aset kembali *Tersedia* atau *Dalam Perbaikan*.
- **Lanjut ke menu:** Approval Inbox → Aset Dipegang.

### 13. Peminjaman Aset (Loan)
- **Perlu ke menu:** Asset Register (aset *Tersedia*), Karyawan, Lokasi, Pengaturan (durasi maksimal).
- **Langkah:**
  1. **Staff/Admin** › *Ajukan Peminjaman*: pilih aset, karyawan peminjam, lokasi penggunaan, tujuan, tanggal mulai, dan jatuh tempo, lalu **Submit**.
  2. **Manager peminjam** › *Approval Inbox*: setujui atau tolak.
  3. **Asset Administrator** › *Daftar Pengajuan* › detail: **Catat Serah-Terima** beserta kondisi aset. Status aset menjadi *Dipinjam*.
  4. Perpanjangan (opsional) dari *Pinjaman Aktif* › **Perpanjang** → kembali ke Approval Inbox.
  5. Pengembalian: **Asset Administrator** › *Pinjaman Aktif* › **Kembalikan**. Keterlambatan ditandai otomatis.
- **Lanjut ke menu:** Approval Inbox → Pinjaman Aktif.

### 14. Disposal Aset
- **Perlu ke menu:** Asset Register. Aset tidak boleh sedang diserahterimakan atau dipinjam; selesaikan dulu pengembaliannya di menu Serah Terima/Peminjaman.
- **Langkah:**
  1. **Staff/Admin** › *Ajukan Penghapusan*: pilih aset, jenis dan penjelasan alasan, kondisi, metode rencana, serta lampiran bukti, lalu **Submit**. Status aset menjadi *Menunggu Disposal*.
  2. **Manager** › *Approval Inbox*: setujui atau tolak. Jika ditolak, aset kembali ke status sebelumnya.
  3. **Asset Administrator** › *Daftar Disposal* › detail: **Eksekusi Disposal** dengan tanggal aktual, metode, dan bukti. Status aset menjadi *Dihapus* (riwayat tetap tersimpan).

### 15. Dashboard
- **Perlu ke menu:** tidak ada (isinya berasal dari transaksi di menu 9–14).
- **Isi:** ringkasan aset per status/lokasi/kategori, pengajuan menunggu approval, dan tenggat.

### 16. Laporan
- **Perlu ke menu:** tidak ada (isinya berasal dari data aset dan transaksi).
- **Isi:** register aset, histori serah terima dan peminjaman, pinjaman jatuh tempo/terlambat, pengadaan, disposal, dan lainnya, beserta ekspor.

### 17. Administrasi › Audit Log
- **Perlu ke menu:** tidak ada.
- **Isi:** catatan semua aksi penting (aktor, waktu, data sebelum/sesudah) untuk keperluan audit.
