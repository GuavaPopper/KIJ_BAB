# BAB 5: Seni Memastikan Integritas (The Art of Ensuring Integrity)

## Gambaran Umum
Bab 5 membahas tentang **"The Art of Ensuring Integrity" (Seni Memastikan Integritas)**. Bab ini berfokus pada konsep, metode, dan teknologi yang digunakan oleh para profesional keamanan siber (cybersecurity) untuk memastikan **Data Integrity** (Integritas Data).

**Integritas data berarti:** memastikan bahwa data tetap akurat, konsisten, dapat diandalkan, dan tidak diubah oleh siapa pun atau apa pun sepanjang siklus hidupnya.

---

## Tiga Pilar Penegakan Integritas

### 1. Kontrol Integritas Kriptografi
Penggunaan algoritma **Hashing**, **Salting**, dan **HMAC** untuk memastikan file atau kata sandi tidak diubah.

### 2. Autentikasi dan Verifikasi Digital
Penggunaan **Digital Signature** dan **Digital Certificate** untuk memverifikasi keaslian dokumen dan pesan yang dikirim melalui internet.

### 3. Penegakan Database Integrity
Melindungi, memvalidasi, dan menjaga konsistensi kumpulan data yang disimpan di dalam *database* seiring dengan bertambahnya jumlah data yang sensitif.

---

## 1. Kontrol Integritas Kriptografi

### Konsep Dasar

#### Data Integrity
Akurasi, konsistensi, dan keandalan data yang disimpan.

**Aspek penting:**
- Data tidak berubah saat penyimpanan
- Data tidak dimodifikasi saat transmisi
- Data konsisten di seluruh sistem
- Data dapat dipercaya untuk pengambilan keputusan

---

### Hashing

#### Definisi
Algoritma atau fungsi matematika satu arah (*one-way*) yang mengambil data biner (pesan) dengan panjang berapa pun dan mengubahnya menjadi output dengan panjang tetap.

**Karakteristik:**
- ✅ Sangat mudah dihitung
- ✅ Output selalu sama untuk input yang sama
- ✅ Perubahan kecil pada input = output sangat berbeda
- ❌ Hampir tidak mungkin dibalikkan ke bentuk aslinya
- ❌ Collision resistance (sulit menemukan dua input berbeda dengan hash sama)

#### Hash Value / Message Digest
Nilai hasil akhir atau representasi dengan panjang tetap yang dihasilkan oleh algoritma *hashing*.

**Contoh:**
```
Input: "Hello World"
MD5 Hash: b10a8db164e0754105b7a99be72e3fe5
SHA-256 Hash: a591a6d40bf420404a011733cfb7b190d62c65bf0bcda32b57b277d9ad9f146e
```

#### Algoritma Hashing Populer

##### MD5 (Message Digest 5)
- Output: 128-bit (32 karakter hex)
- Status: ⚠️ Sudah tidak aman (vulnerable terhadap collision attacks)
- Penggunaan: Masih digunakan untuk checksum file (non-security)

##### SHA (Secure Hash Algorithm)
- **SHA-1**: 160-bit - ⚠️ Deprecated (tidak aman)
- **SHA-224**: 224-bit - ✅ Aman
- **SHA-256**: 256-bit - ✅ Aman (paling populer)
- **SHA-384**: 384-bit - ✅ Aman
- **SHA-512**: 512-bit - ✅ Aman (sangat kuat)

**Penggunaan SHA:**
- Verifikasi integritas file download
- Digital signatures
- Password storage
- Blockchain (Bitcoin menggunakan SHA-256)

---

### Salting

#### Definisi
Rangkaian karakter acak yang ditambahkan sebagai input tambahan ke dalam sebuah *password* (kata sandi) sebelum dilakukan proses *hashing*.

#### Mengapa Penting?
Tanpa salt, dua pengguna dengan password sama akan memiliki hash yang sama. Ini membuat:
- Rainbow table attacks lebih efektif
- Pattern matching lebih mudah
- Keamanan password berkurang

#### Cara Kerja
```
User 1: Password = "password123"
Salt 1 = "a8f3x9"
Hash = SHA256("password123" + "a8f3x9") = "7d8e9f..."

User 2: Password = "password123"  (sama!)
Salt 2 = "k2p7m1"  (berbeda!)
Hash = SHA256("password123" + "k2p7m1") = "3c4b2a..."  (berbeda!)
```

