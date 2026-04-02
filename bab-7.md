# BAB 7: Melindungi Domain Keamanan Siber (Protecting the Cybersecurity Domain)

## Gambaran Umum
Bab 7 membahas tentang **"Melindungi Domain Keamanan Siber" (*Protecting the Cybersecurity Domain*)**. Fokus utama bab ini adalah menjelaskan teknologi, proses, dan prosedur yang digunakan oleh para spesialis keamanan siber untuk mempertahankan sistem, perangkat, dan data yang membentuk infrastruktur jaringan suatu organisasi dari berbagai ancaman.

---

## Empat Sub-topik Utama

### 1. System and Device Defense (Sistem dan Perangkat Pertahanan)
Langkah-langkah *host hardening* (pengerasan host), perlindungan perangkat lunak, keamanan perangkat mobile, kontrol data, dan kontrol fisik.

### 2. Server Hardening (Pengerasan Server)
Cara mengamankan server melalui remote access terenkripsi, manajemen port dan layanan, privileged accounts, dan perlindungan fisik server.

### 3. Network Hardening (Pengerasan Jaringan)
Pengamanan perangkat inti jaringan (Switch, Router, Firewall), manajemen NOC, segmentasi VLAN, dan keamanan IoT.

### 4. Physical Security (Keamanan Fisik)
Lapis keamanan terluar di dunia nyata: pagar, biometrik, CCTV, badge access, dan pelacakan aset fisik.

---

## 1. System and Device Defense

### Host Hardening

#### Definisi
Proses mengamankan sistem operasi dan aplikasi dengan mengurangi surface attack dan menutup vulnerabilities.

#### Langkah-langkah Host Hardening

##### 1. Operating System Hardening

**Konfigurasi OS yang Aman:**

###### Remove Unnecessary Programs
Hapus aplikasi dan services yang tidak digunakan.

**Contoh:**
```
Windows:
- Hapus games bawaan
- Disable Print Spooler (jika tidak print)
- Uninstall Telnet client
- Remove legacy protocols (SMBv1)

Linux:
- Remove unused packages: `apt purge <package>`
- Disable unnecessary services: `systemctl disable <service>`
```

###### Disable Unnecessary Services
Service yang berjalan = potential attack vector.

**Prinsip:** Jika tidak digunakan, matikan!

**Contoh services yang sering tidak perlu:**
- Remote Desktop (jika tidak remote)
- Bluetooth (desktop PC)
- Print Spooler (server)
- Windows Media Player Network Sharing

###### Configure Security Settings
**Windows:**
- User Account Control (UAC): Enable
- Windows Defender: Enable
- Automatic updates: Enable
- Password policy: Enforce strong passwords
- Account lockout: 5 failed attempts

**Linux:**
- SELinux/AppArmor: Enforce
- Firewall (ufw/iptables): Enable
- SSH: Disable root login
- sudo: Require password

###### Apply Latest Updates and Patches
Patch management adalah kunci!

**Jenis Updates:**
- **Security patches** - Critical, install ASAP
- **Feature updates** - Test dulu before production
- **Firmware updates** - BIOS, drivers, hardware

**Best Practices:**
- Enable automatic security updates
- Test patches di staging environment
- Maintain patch schedule (monthly patch Tuesday)
- Monitor vendor security bulletins

---

### Antimalware Protection

#### Jenis Malware
- **Virus** - Menginfeksi file
- **Worm** - Self-replicating via network
- **Trojan Horse** - Menyamar sebagai legitimate software
- **Spyware** - Memata-matai aktivitas user
- **Ransomware** - Mengenkripsi data, minta tebusan
- **Rootkit** - Hide malicious activities
- **Adware** - Unwanted advertisements

#### Antimalware Components

##### Real-time Scanning
Monitor file dan aktivitas secara real-time.

**Kapan scan:**
- File downloaded
- File opened/executed
- Email attachments
- USB drive inserted

##### Scheduled Scans
Full system scan berkala (weekly/monthly).

##### Signature Updates
Database malware signatures harus up-to-date.

**Update frequency:** Daily atau real-time

##### Heuristic Analysis
Detect malware based on behavior, bukan signature.

**Keuntungan:** Detect zero-day malware

##### Quarantine
Isolate infected files sebelum delete.

**Benefit:** Bisa restore jika false positive

#### Antimalware Best Practices

```
✅ Install reputable antimalware
✅ Keep signatures updated
✅ Enable real-time protection
✅ Schedule regular full scans
✅ Don't disable antimalware for "performance"
✅ Educate users tentang safe computing
✅ Use multiple layers (defense in depth)
```

---

### Host-Based Firewall

#### Definisi
Program perangkat lunak yang memfilter paket data dan mengatur lalu lintas jaringan masuk dan kelang pada suatu komputer untuk mencegah akses tidak sah.

#### Cara Kerja
```
Incoming Traffic:
Internet → Firewall Rules → Allow/Block → Application

Outgoing Traffic:
Application → Firewall Rules → Allow/Block → Internet
```

#### Firewall Rules

**Inbound Rules:**
- Block all incoming by default
- Allow only necessary services
- Contoh: Allow port 443 (HTTPS) untuk web server

**Outbound Rules:**
- Allow most outgoing by default
- Block suspicious applications
- Alert on unusual outbound connections

#### Contoh Konfigurasi

**Windows Firewall:**
```
Inbound:
- Block port 135, 137-139, 445 (SMB)
- Allow port 3389 (RDP) dari IP kantor saja
- Block all other inbound

Outbound:
- Allow port 80, 443 (HTTP/HTTPS)
- Block port 25 (SMTP) dari non-email apps
```

**Linux iptables:**
```bash
# Default policy: DROP
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Allow established connections
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow SSH from specific IP
iptables -A INPUT -p tcp --dport 22 -s 192.168.1.100 -j ACCEPT

# Allow HTTP/HTTPS
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

---

### Host Intrusion Detection System (HIDS)

#### Definisi
Perangkat lunak yang berjalan di komputer host untuk mendeteksi dan memantau aktivitas mencurigakan.

#### Apa yang Dimonitor?

##### File Integrity Monitoring
Detect unauthorized changes to critical files.

**Monitored:**
- System files
- Configuration files
- Application binaries

**Tools:**
- AIDE (Advanced Intrusion Detection Environment)
- Tripwire
- OSSEC

**Cara Kerja:**
```
1. Buat baseline hash dari file penting
2. Regularly compare current hash vs baseline
3. Alert jika ada perbedaan
```

##### Log Analysis
Analyze system logs untuk suspicious activities.

**Logs yang dimonitor:**
- Authentication logs (login/logout)
- System logs (errors, warnings)
- Application logs
- Security logs

**Suspicious Patterns:**
- Multiple failed login attempts
- Login dari lokasi unusual
- Privilege escalation attempts
- Unusual process execution

##### Registry Monitoring (Windows)
Detect changes to Windows Registry.

**Critical Registry Keys:**
- Startup programs
- Service configurations
- System policies

##### Process Monitoring
Track running processes dan command execution.

**Red Flags:**
- Unknown processes
- Processes running from temp folders
- Unusual command-line arguments
- Process spawning unusual child processes

#### HIDS vs NIDS

| Aspect | HIDS | NIDS |
|--------|------|------|
| **Scope** | Single host | Network segment |
| **Detection** | Host activities | Network traffic |
| **Encrypted Traffic** | ✅ Can inspect | ❌ Cannot inspect |
| **Resource** | Uses host CPU/RAM | Dedicated device |
| **Deployment** | Per host (scalability issue) | Per network segment |

---

### Secure Connections

#### VPN (Virtual Private Network)

##### Definisi
Jaringan pribadi yang menghubungkan pengguna ke jaringan dari jarak jauh melalui jaringan publik (Internet) secara aman.

##### Cara Kerja VPN
```
User Device → [Encryption] → Internet → [Decryption] → Corporate Network

