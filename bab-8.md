# BAB 8: Menjadi Pakar Keamanan Siber (Becoming a Cybersecurity Specialist)

## Gambaran Umum
**Chapter 8 (Menjadi Pakar Keamanan Siber / *Becoming a Cybersecurity Specialist*)** secara garis besar membahas tentang:
- Pengkategorian infrastruktur teknologi informasi ke dalam **tujuh domain utama**
- Pemahaman mengenai **etika dan hukum siber**
- **Alat-alat** yang digunakan oleh para profesional
- **Panduan untuk memulai karier** di bidang *cybersecurity*

---

## 1. Tujuh Domain Infrastruktur IT (Cybersecurity Domains)

Bab ini membagi infrastruktur IT ke dalam tujuh domain utama beserta ancaman yang ada di dalamnya.

---

### Domain 1: User Domain

#### Definisi
Mencakup pengguna (karyawan, pelanggan, kontraktor) yang mengakses sistem informasi.

#### Mengapa Penting?
Pengguna sering kali menjadi **mata rantai terlemah** yang mengancam kerahasiaan dan integritas data.

#### Ancaman di User Domain

##### 1. Social Engineering
Manipulasi psikologis untuk mendapatkan informasi sensitif.

**Jenis:**
- **Phishing** - Email palsu seolah dari institusi terpercaya
- **Pretexting** - Menggunakan skenario palsu (misal: "saya dari IT support")
- **Baiting** - Menawarkan sesuatu gratis (USB infected, software bajakan)
- **Tailgating** - Ikut masuk saat orang lain buka pintu

**Contoh Kasus:**
```
Email: "Your account will be locked. Click here to verify."
→ Link ke fake website
→ User enter username/password
→ Attacker dapat credentials!
```

##### 2. Weak Passwords
Password lemah = pintu terbuka untuk attacker.

**Password Lemah:**
```
❌ password123
❌ admin
❌ 123456
❌ qwerty
❌ company2024
```

**Password Kuat:**
```
✅ T!r3x$aur_L0v3r#2024
✅ Blu3$ky@Summ3r!Rain
✅ C0ff33&D0nuts#M0rn1ng
```

**Password Best Practices:**
- Minimum 12-16 characters
- Mix: uppercase, lowercase, numbers, symbols
- No dictionary words
- No personal info (nama, tanggal lahir)
- Unique per account (no password reuse!)
- Use password manager (LastPass, 1Password, Bitwarden)

##### 3. Insider Threats
Ancaman dari dalam organisasi.

**Jenis Insider:**

**Malicious Insider:**
- Niat jahat (revenge, financial gain)
- Steal data, sabotase systems
- Contoh: Karyawan yang dipecat download customer database sebelum keluar

**Negligent Insider:**
- Tidak sengaja, tapi careless
- Contoh: Email sensitive data ke alamat salah, klik phishing link

**Compromised Insider:**
- Credentials dicuri attacker
- Contoh: Password phished, attacker gunakan legitimate credentials

**Detection:**
```
Red flags:
- Access data di luar job scope
- Download large volumes of data
- Access systems di unusual hours
- Multiple failed login attempts
- Disable security tools
```

##### 4. Lack of Security Awareness
User tidak tahu bahaya, tidak sadar risiko.

**Contoh:**
- Plug in USB yang ditemukan di parking lot (bisa berisi malware!)
- Share password dengan coworker
- Leave computer unlocked saat pergi
- Post sensitive info di social media
- Click semua attachment di email

**Solusi:**
```
✅ Regular security awareness training
✅ Simulated phishing tests
✅ Clear security policies
✅ Poster/reminder di office
✅ Reward program untuk security-conscious behavior
```

---

#### Mitigasi Ancaman User Domain

**1. Security Awareness Training**
```
Topics:
- Password security
- Phishing recognition
- Social engineering tactics
- Physical security (lock screen, badge)
- Data handling (encryption, classification)
- Incident reporting

Frequency: Quarterly minimum, monthly ideal
Format: Videos, interactive modules, workshops
Testing: Quizzes, simulated attacks
```

**2. Acceptable Use Policy (AUP)**
```
Policy should cover:
☐ Permitted uses of company resources
☐ Prohibited activities (personal business, illegal content)
☐ Password requirements
☐ Data handling procedures
☐ Social media guidelines
☐ BYOD rules
☐ Consequences of violations

Enforcement:
- Signed acknowledgment by all users
- Annual renewal
- Violations tracked and addressed
```

**3. Access Control**
```
Principle of Least Privilege:
- Users get minimum access needed untuk job
- Regular access reviews (quarterly)
- Immediate revocation saat employee leaves

Implementation:
- Role-Based Access Control (RBAC)
- Separate user and admin accounts
- Time-based access (temporary elevated privileges)
```

**4. Monitoring and Auditing**
```
Monitor:
- Login activities (successful & failed)
- File access (sensitive data)
- Email (DLP for sensitive content)
- Web browsing (block malicious sites)
- USB usage

Alerts:
- Multiple failed logins
- Access dari unusual locations
- Large data downloads
- Access to restricted resources
```

---

### Domain 2: Device Domain

#### Definisi
Semua endpoint devices yang terhubung ke network: workstations, laptops, mobile devices, servers.

#### Ancaman di Device Domain

##### 1. Unattended Workstations
Komputer yang ditinggalkan tanpa pengawasan dan tidak terkunci.

**Risiko:**
- Unauthorized access
- Data theft
- Malware installation
- Configuration tampering

**Mitigasi:**
```
✅ Automatic screen lock (5 minutes inactivity)
✅ Require password untuk unlock
✅ Security awareness (selalu lock saat tinggal)
✅ Physical cable locks untuk laptops
```

**Windows:**
```
Win + L → Lock immediately
Settings → Screen timeout → 5 minutes
```

**macOS:**
```
Cmd + Ctrl + Q → Lock screen
System Preferences → Security → Require password immediately
```

**Linux:**
```
Ctrl + Alt + L → Lock screen
xset s 300 → Screen blank after 5 minutes
```

##### 2. User Downloads
File yang didownload user bisa mengandung malware.

**Risky Downloads:**
- **Email attachments** - .exe, .zip, .doc dengan macro
- **Freeware/Shareware** - Software dari untrusted sources
- **Pirated software** - Cracked apps sering bundled dengan malware
- **Browser downloads** - Drive-by downloads

**Mitigasi:**
```
✅ Antivirus/antimalware dengan real-time scanning
✅ Web filtering (block malicious sites)
✅ Email gateway filtering
✅ User education (don't download from untrusted sources)
✅ Application whitelisting (only approved apps can run)
✅ Sandboxing (run suspicious files di isolated environment)
```

##### 3. Unpatched Software
Software yang belum diupdate memiliki known vulnerabilities.

**Mengapa Dangerous?**
```
Attacker workflow:
1. Vendor release patch untuk vulnerability CVE-XXXX
2. Security researchers publish exploit details
3. Attacker scan internet untuk unpatched systems
4. Attacker exploit vulnerability
5. Gain access!

Unpatched software = sitting duck!
```

**Mitigasi:**
```
✅ Patch Management Program:
   - Automated patch deployment
   - Testing di staging environment first
   - Prioritize critical security patches
   - Monthly patch schedule (Patch Tuesday untuk Microsoft)

✅ Vulnerability Scanning:
   - Regular scans untuk identify unpatched systems
   - Compliance reporting

✅ Asset Management:
   - Inventory all software
   - Track patch status
   - Identify EOL (End-of-Life) software
```

##### 4. Malware
Berbagai jenis malware dapat menginfeksi devices.

**Jenis Malware:** (Review dari Bab 3)
- Virus
- Worms
- Trojans
- Ransomware
- Spyware
- Adware
- Rootkits

**Mitigasi:**
```
✅ Antimalware suite:
   - Real-time protection
   - Scheduled scans
   - Automatic signature updates
   - Behavioral analysis (detect zero-day)

✅ Email security:
   - Attachment scanning
   - Link protection
   - Spam filtering

✅ Web protection:
   - Block malicious sites
   - Download scanning

✅ EDR (Endpoint Detection and Response):
   - Advanced threat detection
   - Automated response
   - Forensic analysis
```

---

#### Mitigasi Ancaman Device Domain

**1. Endpoint Security Suite**
```
Components:
- Antivirus/Antimalware
- Firewall (host-based)
- HIDS (Host Intrusion Detection System)
- Disk encryption
- DLP (Data Loss Prevention)

Popular Solutions:
- CrowdStrike Falcon
- Microsoft Defender ATP
- Symantec Endpoint Protection
- Carbon Black
- SentinelOne
```

**2. Mobile Device Management (MDM)**
```
For corporate mobile devices:
- Remote wipe
- Enforce encryption
- App management (whitelist/blacklist)
- Compliance monitoring
- GPS tracking

Popular MDM:
- Microsoft Intune
- VMware Workspace ONE
- Jamf (iOS/macOS)
```

