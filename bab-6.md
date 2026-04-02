# BAB 6: Seni Memastikan Ketersediaan (The Art of Ensuring Availability)

## Gambaran Umum
Bab 6 membahas dasar prinsip keamanan siber yang berfokus pada **ketersediaan (*availability*) sistem dan data** di dalam sebuah organisasi. Secara garis besar, bab ini menjelaskan:
- Standar tingkat tinggi dalam menjaga agar sistem terus menyala
- Berbagai metode untuk meminimalkan risiko kegagalan
- Langkah-langkah ketika organisasi menghadapi insiden peretasan maupun bencana alam
- Strategi agar bisnis dapat terus berjalan

---

## Konsep Utama Availability

### Five Nines (Konsep Lima Sembilan)

#### Definisi
Sebuah standar ketersediaan sistem dan layanan yang menuntut sistem beroperasi **99,999% sepanjang waktu**.

#### Standar Downtime
Dalam standar ini, *downtime* (waktu tidak aktif) baik yang direncanakan maupun tidak, harus **kurang dari 5,26 menit dalam satu tahun**.

**Perhitungan:**
```
1 tahun = 365 hari = 525,600 menit
99.999% uptime = 0.001% downtime
0.001% × 525,600 menit = 5.256 menit/tahun
```

**Breakdown downtime maksimal:**
- Per tahun: 5.26 menit
- Per bulan: 26 detik
- Per minggu: 6 detik
- Per hari: 0.86 detik

#### Industri yang Memerlukan Five Nines
- 🏦 **Keuangan/Perbankan** - Transaksi tidak boleh terhenti
- 🏥 **Kesehatan** - Sistem medis kritis harus selalu tersedia
- 🚨 **Keamanan Publik** - Layanan darurat 911/112
- 🛒 **Ritel/E-commerce** - Downtime = kehilangan revenue
- ☁️ **Cloud Service Providers** - AWS, Google Cloud, Azure

**Perbandingan Standar Availability:**

| Level | Uptime | Downtime/Tahun | Downtime/Bulan | Kasus Penggunaan |
|-------|--------|----------------|----------------|------------------|
| 99% (Two Nines) | 99% | 3.65 hari | 7.31 jam | Website kecil |
| 99.9% (Three Nines) | 99.9% | 8.77 jam | 43.83 menit | Aplikasi bisnis |
| 99.99% (Four Nines) | 99.99% | 52.60 menit | 4.38 menit | E-commerce |
| 99.999% (Five Nines) | 99.999% | 5.26 menit | 26 detik | Mission-critical |
| 99.9999% (Six Nines) | 99.9999% | 31.56 detik | 2.63 detik | Extreme high availability |

---

### High Availability (Ketersediaan Tinggi)

#### Definisi
Sistem yang dirancang untuk terus beroperasi tanpa gangguan.

#### Tiga Prinsip Utama High Availability

##### 1. Eliminasi Single Point of Failure
Menghilangkan elemen tunggal yang bisa menyebabkan kegagalan total sistem.

**Strategi:**
- Redundansi komponen kritis
- Backup systems
- Failover mechanisms

##### 2. System Resilience (Ketahanan Sistem)
Sistem mampu mendeteksi kegagalan dan pulih secara otomatis.

**Karakteristik:**
- Self-healing capabilities
- Dynamic routing
- Automatic failover
- Load balancing

##### 3. Fault Tolerance (Toleransi Kesalahan)
Sistem tetap berfungsi meskipun ada komponen yang gagal.

**Implementasi:**
- RAID configurations
- Clustering
- Redundant power supplies
- Hot-swappable components

---

## Strategi Meningkatkan Ketersediaan

### 1. Asset Management (Manajemen Aset)

#### Definisi
Proses inventarisasi seluruh perangkat keras, perangkat lunak, sistem operasi, hingga *firmware* agar organisasi mengetahui dengan pasti komponen apa saja yang berisiko dan perlu dilindungi.

#### Komponen Asset Management

##### Hardware Assets
- Servers
- Workstations
- Network devices (routers, switches, firewalls)
- Storage devices
- Mobile devices
- IoT devices

##### Software Assets
- Operating systems
- Applications
- Databases
- Middleware
- Firmware versions

##### Information Assets
- Data repositories
- Databases
- File shares
- Cloud storage