**Manfaat:**
- ✅ Dua password sama = hash berbeda
- ✅ Melindungi dari rainbow table attacks
- ✅ Mempersulit brute force attacks
- ✅ Meningkatkan keamanan secara signifikan

---

### HMAC (Keyed-Hash Message Authentication Code)

#### Definisi
Metode yang memperkuat algoritma *hashing* dengan cara menggabungkan fungsi *hash* kriptografi dengan *Secret Key* (Kunci Rahasia).

#### Fungsi Ganda
1. **Memastikan integritas data** (seperti hashing biasa)
2. **Menambahkan autentikasi** (memverifikasi pengirim)

#### Cara Kerja
```
HMAC = Hash(Secret_Key + Message)
```

**Contoh:**
```
Message: "Transfer $1000 to Account X"
Secret Key: "mySecretKey123"
HMAC-SHA256 = Hash(Secret_Key + Message)
Output: "8a7b3c..."

Penerima:
- Hitung ulang HMAC dengan secret key yang sama
- Jika cocok → pesan asli dan dari pengirim yang benar
- Jika tidak cocok → pesan sudah diubah atau palsu
```

**Keunggulan:**
- ✅ Integritas + Autentikasi sekaligus
- ✅ Melindungi dari man-in-the-middle attacks
- ✅ Memverifikasi identitas pengirim
- ✅ Mendeteksi perubahan data sekecil apapun

**Penggunaan:**
- API authentication (JWT tokens)
- Message authentication protocols
- VPN tunnels
- Secure file transfers

---

## 2. Autentikasi dan Verifikasi Digital

### Asymmetric Cryptography
Kriptografi asimetris yang menggunakan algoritma matematika untuk menghasilkan dua kunci yang saling terhubung:
- **Private Key** (kunci privat) - harus dirahasiakan
- **Public Key** (kunci publik) - boleh dibagikan

**Prinsip:**
- Apa yang dienkrip dengan Public Key hanya bisa didekripsi dengan Private Key
- Apa yang dienkrip dengan Private Key bisa didekripsi dengan Public Key (untuk verifikasi)

---

### Digital Signature (Tanda Tangan Digital)

#### Definisi
Sebuah metode matematis yang setara dengan tanda tangan tulisan tangan pada dokumen elektronik.

#### Fungsi Utama
1. **Authentication** - Memastikan identitas pengirim
2. **Integrity** - Memastikan dokumen tidak diubah
3. **Non-repudiation** - Pengirim tidak bisa menyangkal telah mengirim

#### Cara Kerja Digital Signature

**Proses Penandatanganan:**
```
1. Alice membuat dokumen
2. Alice menghash dokumen (SHA-256)
3. Alice enkripsi hash dengan Private Key-nya
4. Hasil enkripsi = Digital Signature
5. Alice kirim dokumen + signature
```

**Proses Verifikasi:**
```
1. Bob terima dokumen + signature
2. Bob dekripsi signature dengan Public Key Alice → Hash A
3. Bob hash dokumen yang diterima → Hash B
4. Jika Hash A = Hash B → Valid!
   - Dokumen tidak diubah
   - Memang dikirim oleh Alice
```

**Contoh Penggunaan:**
- Kontrak elektronik
- Email signing (S/MIME)
- Software distribution (memastikan tidak ada malware)
- PDF signing
- Transaksi keuangan digital

---

### Digital Certificate (Sertifikat Digital)

#### Definisi
Paspor elektronik (menggunakan standar X.509) yang memungkinkan pengguna, host, atau organisasi bertukar informasi secara aman di Internet dan memverifikasi identitas asli pengirim pesan.

#### Isi Digital Certificate
1. **Subject** - Nama pemilik (individu/organisasi/server)
2. **Public Key** - Kunci publik pemilik
3. **Issuer** - Siapa yang menerbitkan (Certificate Authority)
4. **Valid From/To** - Periode validitas
5. **Serial Number** - Nomor unik sertifikat
6. **Digital Signature** - Tanda tangan dari CA

#### Fungsi
- ✅ Memverifikasi identitas website (HTTPS)
- ✅ Memastikan public key benar milik yang diklaim
- ✅ Mencegah man-in-the-middle attacks
- ✅ Membangun trust dalam komunikasi online