**3. Device Hardening**
(Sudah dijelaskan detail di Bab 7)
```
- Remove unnecessary software
- Disable unnecessary services
- Strong authentication
- Full disk encryption
- Regular updates
```

---

### Domain 3: LAN Domain (Local Area Network)

#### Definisi
Jaringan internal organisasi yang menghubungkan devices dalam satu lokasi (office, building, campus).

#### Ancaman di LAN Domain

##### 1. Unauthorized Access to LAN
Attacker gain access ke internal network.

**Entry Points:**
- **Rogue Access Point** - Unauthorized Wi-Fi AP installed
- **Rogue Device** - Attacker plug in device ke network port
- **Compromised Credentials** - Stolen username/password
- **Physical intrusion** - Attacker masuk building

**Impact:**
```
Once inside LAN:
→ Can sniff traffic (credentials, sensitive data)
→ Can perform man-in-the-middle attacks
→ Can pivot to other systems (lateral movement)
→ Can install backdoors
```

**Mitigasi:**
```
✅ 802.1X Network Access Control (NAC):
   - Authenticate devices before granting network access
   - RADIUS server verify credentials
   - Quarantine non-compliant devices

✅ Physical Security:
   - Lock network closets
   - Disable unused network ports
   - Monitor for rogue devices

✅ Network Segmentation:
   - VLANs untuk isolate departments
   - Inter-VLAN routing via firewall
   - Guest network isolated dari corporate

✅ Wireless Security:
   - WPA3 encryption
   - Hidden SSID (minimal benefit, tapi helps)
   - MAC filtering (also minimal, tapi layer tambahan)
   - Wireless IDS/IPS
```

##### 2. Network Operating System Vulnerabilities
Kerentanan dalam OS yang menjalankan network devices (routers, switches, firewalls).

**Common Vulnerabilities:**
- **Default credentials** - admin/admin tidak diubah
- **Unpatched firmware** - Known CVEs tidak dipatch
- **Weak encryption** - Old protocols (Telnet, SNMPv1/v2)
- **Misconfiguration** - Overly permissive rules

**Mitigasi:**
```
✅ Change default credentials immediately
✅ Regular firmware updates
✅ Disable Telnet, use SSH only
✅ Use SNMPv3 (encrypted), disable v1/v2
✅ Configuration audits (quarterly)
✅ Backup configurations
✅ Principle of least privilege untuk admin access
```

##### 3. Network Port Scanning (Probing)
Attacker scan network untuk identify open ports and services.

**Tools Used:**
- **Nmap** - Most popular port scanner
- **Masscan** - Very fast scanner
- **Angry IP Scanner** - Simple GUI scanner

**What Attacker Looks For:**
```
Open Ports:
- 22 (SSH) → Try brute force
- 3389 (RDP) → Try exploit
- 445 (SMB) → Try EternalBlue exploit
- 1433 (SQL Server) → Try SQL injection

Services:
- Apache/Nginx version → Look for known CVEs
- FTP server → Try anonymous login
- Database → Try default credentials
```

**Detection:**
```
IDS/IPS Signatures:
- Detect port scan patterns
- Alert on rapid connection attempts

Honeypots:
- Decoy systems to attract attackers
- Monitor attacker techniques

Firewall Logs:
- Analyze connection attempts
- Identify scanning IPs
```

**Mitigasi:**
```
✅ Close unnecessary ports (firewall)
✅ Disable unnecessary services
✅ Change default ports (security by obscurity)
✅ Rate limiting (slow down scans)
✅ IDS/IPS untuk detect and block scanners
✅ Fail2ban (auto-block IPs after multiple failures)
```

---

#### Mitigasi Ancaman LAN Domain

**1. Network Segmentation**
```
Segmentation Strategy:
┌─────────────────────────────────────────┐
│ Internet                                 │
└─────────────┬───────────────────────────┘
              │
       ┌──────▼──────┐
       │  Firewall   │
       └──────┬──────┘
              │
       ┌──────▼──────┐
       │ Core Switch │
       └─┬──┬──┬──┬──┘
         │  │  │  │
    ┌────▼──▼──▼──▼─────┐
    │ VLANs:             │
    │ 10: Corporate      │
    │ 20: Servers        │
    │ 30: Guest          │
    │ 40: IoT            │
    │ 50: Management     │
    └────────────────────┘

Inter-VLAN traffic → Goes through firewall (inspection & filtering)
```

**2. Intrusion Detection/Prevention**
```
NIDS (Network IDS):
- Promiscuous mode (monitor all traffic)
- Signature-based detection
- Anomaly-based detection
- Alert to SOC

NIPS (Network IPS):
- Inline deployment
- Block malicious traffic
- Automatic response
- Log to SIEM

Placement:
- Perimeter (between internet and firewall)
- Internal (between VLANs)
- DMZ (protect public-facing servers)
```

**3. Network Access Control (NAC)**
```
802.1X Components:
- Supplicant (client device)
- Authenticator (switch/AP)
- Authentication Server (RADIUS)

Workflow:
1. Device connects to network
2. Switch request authentication
3. Device provide credentials (certificate/username+password)
4. RADIUS verify credentials
5. RADIUS send accept/reject to switch
6. Switch grant/deny access

Benefits:
✅ Only authenticated devices on network
✅ Role-based VLAN assignment
✅ Quarantine non-compliant devices (no antivirus, no patch)
```

---

### Domain 4: Private Cloud Domain / WAN

#### Definisi
Wide Area Network (WAN) yang menghubungkan multiple locations (branch offices, data centers, remote sites).

Modern implementation often menggunakan **Private Cloud** (dedicated cloud resources untuk single organization).

#### Ancaman di Private Cloud/WAN Domain

##### 1. Router Vulnerabilities
Routers adalah gateway antara networks - critical devices!

**Common Vulnerabilities:**
- **Default credentials** - admin/admin
- **Unpatched firmware** - CVEs tidak dipatch
- **Weak encryption** - Old VPN protocols
- **Misconfiguration** - Overly permissive ACLs

**Mitigasi:**
```
✅ Change default credentials
✅ Regular firmware updates
✅ Disable unnecessary services (HTTP, Telnet)
✅ Use strong VPN encryption (IKEv2/IPsec, WireGuard)
✅ ACL hardening (deny by default)
✅ Logging enabled, sent to SIEM
✅ SNMP secured (v3 only)
```

##### 2. Firewall Vulnerabilities
Firewalls protect network perimeter - compromise = game over!

**Common Issues:**
- **Outdated firmware**
- **Overly permissive rules** - "Allow all" rules
- **Lack of logging**
- **No change management** - Rules added tanpa documentation

**Mitigasi:**
```
✅ Regular firmware updates
✅ Rule review (quarterly) - Remove unnecessary rules
✅ Principle of least privilege (deny by default)
✅ Change management process (document all changes)
✅ Centralized logging to SIEM
✅ High availability (dual firewalls - HSRP/VRRP)
```

##### 3. Remote User Risks
Remote workers accessing network via VPN.

**Risks:**
- **Compromised home network** - Attacker pivot from home to corporate
- **Unmanaged devices** - Personal devices tanpa corporate security
- **Weak VPN credentials** - Easy-to-guess passwords
- **Public Wi-Fi** - Man-in-the-middle attacks
- **Lost/stolen laptops** - Unencrypted data

**Mitigasi:**
```
✅ VPN dengan strong authentication:
   - MFA mandatory
   - Certificate-based authentication

✅ Endpoint security untuk remote devices:
   - Antivirus/EDR mandatory
   - Full disk encryption
   - Patch compliance check before VPN access

✅ Network segmentation:
   - Remote users di separate VLAN
   - Limited access (principle of least privilege)

✅ Split-tunneling policy:
   - Only corporate traffic via VPN
   - Personal traffic direct to internet (reduce VPN load)

✅ User training:
   - Avoid public Wi-Fi
   - Use company-issued devices only
   - Lock screen when away
```

##### 4. Data Exfiltration
Sensitive data transmitted via WAN/VPN dapat dicuri.

**Methods:**
- **Sniffing** - Intercept unencrypted traffic
- **MitM** - Intercept VPN connections
- **Insider** - Authorized user download large volumes
- **Malware** - Exfiltrate data via C&C channels

**Mitigati:**
```
✅ Encryption in transit:
   - VPN untuk all WAN traffic
   - TLS untuk all web traffic

✅ DLP (Data Loss Prevention):
   - Monitor outbound traffic
   - Block sensitive data transfers
   - Alert on large uploads/downloads

✅ Monitoring:
   - SIEM correlate logs
   - Baseline normal traffic patterns
   - Alert on anomalies
```

---

#### Private Cloud vs Public Cloud

**Private Cloud:**
- Dedicated resources untuk single organization
- Hosted on-premises atau di dedicated data center
- Full control over infrastructure
- Higher cost
- Better compliance (regulated industries)

**Public Cloud:**
- Shared resources (multi-tenant)
- Hosted by cloud provider (AWS, Azure, GCP)
- Limited control (provider-managed)
- Lower cost (economies of scale)
- Faster provisioning