#### Proses Asset Management
```
1. Discovery → Identifikasi semua aset
2. Inventory → Katalog dan dokumentasi
3. Classification → Kategorisasi berdasarkan kritikalitas
4. Tracking → Monitor perubahan dan status
5. Maintenance → Update dan patch management
6. Disposal → Penghapusan aset yang sudah tidak terpakai
```

**Manfaat:**
- ✅ Mengetahui critical assets
- ✅ Prioritisasi proteksi
- ✅ Compliance dan audit
- ✅ Cost optimization
- ✅ Risk assessment yang akurat

---

### 2. Risk Mitigation (Mitigasi Risiko)

#### Definisi
Langkah-langkah untuk mengurangi tingkat keparahan atau kemungkinan terjadinya suatu kerugian.

#### Strategi Risk Mitigation

##### 1. Risk Avoidance (Menghindari Risiko)
Menghilangkan aktivitas yang menimbulkan risiko.

**Contoh:**
- Tidak menggunakan software yang sudah EOL (End of Life)
- Menutup port yang tidak perlu

##### 2. Risk Reduction (Mengurangi Risiko)
Implementasi kontrol keamanan untuk mengurangi dampak atau probabilitas.

**Contoh:**
- Install firewall
- Implementasi authentication system
- Regular security patches
- Employee training

##### 3. Risk Transfer (Transfer Risiko)
Memindahkan risiko ke pihak ketiga.

**Contoh:**
- Cyber insurance
- Outsourcing ke MSP (Managed Service Provider)
- Cloud service SLA

##### 4. Risk Acceptance (Menerima Risiko)
Menerima risiko karena cost mitigation > potential loss.

**Contoh:**
- Risiko kecil dengan dampak minimal
- Residual risk setelah semua kontrol diterapkan

---

### 3. Defense in Depth (Pertahanan Berlapis)

#### Definisi
Strategi keamanan yang membuat lapisan perlindungan ganda untuk meminimalkan risiko penembusan.

#### Empat Prinsip Defense in Depth

##### 1. Layering (Berlapis)
Membuat penghalang dari beberapa pertahanan, di mana jika peretas menembus satu lapisan, mereka harus menghadapi lapisan lain yang lebih rumit.

**Contoh Layers:**
```
Layer 7: Data → Encryption, DLP
Layer 6: Application → WAF, Input validation
Layer 5: Endpoint → Antivirus, EDR
Layer 4: Network → Firewall, IDS/IPS
Layer 3: Perimeter → DMZ, VPN
Layer 2: Physical → Locks, guards, CCTV
Layer 1: Policies → Security policies, training
```

**Analogi Kastil Abad Pertengahan:**
```
1. Parit dengan air (Network perimeter)
2. Tembok luar (Firewall)
3. Gerbang dengan penjaga (Authentication)
4. Tembok dalam (Internal segmentation)
5. Menara pengawas (IDS/IPS)
6. Ruang rahasia (Encryption)
```

##### 2. Limiting (Pembatasan)
Membatasi akses pengguna hanya pada tingkat yang diperlukan untuk pekerjaan mereka.

**Prinsip: Least Privilege**
- User hanya dapat akses apa yang mereka butuhkan
- Minimal permissions necessary
- Regular access reviews

**Contoh:**
```
CEO → Full access to financial reports
Finance Staff → Read-only financial reports
Sales → Access to CRM only
IT Admin → System access, no financial data
```

**Segmentasi Jaringan:**
- VLAN untuk departemen berbeda
- Network zones (DMZ, Internal, Management)
- Micro-segmentation

##### 3. Diversity (Keanekaragaman)
Menggunakan sistem kontrol atau algoritma enkripsi yang berbeda-beda di setiap lapis keamanan.

**Mengapa Penting?**
- Jika attacker menemukan cara bypass satu sistem, tidak otomatis bisa bypass sistem lain
- Mengurangi impact dari zero-day vulnerabilities

**Contoh:**
```
Layer 1: Firewall A (Vendor X)
Layer 2: IPS (Vendor Y) 
Layer 3: Firewall B (Vendor Z)

Encryption:
- VPN: AES-256
- Database: RSA-2048
- Files: ChaCha20
```

**Multi-Vendor Strategy:**
- Different firewall vendors
- Different antivirus engines
- Different cloud providers