**Contoh:**
Ketika Anda mengakses `https://google.com`:
1. Server Google kirim Digital Certificate
2. Browser cek:
   - Apakah certificate valid (belum expired)?
   - Apakah dikeluarkan oleh CA terpercaya?
   - Apakah nama domain cocok?
3. Jika ya → koneksi aman (gembok hijau)
4. Jika tidak → warning!

---

### PKI (Public Key Infrastructure)

#### Definisi
Kebijakan, peran, dan prosedur yang mengatur cara membuat, mengelola, mendistribusikan, dan mencabut *Digital Certificate*.

#### Komponen PKI

##### 1. Certificate Authority (CA)
Organisasi terpercaya yang menerbitkan dan mengelola digital certificates.

**Contoh CA terkenal:**
- DigiCert
- Let's Encrypt
- Comodo
- GlobalSign

##### 2. Registration Authority (RA)
Memverifikasi identitas pengguna sebelum CA menerbitkan certificate.

##### 3. Certificate Revocation List (CRL)
Daftar certificate yang sudah dicabut sebelum expire (karena kunci bocor, dll).

##### 4. Certificate Database
Penyimpanan semua certificate yang diterbitkan.

#### Proses PKI

**Mendapatkan Certificate:**
```
1. User generate key pair (public + private)
2. User buat Certificate Signing Request (CSR)
3. RA verifikasi identitas user
4. CA approve dan issue certificate
5. Certificate dipublikasikan
```

**Menggunakan Certificate:**
```
1. User A kirim certificate ke User B
2. User B cek signature CA
3. User B cek CRL (apakah masih valid?)
4. Jika OK → gunakan public key dari certificate
```

---

## 3. Penegakan Database Integrity

### Database Integrity
Aturan-aturan untuk menjaga kepercayaan dan kegunaan data di dalam sistem pengarsipan *database*.

---

### Empat Aturan Utama Database Integrity

#### 1. Entity Integrity

**Definisi:**
Aturan yang menyatakan bahwa semua baris data harus memiliki **Primary Key** (Kunci Utama) yang unik dan nilainya tidak boleh **NULL** (hilang atau tidak diketahui).

**Primary Key:**
- Kolom (atau kombinasi kolom) yang mengidentifikasi setiap baris secara unik
- Contoh: StudentID, EmployeeID, OrderNumber

**Aturan:**
- ✅ Setiap row harus punya Primary Key
- ✅ Primary Key harus unik
- ❌ Primary Key tidak boleh NULL
- ❌ Primary Key tidak boleh duplikat

**Contoh:**

✅ **VALID:**
```
StudentID | Name      | Grade
----------|-----------|------
001       | Alice     | A
002       | Bob       | B
003       | Charlie   | C
```

❌ **INVALID:**
```
StudentID | Name      | Grade
----------|-----------|------
001       | Alice     | A
NULL      | Bob       | B    ← NULL tidak diizinkan!
001       | Charlie   | C    ← Duplikat!
```

---

#### 2. Domain Integrity

**Definisi:**
Aturan yang memastikan bahwa semua data yang disimpan dalam sebuah kolom (*field*) harus mematuhi format, kumpulan nilai, dan definisi yang sama.

**Aspek Domain Integrity:**

##### Data Type
- Integer, String, Date, Boolean, dll.
- Contoh: Age harus integer, bukan text

##### Format
- Email: harus ada @ dan domain
- Phone: format tertentu (misal: +62-xxx-xxxx-xxxx)
- Date: YYYY-MM-DD

##### Range / Constraint
- Age: 0-150
- Grade: A, B, C, D, E, F (hanya nilai tertentu)
- Percentage: 0-100

##### Default Value
- Status: 'Active' (jika tidak diisi)
- CreatedDate: Current timestamp

**Contoh:**

✅ **VALID:**
```
Email                | Phone           | Age
---------------------|-----------------|----
alice@email.com      | +62-812-3456    | 25
bob@company.id       | +62-813-7890    | 30
```

❌ **INVALID:**
```
Email                | Phone           | Age
---------------------|-----------------|----
alice.email.com      | abc-def         | 25   ← Email tanpa @
bob@company          | +62-813-7890    | -5   ← Age negatif
charlie@test.com     | +62-812-3456    | 200  ← Age > 150
```

---

#### 3. Referential Integrity

