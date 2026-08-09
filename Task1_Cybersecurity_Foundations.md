# Task 1 — Foundation & Environment Setup
**Cybersecurity Lab: Days 1–12**

This document covers all six sections of Task 1: Cybersecurity Basics, Lab Environment Setup, Linux Fundamentals, Networking Basics, Cryptography Basics, and Tool Familiarization. Use it as your working notes and Linux cheat-sheet for your GitHub repo.

---

## 1. Cybersecurity Basics

### The CIA Triad
The three pillars every security control is designed to protect:

| Principle | Meaning | Broken By | Example Control |
|---|---|---|---|
| **Confidentiality** | Only authorized people can see the data | Data leaks, eavesdropping | Encryption, access control |
| **Integrity** | Data isn't altered without authorization | Tampering, corruption | Hashing, checksums, digital signatures |
| **Availability** | Systems/data are accessible when needed | DDoS, hardware failure | Redundancy, backups, load balancing |

### Threat Types

| Threat | What it does | Typical defense |
|---|---|---|
| **Phishing** | Tricks users into revealing credentials via fake emails/sites | User training, email filtering, MFA |
| **Malware** | Malicious software (viruses, worms, trojans, spyware) | AV/EDR, patching, sandboxing |
| **DDoS** | Floods a service with traffic to make it unavailable | Rate limiting, CDNs, traffic scrubbing |
| **SQL Injection** | Injects malicious SQL through unsanitized input fields | Parameterized queries, input validation |
| **Brute Force** | Repeatedly guesses passwords/keys | Account lockout, rate limiting, strong passwords, MFA |
| **Ransomware** | Encrypts victim data and demands payment | Backups, patching, endpoint protection |

### Attack Vectors

- **Social Engineering** — manipulating people (phishing, pretexting, baiting, tailgating) rather than exploiting technical flaws.
- **Wireless Attacks** — rogue access points, WPA2 handshake cracking, deauthentication attacks, evil twin APs.
- **Insider Threats** — malicious or negligent actions by employees/contractors who already have legitimate access.

---

## 2. Lab Environment Setup

**Goal:** an isolated network with one attacker VM and one or more vulnerable target VMs, so nothing you do touches your real network or the internet.

### Step-by-step

1. **Install a hypervisor**
   - VirtualBox: https://www.virtualbox.org/wiki/Downloads
   - or VMware Workstation Player: https://www.vmware.com/products/workstation-player.html

2. **Install Kali Linux (attacker machine)**
   - Download the pre-built VirtualBox/VMware image from https://www.kali.org/get-kali/#kali-virtual-machines (fastest option — no manual OS install needed).
   - Import the `.ova`/`.vmx` into your hypervisor.
   - Default credentials on newer images: `kali` / `kali` (change immediately).

3. **Install a target machine**
   - **Metasploitable2** (intentionally vulnerable Linux server): https://sourceforge.net/projects/metasploitable/
   - **DVWA** (Damn Vulnerable Web App) — can be installed on Metasploitable2 or as its own VM/Docker container: https://github.com/digininja/DVWA

4. **Configure a private/isolated network**
   - In VirtualBox: `File → Host Network Manager` → create a Host-Only network (e.g. `vboxnet0`).
   - Set **both** the Kali VM and the target VM's network adapter to **Host-Only Adapter** using that network.
   - This means the VMs can talk to each other and your host, but **cannot** reach the internet or your home LAN — critical for safely running attacks.
   - Verify connectivity: from Kali, `ping <target-IP>` should succeed; a public IP ping should fail (confirms isolation).

5. **Snapshot both VMs** once set up, so you can always roll back after testing an exploit.

### Deliverable for this section
Take screenshots of: Kali desktop, Metasploitable2/DVWA login screen, and a successful `ping` between the two over the host-only network.

---

## 3. Linux Fundamentals — Cheat Sheet

### File System Navigation
```bash
pwd                     # print working directory
ls                       # list files
ls -la                   # list all files, including hidden, long format
cd /path/to/dir          # change directory
cd ..                    # go up one level
cd ~                     # go to home directory
find / -name "filename"  # search for a file
```

### File & Directory Permissions
```bash
ls -l file.txt            # view permissions (e.g. -rwxr-xr-x)
chmod 755 file.sh          # rwx for owner, r-x for group/others
chmod +x script.sh         # make executable
chown user:group file.txt  # change ownership
chown -R user:group dir/   # recursive ownership change
```
Permission digits: `4 = read, 2 = write, 1 = execute` (sum them per owner/group/other).

### Package Management
```bash
apt update                  # refresh package index
apt upgrade                 # upgrade installed packages
apt install <package>       # install a package
apt remove <package>        # remove a package
dpkg -l                     # list installed packages
dpkg -i package.deb         # install a local .deb file
```