##### 4. Obscurity (Pengaburan)
Menyembunyikan informasi penting, seperti versi sistem operasi yang digunakan, agar tidak mudah dipelajari oleh penjahat siber.

**⚠️ Catatan:** Obscurity bukan pengganti security, tapi lapisan tambahan!

**Contoh:**
- Disable banner yang menampilkan versi software
- Custom error messages (tidak detail)
- Hide network topology
- Rename admin accounts (bukan "admin" atau "administrator")
- Change default ports (SSH bukan 22, RDP bukan 3389)

**Teknik:**
```
Web Server:
❌ Server: Apache/2.4.41 (Ubuntu)
✅ Server: WebServer

SSH:
❌ SSH-2.0-OpenSSH_7.6p1 Ubuntu-4ubuntu0.3
✅ SSH-2.0-Server

Error Messages:
❌ "SQL Error: Table 'users' doesn't exist"
✅ "An error occurred. Please contact support."
```

---

### 4. Redundancy (Redundansi)

#### Definisi
Komponen cadangan yang dibangun ke dalam operasi kritis untuk mengambil alih pekerjaan jika komponen utama gagal.

#### Jenis Redundancy

##### N+1 Redundancy
Memiliki setidaknya satu komponen cadangan tambahan.

**Analogi:** Seperti memiliki satu ban serep di mobil

**Contoh:**
```
Server Farm:
- Butuh 4 server untuk handle load
- Deploy 5 server (4 + 1 backup)
- Jika 1 server mati, masih ada 4 yang beroperasi

Power Supply:
- Satu PSU cukup untuk server
- Install 2 PSU (1 + 1 backup)
- Jika 1 PSU mati, server tetap menyala
```

**Level Redundancy:**
- **N** - No redundancy (minimum required)
- **N+1** - One extra component
- **N+2** - Two extra components
- **2N** - Complete duplicate system (100% redundancy)
- **2N+1** - Duplicate system + one extra

##### RAID (Redundant Array of Independent Disks)
Menggabungkan beberapa *hard drive* fisik menjadi satu untuk redundansi data.

**Teknik RAID:**

###### Parity (Deteksi Error)
Informasi tambahan yang memungkinkan rekonstruksi data jika satu drive gagal.

###### Striping (Distribusi Data)
Menulis data di beberapa drive secara paralel untuk meningkatkan performa.

###### Mirroring (Duplikasi)
Menyimpan data duplikat di drive berbeda.

**Level RAID Populer:**

| RAID Level | Teknik | Min. Disks | Fault Tolerance | Use Case |
|------------|--------|------------|-----------------|----------|
| **RAID 0** | Striping only | 2 | ❌ None | Performance (no redundancy) |
| **RAID 1** | Mirroring | 2 | ✅ 1 disk failure | OS, critical apps |
| **RAID 5** | Striping + Parity | 3 | ✅ 1 disk failure | General purpose servers |
| **RAID 6** | Striping + Double Parity | 4 | ✅ 2 disk failures | Large storage arrays |
| **RAID 10** | Mirror + Stripe | 4 | ✅ Multiple (depends) | High performance + redundancy |

**Contoh RAID 1 (Mirroring):**
```
Disk 1: [Data A] [Data B] [Data C]
Disk 2: [Data A] [Data B] [Data C] ← Exact copy

Jika Disk 1 mati → Disk 2 mengambil alih
Data tetap aman!
```

**Contoh RAID 5 (Striping + Parity):**
```
Disk 1: [Data A] [Data D] [Parity 3]
Disk 2: [Data B] [Parity 2] [Data G]
Disk 3: [Parity 1] [Data E] [Data H]

Jika 1 disk mati → Data bisa direkonstruksi dari parity
```

##### Router Redundancy
Memasang *router* cadangan dengan protokol khusus untuk menjaga koneksi internet tetap hidup jika router utama mati.

**Protokol Router Redundancy:**

###### HSRP (Hot Standby Router Protocol)
- **Vendor:** Cisco proprietary
- **Cara kerja:** Satu router aktif, satu standby
- **Failover:** 3-10 detik
- **Virtual IP:** Satu IP virtual untuk gateway

```
Router 1 (Active): 192.168.1.2
Router 2 (Standby): 192.168.1.3
Virtual IP: 192.168.1.1 ← Gateway untuk clients

Jika Router 1 mati → Router 2 ambil alih Virtual IP
```