**Definisi:**
Aturan yang menjaga agar hubungan antar tabel tetap konsisten. Ini dilakukan dengan memastikan bahwa **Foreign Key** (Kunci Asing) di satu tabel merujuk dengan benar ke *Primary Key* di tabel lainnya.

**Foreign Key:**
- Kolom di satu tabel yang merujuk ke Primary Key di tabel lain
- Menciptakan relasi antar tabel

**Aturan:**
- ✅ Foreign Key harus merujuk ke Primary Key yang ada
- ❌ Tidak boleh delete parent record jika ada child yang merujuk
- ❌ Tidak boleh insert child dengan Foreign Key yang tidak ada

**Contoh:**

**Tabel Students (Parent):**
```
StudentID | Name    | Class
----------|---------|------
001       | Alice   | 10A
002       | Bob     | 10B
```

**Tabel Enrollments (Child):**
```
EnrollmentID | StudentID (FK) | Course
-------------|----------------|--------
E001         | 001            | Math
E002         | 002            | Physics
```

✅ **VALID:**
- E001 merujuk ke StudentID 001 (ada di tabel Students)

❌ **INVALID:**
```
EnrollmentID | StudentID (FK) | Course
-------------|----------------|--------
E003         | 999            | Chemistry  ← StudentID 999 tidak ada!
```

❌ **INVALID DELETE:**
```
DELETE FROM Students WHERE StudentID = '001'
→ Error! Ada Enrollment yang merujuk ke student ini
```

**Cascade Options:**
- **ON DELETE CASCADE** - Hapus parent → otomatis hapus child
- **ON DELETE SET NULL** - Hapus parent → set Foreign Key jadi NULL
- **ON DELETE RESTRICT** - Tidak boleh hapus parent jika ada child

---

#### 4. User-defined Integrity

**Definisi:**
Seperangkat aturan bisnis khusus yang ditentukan oleh pengguna yang tidak termasuk dalam ketiga kategori di atas.

**Contoh Aturan Bisnis:**

##### 1. Business Logic
```sql
-- Gaji manager harus lebih besar dari gaji staff
IF Position = 'Manager' THEN Salary > StaffMaxSalary
```

##### 2. Complex Validation
```sql
-- Tanggal akhir proyek harus setelah tanggal mulai
EndDate > StartDate
```

##### 3. Multi-column Validation
```sql
-- Jika status = 'Married', kolom SpouseName tidak boleh kosong
IF MaritalStatus = 'Married' THEN SpouseName IS NOT NULL
```

##### 4. Conditional Requirements
```sql
-- Mahasiswa S2 harus punya IPK minimal 3.0
IF StudentLevel = 'Graduate' THEN GPA >= 3.0
```

---

### Validation Rules (Aturan Validasi)

Aturan validasi yang memastikan kelengkapan dan keakuratan data sesuai parameter.

#### 1. Size Validation
Memvalidasi jumlah karakter atau ukuran data.

**Contoh:**
- Username: minimal 4 karakter, maksimal 20 karakter
- Password: minimal 8 karakter
- Description: maksimal 500 karakter

```sql
LEN(Username) BETWEEN 4 AND 20
LEN(Password) >= 8
```

---

#### 2. Format Validation
Memvalidasi format data sesuai pattern tertentu.

**Contoh:**
- Email: `[name]@[domain].[extension]`
- Phone: `+[country]-[area]-[number]`
- Postal Code: `[5 digits]` (untuk Indonesia)

**Regular Expression:**
```
Email: ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$
Phone: ^\+62-[0-9]{3}-[0-9]{4,8}$
```

---

#### 3. Consistency Validation
Memvalidasi konsistensi kode atau data di seluruh sistem.

**Contoh:**
- Kode produk: `CAT-[Category]-[Number]`
  - CAT-ELEC-001 (Electronics)
  - CAT-FURN-002 (Furniture)
- Transaction ID: `TRX-[Date]-[Sequence]`
  - TRX-20260401-0001

---

#### 4. Range Validation
Memvalidasi rentang nilai minimum dan maksimum.

**Contoh:**
- Age: 0 - 150
- Percentage: 0 - 100
- Temperature: -273.15 (absolute zero) - max
- Grade: 0 - 100
- Discount: 0 - 50 (persen)

```sql
Age BETWEEN 0 AND 150
Percentage BETWEEN 0 AND 100
Discount >= 0 AND Discount <= 50
```

---

#### 5. Check Digit Validation
Perhitungan ekstra untuk mendeteksi kesalahan input (typo).