Tanpa VPN:
User → Internet (Plaintext - insecure!) → Corporate Network

Dengan VPN:
User → VPN Tunnel (Encrypted) → Corporate Network
```

##### VPN Protocols

###### PPTP (Point-to-Point Tunneling Protocol)
- Status: ❌ Deprecated (tidak aman)
- Encryption: Weak (MPPE)
- Speed: Fast
- Penggunaan: Legacy systems only

###### L2TP/IPsec (Layer 2 Tunneling Protocol)
- Status: ⚠️ Secure tapi lambat
- Encryption: IPsec (strong)
- Speed: Slow (double encapsulation)
- Penggunaan: Legacy corporate VPN

###### OpenVPN
- Status: ✅ Secure dan popular
- Encryption: SSL/TLS (strong)
- Speed: Medium
- Penggunaan: Most common, open-source

###### IKEv2/IPsec
- Status: ✅ Secure dan fast
- Encryption: IPsec (strong)
- Speed: Fast
- Penggunaan: Mobile devices (stable saat switch networks)

###### WireGuard
- Status: ✅ Modern, very secure
- Encryption: State-of-the-art cryptography
- Speed: Very fast
- Penggunaan: Gaining popularity

**Comparison:**
| Protocol | Security | Speed | Stability | Best For |
|----------|----------|-------|-----------|----------|
| PPTP | ❌ Low | ⚡ Very Fast | ✅ Good | ❌ Don't use |
| L2TP/IPsec | ✅ High | 🐌 Slow | ✅ Good | Legacy |
| OpenVPN | ✅ High | 🏃 Medium | ✅ Good | General use |
| IKEv2 | ✅ High | ⚡ Fast | ✅ Very Good | Mobile |
| WireGuard | ✅ Very High | ⚡ Very Fast | ✅ Good | Modern |

##### VPN Use Cases
1. **Remote Work** - Employees connect to corporate network
2. **Privacy** - Hide browsing from ISP
3. **Bypass Geo-restrictions** - Access region-locked content
4. **Site-to-Site** - Connect branch offices

---

#### Wireless Security

##### WEP (Wired Equivalent Privacy)
- Status: ❌ **DEPRECATED - DO NOT USE**
- Encryption: RC4 (broken)
- Key: 64-bit or 128-bit
- Vulnerability: Crack dalam hitungan menit

##### WPA (Wi-Fi Protected Access)
- Status: ⚠️ Better than WEP, tapi sudah outdated
- Encryption: TKIP (Temporal Key Integrity Protocol)
- Authentication: PSK (Pre-Shared Key) atau Enterprise (RADIUS)
- Vulnerability: TKIP bisa ditembus

##### WPA2
- Status: ✅ Current standard (since 2004)
- Encryption: AES-CCMP (strong)
- Authentication: PSK atau Enterprise
- Vulnerability: KRACK attack (2017) - sudah dipatch

##### WPA3
- Status: ✅ Latest standard (since 2018)
- Encryption: AES-GCMP-256 (strongest)
- Features:
  - **Forward secrecy** - Past traffic tetap aman jika password compromised
  - **SAE** (Simultaneous Authentication of Equals) - Replace PSK
  - **Protection against brute force** - Limit login attempts
  - **Improved public Wi-Fi** - Individualized encryption per device

**Comparison:**
| Standard | Encryption | Status | Recommendation |
|----------|------------|--------|----------------|
| WEP | RC4 | ❌ Broken | Never use |
| WPA | TKIP | ⚠️ Weak | Upgrade ASAP |
| WPA2 | AES | ✅ Good | Minimum acceptable |
| WPA3 | AES-GCMP | ✅ Best | Use if available |

##### Wireless Security Best Practices
```
✅ Use WPA3 (or minimum WPA2)
✅ Strong password (20+ characters)
✅ Change default SSID
✅ Disable WPS (Wi-Fi Protected Setup)
✅ Enable MAC filtering (optional, low security value)
✅ Hide SSID (security by obscurity, minimal benefit)
✅ Use separate guest network
✅ Regularly update router firmware
✅ Use enterprise authentication for business
```

---

#### Mutual Authentication

##### Definisi
Proses di mana dua entitas jaringan saling memverifikasi identitas satu sama lain, yang bertujuan untuk mencegah serangan penyadapan (*man-in-the-middle*).

##### Cara Kerja
```
Normal Authentication:
Client → Server: "I'm Alice, here's my password"
Server → Client: "OK, you're authenticated"

Mutual Authentication:
Client → Server: "I'm Alice, here's my password. Prove you're the real server!"
Server → Client: "Here's my certificate signed by CA"
Client verifies certificate
Client → Server: "OK, you're the real server. Here's my credentials"
```

##### Implementasi

###### TLS/SSL with Client Certificates
- Server punya certificate
- Client juga punya certificate
- Keduanya saling verify

###### 802.1X (Network Access Control)
```
Supplicant (Client) ←→ Authenticator (Switch) ←→ Authentication Server (RADIUS)