###### VRRP (Virtual Router Redundancy Protocol)
- **Vendor:** Open standard (IEEE)
- **Cara kerja:** Similar dengan HSRP
- **Kelebihan:** Multi-vendor support
- **Failover:** 1-3 detik

###### GLBP (Gateway Load Balancing Protocol)
- **Vendor:** Cisco proprietary
- **Cara kerja:** Multiple routers aktif bersamaan (load balancing)
- **Kelebihan:** Tidak ada router yang idle
- **Use case:** High traffic environments

```
Router 1: Handle 50% traffic
Router 2: Handle 50% traffic
Virtual IP: 192.168.1.1

Jika Router 1 mati → Router 2 handle 100% traffic
```

---

### 5. System Resilience (Ketahanan Sistem)

#### Definisi
Metode dan konfigurasi yang dirancang untuk membuat sistem atau jaringan toleran terhadap kegagalan dan dapat pulih secara dinamis.

#### Komponen System Resilience

##### 1. Self-Healing Systems
Sistem yang bisa detect dan fix masalah otomatis.

**Contoh:**
- Kubernetes auto-restart failed containers
- Database automatic failover
- Network automatic rerouting

##### 2. Dynamic Routing Protocols
Protokol yang otomatis menemukan jalur alternatif jika ada link yang putus.

**Contoh Protokol:**
- **OSPF** (Open Shortest Path First)
- **EIGRP** (Enhanced Interior Gateway Routing Protocol)
- **BGP** (Border Gateway Protocol) - untuk internet routing

**Cara Kerja:**
```
Normal:
Client → Router A → Router B → Server

Link B putus:
Client → Router A → Router C → Router D → Server
(Routing protocol otomatis menemukan jalur baru)
```

##### 3. Load Balancing
Distribusi traffic ke multiple servers untuk mencegah overload.

**Algoritma:**
- **Round Robin** - Bergiliran
- **Least Connections** - Server dengan koneksi paling sedikit
- **IP Hash** - Berdasarkan IP client

```
Client Requests
     ↓
Load Balancer
   ↙  ↓  ↘
Server1 Server2 Server3
```

##### 4. Health Monitoring
Monitor kondisi sistem secara real-time.

**Metrics:**
- CPU usage
- Memory usage
- Disk space
- Network latency
- Application response time

**Tools:**
- Nagios
- Zabbix
- Prometheus + Grafana
- PRTG

---

## Single Point of Failure (SPOF)

### Definisi
Elemen vital (bisa berupa *hardware*, proses, atau jalur) yang apabila rusak dapat menyebabkan terganggunya seluruh operasi organisasi.

### Identifikasi SPOF

#### Contoh SPOF Umum:
1. **Single Internet Connection**
   - Solusi: Dual ISP, backup connection

2. **Single Power Source**
   - Solusi: UPS, generator, dual power feeds

3. **Single Database Server**
   - Solusi: Database clustering, replication

4. **Single Network Switch**
   - Solusi: Stacked switches, redundant topology

5. **Single Data Center**
   - Solusi: Geo-redundant data centers, cloud DR

6. **Key Personnel (Human SPOF)**
   - Solusi: Cross-training, documentation, succession planning

### Eliminasi SPOF

**Checklist:**
```
☐ Redundant power supplies
☐ Multiple internet connections
☐ Clustered servers
☐ RAID storage
☐ Backup sites
☐ Redundant network paths
☐ UPS + generators
☐ Cross-trained staff
☐ Comprehensive documentation
```

---

## Penanganan Insiden dan Bencana

### 1. Incident Response (Tanggapan Insiden)

#### Definisi
Prosedur terstruktur yang harus diikuti organisasi setelah terjadi peristiwa serangan siber atau anomali jaringan.

#### Fase Incident Response (berdasarkan NIST)

##### Phase 1: Preparation (Persiapan)
**Aktivitas:**
- Bentuk Incident Response Team (IRT)
- Buat Incident Response Plan
- Setup monitoring tools (IDS/IPS, SIEM)
- Training dan simulasi
- Siapkan communication channels
- Dokumentasi contact list (internal & eksternal)

**Deliverables:**
- Incident Response Policy
- Incident Classification Matrix
- Escalation procedures
- Communication templates

##### Phase 2: Detection and Analysis (Deteksi dan Analisis)
**Aktivitas:**
- Monitor alerts dari security tools
- Analyze suspicious activities
- Determine incident scope
- Classify incident severity
- Document initial findings