**Hybrid Cloud:**
- Mix of private and public
- Sensitive data di private
- Non-sensitive workloads di public
- Flexible and cost-effective

---

### Domain 5: Public Cloud Domain

#### Definisi
Public cloud services (AWS, Azure, GCP, etc.) yang digunakan organisasi untuk host applications and data.

#### Ancaman di Public Cloud Domain

##### 1. Data Breaches
Unauthorized access to data stored di cloud.

**Causes:**
- **Misconfigured S3 buckets** - Publicly accessible (default should be private!)
- **Weak access controls** - Overly permissive IAM policies
- **Stolen credentials** - API keys, access tokens exposed
- **Insider threats** - Malicious cloud admins
- **Vulnerabilities** - Unpatched cloud services

**Famous Examples:**
```
Capital One Breach (2019):
- Misconfigured AWS WAF
- 100 million customer records exposed

Uber Breach (2016):
- AWS credentials committed to GitHub
- 57 million users affected
```

**Mitigasi:**
```
✅ Principle of Least Privilege:
   - IAM roles dengan minimal permissions
   - Regular access reviews

✅ Encryption:
   - Data at rest (AES-256)
   - Data in transit (TLS 1.3)

✅ Access Controls:
   - MFA untuk all accounts
   - IP whitelisting
   - Conditional access policies

✅ Monitoring:
   - Cloud Security Posture Management (CSPM)
   - CloudTrail (AWS), Azure Monitor, GCP Logging
   - SIEM integration

✅ Configuration Management:
   - Infrastructure as Code (Terraform, CloudFormation)
   - Automated compliance checks
   - Regular audits
```

##### 2. Intellectual Property Theft
Valuable IP (source code, designs, patents) stolen from cloud.

**Attack Vectors:**
- **Compromised developer accounts** - Access to code repositories
- **Insider threats** - Employees download IP before leaving
- **Supply chain** - Third-party integrations compromised

**Mitigati:**
```
✅ Access Controls:
   - Role-based access (developers, QA, ops)
   - Just-in-time access (temporary elevated permissions)

✅ DLP:
   - Monitor file uploads/downloads
   - Block sensitive file transfers
   - Watermark documents

✅ Encryption:
   - Encrypt repos (GitHub, GitLab)
   - Encrypt storage (S3, Blob Storage)

✅ Monitoring:
   - Audit logs for code access
   - Alert on mass downloads
   - Track IP movement
```

##### 3. Account Hijacking
Attacker takeover cloud accounts.

**Methods:**
- **Phishing** - Steal credentials
- **Credential stuffing** - Reused passwords from other breaches
- **Session hijacking** - Steal session tokens
- **API key exposure** - Keys committed to GitHub

**Impact:**
```
Hijacked account can:
→ Spin up expensive resources (cryptomining)
→ Access sensitive data
→ Modify configurations (install backdoors)
→ Delete resources (sabotage)
→ Pivot to other accounts
```

**Mitigasi:**
```
✅ Strong Authentication:
   - MFA mandatory (no exceptions!)
   - Phishing-resistant MFA (FIDO2/WebAuthn)
   - Passwordless authentication

✅ Session Management:
   - Short session timeouts
   - IP-based restrictions
   - Device trust (managed devices only)

✅ API Security:
   - Rotate API keys regularly
   - Scan repos for exposed keys (git-secrets, TruffleHog)
   - Use short-lived tokens (IAM roles, not long-term keys)

✅ Monitoring:
   - Alert on logins from new locations
   - Alert on unusual API calls
   - Impossible travel detection (login NYC then Tokyo 1 hour later)
```

##### 4. Insecure APIs
Cloud services exposed via APIs - vulnerabilities = major risk!

**Common API Vulnerabilities:**
- **Broken authentication** - Weak/no auth
- **Excessive data exposure** - Return too much data
- **Lack of rate limiting** - Enable brute force
- **Injection** - SQL, NoSQL, command injection
- **Misconfiguration** - Overly permissive CORS

**Mitigasi:**
```
✅ API Gateway:
   - Centralized authentication
   - Rate limiting
   - Input validation
   - Logging

✅ OAuth/OpenID Connect:
   - Token-based authentication
   - Scoped permissions

✅ API Security Testing:
   - OWASP API Security Top 10
   - Penetration testing
   - Automated scanning (Burp Suite, Postman)

✅ Documentation:
   - Clear API contracts
   - Security requirements
   - Example requests/responses
```

##### 5. Shared Responsibility Model Confusion
Misunderstanding siapa yang responsible untuk apa.

**Cloud Provider Responsible For:**
- Physical security (data centers)
- Network infrastructure
- Hypervisor
- Hardware maintenance

**Customer Responsible For:**
- Data encryption
- Access management (IAM)
- Application security
- OS patching (IaaS)
- Configuration

**Confusion = Security Gaps!**

**Mitigasi:**
```
✅ Understand shared responsibility model:
   - SaaS: Provider handles most
   - PaaS: Shared responsibility
   - IaaS: Customer handles most

✅ Clear ownership:
   - Document responsibilities
   - Security policies
   - Compliance matrix

✅ Regular audits:
   - Verify configurations
   - Penetration testing
   - Compliance assessments
```

---

#### Cloud Security Best Practices

**CASB (Cloud Access Security Broker):**
```
Functions:
- Visibility (shadow IT discovery)
- Data security (DLP, encryption)
- Threat protection (malware, anomaly detection)
- Compliance (audit logs, reports)

Popular CASB:
- Microsoft Defender for Cloud Apps
- Netskope
- Symantec CloudSOC
- Zscaler
```

**Cloud Security Posture Management (CSPM):**
```
Functions:
- Continuous compliance monitoring
- Misconfiguration detection
- Remediation recommendations
- Policy enforcement

Tools:
- Prisma Cloud (Palo Alto)
- AWS Security Hub
- Azure Security Center
- Google Cloud Security Command Center
```

---

### Domain 6: Physical Facilities Domain

#### Definisi
Physical infrastructure: buildings, data centers, offices, dan segala hal physical yang support IT operations.

#### Ancaman di Physical Facilities Domain

##### 1. Natural Disasters
Bencana alam yang merusak physical infrastructure.

**Types:**
- **Earthquakes** - Building collapse, equipment damage
- **Floods** - Water damage to servers, electrical systems
- **Hurricanes/Typhoons** - Wind damage, power outages
- **Fires** - Destroyed equipment, data loss
- **Tornadoes** - Severe damage to facilities

**Mitigasi:**
```
✅ Site Selection:
   - Avoid flood zones
   - Avoid earthquake fault lines
   - Avoid hurricane-prone areas (or build accordingly)

✅ Building Design:
   - Earthquake-resistant structures
   - Raised floors (flood protection)
   - Fire suppression systems (gas-based untuk data centers)
   - Reinforced walls/roof

✅ Geographic Redundancy:
   - Backup data center di different region
   - Minimum 100km apart (avoid same disaster affecting both)

✅ Disaster Recovery Plan:
   - Regular backups (offsite)
   - Hot/warm/cold site
   - Tested DR procedures
```

##### 2. Power Outages
Loss of electrical power.

**Causes:**
- Utility failures
- Natural disasters
- Equipment failures
- Human error (construction dig up power line!)
- Cyber attacks (Stuxnet-style)

**Impact:**
```
Immediate:
→ Servers down
→ Network equipment offline
→ Data corruption (improper shutdown)

Prolonged:
→ Revenue loss
→ SLA violations
→ Reputation damage
```

**Mitigasi:**
(Sudah dijelaskan di Bab 6 & 7)
```
✅ UPS (Uninterruptible Power Supply):
   - Battery backup (5-30 minutes)
   - Time untuk graceful shutdown atau generator start

✅ Generator:
   - Diesel/gas generator
   - Automatic start (10-30 seconds)
   - Fuel for 48-72 hours
   - Regular testing

✅ Redundant Power Feeds:
   - Multiple utility connections
   - Different substations
   - Dual PDUs

✅ Dual Power Supply Servers:
   - PSU 1 → PDU A → UPS A → Feed 1
   - PSU 2 → PDU B → UPS B → Feed 2
```

##### 3. Open Lobbies / Unsecured Entrances
Physical access controls inadequate.

**Risks:**
- Unauthorized persons enter building
- Tailgating (follow employee through door)
- Social engineering (pretend to be visitor/contractor)
- Physical theft (laptops, documents)
- Install rogue devices (keyloggers, network taps)

**Mitigasi:**
```
✅ Reception/Security Desk:
   - All visitors check in
   - ID verification
   - Visitor badges (clearly marked)
   - Escort policy (visitor must be accompanied)

✅ Access Control:
   - Badge readers at all entrances
   - Turnstiles/gates
   - Mantraps untuk high-security areas

✅ Surveillance:
   - CCTV cameras
   - Coverage of all entrances
   - 24/7 recording
   - Security monitoring

✅ Policies:
   - Clean desk policy (lock up documents)
   - Visible badge requirement
   - Challenge strangers ("Can I help you?")
```

