# Networking and Reconnaissance Lab

## Scope and authorisation
Lab system: Windows with PowerShell, over Wi-Fi. The only scan target is `scanme.nmap.org`, which its owners [authorise for light port scanning](http://scanme.nmap.org/), or my own lab machine. Any other system needs written permission.

IPv6 and router addresses that could identify my connection are hidden in the screenshots.

## 1. Networking basics

| Term | What it is | Default port |
| --- | --- | --- |
| Private IP | Address used inside a local network (10/8, 172.16/12, 192.168/16) | - |
| Public IP | Address reachable across the internet | - |
| Port | Number (0-65535) that directs traffic to a service | - |
| DNS | Translates names into IP addresses and other records | 53 UDP/TCP |
| HTTP | Web traffic without encryption | 80 TCP |
| HTTPS | HTTP protected by TLS | 443 |
| SSH | Encrypted remote login and file transfer | 22 TCP |

## 2. My own system
On Windows, `ipconfig` replaces `ip a`, `tracert` replaces `traceroute` and `nslookup` replaces `dig`.

```powershell
ipconfig
```
![ipconfig](screenshots/01-ipconfig.png)

`ipconfig` lists network adapters and addresses. My Wi-Fi adapter has private IPv4 address 192.168.1.69, mask 255.255.255.0 (/24) and default gateway 192.168.1.254 (the router).

```powershell
ping -n 4 google.com
tracert google.com
```
![ping and tracert](screenshots/02-ping-tracert.png)

- `ping` sends ICMP echo requests. All 4 replies arrived (0% loss): 19 ms minimum, 28 ms maximum, 25 ms average, over IPv6.
- `tracert` lists the routers on the path. Hops 1-10 replied, hop 11 timed out, and the screenshot ends at hop 12, so it does not show the destination being reached. Routers often answer trace probes slowly, so one slow hop does not mean the whole path is slow.

## 3. Passive reconnaissance
```powershell
nslookup -type=A example.com
nslookup -type=NS example.com
nslookup -type=TXT example.com
whois -accepteula example.com
```
![nslookup and whois](screenshots/03-dns-whois.png)

| Record | Result | Meaning |
| --- | --- | --- |
| A | 104.20.23.154, 172.66.147.243 | IPv4 addresses |
| NS | hera and elliott (ns.cloudflare.com) | Authoritative name servers |
| TXT | `v=spf1 -all` | No server may send email for this domain |
| TXT | `_k2n1y4vw3qtb4skdx9e7dxt97qrmmq9` | A token; its purpose is not shown |

`whois`: registrar RESERVED-Internet Assigned Numbers Authority, created 1995-08-14, updated 2026-08-14, expires 2027-08-13.

## 4. Active reconnaissance
```powershell
nmap -sV scanme.nmap.org
```
**TODO: scan not yet run. Add the screenshot and date here.**

`-sV` identifies the service and version on each open port. By default Nmap checks the 1,000 most common TCP ports.

## 5. Open ports and services
**TODO: confirm against the scan.** Ports commonly seen on this host:

| Port | Service | Use |
| --- | --- | --- |
| 22/tcp | SSH | Encrypted remote administration |
| 80/tcp | HTTP | Web pages |
| 9929/tcp | Nping echo | Nmap project test service that reports back received packets |
| 31337/tcp | Often tcpwrapped | Closes before identifying itself, so purpose is unconfirmed |

## Passive vs active reconnaissance
- **Passive** (`nslookup`, `whois`): reads public records without probing the target's services. `nslookup` queries can reach the domain's name servers through the resolver, as ordinary DNS traffic.
- **Active** (`nmap`): sends probes directly to the target, which can log them, so it needs authorisation.