**Indikator Incident:**
- Unusual network traffic
- Unauthorized access attempts
- Malware alerts
- Data exfiltration signs
- System performance degradation

**Incident Severity Levels:**
```
Critical (P1): Production down, data breach
High (P2): Major service degradation
Medium (P3): Limited impact, workaround exists
Low (P4): Minimal impact, informational
```

##### Phase 3: Containment, Eradication, and Recovery

###### Containment (Penahanan)
**Tujuan:** Isolasi threat, prevent spreading

**Short-term Containment:**
- Isolate affected systems
- Block malicious IPs
- Disable compromised accounts
- Segment network

**Long-term Containment:**
- Apply temporary patches
- Deploy additional monitoring
- Implement temporary access controls

###### Eradication (Pemberantasan)
**Tujuan:** Remove threat dari environment

**Aktivitas:**
- Delete malware
- Patch vulnerabilities
- Reset compromised credentials
- Rebuild infected systems
- Close backdoors

###### Recovery (Pemulihan)
**Tujuan:** Restore normal operations

**Aktivitas:**
- Restore from clean backups
- Rebuild systems from scratch
- Verify system integrity
- Gradual return to production
- Enhanced monitoring

##### Phase 4: Post-Incident Follow-up

**Aktivitas:**
- Conduct post-mortem meeting
- Document lessons learned
- Update incident response plan
- Implement preventive measures
- Report to management/regulators
- Review and improve procedures

**Questions to Ask:**
- Apa yang terjadi?
- Bagaimana bisa terjadi?
- Apa yang berhasil/gagal dalam response?
- Apa yang bisa diperbaiki?
- Perubahan apa yang perlu dilakukan?

---

### 2. Disaster Recovery (Pemulihan Bencana)

#### Definisi
Perencanaan krusial untuk menjaga agar fungsi vital organisasi tetap berjalan ketika terjadi bencana.

#### Jenis Bencana

##### Natural Disasters (Bencana Alam)
- Gempa bumi
- Banjir
- Badai/topan
- Kebakaran
- Tsunami

##### Man-made Disasters (Bencana Buatan Manusia)
- Terorisme
- Cyber attacks
- Pemadaman listrik
- Sabotase
- Kerusuhan sipil

#### Komponen Disaster Recovery Plan (DRP)

##### 1. Risk Assessment
Identifikasi threats dan vulnerabilities spesifik untuk lokasi dan bisnis.

##### 2. Business Impact Analysis (BIA)
Tentukan critical systems dan maximum tolerable downtime.

**Metrics:**
- **RTO (Recovery Time Objective)** - Berapa lama maksimal sistem boleh down
- **RPO (Recovery Point Objective)** - Berapa banyak data loss yang bisa ditoleransi

```
Contoh:
Email System:
RTO = 4 jam (harus up dalam 4 jam)
RPO = 1 jam (maksimal kehilangan 1 jam email)

E-commerce Website:
RTO = 1 jam
RPO = 15 menit
```

##### 3. Recovery Strategies

###### Hot Site
- Fully equipped data center replica
- Real-time data replication
- Immediate failover (minutes)
- $$$ Sangat mahal

###### Warm Site
- Partially equipped facility
- Periodic data backups
- Failover dalam hours to days
- $$ Moderate cost

###### Cold Site
- Empty facility dengan infrastructure dasar
- No equipment/data
- Failover dalam days to weeks
- $ Murah

###### Cloud DR
- Cloud-based recovery
- Scalable dan flexible
- Pay-as-you-go
- $$ Cost-effective

##### 4. Data Backup Strategy

**3-2-1 Backup Rule:**
- **3** copies of data
- **2** different media types
- **1** copy offsite

**Backup Types:**
- **Full Backup** - Complete copy (slow, banyak storage)
- **Incremental Backup** - Only changes since last backup (fast, sedikit storage)
- **Differential Backup** - Changes since last full backup (middle ground)

**Backup Frequency:**
```
Critical Data: Real-time replication
Important Data: Daily backup
Archive Data: Weekly/monthly backup
```

##### 5. Testing dan Training
- Regular DR drills (quarterly/annually)
- Tabletop exercises
- Full-scale simulations
- Documentation updates
- Staff training

---