1. Client request access
2. Switch minta credentials
3. Client kirim credentials ke RADIUS (via switch)
4. RADIUS verify credentials
5. RADIUS inform switch: allow/deny
6. Switch grant/deny network access
```

**Benefit:**
- ✅ Prevent rogue devices
- ✅ Prevent man-in-the-middle
- ✅ Strong authentication
- ✅ Centralized access control

---

### Mobile Device Security

#### Mobile Device Threats
- **Lost/Stolen devices** - Physical theft
- **Malware** - Malicious apps
- **Phishing** - SMS/email phishing
- **Unsecured Wi-Fi** - Public hotspot risks
- **Outdated OS** - Unpatched vulnerabilities
- **Jailbreaking/Rooting** - Remove security restrictions

#### Mobile Security Measures

##### 1. Strong Authentication
- **PIN/Password** - Minimum 6 digits
- **Biometrics** - Fingerprint, Face ID
- **Two-factor authentication** - For sensitive apps

##### 2. Encryption
- **Full disk encryption** - Encrypt seluruh storage
- **App-level encryption** - Sensitive app data encrypted

##### 3. Remote Management

###### MDM (Mobile Device Management)
Enterprise solution untuk manage corporate devices.

**Features:**
- Remote wipe (hapus data dari jarak jauh)
- Remote lock
- Locate device (GPS tracking)
- Enforce policies (password, encryption)
- App whitelisting/blacklisting
- OTA updates

**Popular MDM:**
- Microsoft Intune
- VMware Workspace ONE
- IBM MaaS360
- Jamf (untuk iOS/macOS)

###### Find My Device
Consumer solution (Apple, Google, Samsung).

**Features:**
- Locate device
- Play sound
- Remote lock
- Remote erase

##### 4. App Security
```
✅ Download apps dari official store only
✅ Check app permissions (minimal permissions principle)
✅ Read reviews before install
✅ Keep apps updated
✅ Uninstall unused apps
✅ Use reputable mobile antivirus
```

##### 5. Network Security
```
✅ Disable auto-connect to Wi-Fi
✅ Use VPN on public Wi-Fi
✅ Disable Bluetooth when not in use
✅ Avoid sensitive transactions on public Wi-Fi
```

##### 6. BYOD (Bring Your Own Device) Policies
**Challenges:**
- Personal device used for work
- Mix personal and corporate data
-難以 enforce security

**BYOD Solutions:**
- **Containerization** - Separate work and personal data
- **MAM** (Mobile Application Management) - Manage work apps only, bukan seluruh device
- **Acceptable Use Policy** - Rules untuk BYOD usage

---

### Data Controls

#### Data Encryption

##### Full Disk Encryption (FDE)
Encrypt seluruh hard drive/SSD.

**Windows:**
- BitLocker (Pro/Enterprise edition)

**macOS:**
- FileVault

**Linux:**
- LUKS (Linux Unified Key Setup)
- dm-crypt

**Benefit:**
- ✅ Protect data jika device stolen
- ✅ Automatic encryption/decryption
- ✅ Transparent to user

**Consideration:**
- ❌ Slight performance impact
- ❌ Recovery key management penting!

##### File/Folder Encryption
Encrypt specific files atau folders.

**Tools:**
- VeraCrypt - Open-source, cross-platform
- 7-Zip - File archive dengan AES encryption
- AxCrypt - File encryption tool

**Use Case:**
- Sensitive documents
- Financial records
- Personal information

##### Email Encryption
**S/MIME** (Secure/Multipurpose Internet Mail Extensions):
- Encrypt dan sign email
- Memerlukan digital certificate

**PGP/GPG** (Pretty Good Privacy / GNU Privacy Guard):
- Public key encryption untuk email
- Decentralized (tidak perlu CA)

---

#### Data Backup

##### Backup Strategies

###### 3-2-1 Rule (Review dari Bab 6)
- **3** copies of data
- **2** different media types
- **1** copy offsite

###### Backup Types
**Full Backup:**
- Complete copy of all data
- Pros: Easy to restore
- Cons: Time-consuming, large storage

**Incremental Backup:**
- Only changes since last backup (any type)
- Pros: Fast, minimal storage
- Cons: Restore requires full + all incrementals

**Differential Backup:**
- Changes since last full backup
- Pros: Faster than full, easier restore than incremental
- Cons: Grows over time

**Backup Schedule Example:**
```
Sunday: Full backup
Monday: Incremental
Tuesday: Incremental
Wednesday: Incremental
Thursday: Incremental
Friday: Incremental
Saturday: Incremental

Monthly: Full backup to offsite storage
```

##### Backup Solutions

###### Disk Cloning
Aplikasi yang menyalin seluruh isi data pada hard disk komputer menjadi satu *file* gambar (*image*) untuk keperluan pemulihan sistem.

**Tools:**
- Clonezilla (free, open-source)
- Acronis True Image
- Macrium Reflect
- Norton Ghost

**Use Case:**
- System migration
- Disaster recovery
- Deploy same configuration ke multiple machines

**Pros:**
- ✅ Exact copy of system
- ✅ Fast recovery (restore entire system)

**Cons:**
- ❌ Large image files
- ❌ Not efficient untuk incremental changes

###### Cloud Backup
**Services:**
- Backblaze
- Carbonite
- Google Drive Backup
- iCloud Backup
- OneDrive Backup

**Pros:**
- ✅ Offsite automatically
- ✅ Protection dari physical disasters
- ✅ Easy access dari mana saja

**Cons:**
- ❌ Requires internet
- ❌ Subscription cost
- ❌ Privacy concerns (data di third-party)

##### Deep Freeze
Perangkat lunak pembeku (*freezing*) sistem; ketika pengguna merestart komputer, semua perubahan atau aplikasi baru yang dipasang akan hilang dan sistem kembali ke pengaturan awal.

**Cara Kerja:**
```
1. Install Deep Freeze
2. Configure "frozen" state
3. User make changes (install app, download files, modify settings)
4. Reboot
5. All changes discarded, system kembali ke frozen state
```

**Use Cases:**
- **Public computers** (libraries, internet cafes)
- **School labs** - Prevent students dari mess up systems
- **Kiosks** - Maintain consistent configuration
- **Testing environments** - Clean slate setiap boot

**Pros:**
- ✅ Automatic malware removal on reboot
- ✅ Prevent accidental changes
- ✅ Easy maintenance

**Cons:**
- ❌ Legitimate updates juga hilang
- ❌ Perlu "thaw" untuk permanent changes
- ❌ Not suitable untuk production servers

---

### Physical Controls

#### Device Security

##### Cable Locks
- Kensington lock slot (standard pada laptop)
- Lock laptop ke desk
- Deterrent untuk opportunistic theft

##### USB Port Locks
- Physical lock untuk USB ports
- Prevent unauthorized USB devices
- Prevent data exfiltration via USB

##### Equipment Cages
- Locked cabinet/room untuk servers
- Climate-controlled
- Limited access

---

## 2. Server Hardening

### Secure Remote Access

#### Mengapa Remote Access Penting?
- Administer servers dari jarak jauh
- Troubleshooting tanpa harus ke data center
- 24/7 monitoring dan maintenance

#### ❌ Insecure Protocols (JANGAN GUNAKAN!)

##### Telnet
- Port: 23
- Encryption: ❌ NONE (plaintext)
- Authentication: Username/password in plaintext
- Status: **DEPRECATED**

**Bahaya:**
```
Attacker sniff network traffic:
→ Dapat lihat username: "admin"
→ Dapat lihat password: "P@ssw0rd123"
→ Dapat lihat semua command yang diketik
```

##### FTP (File Transfer Protocol)
- Port: 21
- Encryption: ❌ NONE
- Authentication: Plaintext credentials
- Status: Use SFTP/FTPS instead

##### HTTP (untuk management interface)
- Port: 80
- Encryption: ❌ NONE
- Status: Use HTTPS instead

---

#### ✅ Secure Protocols (GUNAKAN INI!)

##### SSH (Secure Shell)
Protokol terenkripsi untuk remote login dan command execution.

**Port:** 22 (default, best practice: change to non-standard port)

**Encryption:** Strong (AES, 3DES, Blowfish)

**Authentication Options:**
1. **Password** - Weakest
2. **Public Key** - Recommended
3. **Two-factor** - Best (password + key atau OTP)

**SSH Best Practices:**
```bash
# /etc/ssh/sshd_config