##### 4. Unmonitored Facilities
Facilities tanpa security presence.

**Risks:**
- After-hours intrusions
- Insider threats (work late, steal data)
- Equipment tampering
- Physical sabotage

**Mitigasi:**
```
✅ 24/7 Security:
   - Guards (rotating shifts)
   - Remote monitoring (SOC/NOC)

✅ Alarm Systems:
   - Motion detectors
   - Door/window sensors
   - Glass break detectors
   - Integration dengan security company (police dispatch)

✅ Access Logging:
   - Badge swipes logged
   - Audit trail (who entered when)
   - Alerts pada unusual access (3 AM weekend)

✅ CCTV:
   - 24/7 recording
   - Motion-triggered alerts
   - Integration dengan alarm system
```

---

### Domain 7: Application Domain

#### Definisi
Software applications yang digunakan organisasi: web apps, mobile apps, desktop software, databases.

#### Ancaman di Application Domain

##### 1. Data Loss
Kehilangan data penting.

**Causes:**
- **Accidental deletion** - User hapus file penting
- **Hardware failure** - Disk crash, server failure
- **Ransomware** - Data encrypted, backups juga
- **Insider** - Malicious deletion
- **Natural disaster** - Fire, flood destroy servers

**Impact:**
```
- Lost productivity
- Lost revenue
- Compliance violations (if regulated data)
- Reputation damage
- Potential lawsuits
```

**Mitigati:**
```
✅ Backup Strategy (3-2-1 Rule):
   - 3 copies of data
   - 2 different media
   - 1 offsite

✅ Backup Frequency:
   - Critical data: Real-time replication
   - Important data: Daily
   - Archives: Weekly/monthly

✅ Backup Testing:
   - Regular restore tests (quarterly)
   - Verify backup integrity
   - Test DR procedures

✅ Versioning:
   - Keep multiple versions (recover from older backup)
   - Protect against ransomware (can't encrypt all versions)

✅ Immutable Backups:
   - Cannot be modified/deleted (even by admin)
   - Protection against ransomware
```

##### 2. Server Downtime
Server offline = applications unavailable.

**Causes:**
- Hardware failures
- Software bugs
- DDoS attacks
- Maintenance (patching, upgrades)
- Human error (misconfiguration)

**Impact:**
```
E-commerce site down 1 hour:
- Lost sales
- Customer frustration
- Abandoned carts
- Reputation damage

Example:
Amazon: $10,000+/minute lost revenue during downtime!
```

**Mitigasi:**
```
✅ High Availability Architecture:
   - Load balancers (distribute traffic)
   - Clustered servers (failover)
   - Database replication (master-slave, master-master)

✅ Redundancy:
   - N+1 servers (extra capacity)
   - Geographic redundancy (multi-region)

✅ Monitoring:
   - Uptime monitoring (Pingdom, UptimeRobot)
   - Performance monitoring (New Relic, Datadog)
   - Alerting (SMS, email, PagerDuty)

✅ Maintenance Windows:
   - Schedule during low-traffic periods
   - Notify users in advance
   - Rolling updates (zero-downtime deployments)

✅ Incident Response:
   - Runbooks (step-by-step procedures)
   - On-call rotation
   - Post-mortem analysis
```

##### 3. Software Development Weaknesses
Vulnerabilities dalam application code.

**Common Vulnerabilities (OWASP Top 10):**
1. **Injection** (SQL, NoSQL, OS command, LDAP)
2. **Broken Authentication** (weak passwords, session management)
3. **Sensitive Data Exposure** (unencrypted data)
4. **XML External Entities (XXE)**
5. **Broken Access Control** (unauthorized access)
6. **Security Misconfiguration** (default settings, errors)
7. **Cross-Site Scripting (XSS)**
8. **Insecure Deserialization**
9. **Using Components with Known Vulnerabilities** (outdated libraries)
10. **Insufficient Logging & Monitoring**

**Mitigasi:**
```
✅ Secure Development Lifecycle (SDL):
   - Security requirements (design phase)
   - Threat modeling (identify risks)
   - Secure coding standards (OWASP guidelines)
   - Code reviews (peer review)
   - Static Analysis (SAST tools: SonarQube, Checkmarx)
   - Dynamic Analysis (DAST tools: OWASP ZAP, Burp Suite)
   - Penetration testing (before production)

✅ Dependency Management:
   - Track third-party libraries
   - Vulnerability scanning (Snyk, Dependabot)
   - Regular updates

✅ Input Validation:
   - Whitelist approach (allow known good)
   - Sanitize all user input
   - Parameterized queries (prevent SQL injection)

✅ Authentication & Authorization:
   - Strong password policy
   - MFA
   - OAuth/OpenID Connect
   - Principle of least privilege

✅ Logging & Monitoring:
   - Log security events
   - SIEM integration
   - Real-time alerts
```

---

#### Application Security Tools

**SAST (Static Application Security Testing):**
```
Analyze source code tanpa executing.

Tools:
- SonarQube
- Checkmarx
- Fortify
- Veracode

Pros:
✅ Early detection (development phase)
✅ Find logic flaws
✅ Complete code coverage

Cons:
❌ False positives
❌ Cannot detect runtime issues
```

**DAST (Dynamic Application Security Testing):**
```
Test running application (black-box testing).

Tools:
- OWASP ZAP
- Burp Suite
- Acunetix
- AppScan

Pros:
✅ Detect runtime issues
✅ Find configuration problems
✅ Low false positives

Cons:
❌ Late detection (after development)
❌ Incomplete coverage
```

**IAST (Interactive Application Security Testing):**
```
Combine SAST and DAST (hybrid approach).

Tools:
- Contrast Security
- Seeker

Pros:
✅ Real-time feedback
✅ Low false positives
✅ Detailed context

Cons:
❌ Performance overhead
❌ Requires instrumentation
```

**WAF (Web Application Firewall):**
```
Filter HTTP/HTTPS traffic to web app.

Functions:
- Block SQL injection
- Block XSS
- Rate limiting (prevent DDoS)
- Bot detection

Popular WAF:
- Cloudflare WAF
- AWS WAF
- Azure WAF
- F5 BIG-IP ASM
- Imperva

Deployment:
- Cloud-based (Cloudflare)
- On-premises (F5, Imperva)
- Hybrid
```

---

## 2. Etika dan Hukum Siber (Ethics & Cyber Laws)

### Ethics (Etika)

#### Mengapa Etika Penting?

Spesialis keamanan siber dipercaya untuk menangani data yang sangat sensitif:
- **Personal information** - SSN, credit cards, medical records
- **Financial data** - Bank accounts, transactions
- **Intellectual property** - Source code, trade secrets
- **Strategic plans** - Business strategies, M&A plans

**Dengan great power, comes great responsibility!**

#### Etika ≠ Hukum

```
Legal ≠ Ethical
Illegal ≠ Unethical

Examples:
- Legal tapi unethical: Sell user data to third parties (jika ToS allow)
- Illegal tapi ethical: Whistleblowing (expose corporate wrongdoing)
```

**Ethics = "suara kecil" yang memandu keputusan:**
- "Should I do this, even though I can?"
- "Is this the right thing to do?"
- "Would I be comfortable if this was made public?"

---

#### Computer Ethics Institute (CEI)

**Ten Commandments of Computer Ethics:**

1. **Thou shalt not use a computer to harm other people.**
   - No cyber attacks, harassment, stalking

2. **Thou shalt not interfere with other people's computer work.**
   - No DDoS, sabotage, malware

3. **Thou shalt not snoop around in other people's computer files.**
   - No unauthorized access, even if you can

4. **Thou shalt not use a computer to steal.**
   - No piracy, IP theft, fraud

5. **Thou shalt not use a computer to bear false witness.**
   - No fake news, impersonation, defamation

6. **Thou shalt not copy or use proprietary software for which you have not paid.**
   - No pirated software

7. **Thou shalt not use other people's computer resources without authorization or proper compensation.**
   - No unauthorized use of computing power (cryptomining on company servers)

8. **Thou shalt not appropriate other people's intellectual output.**
   - No plagiarism, IP theft

9. **Thou shalt think about the social consequences of the program you are writing or the system you are designing.**
   - Consider impact (privacy, security, society)

10. **Thou shalt always use a computer in ways that ensure consideration and respect for your fellow humans.**
    - Be respectful, professional

---

#### Ethical Dilemmas dalam Cybersecurity

**Scenario 1: Vulnerability Discovery**
```
You discover zero-day vulnerability di company software.

Options:
A) Report to company (responsible disclosure)
B) Sell to highest bidder (black market)
C) Publish publicly (full disclosure)
D) Keep quiet (do nothing)

Ethical choice: A (responsible disclosure)
- Give company time to patch
- Negotiate disclosure timeline
- Protect users
```