### 3. Business Continuity (Kelangsungan Bisnis)

#### Definisi
Rencana strategis berskala penuh yang tidak hanya sekadar mencadangkan data, tetapi mencakup semua aspek untuk menjaga keberlangsungan operasional bisnis saat kondisi kacau.

#### Perbedaan DRP vs BCP

| Aspect | Disaster Recovery (DRP) | Business Continuity (BCP) |
|--------|-------------------------|---------------------------|
| **Fokus** | IT systems dan data | Entire business operations |
| **Scope** | Technical recovery | Strategic continuity |
| **Timeline** | After disaster | Before, during, after |
| **Goal** | Restore systems | Maintain business functions |

#### Komponen Business Continuity Plan (BCP)

##### 1. Emergency Response Procedures
- Evacuation plans
- Emergency contacts
- First aid procedures
- Safety protocols

##### 2. Crisis Communication Plan
**Internal:**
- Employee notification system
- Chain of command
- Status updates

**External:**
- Customer communication
- Vendor/partner updates
- Media relations
- Regulatory reporting

##### 3. Alternate Work Arrangements
- Remote work capabilities
- Temporary office locations
- Work-from-home policies
- Essential vs non-essential personnel

##### 4. Supply Chain Continuity
- Alternate suppliers
- Inventory management
- Logistics backup plans

##### 5. Financial Continuity
- Cash reserves
- Credit facilities
- Insurance coverage
- Payment processing backups

##### 6. Documentation
- Configuration documentation
- Standard Operating Procedures (SOPs)
- Contact lists
- System diagrams
- Passwords/credentials (secure vault)

##### 7. Utilities dan Services Backup
**Power:**
- UPS (Uninterruptible Power Supply)
- Generators
- Battery banks

**Communication:**
- Backup phone lines
- Satellite phones
- Alternative internet connections

**Infrastructure:**
- Water supply
- HVAC systems
- Physical security

---

## Teknologi Pendukung

### 1. IDS (Intrusion Detection System)

#### Definisi
Sistem pasif yang memantau dan mendeteksi anomali/ancaman pada lalu lintas jaringan.

#### Karakteristik
- 👁️ Monitor only (tidak block)
- 📊 Generate alerts
- 🔍 Deep packet inspection
- 📝 Logging dan reporting

#### Jenis IDS

##### Network-based IDS (NIDS)
Monitor traffic di network segment.

**Placement:** Span port, network tap

##### Host-based IDS (HIDS)
Monitor activity di individual host.

**Monitors:**
- File integrity
- System logs
- Registry changes (Windows)
- Process activity

#### Detection Methods

##### Signature-based
Match traffic pattern dengan known attack signatures.

**Pros:**
- ✅ Akurat untuk known threats
- ✅ Low false positives

**Cons:**
- ❌ Tidak detect zero-day attacks
- ❌ Perlu update signature database

##### Anomaly-based
Detect deviasi dari baseline normal behavior.

**Pros:**
- ✅ Detect unknown threats
- ✅ Detect zero-day attacks

**Cons:**
- ❌ High false positives
- ❌ Perlu training period

---

### 2. IPS (Intrusion Prevention System)

#### Definisi
Sistem aktif yang beroperasi di dalam jalur jaringan (*inline*) untuk mendeteksi sekaligus mencegah ancaman secara langsung.

#### Karakteristik
- 🛡️ Inline deployment (di jalur traffic)
- 🚫 Actively blocks threats
- ⚡ Real-time prevention
- 📊 Monitoring + action

#### IDS vs IPS

| Aspect | IDS | IPS |
|--------|-----|-----|
| **Mode** | Passive (monitor) | Active (inline) |
| **Action** | Alert only | Block + alert |
| **Placement** | Out-of-band (tap/span) | In-band (inline) |
| **Latency** | None | Minimal |
| **Risk** | Low (hanya observe) | Higher (bisa block legitimate) |
| **Response** | Manual | Automatic |

**Visualisasi:**
```
IDS (Passive):
Internet → Firewall → Switch → [IDS monitors via tap] → Servers
                                  ↓
                            Alert to SOC

IPS (Active):
Internet → Firewall → IPS → Switch → Servers
                       ↓
                 Block threats here
```

#### IPS Actions
- **Alert** - Log dan notify
- **Drop** - Drop malicious packets
- **Reset** - Reset connection
- **Block** - Block source IP (temporary/permanent)

