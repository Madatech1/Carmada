# CARMADA — PROJECT BLUEPRINT

**Project:** Carmada — Car & Bus Rental Booking and Management System  
**Context:** Javatekno Internship Project 2026  
**Document Version:** 1.1  
**Document Status:** Approved Baseline  
**Business Rules Reference:** `CARMADA_BUSINESS_RULES_MASTER_v1.3.4_FINAL.md`  
**Technology Stack:** PHP, Laravel, Laravel Blade, Tailwind CSS, JavaScript, PostgreSQL, Git, GitHub

---

## 1. Project Overview

Carmada adalah aplikasi web untuk pemesanan layanan penyewaan mobil dan bus sekaligus pengelolaan operasional perusahaan rental.

Carmada dikembangkan sebagai proyek internship Javatekno 2026 dan portofolio pengembangan perangkat lunak. Aplikasi mengintegrasikan dua area utama:

1. **Customer Website** — digunakan pelanggan untuk melihat layanan, memilih kendaraan atau jadwal, melakukan pemesanan, membayar, dan melacak booking.
2. **Admin Dashboard** — digunakan Admin untuk mengelola armada, jadwal, rute, Driver, booking, pembayaran, serta kegiatan operasional perusahaan.

MVP Carmada menggunakan model **single-operator**: satu perusahaan mengelola layanan dan seluruh armada yang disimulasikan sebagai aset Carmada. Pengembangan multi-vendor tidak termasuk dalam MVP.

## 2. Project Objectives

Tujuan pengembangan Carmada adalah:

1. Menyediakan platform pemesanan rental mobil dan bus yang mudah digunakan.
2. Mendigitalisasi proses pemesanan dan pengelolaan operasional perusahaan rental.
3. Membantu Admin mengelola armada, jadwal, rute, Driver, pelanggan, booking, dan transaksi.
4. Mengurangi kesalahan operasional, terutama benturan jadwal dan double booking.
5. Mendukung pengelolaan pembayaran, pembatalan, dan refund secara terstruktur.
6. Menjaga konsistensi data dan melindungi informasi pribadi pelanggan.
7. Menghasilkan aplikasi yang maintainable dan dapat dikembangkan lebih lanjut.

## 3. Service Scope

Carmada menyediakan empat jenis layanan utama.

### 3.1 Regular Bus Booking

Pelanggan memesan perjalanan bus berdasarkan rute dan jadwal yang tersedia, kemudian memilih kursi.

Ketentuan tingkat blueprint:

- Jadwal perjalanan dan penetapan bus dikelola Admin.
- Pelanggan memilih jadwal yang tersedia dan kursi yang masih dapat dipesan.
- Sistem harus mencegah satu kursi dipesan lebih dari sekali untuk keberangkatan yang sama.
- Tarif perjalanan ditetapkan berdasarkan aturan tarif yang dikelola Admin.
- Pengelolaan penumpang, pembayaran, perubahan, pembatalan, dan operasional mengikuti Business Rules.

### 3.2 Private Bus Charter

Pelanggan menyewa bus untuk kebutuhan perjalanan pribadi atau kelompok.

Ketentuan tingkat blueprint:

- Pelanggan memilih kendaraan yang diinginkan.
- Sistem memeriksa ketersediaan kendaraan dan Driver untuk periode layanan.
- Harga awal mengikuti paket charter yang ditetapkan Admin.
- Biaya tambahan yang diizinkan harus mengikuti kebijakan persetujuan biaya tambahan dalam Business Rules.
- Kendaraan dan Driver tidak boleh dialokasikan pada jadwal yang saling bertabrakan.

### 3.3 Car Rental With Driver

Pelanggan menyewa mobil beserta Driver dari Carmada.

Ketentuan tingkat blueprint:

- Pelanggan memilih mobil yang diinginkan.
- Carmada menyediakan Driver.
- Sistem memeriksa kelayakan dan ketersediaan mobil serta Driver.
- Perubahan layanan, durasi, dan biaya mengikuti aturan khusus Car Rental With Driver dalam Business Rules.

### 3.4 Car Rental Self-Drive

Pelanggan menyewa mobil untuk dikendarai sendiri.

Ketentuan tingkat blueprint:

- Pelanggan memilih mobil yang diinginkan.
- Sistem memeriksa ketersediaan dan kelayakan kendaraan.
- Pelanggan harus melalui verifikasi dokumen identitas dan SIM sesuai ketentuan Self-Drive.
- Pelunasan wajib dilakukan sebelum serah terima kendaraan.
- Layanan ini tidak menggunakan Driver Carmada.

### 3.5 Prinsip Pemilihan Kendaraan

Untuk Private Bus Charter, Car Rental With Driver, dan Car Rental Self-Drive, pelanggan memilih kendaraan yang diinginkan. Sistem memeriksa ketersediaannya untuk periode yang diminta.

Jika kendaraan tidak tersedia, sistem dapat menawarkan alternatif yang memenuhi kebutuhan. Sistem tidak boleh mengganti kendaraan pilihan pelanggan secara diam-diam; perubahan harus mengikuti persetujuan dan aturan yang berlaku.

Untuk Regular Bus Booking, bus dan jadwal keberangkatan dikelola Admin. Pelanggan memilih jadwal serta kursi yang tersedia.

## 4. Target Users and Access

### 4.1 Customer

Customer adalah orang yang melakukan pemesanan layanan Carmada.

- Seluruh perjalanan pelanggan pada MVP berbasis guest; akun pelanggan dan login pelanggan tidak diwajibkan.
- Nama dan nomor WhatsApp merupakan data kontak booking yang diperlukan.
- Email bersifat opsional, kecuali ada kebutuhan layanan yang disetujui kemudian.
- Pelacakan publik menggunakan booking code dan verifikasi WhatsApp.
- Data pribadi dan dokumen sensitif tidak boleh ditampilkan pada halaman pelacakan publik.

### 4.2 Admin

Admin adalah pengguna internal perusahaan yang mengelola sistem melalui Admin Dashboard.

- Admin wajib login.
- MVP menggunakan satu role `admin`; beberapa akun Admin dapat tersedia.
- Admin mengelola data operasional, booking, pembayaran, dan proses administrasi.
- Driver tidak memiliki akun atau dashboard tersendiri pada MVP.

## 5. Product Structure

### 5.1 Customer Website

Customer Website mencakup kapabilitas berikut:

- Menampilkan informasi layanan dan katalog armada.
- Menampilkan pilihan rute dan jadwal Regular Bus.
- Memeriksa ketersediaan kendaraan, kursi, dan kebutuhan Driver sesuai layanan.
- Mengumpulkan detail pemesanan dan data pelanggan.
- Menampilkan ringkasan harga dan ketentuan sebelum booking dikirim.
- Membuat booking dan menerbitkan booking code.
- Menyediakan proses pembayaran dan pengiriman bukti pembayaran sesuai metode yang didukung.
- Menyediakan pelacakan booking dengan booking code dan verifikasi WhatsApp.
- Menampilkan dokumen transaksi/layanan yang relevan, seperti konfirmasi booking, e-ticket, invoice, dan bukti pembayaran.
- Menyediakan informasi kebijakan, panduan, FAQ, dan kontak bantuan.

### 5.2 Admin Dashboard

Admin Dashboard mencakup kapabilitas berikut.

**Overview**
- Ringkasan operasional.
- Ringkasan booking dan transaksi.
- Laporan dasar.

**Operations**
- Booking Management.
- Fleet Management.
- Schedule and Route Management.
- Driver Management.
- Vehicle Inspection and Maintenance.
- Pengelolaan perjalanan, serah terima, pengembalian, dan status operasional yang relevan.

