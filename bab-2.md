# BAB 2: Kubus Keamanan Siber (Cybersecurity Cube)

## Gambaran Umum
Bab 2 membahas secara komprehensif tentang **Kubus Keamanan Siber (Cybersecurity Cube)** yang juga dikenal sebagai **Kubus McCumber**, yang merupakan dasar dari semua konsep keamanan siber. Bab ini menjelaskan tiga dimensi utama yang berkontribusi terhadap keamanan secara keseluruhan serta memperkenalkan model kerangka kerja keamanan siber standar internasional, yaitu ISO/IEC 27000.

---

## Tiga Dimensi Kubus Keamanan Siber

### 1. Prinsip Keamanan (Security Principles)
Mengidentifikasi tujuan utama perlindungan dunia siber, yang dikenal dengan prinsip **Triad CIA** (Kerahasiaan, Integritas, Ketersediaan).

### 2. Status Data (Data States)
Berfokus pada perlindungan data dalam tiga kondisi yang mungkin terjadi di dunia maya:
- Saat istirahat (*at rest*)
- Dalam perjalanan (*in transit*)
- Dalam proses (*in process*)

### 3. Perlindungan/Penanggulangan (Countermeasures)
Mendefinisikan kekuatan yang digunakan untuk menangkis penjahat siber dan melindungi sistem, yang terdiri dari:
- **Teknologi**
- **Kebijakan dan Praktik**
- **Orang (People)**

---

## Istilah-istilah Penting

### Prinsip Keamanan - Triad CIA

#### Kerahasiaan (Confidentiality) / Privasi
Prinsip untuk mencegah pengungkapan informasi kepada orang, sumber daya, dan proses yang tidak berwenang.

#### Integritas (Integrity) / Kualitas
Keakuratan, konsistensi, dan kepercayaan data selama seluruh siklus hidupnya.

#### Ketersediaan (Availability)
Kebutuhan untuk menjaga sistem dan layanan informasi agar selalu dapat diakses dan digunakan setiap saat tanpa gangguan.

---

### Layanan Keamanan Tambahan (AAA)

#### Otentikasi (Authentication)
Layanan untuk memverifikasi identitas pengguna (misal: menggunakan nama pengguna) guna mencegah akses yang tidak sah.

#### Otorisasi (Authorization)
Layanan yang menentukan sumber daya mana yang boleh diakses oleh pengguna dan operasi apa yang boleh mereka lakukan.

#### Akuntansi (Accounting)
Pelacakan terhadap apa yang dilakukan pengguna, apa yang mereka akses, dan perubahan apa saja yang dibuat.

#### Pemeriksaan Integritas / Fungsi Hash
Cara mengukur konsistensi data dengan mengambil *snapshot* (gambaran instan) dari data tersebut.

---

### Status Data (Data States)

#### Data saat istirahat (Data at rest)
Data yang sedang disimpan di perangkat penyimpanan dan tidak sedang digunakan oleh pengguna atau proses mana pun.

#### Data dalam perjalanan (Data in transit)
Data yang sedang ditransmisikan atau dikirimkan dari satu perangkat ke perangkat lainnya.

#### Data dalam proses (Data in process)
Data yang sedang berada pada tahap input awal, modifikasi, komputasi, atau output.

---

### Teknologi Penyimpanan Data

#### DAS (Direct Attached Storage)
Penyimpanan yang terhubung langsung ke komputer, seperti USB flash drive.

#### RAID (Redundant Array of Independent Disks)
Metode menggabungkan beberapa hard drive yang dibaca sebagai satu disk oleh sistem operasi untuk meningkatkan performa dan toleransi kesalahan.

#### NAS (Network Attached Storage)
Perangkat penyimpanan fleksibel yang terhubung ke jaringan agar pengguna yang berwenang dapat mengambil data dari lokasi terpusat.

#### SAN (Storage Area Network)
Sistem penyimpanan berbasis jaringan antarmuka berkecepatan tinggi yang menghubungkan banyak server ke penyimpanan disk terpusat.

#### Sneaker net
Metode pengiriman data secara fisik menggunakan media yang dapat dilepas untuk memindahkan data dari satu komputer ke komputer lain.

---

### Penanggulangan Keamanan Siber (Countermeasures)

#### Teknologi Keamanan

##### VPN (Virtual Private Network)
Jaringan virtual aman yang melakukan enkripsi data melalui jaringan publik (Internet).

##### NAC (Network Access Control)
Rangkaian pemeriksaan sistem (seperti status *update* OS atau antivirus) sebelum sebuah perangkat diizinkan terhubung ke jaringan.

---

#### Cloud Computing Services

##### SaaS (Software as a Service)
Teknologi *cloud* di mana penyedia *cloud* memungkinkan pengguna untuk mengakses aplikasi dan basis data, sementara infrastrukturnya dikelola oleh penyedia.

##### IaaS (Infrastructure as a Service)
Teknologi *cloud* di mana sumber daya komputasi tervirtualisasi (perangkat keras, server, penyimpanan) disediakan melalui internet.

---

#### Kebijakan dan Prosedur

##### Kebijakan Keamanan (Security Policy)
Kumpulan aturan perilaku dan tujuan keamanan perusahaan yang memastikan keamanan jaringan dan sistem organisasi.

##### Standar dan Pedoman
- **Standar:** Menjaga konsistensi operasi jaringan sesuai kriteria wajib
- **Pedoman:** Daftar saran implementasi yang lebih fleksibel

---

### Kerangka Manajemen Keamanan TI

#### Model Keamanan Siber ISO (ISO/IEC 27000)
Sebuah standar atau kerangka kerja internasional universal untuk memandu implementasi sistem manajemen keamanan informasi (ISMS) pada sebuah organisasi.

**Komponen Utama:**
- ISO/IEC 27001: Spesifikasi untuk ISMS
- ISO/IEC 27002: Panduan praktik terbaik keamanan informasi
- ISO/IEC 27003: Panduan implementasi ISMS
- ISO/IEC 27004: Pengukuran manajemen keamanan informasi
- ISO/IEC 27005: Manajemen risiko keamanan informasi

---

## Diagram Kubus Keamanan Siber

```
        Keamanan Data
       /              \
      /                \
 Kerahasiaan      Integritas      Ketersediaan
     |                |                 |
     |                |                 |
  At Rest      In Transit        In Process
     |                |                 |
     └────────────────┴─────────────────┘
              Teknologi
          Kebijakan & Praktik
                Orang
```

---

## Poin-poin Penting

1. **Triad CIA** adalah fondasi keamanan siber: Confidentiality, Integrity, Availability
2. **Tiga status data** harus dilindungi: at rest, in transit, in process
3. **Tiga pilar perlindungan**: Teknologi, Kebijakan & Praktik, Orang
4. **ISO/IEC 27000** menyediakan framework standar internasional untuk manajemen keamanan informasi
5. Keamanan yang efektif memerlukan **pendekatan holistik** yang mencakup ketiga dimensi kubus

---

## Referensi
- [1-27] Materi kuliah Keamanan Siber Bab 2