---

### 3. STP (Spanning Tree Protocol)

#### Definisi
Protokol jaringan yang mencegah terjadinya *loop* (perulangan data) ketika banyak *switch* saling terhubung menggunakan jalur fisik redundan.

#### Masalah Loop
Tanpa STP, redundant links menyebabkan:
- **Broadcast Storm** - Broadcast packets loop forever
- **MAC Table Instability** - Switch confused tentang device location
- **Multiple Frame Copies** - Duplicate packets

**Contoh Loop:**
```
     Switch A
      ↙    ↘
Switch B ← → Switch C

Broadcast dari Switch A:
→ B dan C terima
→ B forward ke C, C forward ke B
→ Loop forever! 💥
```

#### Cara Kerja STP

##### 1. Elect Root Bridge
Switch dengan lowest Bridge ID jadi root.

##### 2. Determine Best Path
Setiap switch hitung path terpendek ke root.

##### 3. Block Redundant Links
Ports yang bukan di best path = BLOCKING state.

**Hasil:**
```
     Switch A (Root)
      ↙    ↘
Switch B    Switch C
        ✗ (blocked)

No loop! Traffic mengalir via tree topology.
```

#### STP Port States
1. **Blocking** - No forwarding, listening to BPDUs
2. **Listening** - Not forwarding, sending/receiving BPDUs
3. **Learning** - Not forwarding, learning MAC addresses
4. **Forwarding** - Normal operation
5. **Disabled** - Administratively down

#### STP Variants
- **STP** (802.1D) - Original, slow convergence (30-50 sec)
- **RSTP** (802.1w) - Rapid STP, faster convergence (1-6 sec)
- **MSTP** (802.1s) - Multiple STP, multiple VLAN support
- **PVST+** (Cisco) - Per-VLAN STP

---

## Poin-poin Penting

1. **Five Nines (99.999%)** = maksimal 5.26 menit downtime per tahun
   - Critical untuk finance, healthcare, e-commerce
   - Memerlukan investasi besar di redundancy

2. **High Availability** bertumpu pada 3 pilar:
   - Eliminasi SPOF
   - System Resilience
   - Fault Tolerance

3. **Defense in Depth** = Layering + Limiting + Diversity + Obscurity
   - Tidak ada single security measure yang sempurna
   - Multiple layers memperlambat attacker

4. **Redundancy** adalah kunci availability:
   - N+1 untuk component redundancy
   - RAID untuk data redundancy
   - Router redundancy untuk network

5. **SPOF** harus diidentifikasi dan dieliminasi:
   - Hardware, software, network, people
   - Gunakan redundancy dan failover

6. **Incident Response** punya 4 fase:
   - Preparation → Detection → Containment/Eradication/Recovery → Post-Incident

7. **Disaster Recovery** berbeda dengan **Business Continuity**:
   - DR = IT-focused (restore systems)
   - BC = Business-focused (maintain operations)

8. **RTO** (Recovery Time Objective) vs **RPO** (Recovery Point Objective):
   - RTO = Berapa lama downtime ditoleransi
   - RPO = Berapa banyak data loss ditoleransi

9. **Backup 3-2-1 Rule**:
   - 3 copies
   - 2 different media
   - 1 offsite

10. **IDS vs IPS**:
    - IDS = Detective control (passive)
    - IPS = Preventive control (active inline)

11. **STP** essential untuk redundant network topology
    - Prevent broadcast storms
    - Enable redundant links without loops

---

## Diagram: High Availability Architecture

```
                      Internet
                         |
                   Load Balancer
                    /         \
            Firewall 1     Firewall 2 (HSRP)
                \             /
                 Core Switch (Redundant)
                /      |      \
          VLAN 10   VLAN 20   VLAN 30
           /  \      /  \      /  \
       Srv1 Srv2  Srv3 Srv4  Srv5 Srv6
       (Cluster) (Cluster) (Cluster)
           |         |         |
      RAID Storage (SAN - Redundant)

Backup:
- Daily incremental backup → Local NAS
- Weekly full backup → Offsite cloud
- Real-time replication → DR site (100km away)

Power:
- Dual power feeds from utility
- UPS (15 minutes runtime)
- Diesel generator (72 hours fuel)
```

---

## Referensi
- [1-30] Materi kuliah Keamanan Siber Bab 6
