# SERVICE ENUMERATION REPORT

*Fingerprinting of Exposed Network Services on a Lab Target*

VAPT Practice Project, Day 4

Target: 192.168.56.101 (Metasploitable 2)    |    Date: 23 December 2026

## 1. Document Control

| Field | Detail |
|---|---|
| Project | VAPT Practice Project |
| Day | Day 4, Service Enumeration |
| Document | Service enumeration report (service_enumeration_report) |
| Target | 192.168.56.101, Metasploitable 2 virtual machine (MAC 08:00:27:A7:FB:17) |
| Activity | Active service enumeration on the isolated labnet segment |
| Date of activity | 23 December 2026 |
| Tester | Mansur Hussain Syed |
| Related documents | Rules of Engagement, roe_document.pdf (Day 1); passive reconnaissance log (Day 2); active scanning log (Day 3) |
| Classification | Coursework, internal |

## 2. Purpose

This document records the service enumeration carried out on Day 4 of the VAPT practice project against the Metasploitable 2 virtual machine at 192.168.56.101. The Day 3 scan established which TCP ports on the host were open. Day 4 took the exposed services and asked what each one is: the software, its version, and what it lets an unauthenticated client do.

Four services were probed directly, HTTP on port 80, FTP on port 21, SSH on port 22, and SMB on ports 139 and 445. The results below are what the tools returned in the session on 23 December 2026. Nothing was exploited, and no credentials were used beyond the anonymous login that the FTP server offered.

## 3. Basis and Scope

Basis. The Rules of Engagement written on Day 1 authorise testing of the isolated labnet segment and the two virtual machines on it, and nothing else. Both machines are VirtualBox guests attached to an Internal Network named labnet, which has no route to the internet or to the host's local network. The target is a deliberately vulnerable training virtual machine, not a production system, and the whole engagement runs inside that segment.

In scope

- the target host 192.168.56.101 and the services listening on it.
- banner retrieval and version identification on ports 21, 22, 80, 139 and 445.
- the anonymous FTP login test performed by the nmap ftp-anon script.
- HTTP header retrieval and a web component fingerprint, one request per tool.
Out of scope

- any host other than 192.168.56.101, including the host machine and the internet.
- authentication attempts against SSH or SMB with real, guessed or default credentials.
- uploading, modifying or deleting files on the target.
- exploitation of any finding, which is reserved for Day 5.
- denial-of-service, fuzzing or resource-exhaustion testing of any service.

## 4. Environment

| Role | System | Address | Notes |
|---|---|---|---|
| Attacker | Kali Linux | 192.168.56.10 | source of every command in this report |
| Target | Metasploitable 2 | 192.168.56.101 | MAC 08:00:27:A7:FB:17, VirtualBox virtual NIC |
| Network | VirtualBox Internal Network, labnet | not applicable | isolated; no route to the internet or the host LAN |

One environment fault affected the session. After the target was restarted, its eth0 interface came back with no IPv4 address, so the first connection attempts from Kali failed. The address was restored on the target with sudo ifconfig eth0 192.168.56.101 netmask 255.255.255.0 up, and testing resumed once curl -I http://192.168.56.101 returned HTTP/1.1 200 OK.

## 5. Methodology

The Day 3 scan of the same host found 18 open TCP ports, 21, 22, 23, 25, 53, 80, 111, 139, 445, 512, 513, 514, 1524, 2049, 2121, 5900, 6000 and 6667, and fingerprinted the operating system as Linux 2.6.x. Day 4 did not repeat the full port scan. It took five of those ports, the ones most likely to carry a service worth attacking, and probed each one directly, so that every version claim in this report rests on the service's own answer rather than on a single scan.

Each tool answers a different question. nmap carries the service-specific scripts: ftp-anon asks the FTP server whether it will accept an anonymous login, and smb-enum-shares asks the SMB service to list its shares. curl retrieves the response headers alone, so the server identifies itself without the body being parsed. whatweb reads the page and reports the components it recognises. netcat opens a raw TCP connection and prints whatever the service sends before any client protocol starts, which is the cleanest way to read a banner. smbclient is the SMB client itself, and its error messages say at which stage a session failed.

