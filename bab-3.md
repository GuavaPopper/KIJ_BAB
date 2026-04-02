# BAB 3: Ancaman Keamanan Siber, Kerentanan, dan Serangan

## Gambaran Umum
Bab 3 membahas tentang **Ancaman Keamanan Siber, Kerentanan, dan Serangan** (*Cybersecurity Threats, Vulnerabilities, and Attacks*). Secara garis besar, bab ini menjelaskan berbagai metode dan teknik yang digunakan oleh penjahat dunia maya, mulai dari penyebaran program jahat, taktik manipulasi psikologis, hingga serangan teknis pada jaringan komputer, perangkat nirkabel, seluler, dan aplikasi web. 

**Pemahaman ini penting agar organisasi atau individu dapat mengidentifikasi kerentanan mereka dan bertahan dari serangan tersebut.**

---

## Kategori Ancaman dan Serangan

### 1. Malware dan Kode Berbahaya (Malware and Malicious Code)

Penjahat dunia maya menargetkan perangkat pengguna dengan memasang berbagai jenis *malware* (perangkat lunak berbahaya).

#### Virus
Kode berbahaya yang menempel pada program sah dan dapat berjalan. Virus membutuhkan interaksi atau inisiasi dari pengguna akhir untuk bisa aktif.

#### Worm (Cacing)
Kode jahat yang dapat mereplikasi dan menyebar dengan sendirinya dengan mengeksploitasi celah jaringan. Berbeda dengan virus, *worm* tidak membutuhkan program inang atau interaksi pengguna.

#### Trojan Horse
*Malware* yang menyamar sebagai program yang seolah-olah berguna atau diinginkan (seperti game atau file gambar), tetapi diam-diam mengeksploitasi dan melakukan operasi jahat di belakang layar.

#### Logic Bomb (Bom Logika)
Program jahat yang tertidur dan baru akan aktif secara otomatis apabila ada pemicu tertentu, seperti tanggal, waktu, atau jika suatu akun pengguna dihapus.

#### Ransomware
*Malware* yang mengenkripsi (mengunci) data atau sistem komputer, lalu menyandera data tersebut hingga korban membayar tebusan (*ransom*).

#### Backdoor dan Rootkit
- **Backdoor** (pintu belakang): Program yang memotong otentikasi normal untuk masuk ke sistem
- **Rootkit**: Memodifikasi sistem operasi untuk membuat *backdoor* tersebut, sehingga penyerang bisa mengakses komputer secara diam-diam dari jarak jauh

---

### 2. Serangan Email dan Browser (Email and Browser Attacks)

#### Spam
Email sampah atau email massal yang tidak diminta, sering digunakan untuk iklan namun juga bisa menyebarkan *malware* atau tautan berbahaya.

#### Spyware
Perangkat lunak yang memata-matai atau mengumpulkan informasi aktivitas pengguna secara diam-diam, seperti merekam ketikan (*keystroke*).

#### Adware
*Malware* yang melacak kebiasaan kunjungan web pengguna dan memunculkan iklan *pop-up* yang mengganggu untuk menghasilkan uang bagi pembuatnya.

#### Scareware
Program yang menakut-nakuti pengguna (misalnya, membuat *pop-up* peringatan virus palsu) agar pengguna panik dan menginstal *malware* tambahan atau menyerahkan uang.

#### Phishing
Penipuan yang menyamar sebagai pihak terpercaya (lewat email/sosmed) untuk mencuri kata sandi atau informasi keuangan pengguna.

#### Spear Phishing
Serangan *phishing* yang sangat spesifik dan ditargetkan kepada orang tertentu secara personal.

#### Vishing
*Phishing* yang menggunakan telepon (suara/VoIP) untuk menipu korban.

#### Pharming
Membajak dan mengarahkan korban ke situs web palsu yang menyerupai aslinya agar mereka memasukkan kredensial *login*.

#### Whaling
Serangan *phishing* yang menargetkan individu berprofil tinggi dalam organisasi, seperti eksekutif atau direktur.

#### SEO Poisoning (Keracunan SEO)
Menggunakan teknik Optimisasi Mesin Pencari (SEO) agar situs web jahat muncul di posisi teratas pada hasil pencarian Google.

#### Browser Hijacker (Pembajak Browser)
*Malware* yang mengubah pengaturan peramban web pengguna dan mengarahkan mereka ke situs web milik penjahat siber tanpa izin.

---

### 3. Rekayasa Sosial (Social Engineering / Deception)

Taktik manipulasi psikologis (non-teknis) untuk mengelabui orang agar membocorkan informasi rahasia.

#### Pretexting
Penyerang berbohong dan menggunakan skenario palsu (misalnya, mengaku dari *help desk* IT) untuk mendapatkan kata sandi korban.

#### Quid Pro Quo (Sesuatu untuk Sesuatu)
Meminta data pribadi sebagai ganti dari sebuah imbalan, seperti hadiah.

#### Shoulder Surfing
Mencuri PIN atau sandi dengan cara mengintip dari belakang (atau lewat kamera).

#### Dumpster Diving
Mencari dokumen rahasia yang dibuang di tempat sampah.

#### Impersonation (Peniruan Identitas)
Berpura-pura menjadi orang lain, seperti berpura-pura menjadi penagih pajak (IRS) yang menuntut pembayaran.

#### Piggybacking & Tailgating
Mengikuti karyawan sah yang memiliki akses masuk demi menyusup ke area fisik gedung yang terlarang atau aman.

#### Hoax (Hoaks)
Tipuan, lelucon, atau cerita peringatan palsu di internet.

---

### 4. Jenis Serangan Siber Teknis (Types of Cyber Attacks)