**Scenario 2: Penetration Testing**
```
During pen test, you discover CEO having affair (accessed his email).

Options:
A) Report to management
B) Blackmail CEO
C) Keep confidential, report only security findings
D) Tell colleagues (gossip)

Ethical choice: C
- Confidentiality is paramount
- Only report security issues
- Avoid personal/private matters
```

**Scenario 3: Data Access**
```
You have admin access to HR database (salaries, performance reviews).

Options:
A) Look up your own salary vs colleagues (curiosity)
B) Look up performance reviews (who's getting fired?)
C) Only access when necessary for job duties
D) Share info with friends

Ethical choice: C
- Principle of least privilege
- Access only when needed
- Respect privacy
```

---

### Cybercrime (Kejahatan Siber)

#### Definisi
Kejahatan yang melibatkan komputer.

#### Tiga Kategori Cybercrime

##### 1. Computer-Assisted Crime
Komputer sebagai **alat bantu** kejahatan.

**Examples:**
- **Fraud** - Online scams, phishing untuk steal money
- **Identity theft** - Steal personal info untuk impersonate
- **Cyberstalking** - Harass victims online
- **Child exploitation** - Distribute illegal content

**Characteristics:**
- Kejahatan traditional, tapi menggunakan komputer
- Komputer mempermudah/memperluas scope

##### 2. Computer-Targeted Crime
Komputer sebagai **target** kejahatan.

**Examples:**
- **Hacking** - Unauthorized access to systems
- **DDoS** - Overwhelm servers
- **Malware** - Viruses, worms, ransomware
- **Data breaches** - Steal databases

**Characteristics:**
- Serangan langsung ke computer systems
- Tujuan: disrupt, damage, steal

##### 3. Computer-Incidental Crime
Komputer hanya **terlibat insidental** (tempat penyimpanan data).

**Examples:**
- **Drug trafficking** - Records di komputer
- **Money laundering** - Transaction logs
- **Terrorism** - Communication records

**Characteristics:**
- Kejahatan terjadi di dunia nyata
- Komputer hanya contains evidence
- Digital forensics penting untuk prosecution

---

### Cyber Laws (Hukum Siber)

#### Mengapa Cyber Laws Penting?

**Proteksi:**
- Consumer privacy
- Intellectual property
- National security
- Critical infrastructure

**Compliance:**
- Regulatory requirements
- Industry standards
- Contractual obligations

**Consequences:**
- Fines (millions of dollars)
- Lawsuits
- Jail time
- Reputation damage
- Business closure

---

#### Kerangka Hukum untuk Kerahasiaan (Confidentiality)

##### GLBA (Gramm-Leach-Bliley Act)
**Industri:** Financial services (banks, insurance, brokers)

**Requirements:**
- Protect customer financial information
- Privacy notices to customers
- Opt-out of data sharing

**Penalties:**
- Civil: Up to $100,000 per violation
- Criminal: Up to $250,000 and 5 years imprisonment

##### FISMA (Federal Information Security Management Act)
**Industri:** US Federal agencies and contractors

**Requirements:**
- Information security program
- Annual security assessments
- Incident response procedures
- Continuous monitoring

**Penalties:**
- Contract termination
- Debarment (banned dari future contracts)

##### FERPA (Family Educational Rights and Privacy Act)
**Industri:** Educational institutions

**Requirements:**
- Protect student education records
- Parental access to records
- Consent for disclosure

**Penalties:**
- Loss of federal funding

---

#### Kerangka Hukum untuk Integritas (Integrity)

##### SOX (Sarbanes-Oxley Act)
**Industri:** Publicly traded companies

**Requirements:**
- Accurate financial reporting
- Internal controls
- Audit trails
- IT controls (prevent data tampering)

**Penalties:**
- Civil: Up to $5 million
- Criminal: Up to 20 years imprisonment

##### FISMA
(Sudah dijelaskan di atas - also covers integrity)

##### FERPA
(Sudah dijelaskan di atas - also covers integrity)

---

#### Kerangka Hukum untuk Ketersediaan (Availability)

##### FISMA
(Sudah dijelaskan di atas - also covers availability)

##### GLBA
(Sudah dijelaskan di atas - also covers availability)

##### SOX
(Sudah dijelaskan di atas - also covers availability via business continuity)

##### CIPA (Children's Internet Protection Act)
**Industri:** Schools and libraries (yang menerima federal funding)

**Requirements:**
- Internet safety policy
- Technology protection measures (filters)
- Monitoring online activities
- Block harmful content

**Penalties:**
- Loss of E-rate discounts (internet/telecom funding)

---

#### Hukum Privasi Modern

##### GDPR (General Data Protection Regulation)
**Jurisdiksi:** European Union

**Applies to:**
- Organizations di EU
- Organizations yang process data of EU residents

**Key Requirements:**
- **Lawful basis** untuk data processing
- **Consent** (explicit, informed)
- **Right to access** (users can request their data)
- **Right to erasure** ("right to be forgotten")
- **Data portability** (export data)
- **Breach notification** (72 hours)
- **DPO** (Data Protection Officer) untuk large organizations

**Penalties:**
- Up to €20 million OR 4% of global annual revenue (whichever is higher!)

**Famous Cases:**
```
Google (2019): €50 million fine - Lack of transparency, invalid consent
British Airways (2020): £20 million fine - Data breach (poor security)
```

##### CCPA (California Consumer Privacy Act)
**Jurisdiksi:** California, USA

**Applies to:**
- Businesses operating in California dengan:
  - Annual revenue > $25 million, OR
  - Process data of 50,000+ consumers, OR
  - 50%+ revenue from selling consumer data

**Key Rights:**
- **Right to know** - What data is collected
- **Right to delete** - Request deletion
- **Right to opt-out** - Opt-out of data sale
- **Right to non-discrimination** - No penalty for exercising rights

**Penalties:**
- $2,500 per violation
- $7,500 per intentional violation
- Private right of action (consumers can sue)

---

#### Compliance Best Practices

```
✅ Understand applicable regulations:
   - Industry-specific (GLBA, FERPA, HIPAA)
   - Geographic (GDPR, CCPA)
   - General (FISMA, SOX)

✅ Implement controls:
   - Technical (encryption, access control)
   - Administrative (policies, training)
   - Physical (locks, cameras)

✅ Documentation:
   - Policies and procedures
   - Risk assessments
   - Audit logs
   - Incident reports

✅ Regular audits:
   - Internal audits (quarterly)
   - External audits (annual)
   - Penetration testing

✅ Training:
   - Employee awareness
   - Role-specific training (admins, developers)
   - Compliance training

✅ Incident response:
   - Breach notification procedures
   - Legal counsel consultation
   - Public relations strategy
```

---

## 3. Cybersecurity Tools

### Information Security Resources

#### National Vulnerability Database (NVD)
**URL:** https://nvd.nist.gov/

**Purpose:**
Gudang data milik pemerintah AS yang menyediakan manajemen kerentanan berbasis standar menggunakan protokol keamanan otomatis.

**Features:**
- **CVE (Common Vulnerabilities and Exposures)** database
- **CVSS (Common Vulnerability Scoring System)** scores
- **CPE (Common Platform Enumeration)** dictionary
- **CWE (Common Weakness Enumeration)** mapping

**Use Cases:**
```
Security Teams:
- Check if systems affected by new CVE
- Prioritize patching based on CVSS score
- Track vulnerability trends

Vendors:
- Publish vulnerabilities
- Coordinate disclosure

Researchers:
- Study vulnerability patterns
- Develop exploits (for research/testing)
```

**Example CVE:**
```
CVE-2021-44228 (Log4Shell)
CVSS Score: 10.0 (CRITICAL)
Description: Apache Log4j2 remote code execution vulnerability
Impact: Millions of systems affected
```

---

#### CERT (Computer Emergency Response Team)
**URL:** https://www.cert.org/

**Organization:**
Lembaga dari *Software Engineering Institute* di Universitas Carnegie Mellon yang membantu pemerintah dan industri membangun perangkat lunak yang aman dan terpercaya.

**Services:**
- **Vulnerability analysis** - Research dan disclosure
- **Incident handling** - Coordinate responses to major incidents
- **Training** - Security courses dan certification
- **Best practices** - Secure coding, system administration

**Notable Work:**
- CERT Coordination Center (CERT/CC)
- US-CERT (now CISA)
- Secure coding standards
- Incident response frameworks

---

#### Internet Storm Center
**URL:** https://isc.sans.org/

**Purpose:**
Layanan gratis yang menganalisis dan memberikan peringatan terkait ancaman internet dengan mengumpulkan jutaan entri *log* setiap hari untuk melawan *cybercriminals*.

**Features:**
- **DShield** - Distributed firewall log correlation
- **Threat Level Indicator** - Current threat level (Low/Guarded/Elevated/High/Severe)
- **Port reports** - Most attacked ports
- **Top attackers** - IPs dengan highest attack activity
- **Daily podcasts** - Security news dan analysis

**Use Cases:**
```
Security Teams:
- Monitor threat landscape
- Block known malicious IPs
- Adjust firewall rules based on threat level

Home Users:
- Stay informed about threats
- Adjust security posture
```