**Finance**
- Payment Management.
- Verifikasi pembayaran.
- Refund Management.
- Pencatatan transaksi dan penyesuaian keuangan sesuai kewenangan.

**Management**
- Customer Records.
- Pengelolaan informasi layanan dan kebijakan.
- Konten bantuan dan informasi kontak.
- Pengaturan akun Admin.

Pengelompokan di atas merupakan gambaran fungsional. Perincian halaman, hak akses, dan perilaku setiap fitur akan dijabarkan pada PRD.

## 6. Business and Operational Model

1. Carmada menggunakan model single-operator pada MVP.
2. Seluruh armada MVP diperlakukan sebagai aset Carmada untuk kebutuhan sistem.
3. Admin mengelola data kendaraan, tarif, jadwal, rute, Driver, booking, dan operasional.
4. Customer melakukan pemesanan sebagai guest.
5. Driver dikelola oleh Admin dan tidak memiliki login pada MVP.
6. Sistem harus memeriksa konflik alokasi sumber daya secara menyeluruh, termasuk kendaraan dan Driver.
7. Aturan rinci operasional setiap layanan mengacu pada Business Rules Master v1.3 FINAL.

## 7. Technology Stack

| Layer | Technology |
|---|---|
| Backend | PHP dengan Laravel |
| Frontend | Laravel Blade |
| Styling | Tailwind CSS |
| Interactivity | JavaScript |
| Database | PostgreSQL |
| Version Control | Git |
| Repository | GitHub |

Teknologi utama tidak diganti tanpa alasan teknis yang jelas dan persetujuan pemilik proyek.

## 8. UI/UX Direction

Arah desain Carmada adalah **Contemporary Automotive**.

Prinsip desain:

- Profesional, modern, dan memiliki identitas visual.
- Bersih, terstruktur, dan mudah digunakan.
- Tidak terlihat seperti template SaaS generik.
- Customer Website berorientasi pada pengalaman pemesanan.
- Admin Dashboard mengutamakan keterbacaan dan efisiensi operasional.
- Responsif untuk desktop dan perangkat mobile.
- Konsisten dalam warna, tipografi, spacing, komponen, dan interaksi.

### 8.1 Customer Navigation

- Menggunakan top horizontal navigation pada desktop.
- Pada perangkat mobile, navigasi disajikan melalui menu hamburger.
- Struktur navigasi mengutamakan penemuan layanan dan proses pemesanan.

### 8.2 Admin Navigation

- Menggunakan left sidebar pada desktop.
- Sidebar dapat dibuka atau ditutup sesuai kebutuhan.
- Pada perangkat mobile, navigasi menggunakan drawer yang dapat dibuka dan ditutup.
- Navigasi dikelompokkan berdasarkan fungsi operasional.

Detail visual seperti warna, tipografi, komponen, spacing, dan pola interaksi ditetapkan dalam dokumen UI/UX Guideline.

## 9. Language and Localization

Bahasa utama aplikasi pada MVP adalah **Bahasa Indonesia**.

Ketentuan:

- Customer Website menggunakan Bahasa Indonesia.
- Admin Dashboard menggunakan Bahasa Indonesia.
- Informasi booking dan dokumen yang dihasilkan sistem menggunakan Bahasa Indonesia.
- Mata uang menggunakan Rupiah (IDR).
- Waktu tampilan menggunakan zona waktu `Asia/Jakarta` (WIB).
- Format tanggal, angka, dan mata uang mengikuti kebiasaan lokal Indonesia.

Bahasa Inggris tidak termasuk fitur MVP. Namun, implementasi perlu menjaga agar teks antarmuka dapat dikelola secara terpisah dari logika aplikasi sehingga dukungan multibahasa dapat ditambahkan secara efisien pada masa mendatang.

Nama tabel, kolom database, class, method, dan variabel kode menggunakan Bahasa Inggris secara konsisten.

## 10. MVP Scope