#### Denial-of-Service (DoS) Attack
Serangan yang membanjiri sistem sehingga menyebabkan gangguan jaringan atau layanannya tidak bisa diakses sama sekali oleh pengguna yang sah.

#### Sniffing
Menguping atau mencegat lalu lintas data jaringan saat melewati kartu jaringan menggunakan alat atau *software* khusus.

#### Spoofing
Serangan peniruan identitas sebuah sistem (atau alamat IP) agar bisa melewati proses otentikasi dengan memanfaatkan hubungan saling percaya antar sistem.

#### Man-in-the-Middle (MitM)
Penyerang menempatkan dirinya di tengah-tengah komunikasi dua komputer untuk mencegat, mencuri, atau bahkan memanipulasi pesan tanpa diketahui oleh kedua belah pihak.

#### Zero-Day Attack
Serangan pada hari ke-0 yang mengeksploitasi kerentanan *software* yang belum diketahui oleh pencipta *software* itu sendiri (belum ada *patch* pelindung).

#### Keyboard Logging / Keystroke Logging
Merekam semua tombol *keyboard* yang ditekan oleh pengguna untuk mencuri kata sandi dan informasi sensitif.

---

### 5. Serangan Nirkabel dan Seluler (Wireless and Mobile Attacks)

#### Grayware
Aplikasi *smartphone* yang mungkin tidak sepenuhnya disebut *malware*, namun perilakunya sangat mengganggu atau tidak diinginkan.

#### SMiShing (SMS Phishing)
*Phishing* yang dikirimkan menggunakan pesan teks singkat (SMS) ke ponsel.

#### Rogue Access Point (Titik Akses Nakal)
Perangkat pemancar *Wi-Fi* (titik akses) tidak sah yang dipasang diam-diam pada sebuah jaringan perusahaan untuk mencuri data.

#### RF Jamming
Melakukan gangguan frekuensi radio secara sengaja agar sinyal nirkabel tidak sampai ke penerima.

#### Bluejacking
Mengirim pesan tak sah ke perangkat Bluetooth lain.

#### Bluesnarfing
Mencuri informasi (seperti kontak/email) secara diam-diam via koneksi Bluetooth.

---

### 6. Serangan Aplikasi (Application Attacks)

#### Cross-Site Scripting (XSS)
Penyerang menyuntikkan skrip kode berbahaya ke dalam sebuah situs web sah, sehingga saat pengguna (korban) membuka situs tersebut, skrip tersebut menyerang peramban korban.

#### Code Injection Attack (Serangan Penyuntikan Kode)
Mengeksploitasi kelemahan situs web dalam memvalidasi *input*. Contohnya:
- SQL Injection
- XML Injection

Tujuan: mencuri atau mengubah *database* di balik sebuah situs.

#### Buffer Overflow
Memasukkan data melebihi batas memori (buffer) yang disiapkan aplikasi, sehingga aplikasi *crash* atau penyerang bisa mengambil alih sistem.

#### Remote Code Execution
Mengeksploitasi kelemahan untuk bisa mengeksekusi perintah dari jarak jauh pada komputer target dengan hak akses penuh.

---

## Pertahanan Utama

Untuk bertahan dari serangan-serangan di atas, pengguna dan organisasi perlu:

1. **Menulis Kode yang Solid**
   - Memvalidasi semua jenis *input*
   - Mengikuti praktik *secure coding*

2. **Konfigurasi Keamanan**
   - Memodifikasi pengaturan keamanan bawaan perangkat jaringan
   - Menggunakan zona demiliterisasi (DMZ)
   - Implementasi VPN untuk jaringan nirkabel

3. **Update dan Patch Management**
   - Selalu memastikan sistem operasi ter-update
   - Install patch keamanan terbaru
   - Update perangkat lunak secara berkala

4. **Edukasi dan Awareness**
   - Pelatihan kesadaran keamanan bagi karyawan
   - Pengenalan teknik social engineering
   - Simulasi serangan phishing

---

## Tabel Perbandingan Jenis Malware

| Jenis Malware | Cara Kerja | Perlu Interaksi User? | Karakteristik Utama |
|---------------|------------|----------------------|---------------------|
| Virus | Menempel pada program | Ya | Membutuhkan host |
| Worm | Replikasi otomatis | Tidak | Menyebar via jaringan |
| Trojan Horse | Menyamar sebagai program sah | Ya | Backdoor access |
| Logic Bomb | Aktif saat trigger tertentu | Tidak | Time/event-based |
| Ransomware | Enkripsi data | Ya (awal) | Meminta tebusan |
| Rootkit | Modifikasi OS | Tidak | Akses tersembunyi |

---

## Tabel Perbandingan Jenis Phishing

| Jenis | Medium | Target | Contoh |
|-------|--------|--------|--------|
| Phishing | Email/Web | Umum/Massal | Email bank palsu |
| Spear Phishing | Email | Individu spesifik | Email CEO palsu |
| Whaling | Email | Eksekutif/VIP | Penipuan wire transfer |
| Vishing | Telepon/VoIP | Individu | Telepon dari "bank" |
| SMiShing | SMS | Pengguna mobile | SMS dari "operator" |
| Pharming | DNS/Web | Umum | Redirect ke situs palsu |

---

## Poin-poin Penting

1. **Malware** memiliki banyak varian dengan cara kerja berbeda
2. **Social Engineering** memanfaatkan psikologi manusia, bukan kelemahan teknis
3. **Phishing** memiliki berbagai bentuk sesuai medium dan target
4. **Zero-Day attacks** sangat berbahaya karena belum ada patch
5. **Mobile dan wireless** membuka vektor serangan baru
6. **Application attacks** menargetkan kelemahan dalam kode
7. **Pertahanan berlapis** (defense in depth) adalah kunci

---

## Referensi
- [1-33] Materi kuliah Keamanan Siber Bab 3