### Networking Commands
```bash
ifconfig                   # show network interfaces (or `ip a` on newer systems)
ping <host>                 # test reachability
netstat -tulnp               # show listening ports and processes
traceroute <host>            # trace the network path to a host
```

---

## 4. Networking Basics

### OSI Model (7 layers, top to bottom)

| # | Layer | Function | Example |
|---|---|---|---|
| 7 | Application | User-facing services | HTTP, FTP, DNS |
| 6 | Presentation | Data formatting/encryption | SSL/TLS, JPEG |
| 5 | Session | Manages sessions/connections | NetBIOS, RPC |
| 4 | Transport | End-to-end delivery, reliability | TCP, UDP |
| 3 | Network | Logical addressing, routing | IP, ICMP |
| 2 | Data Link | Physical addressing, framing | Ethernet, MAC |
| 1 | Physical | Raw bit transmission | Cables, radio |

### TCP/IP Suite
A simplified 4-layer model mapped to the internet: **Application → Transport (TCP/UDP) → Internet (IP) → Network Access**. TCP is connection-oriented and reliable (3-way handshake: SYN, SYN-ACK, ACK); UDP is connectionless and fast, with no delivery guarantee.

### DNS & HTTP/HTTPS
- **DNS** resolves domain names to IP addresses via a hierarchy of root, TLD, and authoritative name servers.
- **HTTP** is stateless, plaintext; **HTTPS** wraps HTTP in TLS for encryption, integrity, and server authentication (via certificates).
- TLS handshake (simplified): client hello → server hello + certificate → key exchange → encrypted session begins.

### IP Addressing, Subnetting, NAT
- IPv4 address: 32 bits, written as 4 octets (e.g. `192.168.1.10`).
- Subnet mask defines network vs. host portion (e.g. `/24` = `255.255.255.0` = 256 addresses, 254 usable hosts).
- Private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- **NAT** (Network Address Translation) lets many private IPs share one public IP for internet access — this is how your home router works.

---

## 5. Cryptography Basics

### Symmetric vs Asymmetric Encryption

| | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared secret key | Public/private key pair |
| Speed | Fast | Slower |
| Use case | Bulk data encryption | Key exchange, digital signatures |
| Examples | AES, ChaCha20 | RSA, ECC |

### Hashing
A one-way function that turns data into a fixed-length digest. Used for integrity checks, not encryption (not reversible).
- **MD5** — 128-bit, now considered broken/insecure (collisions found).
- **SHA-256** — 256-bit, part of the SHA-2 family, current standard for most integrity/security uses.

### Digital Certificates & SSL/TLS
A certificate binds a public key to an identity (e.g. a domain), signed by a trusted Certificate Authority (CA). SSL/TLS uses this to let a client verify it's talking to the real server before encrypting traffic.

### Hands-on: OpenSSL Commands

**Symmetric encryption/decryption (AES-256):**
```bash
# Encrypt a file
openssl enc -aes-256-cbc -salt -in message.txt -out message.enc

# Decrypt it
openssl enc -aes-256-cbc -d -in message.enc -out message_decrypted.txt
```

**Generate an RSA key pair (asymmetric):**
```bash
openssl genrsa -out private.pem 2048
openssl rsa -in private.pem -pubout -out public.pem
```

**Encrypt/decrypt with RSA:**
```bash
openssl rsautl -encrypt -pubin -inkey public.pem -in message.txt -out message.enc
openssl rsautl -decrypt -inkey private.pem -in message.enc -out message_decrypted.txt
```

**Hashing:**
```bash
md5sum file.txt
sha256sum file.txt
```

---

## 6. Tool Familiarization

| Tool | Purpose | Basic command |
|---|---|---|
| **Wireshark** | GUI packet capture/analysis — inspect traffic on the wire | Launch GUI, select interface, apply filter e.g. `http` |
| **Nmap** | Network/port scanner, host discovery | `nmap -sV -A <target-IP>` |
| **Burp Suite** | Intercepting web proxy for testing web apps (pairs well with DVWA) | Configure browser proxy to `127.0.0.1:8080`, intercept requests |
| **Netcat** | Swiss-army knife for TCP/UDP connections, port testing, banner grabbing | `nc -nv <target-IP> <port>` |

**Suggested first exercises on your isolated lab network:**
1. Run `nmap -sV <Metasploitable-IP>` from Kali and note open ports/services.
2. Start a Wireshark capture, then `ping` the target — observe the ICMP packets.
3. Browse to DVWA through Burp Suite's proxy and inspect a login request.
4. Use `nc -lvp 4444` on Kali and connect to it from the target with `nc <Kali-IP> 4444` to test raw connectivity.

---