### 10.1 In Scope

Cakupan MVP meliputi:

- Empat jenis layanan: Regular Bus Booking, Private Bus Charter, Car Rental With Driver, dan Car Rental Self-Drive.
- Customer Website berbasis guest.
- Admin Dashboard dengan autentikasi.
- Katalog layanan dan kendaraan.
- Pemilihan rute, jadwal, dan kursi untuk Regular Bus.
- Pemilihan kendaraan untuk layanan charter dan rental mobil.
- Pemeriksaan ketersediaan kendaraan dan Driver sesuai layanan.
- Perhitungan harga di backend.
- Booking code unik dan pelacakan booking.
- Pembayaran tunai dan transfer bank.
- Verifikasi pembayaran manual oleh Admin.
- Pengelolaan pembatalan dan refund sesuai Business Rules.
- Pengelolaan armada, jadwal, rute, kursi, dan Driver.
- Pengelolaan inspeksi dan pemeliharaan kendaraan.
- Dokumen booking dan transaksi yang relevan.
- Bantuan pelanggan melalui FAQ, panduan, dan kontak WhatsApp.
- Laporan operasional dan keuangan dasar.
- Validasi input, perlindungan data pelanggan, dan pencatatan riwayat aktivitas penting.

### 10.2 Deferred / Out of Scope

Hal-hal berikut tidak menjadi bagian MVP atau secara eksplisit ditunda:

- Aplikasi native Android dan iOS.
- Marketplace atau multi-vendor.
- Login dan dashboard khusus Driver.
- Integrasi payment gateway otomatis.
- Rekonsiliasi bank otomatis.
- Live GPS tracking.
- Automatic dispatch.
- WhatsApp API otomatis, SMS otomatis, dan push notification otomatis.
- Chatbot dan fitur AI lanjutan.
- Pengelolaan banyak perusahaan dalam satu instalasi.

WhatsApp pada MVP dapat digunakan sebagai bantuan manual, misalnya membuka pesan yang telah diisi sebelumnya. Membuka WhatsApp tidak boleh dianggap sebagai bukti bahwa pesan telah terkirim.

Fitur yang ditunda dapat dievaluasi kembali setelah fungsi inti MVP stabil dan mendapat persetujuan pemilik proyek.

## 11. Development Principles

Pengembangan Carmada mengikuti prinsip berikut:

1. **Business Rule First** — implementasi harus mengikuti aturan bisnis yang telah disetujui.
2. **Backend Validation** — validasi backend menjadi sumber kebenaran; validasi frontend hanya membantu pengalaman pengguna.
3. **Data Consistency** — proses booking, alokasi sumber daya, pembayaran, pembatalan, dan refund harus menjaga konsistensi data.
4. **Resource Availability** — sistem harus mencegah konflik penggunaan kursi, kendaraan, dan Driver.
5. **Server-Side Pricing** — harga dihitung dan diverifikasi di server, bukan mempercayai nilai dari browser.
6. **Security and Privacy** — data pelanggan dan dokumen sensitif harus dilindungi.
7. **Maintainability** — kode dan struktur aplikasi harus mudah dipahami, diuji, dan dipelihara.
8. **Incremental Development** — fitur dikembangkan dan diuji secara bertahap.
9. **Scope Control** — fitur tambahan tidak boleh menghambat penyelesaian fungsi inti.

## 12. Success Criteria

MVP Carmada dinilai berhasil apabila:

- Keempat jenis layanan dapat menjalankan proses booking sesuai aturan bisnis.
- Pelanggan dapat melakukan pemesanan tanpa membuat akun.
- Pelanggan dapat memilih kendaraan sesuai layanan dan melihat hasil pemeriksaan ketersediaan.
- Sistem mencegah double booking kursi.
- Sistem mencegah benturan penggunaan kendaraan dan Driver.
- Perhitungan harga dilakukan dan divalidasi di backend.
- Pembayaran hanya dianggap valid setelah proses verifikasi yang sesuai.
- Pembatalan dan refund mengikuti Business Rules.
- Admin dapat mengelola operasional utama perusahaan.
- Data booking, pembayaran, dan alokasi sumber daya tetap konsisten.
- Informasi sensitif tidak terekspos melalui pelacakan publik.
- Alur utama telah diuji, bukan hanya diselesaikan dari sisi tampilan.