# Disable root login
PermitRootLogin no

# Use SSH protocol 2 only
Protocol 2

# Disable password authentication (use keys)
PasswordAuthentication no
PubkeyAuthentication yes

# Limit user access
AllowUsers alice bob charlie

# Change default port
Port 2222

# Use strong ciphers only
Ciphers aes256-ctr,aes192-ctr,aes128-ctr

# Enable two-factor authentication
AuthenticationMethods publickey,keyboard-interactive
```

**SSH Key Authentication Setup:**
```bash
# Client side: Generate key pair
ssh-keygen -t rsa -b 4096 -C "alice@company.com"

# Copy public key to server
ssh-copy-id -i ~/.ssh/id_rsa.pub alice@server.com

# Login (no password needed)
ssh alice@server.com
```

##### SCP (Secure Copy Protocol)
Protokol untuk secure file transfer menggunakan SSH.

**Syntax:**
```bash
# Copy file TO server
scp localfile.txt alice@server.com:/remote/path/

# Copy file FROM server
scp alice@server.com:/remote/file.txt /local/path/

# Copy directory (recursive)
scp -r /local/folder alice@server.com:/remote/path/
```

**Advantages over FTP:**
- ✅ Encrypted transfer
- ✅ Uses SSH authentication
- ✅ No separate credentials needed

##### SFTP (SSH File Transfer Protocol)
Interactive file transfer protocol berbasis SSH.

**Comparison:**

| Protocol | Port | Encryption | Authentication | Status |
|----------|------|------------|----------------|--------|
| Telnet | 23 | ❌ None | Plaintext | ❌ Deprecated |
| SSH | 22 | ✅ Strong | Encrypted | ✅ Use this |
| FTP | 21 | ❌ None | Plaintext | ❌ Deprecated |
| SFTP | 22 | ✅ Strong | SSH-based | ✅ Use this |
| SCP | 22 | ✅ Strong | SSH-based | ✅ Use this |
| FTPS | 21/990 | ✅ TLS/SSL | Encrypted | ⚠️ Legacy |

---

### Port and Service Management

#### Port Hardening

##### Close Unnecessary Ports
Hanya buka port yang benar-benar diperlukan.

**Common Ports to Close (jika tidak digunakan):**
```
135-139, 445: SMB/NetBIOS (Windows file sharing)
23: Telnet
21: FTP
69: TFTP
80: HTTP (gunakan 443/HTTPS)
3389: RDP (jika tidak remote desktop)
```

**Check Open Ports:**
```bash
# Linux
netstat -tulpn
ss -tulpn
nmap localhost

# Windows
netstat -ano
```

**Close Port (Linux - firewall):**
```bash
# ufw
sudo ufw deny 23/tcp

# iptables
sudo iptables -A INPUT -p tcp --dport 23 -j DROP
```

##### Change Default Ports
Security by obscurity (lapisan tambahan).

**Examples:**
- SSH: 22 → 2222 atau port acak
- RDP: 3389 → port custom
- Web admin: 8080 → port custom

**⚠️ Note:** Ini bukan replacement untuk strong authentication, tapi mengurangi automated scans.

---

#### Disable Unnecessary Services

##### Identify Running Services
```bash
# Linux (systemd)
systemctl list-units --type=service --state=running

# Linux (SysV)
service --status-all

# Windows
services.msc
Get-Service | Where-Object {$_.Status -eq "Running"}
```

##### Common Services to Disable

**Windows Server:**
```
- Print Spooler (jika bukan print server)
- Windows Media Player Network Sharing
- Remote Registry
- Routing and Remote Access (jika bukan router)
- Telephony
- Fax (siapa masih pakai fax? 😅)
```

**Linux Server:**
```
- cups (printing)
- avahi-daemon (Zeroconf)
- bluetooth
- ModemManager
- whoopsie (Ubuntu error reporting)
```

**Disable Service:**
```bash
# Linux (systemd)
sudo systemctl stop <service>
sudo systemctl disable <service>

# Windows
Stop-Service -Name "<service>"
Set-Service -Name "<service>" -StartupType Disabled
```

---

### Privileged Account Management

#### Privileged Accounts
Akun dengan akses tinggi dan tidak terbatas (seperti admin). Akun ini adalah target utama penjahat siber, sehingga harus dikelola atau dihapus jika tidak digunakan.

#### Jenis Privileged Accounts
1. **Local Administrator** (Windows) / **root** (Linux)
2. **Domain Admin** (Active Directory)
3. **Database Admin** (DBA)
4. **Application Admin**
5. **Service Accounts** (run services dengan elevated privileges)

#### Risiko Privileged Accounts
- **High-value target** untuk attackers
- **Lateral movement** - Compromise satu admin account = access ke seluruh network
- **Privilege escalation** - Attacker dapat install malware, create backdoors
- **Data breach** - Full access to sensitive data

---

#### PAM (Privileged Access Management) Best Practices

##### 1. Principle of Least Privilege
Berikan privilege minimal yang diperlukan.

**Example:**
```
❌ BAD: Semua IT staff punya domain admin
✅ GOOD: 
- Desktop support: Local admin pada workstations saja
- Server admin: Admin pada specific servers
- Network admin: Network device access saja
- Only 2-3 people punya domain admin (for emergencies)
```

##### 2. Separate Admin and User Accounts
Jangan gunakan admin account untuk daily tasks.

**Example:**
```
alice_user → Daily work (email, browsing, documents)
alice_admin → Admin tasks only (install software, server maintenance)
```

##### 3. Just-In-Time (JIT) Access
Grant elevated privileges hanya saat diperlukan, temporary.

**Example:**
```
Request: "Need admin access to patch server01"
Approval: Granted for 2 hours
Access automatically revoked after 2 hours
```

##### 4. Password Management
**Requirements:**
- Complex passwords (16+ characters)
- Unique passwords per account
- Regular password rotation (90 days)
- Use password vaults (LastPass, 1Password, Keeper)

##### 5. Multi-Factor Authentication
**Mandatory** untuk semua privileged accounts.

**Options:**
- Hardware token (YubiKey)
- Software token (Google Authenticator)
- SMS (least secure, tapi better than nothing)

##### 6. Session Recording
Record semua administrative sessions untuk audit.

**What to record:**
- Timestamp
- User identity
- Commands executed
- Files accessed
- Configuration changes

##### 7. Disable Built-in Accounts
**Windows:**
```powershell
# Disable built-in Administrator account
net user administrator /active:no