---

#### Advanced Cyber Security Center (ACSC)
**URL:** https://www.acscenter.org/

**Purpose:**
Organisasi nirlaba yang menyatukan industri, akademisi, dan pemerintah untuk mengatasi dan meriset ancaman siber tingkat lanjut.

**Focus Areas:**
- **Critical infrastructure** protection
- **Advanced persistent threats** (APT) research
- **Information sharing** - Threat intelligence
- **Workforce development** - Training, education

**Membership:**
- Corporations (energy, finance, healthcare)
- Government agencies
- Academic institutions
- Technology vendors

---

### Security Testing Tools

#### Vulnerability Scanner

**Definisi:**
Perangkat lunak atau alat yang mengotomatiskan audit keamanan dengan memindai jaringan untuk mencari kelemahan dan risiko keamanan.

**How It Works:**
```
1. Discovery - Identify hosts, services, open ports
2. Enumeration - OS detection, version detection
3. Vulnerability identification - Match against CVE database
4. Reporting - Generate vulnerability report dengan severity ratings
```

**Popular Vulnerability Scanners:**

##### Nessus
- **Vendor:** Tenable
- **Type:** Commercial (free home version available)
- **Strengths:** Large plugin library, easy to use
- **Use case:** Enterprise vulnerability management

##### OpenVAS
- **Vendor:** Open-source
- **Type:** Free
- **Strengths:** Actively maintained, comprehensive
- **Use case:** Budget-conscious organizations

##### Qualys
- **Vendor:** Qualys
- **Type:** Cloud-based SaaS
- **Strengths:** Scalable, continuous monitoring
- **Use case:** Large enterprises, compliance

##### Rapid7 Nexpose/InsightVM
- **Vendor:** Rapid7
- **Type:** Commercial
- **Strengths:** Integration dengan Metasploit, risk-based prioritization
- **Use case:** Pen testers, security teams

**Scan Types:**
```
Network Scan:
- External (from internet perspective)
- Internal (from within network)

Credentialed Scan:
- Authenticated (more thorough)
- Identify missing patches, misconfigurations

Web Application Scan:
- OWASP Top 10
- SQL injection, XSS, etc.
```

---

#### Penetration Testing (Pen Testing)

**Definisi:**
Metode pengujian keamanan dengan cara meretas sistem komputer, jaringan, atau situs web organisasi menggunakan teknik-teknik berbahaya yang dilakukan **dengan izin** organisasi terkait.

**Purpose:**
Membuktikan apakah seorang penyerang bisa mendapat akses secara paksa.

**Pen Testing vs Vulnerability Scanning:**

| Aspect | Vulnerability Scanning | Penetration Testing |
|--------|------------------------|---------------------|
| **Automation** | Fully automated | Manual + automated |
| **Depth** | Identify vulnerabilities | Exploit vulnerabilities |
| **Skill** | Low (anyone can run scanner) | High (expert required) |
| **Cost** | Low ($) | High ($$$) |
| **Frequency** | Continuous/weekly | Annual/semi-annual |
| **Output** | List of vulnerabilities | Proof of exploitation |

**Pen Testing Phases:**

##### 1. Planning and Reconnaissance
```
- Define scope (what's in-scope, what's off-limits)
- Get written authorization (RoE - Rules of Engagement)
- Gather intelligence (OSINT - Open Source Intelligence)
  - Domain registration (WHOIS)
  - DNS records
  - Employee info (LinkedIn)
  - Technology stack (Wappalyzer)
```

##### 2. Scanning
```
- Port scanning (Nmap)
- Service enumeration
- Vulnerability scanning
- Web application scanning (Burp Suite, OWASP ZAP)
```

##### 3. Gaining Access
```
- Exploit vulnerabilities
- Phishing (social engineering)
- Password attacks (brute force, credential stuffing)
- Exploit development (if needed)
```

##### 4. Maintaining Access
```
- Install backdoors
- Create persistent access (rootkits)
- Pivot to other systems (lateral movement)
- Escalate privileges (user → admin → SYSTEM/root)
```

##### 5. Analysis and Reporting
```
- Document findings
- Provide evidence (screenshots, logs)
- Severity ratings (Critical/High/Medium/Low)
- Remediation recommendations
- Executive summary + technical details
```

**Pen Testing Types:**

**Black Box:**
- No prior knowledge
- External attacker perspective
- Most realistic

**White Box:**
- Full knowledge (credentials, source code, architecture)
- Internal audit perspective
- Most thorough

**Gray Box:**
- Partial knowledge (some credentials, network diagram)
- Hybrid approach
- Balanced

**Pen Testing Tools:**

```
Reconnaissance:
- Nmap (port scanning)
- Maltego (OSINT)
- theHarvester (email gathering)
- Shodan (internet-connected device search)

Exploitation:
- Metasploit (exploit framework)
- Burp Suite (web app testing)
- SQLmap (SQL injection)
- Aircrack-ng (wireless attacks)

Post-Exploitation:
- Mimikatz (credential dumping)
- PowerShell Empire (Windows post-exploitation)
- BloodHound (Active Directory mapping)

Reporting:
- Dradis (collaboration, reporting)
- Faraday (vulnerability management)
```

**Ethical Considerations:**
```
✅ Written authorization (MUST HAVE!)
✅ Stay within scope
✅ Avoid destructive actions (data loss, downtime)
✅ Protect client confidentiality
✅ Responsible disclosure
```

---

#### Packet Analyzers / Packet Sniffers

**Definisi:**
Alat yang digunakan untuk menyadap (*intercept*), menangkap, dan mencatat lalu lintas data di dalam suatu jaringan untuk dianalisis kontennya.

**How It Works:**
```
Network Traffic:
Device A → Switch → Device B

Packet Sniffer:
- Promiscuous mode (capture all traffic, not just destined untuk sniffer)
- Capture packets
- Decode protocols (TCP, HTTP, DNS, etc.)
- Display in human-readable format
```

**Popular Packet Analyzers:**

##### Wireshark
- **Type:** Open-source, GUI
- **Platform:** Windows, macOS, Linux
- **Strengths:** 
  - Most popular
  - Decode 1000+ protocols
  - Powerful filters
  - Color-coded display
- **Use case:** General packet analysis

##### tcpdump
- **Type:** Open-source, CLI
- **Platform:** Linux, macOS, BSD
- **Strengths:**
  - Lightweight
  - Scriptable
  - Remote capture via SSH
- **Use case:** Server/headless systems