## 13. Assumptions and Key Risks

### 13.1 Assumptions

- MVP digunakan oleh satu perusahaan rental.
- Seluruh armada MVP diperlakukan sebagai aset Carmada.
- Admin mengelola data utama operasional.
- Customer menggunakan sistem sebagai guest.
- Driver tidak memiliki akun tersendiri pada MVP.
- Pembayaran diverifikasi secara manual oleh Admin.
- Nilai operasional yang berstatus configurable atau TBD tetap mengikuti Business Rules dan tidak boleh diisi berdasarkan asumsi tanpa persetujuan.

### 13.2 Key Risks and Mitigation Direction

| Risk | Mitigation Direction |
|---|---|
| Double booking kursi | Validasi ketersediaan, transaksi database, constraint, dan locking yang sesuai |
| Benturan jadwal kendaraan | Pemeriksaan konflik jadwal pada seluruh proses yang mengubah alokasi kendaraan |
| Benturan jadwal Driver | Pemeriksaan konflik jadwal Driver secara global |
| Harga booking tidak sesuai | Perhitungan dan validasi harga di backend serta penyimpanan snapshot transaksi |
| Pembayaran atau refund diproses ganda | Idempotency dan constraint database |
| Status booking tidak konsisten | Aturan transisi status dan penyimpanan riwayat |
| Data pribadi terekspos | Pembatasan akses, minimisasi data, dan perlindungan dokumen |
| Perubahan operasional tidak terlacak | Audit trail untuk tindakan penting |
| Scope berkembang berlebihan | Menjaga batasan MVP dan mencatat perubahan melalui proses keputusan |

## 14. Relationship with Other Project Documents

Project Blueprint merupakan gambaran tingkat tinggi dan dasar untuk dokumen proyek berikutnya.

Urutan dokumentasi Carmada:

1. **Business Rules** — aturan bisnis dan operasional yang menjadi acuan.
2. **Project Blueprint** — gambaran produk, tujuan, ruang lingkup, dan arah pengembangan.
3. **Product Requirements Document (PRD)** — kebutuhan dan perilaku fitur secara terperinci.
4. **System Architecture** — rancangan struktur teknis sistem.
5. **System Workflow** — alur proses Customer, Admin, dan sistem.
6. **Database Design & ERD** — rancangan data dan relasi database.
7. **Development Planning** — urutan implementasi, prioritas, dan pengujian.

Dokumen teknis berikutnya harus konsisten dengan Business Rules dan Project Blueprint. Database Design dan ERD baru dikerjakan setelah PRD, System Architecture, dan System Workflow selesai ditinjau.

## 15. Document Governance

- Dokumen ini menjadi baseline Project Blueprint Carmada setelah disetujui pemilik proyek.
- Business Rules Master v1.3.4 FINAL merupakan acuan utama aturan bisnis.
- Jika terdapat konflik, aturan bisnis aktif harus ditinjau sebelum perubahan Blueprint atau dokumen turunan dilakukan.
- Perubahan keputusan yang telah disetujui harus dicatat dalam Decision Log beserta alasan, dampak, persetujuan, dan versi efektif.
- Dokumen turunan harus mencerminkan keputusan dan kondisi proyek yang aktual.

---

## 16. Revision History

| Version | Date | Description |
|---|---|---|
| 1.1 | 2026-12-27 | Updated the active Business Rules reference to v1.3.4 after approved DEC-043; project scope and technology stack unchanged. |

**End of Document**
