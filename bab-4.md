# BAB 4: Seni Melindungi Rahasia (The Art of Protecting Secrets)

## Gambaran Umum
Bab 4 dari materi *Cybersecurity Essentials* berjudul **"Seni Melindungi Rahasia" (*The Art of Protecting Secrets*)**. Bab ini membahas berbagai teknik dan prinsip yang digunakan untuk mengamankan data dan komunikasi dari akses yang tidak sah.

**Tiga topik utama:**
1. **Cryptography** (Kriptografi)
2. **Access Control** (Kontrol Akses)
3. **Data Obfuscation / Masking** (Mengaburkan Data)

---

## 1. Cryptography (Kriptografi)

Bagian ini menjelaskan bagaimana teknik enkripsi melindungi kerahasiaan data agar hanya penerima yang dituju yang dapat membaca atau memprosesnya.

### Konsep Dasar

#### Cryptology
Ilmu tentang membuat dan memecahkan kode rahasia.

#### Cipher
Algoritme atau serangkaian langkah spesifik yang digunakan untuk mengenkripsi dan mendekripsi pesan.

**Metode cipher:**
- **Transposition**: Mengacak urutan karakter
- **Substitution**: Mengganti karakter dengan karakter lain
- **One-time pad**: Kunci acak yang hanya digunakan sekali

#### Ciphertext
Pesan rahasia yang sudah terenkripsi dan tidak bisa dibaca tanpa proses dekripsi.

---

### Jenis Enkripsi

#### Symmetric Encryption (Enkripsi Simetris)
Algoritme yang menggunakan satu kunci yang sama (*pre-shared key* / *private key*) untuk proses enkripsi dan dekripsi.

**Karakteristik:**
- ✅ Lebih cepat dan efisien untuk data besar
- ❌ Manajemen kunci lebih sulit
- ❌ Perlu distribusi kunci yang aman

**Standar yang digunakan:**
- **3DES** (Triple Data Encryption Standard)
- **IDEA** (International Data Encryption Algorithm)
- **AES** (Advanced Encryption Standard) - *paling populer saat ini*

#### Asymmetric Encryption (Enkripsi Asimetris / Public Key Encryption)
Algoritme yang menggunakan dua pasang kunci berbeda:
- **Public Key**: Untuk enkripsi (bisa dibagikan ke publik)
- **Private Key**: Untuk dekripsi (harus dirahasiakan)

**Karakteristik:**
- ✅ Sangat aman untuk pertukaran kunci
- ✅ Tidak perlu distribusi kunci rahasia
- ❌ Lebih lambat dari enkripsi simetris
- ⚠️ Cocok untuk data kecil

**Standar yang digunakan:**
- **RSA** (Rivest-Shamir-Adleman)
- **Diffie-Hellman**
- **ElGamal**
- **ECC** (Elliptic Curve Cryptography)

---

### Aplikasi Kriptografi

#### One-time Password (OTP)
Kata sandi yang dihasilkan secara otomatis dan hanya berlaku untuk satu transaksi atau satu sesi dalam waktu singkat.

**Contoh penggunaan:**
- Verifikasi login perbankan
- Konfirmasi transaksi e-commerce
- Autentikasi dua faktor (2FA)

#### Virtual Private Network (VPN) & IPsec
Jaringan privat yang menggunakan jaringan publik (seperti internet) untuk membuat saluran komunikasi terenkripsi dan aman.

**Fungsi utama:**
- Enkripsi seluruh lalu lintas data
- Menyembunyikan alamat IP asli
- Akses aman ke jaringan perusahaan dari jarak jauh

---

## 2. Access Control (Kontrol Akses)

Bagian ini berfokus pada strategi, model, dan prosedur untuk mencegah pengguna yang tidak sah masuk ke gedung, ruangan, sistem, atau mengakses file.

### Tingkat Access Control

#### Physical Access Control
Penghalang fisik aktual untuk melindungi aset organisasi.

**Contoh:**
- Pintu dengan kunci
- Pagar keamanan
- Guard/satpam
- CCTV
- Kartu akses/badge

#### Logical Access Control
Solusi teknologi (perangkat keras/lunak) untuk melindungi akses ke data dan sistem.

**Contoh:**
- Password/PIN
- Firewall
- Antivirus
- Enkripsi
- Biometric scanner

#### Administrative Access Control
Kebijakan/prosedur administratif perusahaan untuk mengatur keamanan.

**Contoh:**
- Kebijakan keamanan
- Prosedur operasional standar (SOP)
- Pelatihan keamanan
- Background check karyawan

---

### Strategi Access Control

#### Mandatory Access Control (MAC)
Membatasi tindakan subjek pada suatu objek (file, perangkat) berdasarkan aturan otorisasi yang ketat.

**Karakteristik:**
- Kontrol terpusat oleh sistem/administrator
- User tidak bisa mengubah level akses
- Sering digunakan di lingkungan militer/pemerintah

#### Discretionary Access Control (DAC)
Pemilik file/objek memiliki kebijaksanaan untuk memberikan atau membatasi akses kepada pengguna lain.

