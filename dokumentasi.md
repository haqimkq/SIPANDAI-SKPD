DOKUMEN SPESIFIKASI TEKNIS FINAL (V.2.0) untuk SIPANDAI SKPD.
Dokumen ini menggabungkan konsep awal dengan semua revisi krusial (Audit Logs, Indexing Database, dan Logika Dashboard yang dikoreksi). Dokumen ini bisa langsung diserahkan kepada Programmer/Developer sebagai acuan kerja mutlak (agar tidak ada interpretasi ganda).
________________________________________
📘 BLUEPRINT TEKNIS: SIPANDAI SKPD
Owner: CV. Prima Cipta Indotech | Lokasi: Kab. Merauke, Papua Selatan
________________________________________
1️⃣ STRUKTUR DATABASE FINAL (ERD - LARAVEL READY)
Revisi: Penambahan kolom audit, timeline, dan tabel log keamanan.
📂 A. MASTER DATA
1. skpd (Data Organisasi)
•	id (PK, BigInt)
•	kode_skpd (String, Unique - ex: "1.01.01") ⚠️ Kunci urutan dinas
•	nama_skpd (String - ex: "Dinas Pendidikan")
•	kepala_dinas_nama (String)
•	kepala_dinas_nip (String)
•	logo_path (String, Nullable)
•	created_at, updated_at
2. users (Pengguna Sistem)
•	id (PK, BigInt)
•	skpd_id (FK -> skpd.id | Nullable untuk Super Admin)
•	nip (String, Unique) ⚠️ Username Login
•	name (String)
•	email (String, Unique)
•	password (String - Hashed)
•	role (Enum: super_admin, admin_skpd, pelaksana, validator, pimpinan)
•	jabatan (String - ex: "Kabid Cipta Karya")
•	is_active (Boolean, Default: 1)
•	last_login_at (Timestamp, Nullable) ✅ Fitur baru untuk monitoring user
•	created_at, updated_at
📂 B. DATA KEGIATAN (CORE)
3. kegiatan (Induk Proyek)
•	id (PK, BigInt)
•	skpd_id (FK -> skpd.id)
•	nama_kegiatan (String)
•	kode_rekening (String - ex: "5.1.02.01")
•	tahun_anggaran (Year)
•	pagu_anggaran (Decimal/Double 15,2) ⚠️ Format uang presisi
•	target_fisik (String - ex: "1 Gedung", "100%")
•	tanggal_mulai (Date) ✅ Untuk Kurva S
•	tanggal_selesai (Date) ✅ Untuk Kurva S
•	pelaksana_id (FK -> users.id)
•	validator_id (FK -> users.id)
•	created_by (FK -> users.id) ✅ Jejak pembuat data
•	status_kegiatan (Enum: belum_mulai, berjalan, selesai, dihentikan)
•	created_at, updated_at
📂 C. DATA TRANSAKSI (LAPORAN)
4. laporan_kegiatan (Progress Berkala)
•	id (PK, BigInt)
•	kegiatan_id (FK -> kegiatan.id)
•	user_id (FK -> users.id | Pelapor)
•	tanggal_lapor (Date)
•	uraian_kerja (Text)
•	realisasi_persen (Float) ⚠️ Input angka kumulatif (misal hari ini total 50%)
•	kendala (Text, Nullable)
•	status_validasi (Enum: draft, submitted, valid, revisi)
•	catatan_validator (Text, Nullable)
•	validated_at (Timestamp, Nullable)
•	koordinat_lokasi (String, Nullable)
•	created_at, updated_at
•	INDEX: kegiatan_id, tanggal_lapor, status_validasi ✅ Wajib agar dashboard cepat
5. laporan_foto (Bukti Visual)
•	id (PK, BigInt)
•	laporan_kegiatan_id (FK -> laporan_kegiatan.id)
•	file_path (String)
•	caption (String, Nullable)
•	created_at
📂 D. KEAMANAN & AUDIT (Baru & Penting!)
6. audit_logs (Jejak Digital)
•	id (PK, BigInt)
•	user_id (FK -> users.id)
•	action (String - ex: "CREATE", "UPDATE", "VALIDATE", "LOGIN")
•	model (String - ex: "Kegiatan", "Laporan")
•	model_id (BigInt, Nullable)
•	ip_address (String, Nullable)
•	user_agent (String, Nullable - Browser info)
•	created_at (Timestamp)
________________________________________
2️⃣ LOGIKA SISTEM (BACKEND LOGIC)
Revisi: Mengganti logika SUM dengan SNAPSHOT agar data akurat.
A. Rumus Persentase (Penting!)
❌ JANGAN PAKAI SUM (Penjumlahan).
✅ LOGIKA FINAL:
Sistem mengambil satu data terakhir dari laporan_kegiatan berdasarkan tanggal_lapor terbaru dengan syarat status_validasi = 'valid'.
Contoh: Jika laporan minggu 1 = 10%, minggu 2 = 25%. Maka progres saat ini adalah 25% (Bukan 35%).
B. Algoritma "Warning System" (Kotak Merah Pimpinan)
Kegiatan ditandai 🚩 BERMASALAH jika salah satu kondisi terpenuhi:
1.	Macet: Laporan terakhir (valid) sudah lebih dari 14 hari yang lalu.
2.	Ada Kendala: Kolom kendala pada laporan terakhir tidak kosong (NOT NULL).
3.	Hampir Deadline: tanggal_selesai < 7 hari lagi, tapi realisasi_persen < 90%.
4.	Overdue: tanggal_selesai < Hari Ini (Now), tapi realisasi_persen < 100%.
C. Hak Akses Pimpinan
•	Role: Read-Only Global (Bisa lihat semua data di SKPD-nya).
•	Restriction: Sembunyikan tombol "Tambah", "Simpan", "Hapus", "Validasi" di tampilan Blade.
________________________________________
3️⃣ MOCKUP DASHBOARD PIMPINAN (VISUAL)
Base Template: AdminLTE 3 / 4 (Theme: Light/Corporate Blue).
A. HEADLINE (Info Boxes)
4 Kotak Utama di baris paling atas:
1.	🟦 TOTAL PAKET
o	Data: Count(kegiatan) where year = active.
2.	🟩 RATA-RATA FISIK
o	Data: Average dari (Snapshot persen terakhir semua kegiatan).
3.	🟨 SERAPAN ANGGARAN
o	Data: Integrasi manual atau input nominal terserap (jika fitur keuangan diaktifkan).
4.	🟥 PERLU PERHATIAN
o	Data: Count kegiatan yang kena flag "Warning System" di atas.
B. VISUALISASI UTAMA
•	Kiri: Grafik Kurva S (Line Chart)
o	X-Axis: Bulan (Jan - Des).
o	Line 1 (Biru): Target (Linear dari tanggal_mulai ke tanggal_selesai).
o	Line 2 (Hijau): Realisasi (Data riwayat laporan_kegiatan).
•	Kanan: Tabel "Top 5 Isu Terkini"
o	Kolom: Nama Kegiatan | Pelaksana | Kendala Terakhir | Status (Badge Merah/Kuning).
o	Hanya menampilkan kegiatan yang bermasalah.
C. FITUR CETAK (Output)
Tombol: 🖨️ Download Laporan Eksekutif (PDF)
•	Format: A4 Portrait.
•	Header: Kop Surat Resmi Dinas.
•	Isi: Ringkasan Info Box + Tabel Kegiatan Bermasalah + Tanda Tangan Kadis.
________________________________________
4️⃣ TEKNOLOGI & DEPLOYMENT
1.	Framework: Laravel 10.x atau 11.x (PHP 8.2+).
2.	Database: MySQL / MariaDB.
3.	Frontend: Blade Templates + AdminLTE 3.
4.	Library Wajib:
o	spatie/laravel-permission (Manajemen Role).
o	barryvdh/laravel-dompdf (Cetak PDF).
o	yajra/laravel-datatables (Tabel interaktif & cepat).
5.	Server: Linux (Ubuntu/CentOS) + Nginx/Apache.
________________________________________
Instruksi Penutup untuk Developer:
"Tolong bangun database sesuai skema poin 1 persis (termasuk audit logs). Untuk logika dashboard, pastikan gunakan logika snapshot terakhir, bukan penjumlahan. Prioritaskan kecepatan akses dan kemudahan penggunaan di HP untuk pelaksana lapangan."