# Rename Administrator account
wmic useraccount where name='Administrator' call rename name='SuperUser123'
```

**Linux:**
```bash
# Disable root login via SSH (sudah dijelaskan di SSH section)
# Use sudo instead of direct root login

# Lock root account
sudo passwd -l root
```

##### 8. Remove Unused Privileged Accounts
Regular audit dan cleanup.

**Checklist:**
```
☐ Ex-employees accounts deleted?
☐ Service accounts masih digunakan?
☐ Test accounts removed?
☐ Vendor/contractor accounts revoked?
```

---

### Physical Server Security

#### Power Protection

##### UPS (Uninterruptible Power Supply)
Battery backup untuk short-term power outages.

**Functions:**
1. **Battery Backup** - Keep servers running saat listrik mati
2. **Surge Protection** - Protect dari voltage spikes
3. **Power Conditioning** - Stabilize voltage fluctuations

**Runtime:**
- Small UPS: 5-15 minutes (cukup untuk graceful shutdown)
- Large UPS: 30-60 minutes (cukup untuk generator start)

**Sizing:**
```
Calculate load:
Server: 500W
Network gear: 200W
Storage: 300W
Total: 1000W

UPS capacity needed: 1000W / 0.8 (efficiency) = 1250VA minimum
Recommended: 1500-2000VA (untuk headroom dan future expansion)
```

##### Generator
Backup power untuk long-term outages.

**Types:**
- **Standby generator** - Starts automatically saat power out (10-30 seconds delay)
- **Portable generator** - Manual start (for small sites)

**Fuel:**
- Diesel - Most common, reliable
- Natural gas - Convenient (piped in)
- Propane - Portable

**Runtime:**
- Depends on fuel capacity
- Typical: 48-72 hours untuk full data center

**Testing:**
- Monthly test run (15-30 minutes)
- Annual full load test
- Regular maintenance (oil, filters, fuel)

##### Redundant Power Feeds
Multiple power sources dari utility company.

**Configurations:**
- **Single feed** - ❌ SPOF
- **Dual feed, single PDU** - ⚠️ PDU is SPOF
- **Dual feed, dual PDU** - ✅ Full redundancy

**Dual Power Supply Servers:**
```
Server:
PSU 1 → PDU A → UPS A → Power Feed 1
PSU 2 → PDU B → UPS B → Power Feed 2

Jika Power Feed 1 mati → Server tetap hidup via Feed 2
```

---

#### Environmental Controls

##### HVAC (Heating, Ventilation, and Air Conditioning)
Sistem krusial di pusat data yang mengontrol suhu, kelembapan, dan kualitas udara agar *hardware* (terutama server) tidak *overheat* (kepanasan).

##### Temperature Control

**Optimal Temperature:**
- **ASHRAE recommended:** 18-27°C (64-80°F)
- **Typical data center:** 20-22°C (68-72°F)

**Why It Matters:**
- Overheating → Hardware failure, reduced lifespan
- Too cold → Condensation risk, energy waste

**Cooling Methods:**
- **CRAC** (Computer Room Air Conditioning) - Traditional
- **CRAH** (Computer Room Air Handling) - Chilled water
- **In-row cooling** - Modular, close to heat source
- **Liquid cooling** - For high-density environments

##### Humidity Control

**Optimal Humidity:**
- **ASHRAE recommended:** 40-60% RH (Relative Humidity)

**Too Low (<40%):**
- Static electricity → ESD (Electrostatic Discharge) damage

**Too High (>60%):**
- Condensation → Short circuits
- Corrosion

##### Airflow Management

**Best Practices:**
- **Hot aisle / Cold aisle** design
  ```
  Cold Aisle (Front of servers):
  ← ← ← ← ← (Cold air from HVAC)
  
  Hot Aisle (Back of servers):
  → → → → → (Hot air exhausted to HVAC)
  ```
- **Blanking panels** - Cover empty rack spaces
- **Cable management** - Don't block airflow
- **Raised floor** - For underfloor cooling

##### Environmental Monitoring

**Sensors:**
- Temperature sensors (multiple locations)
- Humidity sensors
- Water leak detection (for cooling systems)
- Smoke detectors

**Alerting:**
- SMS/email alerts untuk abnormal conditions
- Integration dengan monitoring system (Nagios, PRTG)
- Escalation policies

**Example Thresholds:**
```
Temperature:
- Warning: >24°C
- Critical: >27°C
- Shutdown: >30°C

Humidity:
- Warning: <35% or >65%
- Critical: <30% or >70%
```

---

## 3. Network Hardening

### Network Device Security

#### Core Network Devices
1. **Switches** - Layer 2 switching, VLAN segmentation
2. **Routers** - Layer 3 routing, WAN connectivity
3. **Firewalls** - Traffic filtering, access control

#### Device Hardening Checklist

```
☐ Change default credentials
☐ Disable unused ports/interfaces
☐ Enable logging
☐ Configure NTP (Network Time Protocol) untuk accurate timestamps
☐ Secure management access (SSH only, disable Telnet/HTTP)
☐ Implement access control lists (ACLs)
☐ Enable port security
☐ Disable unnecessary services (CDP, LLDP on untrusted ports)
☐ Regular firmware updates
☐ Backup configurations
☐ Enable SNMPv3 (disable v1/v2c - plaintext community strings)
```

---

### Network Operations Center (NOC)

#### Definisi
Pusat Operasi Jaringan (*Network Operations Center / NOC*): Lokasi pusat (titik nol) di mana administrator memantau status jaringan, kinerja, dan mendistribusikan pembaruan.

#### NOC Functions
1. **Network Monitoring** - 24/7 monitoring
2. **Incident Management** - Detect dan respond to issues
3. **Performance Management** - Track bandwidth, latency, uptime
4. **Configuration Management** - Centralized device configs
5. **Firmware/Patch Management** - Deploy updates
6. **Documentation** - Network diagrams, runbooks

#### NOC vs SOC

| Aspect | NOC (Network Operations) | SOC (Security Operations) |
|--------|--------------------------|---------------------------|
| **Focus** | Network availability & performance | Security threats & incidents |
| **Monitors** | Uptime, bandwidth, latency | Intrusions, malware, anomalies |
| **Tools** | SNMP, NetFlow, MRTG | SIEM, IDS/IPS, threat intelligence |
| **Incidents** | Outages, performance degradation | Security breaches, attacks |
| **Goals** | Keep network running | Keep network secure |

**Overlap:** Sering digabung jadi combined NOC/SOC.

---

### VLAN (Virtual Local Area Network)

#### Definisi
Cara pengelompokan perangkat dalam sebuah sakelar (*Switch*) LAN secara logis/virtual, bukan berdasarkan koneksi fisik kabel.

#### Mengapa Gunakan VLAN?

##### 1. Segmentation
Isolasi traffic antar departemen.

**Example:**
```
VLAN 10: Finance (sensitive data)
VLAN 20: HR (employee records)
VLAN 30: IT (servers)
VLAN 40: Guest (visitors)

