# Nmap Reconnaissance — scanme.nmap.org

| | |
|---|---|
| **Target** | scanme.nmap.org (45.33.32.156) — Nmap's official authorised scan target |
| **Category** | Reconnaissance |
| **Date** | 2026-12-08 |
| **Skills** | Nmap, port scanning, service/version detection, NSE scripts |

## Summary
Scanned the authorised host scanme.nmap.org with a service-and-script scan.
Found 4 open TCP ports; the SSH and HTTP services run noticeably old versions,
which is exactly the kind of detail an attacker uses to look up known
vulnerabilities.

## 1. Command used
```
nmap -sV -sC -oN scanme.txt scanme.nmap.org
```
- `-sV` — detect the service **version** on each open port
- `-sC` — run Nmap's **default scripts** (extra detail: SSH host keys, HTTP title, SSL cert…)
- `-oN scanme.txt` — save the output to a file

## 2. Open ports found
| Port | Service | Version |
|---|---|---|
| 22/tcp | ssh | OpenSSH 6.6.1p1 (Ubuntu) |
| 80/tcp | http | Apache httpd 2.4.7 (Ubuntu) |
| 9929/tcp | nping-echo | Nping echo |
| 31337/tcp | ssl/ncat-chat | Ncat chat |

Many other ports (25, 135, 139, 445…) showed as **filtered** — a firewall is
dropping those packets (no reply), which is why Nmap warned about hitting the
retransmission cap. **closed** ports reply with a reset; **filtered** ports stay silent.

## 3. What this tells an attacker
Both OpenSSH 6.6.1 and Apache 2.4.7 are old (≈2014). The next recon step would be
to look up known CVEs for those exact versions. Open ports are the entry points;
the version numbers show how worthwhile each one is.

## 4. Defensive note
Keep services patched to current versions, expose only the ports actually needed,
and firewall the rest (as this host already does for most ports).

## 5. Lessons learned
The port states (open / closed / filtered) tell me which services are reachable and worth looking at, so I know where to focus next. 
Running -sV and -sC then reveals much more about the target, service versions plus extra details like SSH host keys and SSL certificates, and that detail is what guides the next step. 
Recon isn't just running a scan; reading the results is what turns them into a plan.

---
> ⚠️ Only scanned Nmap's authorised test host. No exploitation, no other targets.