**Karakteristik:**
- Kontrol desentralisasi (oleh pemilik resource)
- Fleksibel tapi kurang aman
- Umum digunakan di sistem operasi (Windows, Linux)

#### Role-Based Access Control (RBAC)
Akses diberikan berdasarkan peran pekerjaan (*job role*) seseorang dalam organisasi.

**Contoh:**
- Manager: akses penuh ke laporan keuangan
- Staff: akses terbatas, hanya baca
- HR: akses ke data karyawan
- IT Admin: akses ke sistem dan infrastruktur

#### Rule-Based Access Control
Menggunakan *Access Control List* (ACL) atau serangkaian aturan untuk memberikan akses.

**Contoh aturan:**
- Akses hanya diizinkan jam 08:00-17:00
- Blokir akses dari IP tertentu
- Izinkan akses hanya dari jaringan internal

---

### Komponen Access Control

#### 1. Identification (Identifikasi)
Proses mengenali subjek saat meminta akses ke sumber daya sistem.

**Contoh:**
- Username
- Email address
- Employee ID
- Smart card

#### 2. Authentication (Autentikasi)
Pembuktian identitas menggunakan salah satu atau kombinasi dari:

##### What You Know (Apa yang Anda Ketahui)
- Password
- PIN
- Passphrase
- Jawaban pertanyaan keamanan

##### What You Have (Apa yang Anda Miliki)
- Smart card
- Token/OTP device
- Mobile phone (untuk SMS code)
- USB security key

##### Who You Are (Siapa Anda - Biometrics)
- Sidik jari (fingerprint)
- Pengenalan wajah (face recognition)
- Scan retina/iris mata
- Pengenalan suara
- Pola pembuluh darah

##### Multi-factor Authentication (MFA)
Penggunaan dua metode atau lebih untuk autentikasi yang lebih kuat.

**Contoh:**
- Password + OTP (2FA)
- Smart card + PIN
- Fingerprint + Password

#### 3. Authorization (Otorisasi)
Aturan yang mengontrol sumber daya jaringan apa saja yang boleh diakses dan tindakan apa yang boleh dilakukan pengguna setelah berhasil login.

**Level akses umum:**
- Read (baca)
- Write (tulis)
- Execute (jalankan)
- Delete (hapus)
- Full Control (kontrol penuh)

#### 4. Accountability (Akuntabilitas)
Proses melacak (seperti via *log file*), mengumpulkan, dan melaporkan aktivitas pengguna untuk keperluan audit.

**Informasi yang dilacak:**
- Siapa yang mengakses
- Kapan waktu akses
- Apa yang diakses
- Perubahan apa yang dibuat
- Dari mana (lokasi/IP)

---

### Jenis Security Controls

#### Preventive Control (Kontrol Pencegahan)
Mencegah aktivitas tidak sah sebelum terjadi.

**Contoh:**
- Firewall
- Enkripsi
- Kebijakan password yang kuat
- Pemisahan tugas (segregation of duties)

#### Deterrent Control (Kontrol Pencegah/Penangkal)
Mencegah/menakut-nakuti pelanggar dengan ancaman konsekuensi.

**Contoh:**
- Peringatan hukuman pidana
- CCTV yang terlihat jelas
- Tanda "Area Terlarang"
- Kebijakan sanksi keras

#### Detective Control (Kontrol Detektif)
Mengidentifikasi jika ada aktivitas mencurigakan yang sedang/telah terjadi.

**Contoh:**
- IDS (Intrusion Detection System)
- Log monitoring
- Audit trail
- Motion sensors
- Alarm

#### Corrective Control (Kontrol Korektif)
Mengembalikan sistem ke kondisi aman setelah ada ancaman.

**Contoh:**
- Patch management
- Antivirus cleanup
- Account lockout setelah login gagal
- System restore

#### Recovery Control (Kontrol Pemulihan)
Memulihkan sumber daya dan fungsi ke keadaan normal setelah insiden parah.

**Contoh:**
- Backup restoration
- Disaster recovery plan
- Business continuity plan
- Failover systems

#### Compensating Control (Kontrol Kompensasi)
Opsi kontrol alternatif jika kontrol utama tidak memungkinkan untuk diterapkan.

**Contoh:**
- Jika tidak bisa enkripsi disk: gunakan enkripsi file-level
- Jika tidak ada biometric: gunakan 2FA dengan token
- Jika tidak bisa update sistem lama: isolasi di network segment terpisah

---

## 3. Data Obfuscation / Masking (Mengaburkan Data)

Bagian ini membahas teknik mengamankan data sensitif dengan mengubah wujudnya agar tidak dimengerti oleh pihak luar, meskipun data sedang digunakan.

### Data Masking
Mengamankan data dengan mengganti informasi sensitif dengan versi yang tidak sensitif agar tetap bisa digunakan untuk proses bisnis/pengujian tanpa mengubah aplikasi aslinya.

#### Metode Data Masking

##### Substitution (Penggantian Nilai)
Mengganti data sensitif dengan data palsu yang terlihat realistis.