| Step | Tool | Command |
|---|---|---|
| 1 | curl | curl -I http://192.168.56.101 |
| 2 | whatweb | whatweb http://192.168.56.101 |
| 3 | nmap, ftp-anon script | nmap -p 21 --script ftp-anon 192.168.56.101 |
| 4 | netcat | nc -w3 192.168.56.101 22 |
| 5 | smbclient | smbclient -L //192.168.56.101 -N, repeated with -p 445 and with --option='client min protocol=NT1' |
| 6 | nmap, smb-enum-shares script | nmap -p139,445 --script smb-enum-shares 192.168.56.101 |

## 6. Findings

### 6.1 Summary

| Port | Service | Version or banner | Observation |
|---|---|---|---|
| 80/TCP | HTTP | Apache/2.2.8 (Ubuntu) DAV/2; PHP/5.2.4-2ubuntu5.10 | Default Metasploitable 2 page served; WebDAV enabled; default credentials advertised on the page |
| 21/TCP | FTP | no version returned by this check | Anonymous login allowed, FTP code 230 |
| 22/TCP | SSH | SSH-2.0-OpenSSH_4.7p1 Debian-8ubuntu1 | Protocol 2.0 banner read; no authentication attempted |
| 139/TCP | SMB, NetBIOS session service | not retrieved | Port open; share enumeration did not complete |
| 445/TCP | SMB over TCP | not retrieved | Port open; same session setup timeout |

### 6.2 HTTP, port 80

The response headers were retrieved with a single HEAD request:

| Header | Value |
|---|---|
| Status line | HTTP/1.1 200 OK |
| Date | Wed, 23 Dec 2026 12:48:17 GMT |
| Server | Apache/2.2.8 (Ubuntu) DAV/2 |
| X-Powered-By | PHP/5.2.4-2ubuntu5.10 |
| Content-Type | text/html |

whatweb reported the same components and confirmed what the headers only hint at. Its output was Apache[2.2.8], IP[192.168.56.101], HTTPServer[Ubuntu Linux][Apache/2.2.8 (Ubuntu) DAV/2], PHP[5.2.4-2ubuntu5.10], Title[Metasploitable2 - Linux], WebDAV[2] and X-Powered-By[PHP/5.2.4-2ubuntu5.10]. The DAV/2 token in the Server header and the WebDAV[2] plugin both confirm that the WebDAV module is enabled and answering on this server.

The page body is the default Metasploitable 2 welcome page. It carries an ASCII banner, the warning “Never expose this VM to an untrusted network!”, the contact address msfdev[at]metasploit.com, and the line “Login with msfadmin/msfadmin to get started”. That last line publishes the default system credentials on a page any unauthenticated client can read.

Nikto could not be used on this build of Kali. It failed with a perl error at nikto.pl line 155 and could not connect to port 80, and it produced no results for the target. The web checks therefore rest on curl and whatweb, and no vulnerability scan of the web application was performed on Day 4.

### 6.3 FTP, port 21

The nmap ftp-anon script was run against port 21 and returned “Anonymous FTP login allowed (FTP code 230)”. The server accepted the anonymous user without a password, so any client on the segment can open an FTP session. The check confirmed the login only; the contents of the anonymous root were not listed on Day 4.

### 6.4 SSH, port 22

A banner read with netcat returned SSH-2.0-OpenSSH_4.7p1 Debian-8ubuntu1. The daemon speaks SSH protocol 2.0, and the package is OpenSSH 4.7p1 in the Debian 8ubuntu1 build, the version that belongs to the Ubuntu 8.04 base Metasploitable 2 is built on. No authentication was attempted: the banner was read and the connection closed.

### 6.5 SMB, ports 139 and 445

