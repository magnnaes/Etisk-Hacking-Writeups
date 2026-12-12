# IIK3100 Ethical Hacking – CTF Write-ups

Write-ups from **IIK3100 Ethical Hacking** (NTNU Gjøvik, autumn 2026), by Magnus Næs.

They cover 37 solved challenges in OSINT, web exploitation, network enumeration, cryptography, binary exploitation, steganography and digital forensics. For each challenge I documented the method and the reasoning behind it, along with the flag, so that the approach can be reproduced.

> All active testing was done against course-provided targets: the course CTF platform and isolated lab VMs on a host-only network. OSINT tasks that asked for passive recon were solved with passive sources only (Shodan, FOFA, search engines, WHOIS, public metadata).

## Reports

| Report | Contents |
|---|---|
| [Task Report](reports/IIK3100-Task-Report.pdf) | 25 of 32 home tasks completed: OSINT, Web, Network, Crypto |
| [Final Task Report](reports/IIK3100-Final-Task-Report.pdf) | 12 of 15 final CTF challenges completed (850 points) |

The individual write-ups for the home tasks are also available as separate documents in [`writeups/`](writeups/).

## Highlights – detection and analysis

These are the challenges closest to defensive and SOC work: reading traffic and logs, correlating evidence, and understanding an attack chain from start to finish.

| Challenge | What it shows | Where |
|---|---|---|
| **Reconstruction** | PCAP analysis in Wireshark: reconstructed an attack chain from ARP sweep to Nmap service scan (identified through NSE artefacts) to vsFTPd 2.3.4 backdoor login | Final report, 3.12 |
| **ShadowCorp Breach** | Insider investigation: treated an automated AI verdict as a hypothesis, then correlated network, badge, access-log and file-manifest evidence into a timeline that pointed to a different person | Final report, 3.6 |
| **Open Box** | Full chain against a lab VM: discovery, full port scan, NSE vuln scan, anonymous SMB share access, credential leak, credential reuse, root over SSH, with root cause identified | Task report, 3.3.5 · [docx](writeups/network/Open_Box.docx) |
| **Shadow DNS** | Split-horizon DNS enumeration across zones: PTR and SOA correlation to reach hidden records, while avoiding decoy data | Final report, 3.3 |
| **QueryTrace** | Forensics on a database whose evidence changes with analyst interaction | Final report, 3.9 |
| **SecureAuth** | Reversing a hardened daemon to find a logic backdoor in the rate limiter's "degraded mode", and telling the decoy flag apart from the real one | Final report, 3.8 |

## Index

### Task Report – home tasks

**OSINT** – [`writeups/osint/`](writeups/osint/)
Bazaar in Bergen · Behind CloudFlare · Earth Book/RSA · Finding Routes · LinkedIn Hacker · Presentation · Rocky/RED · Sharing is not Caring

**Web** – [`writeups/web/`](writeups/web/)
Source Inspection · Encoded Secret · Protocol Forensics · Authentication Bypass (SQLi) · Session Analysis · Object Traversal (IDOR) · Script Injection (XSS) · Request Forgery (CSRF) · Path Traversal · SQL Injection (UNION) · XXE Injection

**Network** – [`writeups/network/`](writeups/network/)
CUPS · Finding SSH · Relying on Internet Chat (IRC) · SMB Enumeration · Open Box

**Crypto** – [`writeups/crypto/`](writeups/crypto/)
Caesar's Column (Caesar + columnar transposition, brute-forced and scored in Python)

### Final Task Report – final CTF

Presentation 2.0 (OSINT) · Clicking in the middle of nowhere (OSINT/geolocation) · Shadow DNS · Apex API (JWT algorithm confusion) · GhostProtocol v3.0 (format string + stack overflow) · ShadowCorp Breach · CryptoWatch (X.509 extension + XOR) · SecureAuth · QueryTrace · What the Caterpillar is Hiding (LSB steganography) · PHP2Shell in NTNU (passive Shodan recon) · Reconstruction (PCAP)

## Tools used

Nmap (NSE scripts) · Wireshark · Burp Suite · Metasploit (auxiliary modules) · arp-scan · exiftool · CyberChef · zsteg · checksec / objdump · pwntools · Python · Shodan / FOFA · Kali Linux · VirtualBox

## Note on AI assistance

As stated in the reports, some helper scripts were written with an AI tool, for example the pwntools automation and the JWT forging script. The analysis, the attack paths and the conclusions are my own.