Devices di VLAN 10 tidak bisa langsung communicate dengan VLAN 40
```

##### 2. Security
Prevent lateral movement.

**Example:**
```
Attacker compromise device di Guest VLAN
→ Cannot access Finance VLAN (segmented)
```

##### 3. Performance
Reduce broadcast domains.

**Without VLAN:**
```
100 devices → 1 broadcast domain
Broadcast storm affects all 100 devices
```

**With VLAN:**
```
100 devices → 4 VLANs (25 each)
Broadcast storm affects only 25 devices dalam VLAN yang sama
```

##### 4. Flexibility
Logical grouping tanpa re-cabling.

**Example:**
```
Employee pindah dari Finance ke HR
→ Change port VLAN assignment (configuration only)
→ No physical cable changes needed
```

---

#### VLAN Configuration

**Cisco Switch Example:**
```
! Create VLANs
vlan 10
 name Finance
vlan 20
 name HR
vlan 30
 name IT

! Assign ports to VLANs
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20

! Trunk port (carry multiple VLANs between switches)
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
```

---

#### VLAN Security Best Practices

```
✅ Don't use VLAN 1 (default VLAN - often attacked)
✅ Disable DTP (Dynamic Trunking Protocol) - prevent VLAN hopping
✅ Use dedicated management VLAN
✅ Implement Private VLANs (PVLAN) untuk stricter isolation
✅ Enable port security (limit MAC addresses per port)
✅ Use 802.1X authentication
```

**VLAN Hopping Attack Prevention:**
```
! Disable DTP
interface FastEthernet0/1
 switchport mode access
 switchport nonegotiate

! Explicitly set native VLAN (dan jangan gunakan VLAN 1)
interface GigabitEthernet0/1
 switchport trunk native vlan 999
```

---

### Modern Network Devices

#### VoIP (Voice over IP)

##### Security Concerns
- **Eavesdropping** - Sniff voice traffic
- **Toll fraud** - Unauthorized calls (costly!)
- **DoS** - Flood VoIP server
- **SPIT** (Spam over Internet Telephony) - Robocalls

##### VoIP Security Measures

**Network Segmentation:**
```
Voice VLAN (separate from data VLAN)
→ QoS priority untuk voice traffic
→ Isolasi dari data network attacks
```

**Encryption:**
- SRTP (Secure Real-time Transport Protocol) - Encrypt voice
- TLS - Encrypt signaling

**Authentication:**
- SIP authentication (prevent unauthorized calls)
- 802.1X network access control

**Firewall Rules:**
- Allow only necessary SIP/RTP ports
- Geo-blocking (block calls dari high-risk countries)

---

#### IP Cameras

##### Security Concerns
- **Default credentials** - admin/admin (often unchanged!)
- **Unpatched firmware** - Vulnerabilities
- **Public exposure** - Cameras accessible dari internet
- **Privacy** - Unauthorized viewing

##### IP Camera Security

**Change Default Credentials:**
```
❌ Username: admin, Password: admin
✅ Username: camsec_admin_2026, Password: C@m$3cUr3!P@ss2026
```

**Firmware Updates:**
```
☐ Check vendor website quarterly
☐ Apply security patches
☐ Subscribe to vendor security bulletins
```

**Network Segmentation:**
```
Cameras di isolated VLAN
→ No internet access
→ Access only from NVR (Network Video Recorder)
```

**Disable UPnP:**
```
UPnP can auto-open firewall ports
→ Potential exposure to internet
→ Disable unless absolutely needed
```

---

#### Video Conferencing

##### Security Concerns
- **Zoombombing** - Unauthorized participants crash meetings
- **Eavesdropping** - Intercept video/audio
- **Screen sharing leaks** - Accidental sensitive info

##### Video Conferencing Security

**Meeting Security:**
```
✅ Use meeting passwords
✅ Enable waiting room
✅ Lock meeting after all participants joined
✅ Don't share meeting links publicly
✅ Use unique meeting IDs (not personal meeting ID)
```

**Participant Control:**
```
✅ Disable screen sharing untuk participants (host only)
✅ Mute all on entry
✅ Disable file transfer
✅ Remove disruptive participants
```

**Encryption:**
```
✅ Enable end-to-end encryption (if available)
✅ Verify encryption indicator during call
```

---

#### IoT (Internet of Things)

##### Definisi
Sektor teknologi yang menggunakan perangkat dan sensor cerdas (seperti termostat pintar, sensor suhu, lampu, dll.) yang terhubung ke jaringan untuk otomasi dan pemantauan lingkungan.

##### IoT Devices Examples
- Smart thermostats (Nest, Ecobee)
- Smart bulbs (Philips Hue)
- Smart locks
- Sensors (temperature, humidity, motion)
- Smart plugs
- IP cameras (sudah dijelaskan)
- Fitness trackers
- Smart TVs
- Home assistants (Alexa, Google Home)

##### IoT Security Challenges

**Massive Attack Surface:**
```
Traditional: 100 workstations + 10 servers = 110 devices
IoT: Add 500 sensors, cameras, smart devices = 610 devices!
```

**Weak Security:**
- Default credentials (seldom changed)
- No firmware updates
- Weak/no encryption
- Limited processing power (sulit implement strong security)

**Privacy Concerns:**
- Always listening (voice assistants)
- Location tracking
- Behavior monitoring

---

##### IoT Security Best Practices

**1. Network Segmentation**
```
IoT VLAN → Isolated dari corporate network

Corporate Network (VLAN 10): Workstations, servers
IoT Network (VLAN 50): Smart devices
Guest Network (VLAN 40): Visitors

IoT devices CANNOT access corporate network
```

**2. Change Default Credentials**
```
EVERY IoT device:
☐ Change default username/password
☐ Disable default accounts if possible
☐ Use strong, unique passwords
```

**3. Firmware Updates**
```
☐ Enable auto-update (if trustworthy vendor)
☐ Manual check monthly (if no auto-update)
☐ Retire devices that no longer receive updates
```

**4. Disable Unnecessary Features**
```
☐ Disable UPnP
☐ Disable remote access (jika tidak perlu)
☐ Disable Bluetooth (jika tidak digunakan)
☐ Disable cloud features (jika bisa local-only)
```

**5. Firewall Rules**
```
Inbound:
- Block ALL from internet to IoT VLAN
- Allow only management from specific admin workstation