##### Tshark
- **Type:** Open-source, CLI (Wireshark's CLI version)
- **Platform:** Windows, macOS, Linux
- **Strengths:**
  - Same decoding as Wireshark
  - Scriptable
  - Statistics generation
- **Use case:** Automation, scripting

**Use Cases:**

**Network Troubleshooting:**
```
Problem: Website slow to load
Analysis:
1. Capture traffic to website
2. Analyze HTTP requests/responses
3. Identify bottleneck (DNS? TCP handshake? Server response?)
```

**Security Analysis:**
```
Scenario: Suspected malware infection
Analysis:
1. Capture traffic from infected host
2. Look for:
   - Connections to known-bad IPs
   - DNS queries to malicious domains
   - Unusual protocols/ports
   - Data exfiltration patterns
```

**Protocol Analysis:**
```
Use case: Understand how application communicates
Analysis:
1. Capture application traffic
2. Decode protocol
3. Reverse-engineer API calls
```

**Forensics:**
```
Incident: Data breach suspected
Analysis:
1. Capture PCAP (packet capture) during incident
2. Analyze for:
   - Attacker IP addresses
   - Attack vectors (exploits used)
   - Data exfiltrated (sensitive files transmitted)
   - Timeline of events
```

**Wireshark Filters:**

**Display Filters (after capture):**
```
http                 # Show only HTTP traffic
tcp.port == 80       # Show traffic on port 80
ip.src == 192.168.1.100  # Show traffic from specific IP
dns.qry.name contains "google"  # Show DNS queries containing "google"
http.request.method == "POST"   # Show HTTP POST requests
tcp.flags.syn == 1 && tcp.flags.ack == 0  # Show SYN packets (connection attempts)
```

**Capture Filters (before capture - more efficient):**
```
host 192.168.1.100      # Capture traffic to/from specific IP
port 80                 # Capture traffic on port 80
net 192.168.1.0/24      # Capture traffic in subnet
not broadcast and not multicast  # Exclude broadcast/multicast
```

**Security Concerns:**
```
⚠️ Packet sniffing can capture:
- Passwords (if unencrypted)
- Cookies/session tokens
- Sensitive data
- Private communications

Legal/Ethical:
- Sniffing your own network: ✅ OK
- Sniffing employer's network (with authorization): ✅ OK
- Sniffing public Wi-Fi: ⚠️ Legal gray area (depends on jurisdiction)
- Sniffing others' traffic without consent: ❌ ILLEGAL
```

**Protection Against Sniffing:**
```
✅ Encryption:
   - HTTPS (not HTTP)
   - VPN
   - SSH (not Telnet)
   - Encrypted email (S/MIME, PGP)

✅ Network Segmentation:
   - VLANs (limit broadcast domain)
   - Switched networks (not hubs!)

✅ Port Security:
   - Disable unused switch ports
   - MAC address filtering
   - 802.1X authentication
```

---

## 4. Memulai Karier di Cybersecurity

### Career Paths

#### Entry-Level Positions

**Security Analyst (Tier 1 SOC Analyst):**
```
Responsibilities:
- Monitor security alerts
- Triage incidents
- Basic investigation
- Escalate to Tier 2

Required Skills:
- Basic networking
- Operating systems (Windows, Linux)
- Security tools (SIEM, IDS/IPS)
- Incident response basics

Salary (US): $50-70k
```

**IT Support / Help Desk (dengan security focus):**
```
Responsibilities:
- User support
- Password resets
- Security awareness enforcement
- Basic troubleshooting

Career path: → Security Analyst → Security Engineer

Salary (US): $40-55k
```

**Junior Penetration Tester:**
```
Responsibilities:
- Assist senior pen testers
- Run automated scans
- Document findings
- Learn exploitation techniques

Required Skills:
- Networking fundamentals
- Linux/Windows administration
- Scripting (Python, Bash)
- Curiosity and willingness to learn

Salary (US): $60-80k
```

---

#### Mid-Level Positions

**Security Engineer:**
```
Responsibilities:
- Design security solutions
- Implement security controls
- Hardening systems
- Vulnerability management

Required Skills:
- 3-5 years experience
- Certifications (Security+, CEH, CISSP)
- Deep technical knowledge
- Scripting/automation

Salary (US): $80-120k
```

**Incident Response Analyst (Tier 2/3 SOC Analyst):**
```
Responsibilities:
- Investigate complex incidents
- Malware analysis
- Threat hunting
- Forensics

Required Skills:
- 3-5 years SOC experience
- SANS GIAC certifications (GCIH, GCFA)
- Forensics tools (EnCase, FTK)
- Scripting (Python, PowerShell)

Salary (US): $90-130k
```

**Penetration Tester:**
```
Responsibilities:
- Conduct pen tests
- Exploit vulnerabilities
- Report writing
- Client communication

Required Skills:
- 3-5 years experience
- Certifications (OSCP, CEH)
- Exploitation skills
- Report writing

Salary (US): $90-140k
```

---

#### Senior-Level Positions

**Security Architect:**
```
Responsibilities:
- Design security architecture
- Evaluate technologies
- Strategic planning
- Compliance frameworks

Required Skills:
- 7-10+ years experience
- CISSP, CISM, or equivalent
- Broad technical knowledge
- Business acumen

Salary (US): $130-180k
```

**CISO (Chief Information Security Officer):**
```
Responsibilities:
- Security strategy
- Budget management
- Board reporting
- Compliance oversight
- Team leadership

Required Skills:
- 10-15+ years experience
- Executive presence
- Business and technical knowledge
- Leadership skills
- Certifications (CISSP, CISM)

Salary (US): $150-300k+ (depending on company size)
```

---

### Certifications

#### Entry-Level

**CompTIA Security+:**
- **Vendor:** CompTIA
- **Level:** Entry
- **Cost:** ~$400
- **Prerequisites:** None (recommended: 2 years IT experience)
- **Topics:** Threats, attacks, cryptography, risk management
- **Validity:** 3 years (renewable)

**CEH (Certified Ethical Hacker):**
- **Vendor:** EC-Council
- **Level:** Entry-Mid
- **Cost:** ~$1,200
- **Prerequisites:** 2 years security experience OR training
- **Topics:** Pen testing, hacking tools, vulnerability assessment
- **Validity:** 3 years (renewable via CEUs)

---

#### Mid-Level

**CISSP (Certified Information Systems Security Professional):**
- **Vendor:** (ISC)²
- **Level:** Mid-Senior
- **Cost:** ~$750
- **Prerequisites:** 5 years security experience (waivable to 4 dengan degree)
- **Topics:** 8 domains (risk, asset security, security engineering, communication, IAM, security assessment, security operations, software security)
- **Validity:** 3 years (renewable via CPE credits)
- **Note:** GOLD STANDARD dalam security

**CISM (Certified Information Security Manager):**
- **Vendor:** ISACA
- **Level:** Mid-Senior (management focus)
- **Cost:** ~$600
- **Prerequisites:** 5 years security experience, 3 years dalam security management
- **Topics:** Governance, risk management, incident management, program development
- **Validity:** Annual maintenance via CPE

**OSCP (Offensive Security Certified Professional):**
- **Vendor:** Offensive Security
- **Level:** Mid-Advanced (hands-on!)
- **Cost:** ~$1,000
- **Prerequisites:** None (tapi perlu strong technical skills)
- **Topics:** Pen testing, exploitation, privilege escalation
- **Exam:** 24-hour hands-on lab (hack machines and submit report)
- **Validity:** Lifetime (no renewal)
- **Note:** HIGHLY RESPECTED dalam pen testing community

---

#### Advanced

**SANS GIAC Certifications:**
- **GCIH** (GIAC Certified Incident Handler)
- **GCFA** (GIAC Certified Forensic Analyst)
- **GPEN** (GIAC Penetration Tester)
- **GWAPT** (GIAC Web Application Penetration Tester)

**Cost:** ~$2,000-8,000 (includes training)

**Note:** Expensive tapi high-quality training

---

#### Specialized

**CCNA Security (Cisco):**
- **Focus:** Cisco network security
- **Level:** Mid
- **Cost:** ~$300

**CCSP (Certified Cloud Security Professional):**
- **Vendor:** (ISC)²
- **Focus:** Cloud security
- **Level:** Mid-Senior
- **Cost:** ~$600

**CISA (Certified Information Systems Auditor):**
- **Vendor:** ISACA
- **Focus:** IT audit
- **Level:** Mid-Senior
- **Cost:** ~$600

---

### Certification Path Recommendations

**Path 1: Security Analyst Track**
```
1. Security+ (entry)
2. CEH (mid)
3. CISSP (senior)
```

**Path 2: Penetration Tester Track**
```
1. Security+ (foundation)
2. CEH (entry pen testing)
3. OSCP (advanced pen testing)
4. GPEN/GWAPT (specialized)
```

**Path 3: Management Track**
```
1. Security+ (foundation)
2. CISSP (technical + management)
3. CISM (pure management)
```

---

### Education and Training

#### Formal Education

**Associate's Degree:**
- 2 years
- Cybersecurity, IT, Computer Science
- Good starting point

**Bachelor's Degree:**
- 4 years
- Cybersecurity, Computer Science, Information Systems
- Preferred by many employers
- Opens doors to management

**Master's Degree:**
- 1-2 years (after bachelor's)
- Cybersecurity, Information Assurance
- Good for senior/management positions
- Not strictly necessary, tapi helpful

---

#### Self-Study Resources

**Online Platforms:**
- **Cybrary** - Free cybersecurity courses
- **Coursera** - University courses (some free)
- **Udemy** - Paid courses ($10-200)
- **Pluralsight** - Subscription-based tech training
- **LinkedIn Learning** - Professional courses

**Hands-On Labs:**
- **TryHackMe** - Gamified cybersecurity training
- **HackTheBox** - Penetration testing labs
- **PentesterLab** - Web app security training
- **OverTheWire** - War games (Linux, scripting)

**Books:**
- "The Web Application Hacker's Handbook"
- "Metasploit: The Penetration Tester's Guide"
- "CISSP All-in-One Exam Guide"
- "Blue Team Handbook" (defensive)

**YouTube Channels:**
- NetworkChuck
- John Hammond
- IppSec (HackTheBox walkthroughs)
- The Cyber Mentor

---

#### Competitions and CTFs

**CTF (Capture The Flag):**
- Gamified hacking challenges
- Jeopardy-style (categories: web, crypto, forensics, pwn, reverse engineering)
- Attack-Defense (teams defend servers while attacking opponents)

**Popular CTFs:**
- **DEFCON CTF** - Most prestigious
- **PicoCTF** - Beginner-friendly (educational)
- **Google CTF** - Annual competition
- **HackTheBox** - Weekly challenges

**Why Participate:**
- Learn by doing
- Network with peers
- Portfolio (show employers)
- Fun!

---

### Job Search

#### Job Boards

**General Tech:**
- Indeed
- LinkedIn Jobs
- Glassdoor
- CareerBuilder

**Security-Specific:**
- **CyberSecJobs.com**
- **(ISC)² Job Board**
- **SANS Cyber Security Jobs**
- **Dice** (tech jobs)

**Startups:**
- AngelList

**Remote:**
- We Work Remotely
- Remote.co
- FlexJobs

---

#### Resume Tips

**Highlights:**
```
✅ Certifications (prominently!)
✅ Hands-on projects (CTF, home lab, GitHub)
✅ Relevant coursework
✅ Internships/volunteer work
✅ Tools/technologies (SIEM, IDS/IPS, pen testing tools)
```

**Avoid:**
```
❌ Typos/grammar errors (attention to detail matters!)
❌ Generic objectives ("seeking challenging position...")
❌ Irrelevant work history (focus on relevant experience)
❌ Buzzword bingo (without substance)
```

**Format:**
- Clear headings
- Bullet points (not paragraphs)
- Quantify achievements ("Reduced security incidents by 40%")
- Tailor untuk each job (keywords from job description)
- 1-2 pages max

---

#### Interview Prep

**Common Interview Questions:**

**Technical:**
```
- Explain the CIA triad.
- What's the difference between symmetric and asymmetric encryption?
- How does a firewall work?
- Describe the OSI model.
- What's the difference between IDS and IPS?
- How would you detect a compromised system?
- Walk me through a SQL injection attack.
```

**Behavioral:**
```
- Tell me about a time you solved a difficult problem.
- Describe a situation where you had to learn something new quickly.
- How do you stay current with security trends?
- Tell me about a time you made a mistake. How did you handle it?
- How do you prioritize multiple tasks?
```

**Scenario:**
```
- You receive an alert: possible ransomware infection. What do you do?
- A user reports phishing email. Walk me through your response.
- You discover a critical vulnerability. How do you communicate this to management?
```

**Prep Tips:**
```
✅ Research company (industry, recent news, security posture)
✅ Prepare questions untuk interviewer (shows interest!)
✅ Practice technical explanations (can you explain to non-technical person?)
✅ Prepare examples (STAR method: Situation, Task, Action, Result)
✅ Review job description (know requirements)
✅ Mock interviews (with friend or online)
```

---

### Continuous Learning

**Stay Updated:**
```
✅ Security blogs:
   - Krebs on Security
   - Schneier on Security
   - Dark Reading
   - The Hacker News

✅ Podcasts:
   - Darknet Diaries (storytelling)
   - Security Now (technical)
   - Risky Business

✅ Conferences:
   - DEFCON (hacking)
   - Black Hat (security research)
   - RSA Conference (industry)
   - BSides (local, affordable)

✅ Communities:
   - Reddit: r/netsec, r/cybersecurity
   - Discord servers (TryHackMe, HackTheBox)
   - Local meetups (OWASP chapters, DEF CON groups)

✅ Newsletters:
   - SANS NewsBites
   - This Week in Security
   - tl;dr sec
```

**Build Portfolio:**
```
✅ GitHub:
   - Security tools/scripts
   - CTF write-ups
   - Research projects

✅ Blog:
   - Write technical articles
   - Document learning journey
   - Share knowledge

✅ Home Lab:
   - Build virtual network
   - Practice attacks/defenses
   - Test tools
```

---

## Poin-poin Penting

1. **7 Domains** cover entire IT infrastructure
   - Each domain memiliki unique threats
   - Defense in depth across all domains

2. **User Domain = Weakest Link**
   - Social engineering target
   - Security awareness training critical
   - Human error biggest risk

3. **Device & LAN Domains = Technical Controls**
   - Patching essential
   - Network segmentation key
   - Monitoring and detection

4. **Cloud Domains = Shared Responsibility**
   - Understand who responsible for what
   - Misconfiguration = #1 cloud breach cause
   - Encryption and access control critical

5. **Physical Domain = Foundation**
   - Physical security supports all other domains
   - Natural disasters and power critical
   - Layered physical controls

6. **Application Domain = Development Matters**
   - Secure coding prevents vulnerabilities
   - Regular testing (SAST, DAST, pen testing)
   - Backups and HA architecture

7. **Ethics ≠ Law**
   - Legal doesn't mean ethical
   - Ethics guide decisions beyond regulations
   - Trust is paramount dalam cybersecurity

8. **Compliance = Mandatory**
   - Understand applicable regulations (GDPR, CCPA, GLBA, etc.)
   - Fines can be massive (millions!)
   - Documentation and audits essential

9. **Tools = Force Multipliers**
   - Vulnerability scanners automate discovery
   - Pen testing proves exploitability
   - Packet analyzers for deep visibility
   - But tools require skilled operators!

10. **Career = Continuous Learning**
    - Technology evolves rapidly
    - Certifications demonstrate commitment
    - Hands-on practice essential (CTFs, labs)
    - Community and networking important

11. **Multiple Career Paths**
    - Blue Team (defense): SOC, incident response, forensics
    - Red Team (offense): pen testing, red teaming
    - Purple Team (both): threat hunting, purple teaming
    - GRC (governance, risk, compliance): auditing, policy
    - Management: CISO, security director

12. **Start Somewhere, Start Now!**
    - No one knows everything
    - Imposter syndrome is common
    - Everyone started as beginner
    - Learn, practice, contribute

---

## Diagram: Cybersecurity Ecosystem

```
┌─────────────────────────────────────────────────────────────────┐
│                    CYBERSECURITY ECOSYSTEM                       │
└─────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────┐
│                    7 DOMAINS OF IT INFRASTRUCTURE              │
│                                                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│  │   User   │  │  Device  │  │   LAN    │  │ Private  │     │
│  │  Domain  │  │  Domain  │  │  Domain  │  │  Cloud   │     │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │
│                                                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                   │
│  │  Public  │  │ Physical │  │Application│                   │
│  │  Cloud   │  │Facilities│  │  Domain  │                   │
│  └──────────┘  └──────────┘  └──────────┘                   │
└───────────────────────────────────────────────────────────────┘
                          ↓
┌───────────────────────────────────────────────────────────────┐
│                      THREAT LANDSCAPE                          │
│                                                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │Social Eng.   │  │   Malware    │  │Misconfig.    │       │
│  │Insider Threat│  │   DDoS       │  │Data Breach   │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└───────────────────────────────────────────────────────────────┘
                          ↓
┌───────────────────────────────────────────────────────────────┐
│                   DEFENSE MECHANISMS                           │
│                                                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│  │ People   │  │ Process  │  │Technology│  │  Policy  │     │
│  │(Training)│  │(Incident │  │(Firewall,│  │(AUP, DR) │     │
│  │          │  │ Response)│  │SIEM, EDR)│  │          │     │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │
└───────────────────────────────────────────────────────────────┘
                          ↓
┌───────────────────────────────────────────────────────────────┐
│                    COMPLIANCE & ETHICS                         │
│                                                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │Regulations   │  │Ethics        │  │ Audit &      │       │
│  │(GDPR, CCPA,  │  │(CEI 10       │  │ Reporting    │       │
│  │ GLBA, SOX)   │  │Commandments) │  │              │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└───────────────────────────────────────────────────────────────┘
                          ↓
┌───────────────────────────────────────────────────────────────┐
│                CYBERSECURITY PROFESSIONALS                     │
│                                                                │
│  Entry: Security Analyst, Help Desk                           │
│    │                                                           │
│    ├─→ Mid: Security Engineer, Pen Tester, IR Analyst        │
│    │                                                           │
│    └─→ Senior: Architect, Manager, CISO                       │
│                                                                │
│  Certifications: Security+ → CEH → CISSP/OSCP                 │
│  Education: Degree + Self-Study + CTFs + Community            │
└───────────────────────────────────────────────────────────────┘

Supporting Resources:
- NVD (vulnerability database)
- CERT (incident coordination)
- ISC (threat intelligence)
- ACSC (research & collaboration)

Tools:
- Vulnerability Scanners (Nessus, OpenVAS)
- Penetration Testing (Metasploit, Burp Suite)
- Packet Analyzers (Wireshark, tcpdump)
- SIEM (Splunk, ELK)
```

---

## Kesimpulan

Bab 8 merangkum keseluruhan materi *Cybersecurity Essentials* dengan:

1. **Framework Komprehensif** - 7 domains untuk understand dan protect IT infrastructure
2. **Ethical Foundation** - Ethics dan compliance sebagai panduan
3. **Practical Tools** - Scanner, pen testing, packet analysis untuk hands-on security
4. **Career Roadmap** - Jelas path dari entry sampai senior positions

**Key Takeaways:**
- Cybersecurity is **multi-faceted** - Technical + Process + People
- **Continuous learning** is essential - Technology evolves rapidly
- **Ethics matter** - Trust is foundation of security profession
- **Start now** - Resources available, community welcoming
- **It's a journey** - Everyone started somewhere

**Final Encouragement:**

Cybersecurity adalah field yang:
✅ **In-demand** - Skills shortage, banyak jobs
✅ **Well-paying** - Competitive salaries
✅ **Challenging** - Never boring, always learning
✅ **Impactful** - Protect organizations, individuals, society
✅ **Accessible** - Entry points untuk different backgrounds

**The future of cybersecurity is bright. Are you ready to join?** 🚀

---

## Referensi
- [1-24] Materi kuliah Keamanan Siber Bab 8
- ISO 27000 Series Standards
- NIST Cybersecurity Framework
- OWASP Top 10
- SANS Top 25 Software Errors
- (ISC)² Career Guide
- CompTIA Career Pathways