**Contoh: Luhn Algorithm** (untuk nomor kartu kredit)
```
Card Number: 4532 1234 5678 9010
1. Kalikan digit ganjil (dari kanan) dengan 2
2. Jika hasil > 9, kurangi 9
3. Jumlahkan semua digit
4. Jika total % 10 = 0 → Valid
```

**Contoh: ISBN** (untuk buku)
- ISBN-10: check digit terakhir
- ISBN-13: check digit berdasarkan weighted sum

**Manfaat:**
- Deteksi typo saat input manual
- Validasi nomor ID, credit card, ISBN
- Mencegah kesalahan entry data

---

## Tabel Perbandingan Algoritma Hash

| Algoritma | Output Size | Status Keamanan | Kecepatan | Penggunaan Umum |
|-----------|-------------|-----------------|-----------|-----------------|
| **MD5** | 128-bit | ❌ Tidak Aman | Sangat Cepat | Checksum file (non-security) |
| **SHA-1** | 160-bit | ⚠️ Deprecated | Cepat | Legacy systems (tidak disarankan) |
| **SHA-256** | 256-bit | ✅ Aman | Sedang | Password, SSL, Blockchain |
| **SHA-512** | 512-bit | ✅ Sangat Aman | Agak Lambat | High security applications |
| **HMAC-SHA256** | 256-bit + Key | ✅ Sangat Aman | Sedang | API auth, Message auth |

---

## Tabel Perbandingan Database Integrity Rules

| Jenis Integrity | Scope | Contoh Aturan | Dampak Pelanggaran |
|-----------------|-------|---------------|---------------------|
| **Entity** | Per Row | Primary Key unik & not null | Data duplikat, inkonsistensi |
| **Domain** | Per Column | Email harus valid format | Data tidak sesuai tipe/format |
| **Referential** | Antar Tabel | Foreign Key merujuk PK valid | Orphan records, relasi rusak |
| **User-defined** | Business Logic | Manager salary > staff | Aturan bisnis dilanggar |

---

## Poin-poin Penting

1. **Hashing** adalah one-way function - tidak bisa dibalik
   - MD5/SHA-1: sudah tidak aman
   - SHA-256: standar saat ini
   - SHA-512: untuk keamanan ekstra tinggi

2. **Salting** wajib untuk password hashing
   - Mencegah rainbow table attacks
   - Setiap password punya hash unik

3. **HMAC** = Hashing + Authentication
   - Memverifikasi integritas DAN pengirim
   - Digunakan untuk API authentication

4. **Digital Signature** menyediakan:
   - Authentication (siapa pengirim)
   - Integrity (data tidak berubah)
   - Non-repudiation (tidak bisa menyangkal)

5. **Digital Certificate** adalah identitas digital
   - Diterbitkan oleh Certificate Authority (CA)
   - Digunakan untuk HTTPS, email signing, code signing

6. **PKI** adalah ekosistem lengkap untuk manage certificates
   - CA = penerbit certificate
   - CRL = daftar certificate yang dicabut

7. **Database Integrity** punya 4 aturan:
   - Entity: Primary Key unik
   - Domain: Format/tipe data konsisten
   - Referential: Relasi antar tabel valid
   - User-defined: Aturan bisnis custom

8. **Validation Rules** mencegah bad data:
   - Size, Format, Consistency, Range, Check Digit
   - Implementasi di database level (constraint)
   - Juga di application level (form validation)

---

## Diagram: Cara Kerja Digital Signature

```
PENANDATANGANAN (Sender)
┌─────────────┐
│  Dokumen    │
└──────┬──────┘
       │
       ▼
    [Hash]
       │
       ▼
┌──────────────┐
│ Hash Value   │
└──────┬───────┘
       │
       ▼ (enkripsi dengan Private Key)
┌──────────────┐
│   Signature  │
└──────────────┘
       │
       └──→ [Dokumen + Signature] → Dikirim


VERIFIKASI (Receiver)
[Dokumen + Signature] diterima
       │
       ├──→ Dokumen ──→ [Hash] ──→ Hash B
       │
       └──→ Signature ──→ [Dekripsi Public Key] ──→ Hash A

       Hash A = Hash B ? ✅ Valid : ❌ Invalid
```

---

## Referensi
- [1-22] Materi kuliah Keamanan Siber Bab 5