Outbound:
- Allow only necessary cloud services (if needed)
- Block all other internet access
```

**6. Monitor Traffic**
```
Anomaly detection:
- Smart bulb shouldn't upload gigabytes of data!
- Temperature sensor shouldn't scan network!
- Smart lock shouldn't connect to random IPs!
```

**7. Procurement Policy**
```
Before buying IoT devices:
☐ Check vendor security track record
☐ Verify firmware update support
☐ Check privacy policy
☐ Prefer devices dengan local control (not cloud-dependent)
☐ Avoid cheap, unknown brands
```

---

## 4. Physical Security

### Access Control

#### Perimeter Security

##### Fencing
- **Height:** 2-3 meters minimum
- **Material:** Chain-link, concrete wall, reinforced steel
- **Top:** Barbed wire atau razor wire

**Zones:**
```
Public area
  ↓ (Fence + Gate)
Controlled area (parking lot)
  ↓ (Fence + Access control)
Restricted area (building)
  ↓ (Badge access)
Highly restricted (server room)
```

##### Gates
- **Vehicle gates** - Barrier arms, bollards
- **Pedestrian gates** - Turnstiles, revolving doors
- **Access control** - Card readers, intercoms

##### Lighting
- **Purpose:** Deter intruders, help CCTV
- **Coverage:** Perimeter, entry points, parking
- **Type:** LED (energy efficient, bright)

---

#### Building Access

##### Biometrics
Metode keamanan yang mengenali ciri fisik atau perilaku seseorang.

**Types:**

###### Physiological Biometrics

**Fingerprint:**
- **Accuracy:** High
- **Cost:** Low-Medium
- **Speed:** Fast
- **Hygiene:** Contact-based (concern di COVID era)
- **Use case:** Most common (offices, phones)

**Iris/Retina Scan:**
- **Accuracy:** Very high
- **Cost:** High
- **Speed:** Medium
- **Hygiene:** Contactless
- **Use case:** High-security facilities

**Facial Recognition:**
- **Accuracy:** Medium-High (improving)
- **Cost:** Medium
- **Speed:** Fast
- **Hygiene:** Contactless
- **Use case:** Airports, surveillance

**Hand Geometry:**
- **Accuracy:** Medium
- **Cost:** Medium
- **Speed:** Fast
- **Hygiene:** Contact-based
- **Use case:** Time & attendance

**Vein Pattern (Palm/Finger):**
- **Accuracy:** Very high
- **Cost:** High
- **Speed:** Medium
- **Hygiene:** Contactless
- **Use case:** Healthcare, banking

###### Behavioral Biometrics

**Voice Recognition:**
- **Accuracy:** Medium
- **Cost:** Low
- **Speed:** Fast
- **Use case:** Phone authentication

**Signature Dynamics:**
- **Accuracy:** Medium
- **Cost:** Medium
- **Speed:** Medium
- **Use case:** Document signing

**Keystroke Dynamics:**
- **Accuracy:** Low-Medium
- **Cost:** Low (software only)
- **Speed:** Continuous
- **Use case:** Continuous authentication

**Gait Analysis:**
- **Accuracy:** Medium
- **Cost:** High
- **Speed:** Medium
- **Use case:** Surveillance, identity verification at distance

**Biometric Concerns:**
```
❌ False Acceptance Rate (FAR) - Attacker accepted
❌ False Rejection Rate (FRR) - Legitimate user rejected
❌ Privacy - Biometric data permanent (can't change like password)
❌ Spoofing - Fake fingerprints, photos
```

**Multi-Factor with Biometrics:**
```
✅ Biometric + PIN
✅ Biometric + Badge
✅ Biometric + Location (geofencing)
```

---

##### Badge/Card Access

**Types:**

**Magnetic Stripe Cards:**
- **Tech:** Magnetic strip (like credit cards)
- **Security:** ⚠️ Low (easy to clone)
- **Cost:** Very low
- **Use case:** Legacy systems, low-security

**Proximity Cards (Prox Cards):**
- **Tech:** RFID, short range (~5-10cm)
- **Security:** ⚠️ Medium (can be cloned)
- **Cost:** Low
- **Use case:** Common dalam offices

**Smart Cards:**
- **Tech:** Embedded chip, crypto capabilities
- **Security:** ✅ High
- **Cost:** Medium-High
- **Use case:** Government, military, high-security

**Mobile Access:**
- **Tech:** Smartphone (NFC, Bluetooth)
- **Security:** ✅ High (if implemented correctly)
- **Cost:** Low (menggunakan existing phones)
- **Use case:** Modern offices, hotels

**Badge Best Practices:**
```
✅ Visible badge requirement (so dapat identify unauthorized persons)
✅ Photo on badge
✅ Expiration date
✅ Color-coding (visitor vs employee vs contractor)
✅ Regular audits (deactivate terminated employees IMMEDIATELY)
✅ Report lost badges (deactivate old, issue new)
✅ Anti-passback (prevent sharing badges)
```

---

#### Mantrap / Airlock
- **Design:** Two doors, only one dapat open at a time
- **Purpose:** Prevent tailgating, force authentication
- **Use case:** Data centers, high-security areas

```
Outside → Door 1 → [Mantrap chamber] → Door 2 → Inside

Process:
1. User badge at Door 1
2. Door 1 opens, user enters chamber
3. Door 1 closes (verify only one person via weight sensor)
4. User badge at Door 2
5. Door 2 opens, user enters secure area
```

---

### Surveillance

#### CCTV (Closed-Circuit Television)

**Camera Types:**

**Dome Cameras:**
- **Form factor:** Dome-shaped
- **Visibility:** Less obvious direction
- **Tampering:** Harder to tamper (enclosed)
- **Use case:** Indoor, general surveillance

**Bullet Cameras:**
- **Form factor:** Cylindrical
- **Visibility:** Obvious (deterrent effect)
- **Range:** Long-range (zoom lenses)
- **Use case:** Outdoor, perimeter

**PTZ (Pan-Tilt-Zoom) Cameras:**
- **Movement:** Remote control pan/tilt/zoom
- **Coverage:** Wide area dengan single camera
- **Cost:** High
- **Use case:** Large areas, active monitoring

---

**Camera Features:**

**Resolution:**
- 720p - ⚠️ Low (outdated)
- 1080p (2MP) - ✅ Acceptable
- 4K (8MP) - ✅ Best (detail untuk facial recognition)

**Night Vision:**
- IR LEDs - Infrared illumination
- Low-light sensors - Starlight cameras

**Analytics:**
- Motion detection
- Facial recognition
- License plate recognition (LPR)
- Perimeter intrusion detection
- People counting

**Storage:**
```
Calculate storage:
- Cameras: 16
- Resolution: 1080p
- FPS: 15
- Compression: H.264
- Bitrate: ~2 Mbps per camera
- Retention: 30 days

Storage = (16 cameras × 2 Mbps × 3600 sec/hr × 24 hr × 30 days) / 8 bits/byte
        ≈ 10 TB
```

**CCTV Best Practices:**
```
✅ Cover all entry/exit points
✅ Adequate lighting
✅ Redundant storage (RAID, backup)
✅ Secure CCTV network (separate VLAN)
✅ Restricted access to recordings
✅ Retention policy (legal requirements)
✅ Signage (notify recording - legal/privacy)
```

---

#### Security Guards

**Functions:**
- Access control (verify IDs)
- Patrols (deter intruders)
- Monitoring (CCTV, alarms)
- Incident response
- Customer service (directions, assistance)

**Advantages:**
- ✅ Human judgment (cameras can't)
- ✅ Deterrent effect
- ✅ Immediate response

**Disadvantages:**
- ❌ Expensive (24/7 coverage)
- ❌ Human error
- ❌ Fatigue (long shifts)

**Technology Integration:**
```
Guards + CCTV = More effective
Guards + Access logs = Audit trail
Guards + Alarm systems = Rapid response
```

---

### Asset Tracking

#### RFID (Radio Frequency Identification)

##### Definisi
Teknologi yang menggunakan gelombang radio dan *tag* (label) kecil pada barang fisik untuk melacak posisi atau inventaris.

##### Components

**RFID Tags:**
- **Passive tags** - No battery, powered by reader (cheap, short range ~1-3m)
- **Active tags** - Battery-powered (expensive, long range ~100m)
- **Semi-passive** - Battery for chip, powered by reader untuk transmit

**RFID Readers:**
- Fixed readers (mounted di doorways, loading docks)
- Handheld readers (inventory audits)

**Backend System:**
- Database untuk track tag IDs
- Integration dengan inventory management

---

##### Use Cases

**Asset Tracking:**
```
IT Assets:
- Laptops: RFID tag attached
- Readers di exit doors
- Alert jika laptop keluar building tanpa authorization
```

**Inventory Management:**
```
Warehouse:
- Products dengan RFID tags
- Forklift dengan RFID reader
- Automatic inventory update saat movement
```

**Access Control:**
```
Employee badges dengan RFID
→ Tap to enter building
→ Log entry/exit times
```

**Library:**
```
Books dengan RFID tags
→ Self-checkout stations
→ Anti-theft gates
```

---

##### RFID Security Concerns

**Cloning:**
```
Attacker dengan reader dapat copy RFID tag
→ Clone tag to blank RFID card
→ Unauthorized access
```

**Eavesdropping:**
```
Attacker intercept RFID transmission
→ Capture tag data
→ Replay attack
```

**Tracking:**
```
Privacy concern: RFID tags readable without consent
→ Track individuals' movements
→ Inventory personal belongings
```

---

##### RFID Security Measures

**Encryption:**
```
✅ Encrypted communication between tag and reader
✅ Challenge-response authentication
```

**Shielding:**
```
✅ RFID-blocking wallets/sleeves (Faraday cage)
✅ Shielded areas untuk prevent unauthorized reads
```

**Access Control:**
```
✅ Limit reader placement
✅ Monitor reader access logs
✅ Deactivate tags when item sold/transferred
```

**Kill Command:**
```
✅ Permanently disable tag after checkout (retail)
✅ Prevent post-sale tracking
```

---

#### Barcode/QR Code

**Comparison:**

| Feature | Barcode | QR Code | RFID |
|---------|---------|---------|------|
| **Data Capacity** | Limited (20-25 chars) | High (4000+ chars) | Medium |
| **Read Distance** | Contact/close | Close (~30cm) | Far (1-100m) |
| **Line of Sight** | Required | Required | Not required |
| **Read Speed** | Slow (one at a time) | Fast | Very fast (multiple tags) |
| **Cost** | Very low | Very low | Medium-High |
| **Durability** | Low (printed) | Low (printed) | High (embedded chip) |

**Use Case Selection:**
```
Simple products, low cost → Barcode
Need more data, still cheap → QR Code
Need bulk read, tracking, automation → RFID
```

---

## Poin-poin Penting

1. **Host Hardening = Defense in Depth**
   - Remove unnecessary software
   - Disable unnecessary services
   - Patch management critical
   - Antimalware + firewall + HIDS

2. **Secure Remote Access = SSH/SCP, NOT Telnet/FTP**
   - Disable Telnet/FTP immediately
   - Use SSH key authentication
   - Enable 2FA untuk admin accounts
   - Change default SSH port (optional)

3. **Privileged Accounts = High-Value Targets**
   - Separate admin and user accounts
   - Just-in-Time access
   - MFA mandatory
   - Session recording for audit

4. **Server Physical Security Matters**
   - UPS + Generator untuk power
   - HVAC untuk temperature/humidity
   - Environmental monitoring dengan alerts
   - Dual power feeds untuk redundancy

5. **Network Segmentation = Key Security**
   - VLAN untuk isolate departments
   - Separate VLAN untuk IoT devices
   - Separate VLAN untuk guests
   - Inter-VLAN traffic via firewall

6. **IoT = Weakest Link**
   - Default credentials epidemic
   - Firmware updates rare
   - Isolate di separate VLAN
   - Monitor untuk anomaly traffic

7. **Physical Security = First Line of Defense**
   - Layered approach (fencing → badge → biometric)
   - CCTV untuk deterrence and forensics
   - Guards untuk human judgment
   - Mantrap untuk prevent tailgating

8. **Biometrics = Convenient but Permanent**
   - Can't change fingerprint (vs password)
   - Use as part of MFA, not sole factor
   - Privacy concerns
   - Spoofing risks

9. **RFID = Powerful but Privacy Risk**
   - Track assets efficiently
   - Can be cloned/eavesdropped
   - Use encryption and access control
   - Consider privacy implications

10. **Defense in Depth Across All Layers**
    ```
    Physical → Network → Host → Application → Data
    (Each layer = independent security controls)
    ```

---

## Diagram: Comprehensive Security Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   PHYSICAL SECURITY                      │
│  Fence → Gate → Guard → Badge → Biometric → Mantrap    │
│                         ↓                                │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                   NETWORK SECURITY                       │
│         Internet → Firewall → Router → Switch            │
│                                                          │
│  VLAN 10: Corporate (workstations, servers)             │
│  VLAN 20: Guest (visitors)                              │
│  VLAN 30: IoT (sensors, cameras)                        │
│  VLAN 40: Management (admin access)                     │
│                         ↓                                │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                    HOST SECURITY                         │
│  OS Hardening + Antimalware + Firewall + HIDS           │
│  Patch Management + Encryption + Backup                 │
│                         ↓                                │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                 APPLICATION SECURITY                     │
│  Secure Coding + Input Validation + WAF                 │
│                         ↓                                │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                    DATA SECURITY                         │
│  Encryption (at rest, in transit) + DLP + Backup        │
└─────────────────────────────────────────────────────────┘

Supporting:
- NOC: 24/7 monitoring (network availability)
- SOC: 24/7 monitoring (security threats)
- SIEM: Centralized logging and correlation
- Incident Response Team: Ready untuk respond
```

---

## Referensi
- [1-26] Materi kuliah Keamanan Siber Bab 7