Both SMB ports are open. smbclient -L //192.168.56.101 -N returned no share list; it failed at session setup with NT_STATUS_IO_TIMEOUT. The same timeout occurred when the client was pinned to port 445 with -p 445. The next attempt added --option='client min protocol=NT1' to allow the older SMB1 dialect, but that option does not exist on this smbclient build, so it could not be tried. The nmap script smb-enum-shares against ports 139 and 445 confirmed both ports open and returned no share data.

No share list was obtained. What this host exposes over SMB is therefore unknown, and it is carried into Day 5 as an open question rather than recorded as a finding.

## 7. Risk Observations

Each observation below is an exposure on an isolated training host. None of them is a confirmed compromise, and none was exploited on Day 4.

- **Apache 2.2.8 and PHP 5.2.4.** Both are end-of-life. The web server and the PHP runtime are years past their last security release, so anything published against them since then is unpatched on this host by default. The DAV/2 module adds a further surface, because WebDAV has a history of authentication and path handling faults.
- **Anonymous FTP.** The FTP service accepts an unauthenticated login. Anyone who can reach port 21 can open a session without credentials, and the exposure is limited only by what the anonymous root contains, which was not enumerated.
- **OpenSSH 4.7p1.** The SSH daemon is an obsolete release from the Ubuntu 8.04 era. Old protocol implementations accumulate published weaknesses, and the version alone narrows the search space for Day 5.
- **SMB exposed on 139 and 445.** The SMB service answers on both the NetBIOS session port and the direct hosting port. The listing timed out at session setup, which is consistent with an SMB1-only stack that will not negotiate a modern dialect, but that was not confirmed with a packet capture or a working SMB1 client.
- **Default credentials published on the web page.** The welcome page tells any visitor to log in with msfadmin/msfadmin. A default account advertised on an unauthenticated page turns a version disclosure into a working credential, and it is the shortest route from enumeration to access.

## 8. Limitations

- Nikto produced no results, failing with a perl error at nikto.pl line 155. No web vulnerability scanner was run against the target.
- SMB share enumeration did not complete, so no share list exists for this host.
- Version strings are the servers' own banners. A banner can be altered, and none of these strings was checked against the installed package on the target.
- Five of the eighteen open ports were probed on Day 4. The remaining thirteen carry only the identification from the Day 3 scan.
- The SMB1-only reading is inferred from a failed negotiation, not confirmed by packet capture.

## 9. Next Steps for Day 5

- **WebDAV on port 80.** Test whether the DAV configuration on this build permits unauthenticated upload or file access, and treat any write primitive as the primary route to a shell.
- **Anonymous FTP.** List the anonymous root and record exactly what an unauthenticated session can read or write.
- **SMB.** Retry the share listing with a client that can negotiate SMB1, or with an SMB scanner from Metasploit, before drawing any conclusion about shares.
- **Default credentials.** Use msfadmin/msfadmin, as the target's own page documents, to establish a baseline shell and confirm the reach of the default account.
- **Version confirmation.** Run the Metasploit auxiliary scanners for Apache, PHP, SSH and SMB so that each version claim in this report is corroborated by a second tool before exploitation begins.
- **Evidence discipline.** Record every Day 5 attempt with its command, output and timestamp, in the same form as the Day 3 and Day 4 logs.

## 10. Evidence and Artefacts

| Artefact | Description |
|---|---|
| curl header output | HTTP response headers from port 80, 23 December 2026 |
| whatweb output | component fingerprint of the web server |
| nmap ftp-anon output | anonymous FTP login result, code 230 |
| netcat banner | SSH protocol banner from port 22 |
| smbclient error output | NT_STATUS_IO_TIMEOUT at session setup, ports 139 and 445 |
| Day 3 nmap scan | 18 open TCP ports and the Linux 2.6.x operating system fingerprint |

## 11. Submission

Prepared and submitted as the Day 4 deliverable of the VAPT practice project.

Name: Mansur Hussain Syed

Date: 23 December 2026
