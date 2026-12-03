# Lab 6: Network Scanning Packet Analysis
My Lab 6 Findings and report on Network Scanning &amp; Packet Analysis

**Course / Module:** Chapter 4 / Week 7 — Scanning (`VA_Week7_Scanning.pdf`)  
**Environment:** Kali Linux (`kali@kali`), Nmap 7.99, Metasploit Framework (`msfconsole`), `tshark` / `strings` / `curl` / `base64`

## Evidence Index

| ID | Screenshot / Evidence File | Scope / Tool | Key Finding |
| :--- | :--- | :--- | :--- |
| E1 | `WhatsApp Image 2026-12-04 at 12.28.37 AM.jpeg` | Nmap (`-sV`, `-v`) on `localhost:8000` | Detected `8000/tcp` open running `SimpleHTTPServer 0.6 (Python 3.14.7)`; `-v` logged SYN Stealth Scan |
| E2 | `WhatsApp Image 2026-12-04 at 12.28.37 AM (1).jpeg` | Nmap (`-sT` on `localhost:8000`, `-p 1-100` on `scanme.nmap.org`) | TCP Connect scan confirmed `8000/tcp` open; `scanme.nmap.org` (`45.33.32.156`) showed `22/tcp` and `80/tcp` open, `21/53/85/90/tcp` closed, and 94 ports filtered |
| E3 | `WhatsApp Image 2026-12-04 at 12.28.37 AM (2).jpeg` | Nmap (`-p 1-1000` on `scanme.nmap.org`) | SYN Stealth Scan in progress (~35.36% done); noted retransmission cap warning (`10`) on `45.33.32.156` |
| E4 | `WhatsApp Image 2026-12-04 at 12.36.41 AM.jpeg` | Metasploit (`auxiliary/scanner/portscan/syn`) | Scanned `127.0.0.1` on `lo`, port `8000`, `THREADS 20` (`100% complete`) |
| E5 | `WhatsApp Image 2026-12-04 at 1.23.48 AM.jpeg` | `packet1.pcap` ICMP echo reply + `base64 -d` | Extracted 28-byte Base64 payload `U1VDVEYyMDIze2FpX2lzX2Nvb2x9` and decoded it to `SUCTF2023{ai_is_cool}` |
| E6 | `WhatsApp Image 2026-12-04 at 1.28.17 AM.jpeg` | `packet2.pcap` FTP session + `strings` | Captured FTP transfer of `global_thermonuclear_war.gamerules.txt` (29 bytes) and extracted `https://tinyurl.com/yr5zprz4` |
| E7 | `WhatsApp Image 2026-12-04 at 1.32.40 AM.jpeg` | `curl -sIL https://tinyurl.com/yr5zprz4` | Observed HTTP `301` redirect to Google Doc `https://docs.google.com/document/d/1C_Poetm93Mxbb0pZxbBB0z0b1881x_LxRlthacLYbuc/edit?usp=share_link` |
| E8 | `WhatsApp Image 2026-12-04 at 1.32.41 AM.jpeg` | Google Docs HTTP/2 `200` response headers | Captured response headers (`content-type: text/html; charset=utf-8`, CSP, `reporting-endpoints`) for the redirected document |
| E9 | `WhatsApp Image 2026-12-04 at 1.32.41 AM (1).jpeg` / `WhatsApp Image 2026-12-04 at 1.40.48 AM.jpeg` | Browser view ("Club Tux") & 12-glyph artifact | Document titled **Club Tux** displays the 12-glyph symbol sequence (`□`, circle-in-partial-box, boxed `×`, `┘`, `└`, `⊓`, `┌`, boxed `×`, `┘`, `┘`, circle-in-partial-box, `┘`) |

## Lab A: Nmap Scanning

### Local HTTP Service (`localhost:8000`)
* Ran `nmap -sV -p 8000 localhost` (`E1`), identifying `8000/tcp` as `open` (`http`, `SimpleHTTPServer 0.6 (Python 3.14.7)`).
* Ran `nmap -v -p 8000 localhost` (`E1`), showing verbose output for the SYN Stealth Scan (`0.08s` scan duration, `8000/tcp` listed as `http-alt`).
* Ran `nmap -sT -p 8000 localhost` (`E2`), completing a full TCP connect scan against port `8000` (`0.02s` duration).