**Contoh:**
- Nama asli: "John Doe" → "Jane Smith"
- Nomor kartu kredit: "4532-1234-5678-9012" → "4532-xxxx-xxxx-1234"
- Email: "john@company.com" → "user123@company.com"

##### Randomization/Shuffling (Pengacakan)
Mengacak urutan baris atau kolom data.

**Contoh:**
- Data gaji karyawan diacak antar karyawan
- Tanggal lahir diacak (tetap valid, tapi tidak cocok dengan orangnya)

**Kapan digunakan:**
- Testing/development environment
- Data analytics (non-production)
- Demonstrasi produk
- Pelatihan staff

---

### Steganography
Teknik menyembunyikan pesan atau data di dalam jenis file lain (seperti file gambar atau audio) sehingga keberadaan pesan tersebut tidak disadari.

#### Komponen Steganography

##### Cover-text
File pembungkus asal (contoh: gambar kucing.jpg)

##### Secret Message
Pesan rahasia yang ingin disembunyikan (contoh: "Meeting at 3pm")

##### Stego-text
File hasil gabungan yang terlihat normal tapi berisi pesan tersembunyi

##### Stego-key
Kunci kontrol untuk ekstraksi pesan (opsional, untuk keamanan tambahan)

#### Teknik Steganography

**Media yang digunakan:**
- **Image files** (JPEG, PNG, BMP) - paling umum
- **Audio files** (MP3, WAV)
- **Video files** (MP4, AVI)
- **Text files** (menggunakan whitespace atau formatting)

**Cara kerja (contoh pada gambar):**
- Mengubah bit terakhir (LSB - Least Significant Bit) pixel
- Perubahan tidak terlihat oleh mata manusia
- Hanya yang tahu metode dan key yang bisa ekstrak pesan

**Kegunaan:**
- Komunikasi rahasia
- Digital watermarking
- Perlindungan hak cipta

---

### Data Obfuscation/Confusion
Seni membuat pesan menjadi membingungkan dan ambigu.

#### Software Watermarking
Menyisipkan pesan rahasia ke dalam perangkat lunak sebagai bukti hak cipta.

**Karakteristik:**
- Jika dihapus, kode akan rusak (tidak berfungsi)
- Sulit dideteksi dan dihapus
- Membuktikan kepemilikan intellectual property

**Penggunaan:**
- Perlindungan software komersial
- Pelacakan distribusi ilegal
- Verifikasi keaslian software

---

## Tabel Perbandingan Enkripsi

| Aspek | Symmetric | Asymmetric |
|-------|-----------|------------|
| **Kunci** | 1 kunci sama | 2 kunci berbeda (public & private) |
| **Kecepatan** | Cepat ⚡ | Lambat 🐌 |
| **Ukuran Data** | Besar (MB-GB) | Kecil (KB) |
| **Kompleksitas** | Sederhana | Kompleks |
| **Distribusi Kunci** | Sulit | Mudah (public key dibagikan) |
| **Contoh** | AES, 3DES, IDEA | RSA, ECC, Diffie-Hellman |
| **Penggunaan** | Enkripsi file, disk, VPN | Digital signature, key exchange |

---

## Tabel Perbandingan Strategi Access Control

| Strategi | Kontrol | Fleksibilitas | Keamanan | Contoh Penggunaan |
|----------|---------|---------------|----------|-------------------|
| **MAC** | Terpusat | Rendah | Sangat Tinggi | Militer, Pemerintah |
| **DAC** | Desentralisasi | Tinggi | Sedang | Windows, Linux personal |
| **RBAC** | Berbasis role | Sedang | Tinggi | Enterprise, korporat |
| **Rule-Based** | Berbasis aturan | Sedang | Tinggi | Firewall, network access |

---

## Tabel Metode Autentikasi

| Metode | Jenis | Contoh | Kekuatan | Kelemahan |
|--------|-------|--------|----------|-----------|
| **Password** | What You Know | Password, PIN | Mudah implementasi | Bisa ditebak/dicuri |
| **Token/Card** | What You Have | Smart card, OTP | Sulit dicuri | Bisa hilang |
| **Biometrics** | Who You Are | Fingerprint, Face ID | Unik per orang | Mahal, privasi |
| **MFA/2FA** | Kombinasi | Password + OTP | Sangat kuat | Sedikit lebih rumit |

---

## Poin-poin Penting

1. **Enkripsi** adalah fondasi perlindungan data:
   - Symmetric: cepat untuk data besar
   - Asymmetric: aman untuk key exchange

2. **Access Control** memerlukan 4 komponen: Identification, Authentication, Authorization, Accountability

3. **Defense in Depth**: Gunakan multiple layers of control (preventive, detective, corrective, recovery)

4. **MFA** adalah standar keamanan modern - password saja tidak cukup

5. **Data masking** penting untuk development/testing tanpa risiko kebocoran data produksi

6. **Steganography** berbeda dengan enkripsi:
   - Enkripsi: menyembunyikan *isi* pesan
   - Steganography: menyembunyikan *keberadaan* pesan

7. **Role-Based Access Control (RBAC)** adalah strategi paling praktis untuk organisasi modern

---

## Referensi
- [1-29] Materi kuliah Keamanan Siber Bab 4