![Nmap -sV and -v on localhost:8000](WhatsApp%20Image%202026-12-04%20at%2012.28.37%20AM.jpeg)
![Nmap -sT on localhost:8000 and -p 1-100 on scanme.nmap.org](WhatsApp%20Image%202026-12-04%20at%2012.28.37%20AM%20(1).jpeg)

### External Target (`scanme.nmap.org` / `45.33.32.156`)
* Ran `nmap -p 1-100 scanme.nmap.org` (`E2`), reporting `22/tcp` (`ssh`) and `80/tcp` (`http`) `open`, `21/tcp`, `53/tcp`, `85/tcp`, and `90/tcp` `closed`, and `94` ports `filtered` (no response).
* Ran `nmap -p 1-1000 scanme.nmap.org` (`E3`), capturing an active SYN Stealth Scan progress snapshot at `35.36%` (`0:01:33` elapsed) along with a warning that `45.33.32.156` hit the retransmission cap (`10`) on a port.

![Nmap -p 1-1000 scan in progress on scanme.nmap.org](WhatsApp%20Image%202026-12-04%20at%2012.28.37%20AM%20(2).jpeg)

## Lab B: Metasploit SYN Port Scanner

* Launched `sudo msfconsole -q` and selected `auxiliary/scanner/portscan/syn` (`E4`).
* Configured `set RHOSTS 127.0.0.1`, `set INTERFACE lo`, `set PORTS 8000`, and `set THREADS 20`, then executed `run`, completing the scan (`100% complete`) against the local listener (`E4`).

![Metasploit auxiliary/scanner/portscan/syn on 127.0.0.1:8000](WhatsApp%20Image%202026-12-04%20at%2012.36.41%20AM.jpeg)

## Lab C: Packet Capture & Artifact Investigation

### 1. ICMP Payload Extraction (`packet1.pcap`)
* Inspected an ICMP Echo Reply (`Type: 0`, `Code: 0`, `172.24.20.31 -> 171.64.20.62`) containing a 28-byte ASCII payload (`E5`):
  ```text
  U1VDVEYyMDIze2FpX2lzX2Nvb2x9

Plaintext: SUCTF2023{ai_is_cool}

The FTP Session & URL Extraction packet2.pcap

Inspected the FTP control exchange between 172.24.20.31 and 171.64.20.62 (E6), which switched to binary transfer (200 Type is set), checked SIZE global_thermonuclear_war.gamerules.txt (213 29), entered passive mode (227 Entering Passive Mode (171,64,20,62,147,65)), retrieved global_thermonuclear_war.gamerules.txt (RETR -> 226 Transfer complete), checked timestamp MDTM (213 20230924192313), and closed with QUIT / 221 Logout.

Extracted https://tinyurl.com/yr5zprz4 from packet2.pcap using strings packet2.pcap | grep -i tinyurl (E6).

Redirect Chain & 12-Glyph Artifact
Checked curl -sIL https://tinyurl.com/yr5zprz4 (E7), which returned an HTTP/2 301 redirect to:
[https://docs.google.com/document/d/1C_Poetm93Mxbb0pZxbBB0z0b1881x_LxRlthacLYbuc/edit?usp=share_link](https://docs.google.com/document/d/1C_Poetm93Mxbb0pZxbBB0z0b1881x_LxRlthacLYbuc/edit?usp=share_link)

Captured the HTTP/2 200 response headers for the Google Doc (E8) and viewed the linked document titled Club Tux (E9), which contains the 12-glyph sequence (□, circle-in-partial-box, boxed ×, ┘, └, ⊓, ┌, boxed ×, ┘, ┘, circle-in-partial-box, ┘).

Symbol Observations & Decoding Status:
The 12-glyph sequence (WhatsApp Image 2026-12-04 at 1.40.48 AM.jpeg / E9) includes repeated glyphs at positions 4, 9, 10, 12 (┘, doubled at 9–10), 2 and 11 (circle-in-partial-box), and 3 and 8 (boxed ×). While corner or arch shapes resemble Pigpen style primitives, several enclosed and circular glyphs differ from a standard Pigpen grid, and no standalone cipher key table was included in the captured files or document view so any letter mapping remains unverified without the corresponding key.

