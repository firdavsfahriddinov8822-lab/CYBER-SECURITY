# Junior · Tarmoq asoslari

> **Qisqacha:** Hujum ham, himoya ham tarmoq ustida ishlaydi. Bu bo‘lim: OSI/TCP-IP modeli, IP/MAC, portlar, TCP vs UDP, DNS/DHCP/ARP, HTTP/HTTPS, va tarmoqni tahlil qilish (Wireshark, tcpdump). Nmap va boshqa tool’lar nega shunday ishlashini shu yerda tushunasiz.
>
> To‘liq tafsilot pastda.

---

## 1. OSI va TCP/IP modellari

| OSI qatlam | TCP/IP | Misol | Hujum/himoya nuqtasi |
|---|---|---|---|
| 7 Application | Application | HTTP, DNS, SSH | Web hujumlar, so‘rov tahlili |
| 6 Presentation | ⬑ | TLS, shifrlash | MITM, sertifikat |
| 5 Session | ⬑ | Sessiya | Session hijacking |
| 4 Transport | Transport | **TCP, UDP** | Port scan, SYN flood |
| 3 Network | Internet | **IP, ICMP** | Routing, spoofing |
| 2 Data Link | Link | **MAC, ARP** | ARP spoofing, VLAN |
| 1 Physical | ⬑ | Kabel, Wi-Fi | Fizik kirish |

**Yodlash:** har bir paket yuqoridan pastga "o‘raladi" (encapsulation), nishonstda pastdan yuqoriga "ochiladi".

## 2. IP manzil va MAC

- **IP (3-qatlam)** — tarmoqdagi mantiqiy manzil. Masalan `192.168.1.10`. O‘zgaradi.
- **MAC (2-qatlam)** — tarmoq kartasining fizik manzili. Masalan `00:1A:2B:3C:4D:5E`. Odatda o‘zgarmas.

```bash
ip addr          # IP
ip link          # MAC
ip neigh         # ARP jadval (IP↔MAC)
```

### IP sinflari va private diapazonlar
| Diapazon | Maqsad |
|---|---|
| `10.0.0.0/8` | Private (katta tarmoq) |
| `172.16.0.0/12` | Private |
| `192.168.0.0/16` | Private (uy/ofis) |
| `127.0.0.0/8` | Loopback (localhost) |
| `169.254.0.0/16` | APIPA (DHCP ishlamasa) |

### Subnet / CIDR
`/24` = 256 ta manzil (254 ta host). `192.168.1.0/24` → `192.168.1.1–254`.
Nmap’da: `nmap 192.168.1.0/24` butun tarmoqni skanerlaydi.

## 3. TCP vs UDP

| TCP | UDP |
|---|---|
| Ulanishli (3-way handshake) | Ulanishsiz |
| Kafolatli yetkazish | Kafolatsiz, tez |
| Tartib saqlanadi | Tartib yo‘q |
| HTTP, SSH, FTP | DNS, DHCP, VoIP, VPN |

### TCP 3-way handshake
```
Client  ──SYN──►       Server
Client  ◄─SYN-ACK─     Server
Client  ──ACK──►       Server     (ulanish o‘rnatildi)
```
Nmap `-sS` (SYN scan) aynan shu handshake’ni to‘liq tugatmay portni aniqlaydi.

### TCP flaglar
`SYN` (boshlash), `ACK` (tasdiq), `FIN` (yopish), `RST` (rad), `PSH`, `URG`. Port scan turlari shu flaglar bilan o‘ynaydi.

## 4. Portlar

- 0–1023: **well-known** (22 SSH, 80 HTTP, 443 HTTPS...)
- 1024–49151: **registered**
- 49152–65535: **dynamic/ephemeral**

| Port | Xizmat | Port | Xizmat |
|---|---|---|---|
| 21 | FTP | 443 | HTTPS |
| 22 | SSH | 445 | SMB |
| 23 | Telnet | 3306 | MySQL |
| 25 | SMTP | 3389 | RDP |
| 53 | DNS | 5432 | PostgreSQL |
| 80 | HTTP | 8080 | HTTP-alt |
| 139 | NetBIOS | 6379 | Redis |

```bash
ss -tulpn        # ochiq (tinglayotgan) portlar
```

## 5. Asosiy protokollar

### DNS (53) — nom → IP
```bash
dig example.com          # A yozuv
dig example.com MX       # pochta serverlari
dig -x 8.8.8.8           # reverse (IP → nom)
nslookup example.com
```
DNS yozuv turlari: **A** (IPv4), **AAAA** (IPv6), **MX** (mail), **NS** (nameserver), **TXT** (SPF/DKIM), **CNAME** (alias).

### DHCP (67/68) — avtomatik IP berish
DORA: Discover → Offer → Request → Ack.

### ARP (2-qatlam) — IP → MAC
```bash
ip neigh         # ARP jadval
arp -a
```
**ARP spoofing** — hujumchi o‘z MAC’ini gateway deb tanitib, trafikni o‘zidan o‘tkazadi (MITM). Himoya: static ARP, Dynamic ARP Inspection (DAI) svitchda.

### ICMP — diagnostika
```bash
ping -c4 1.1.1.1         # yetib boradimi
traceroute example.com   # yo‘l (hop’lar)
mtr example.com          # ping + traceroute birga
```

## 6. HTTP va HTTPS

### HTTP so‘rov tuzilishi
```
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Cookie: session=abc123
```

### Metodlar
`GET` (olish), `POST` (yuborish), `PUT`, `DELETE`, `HEAD`, `OPTIONS`, `PATCH`.

### Status kodlar
| Kod | Ma'no |
|---|---|
| 200 | OK |
| 301/302 | Redirect |
| 401 | Autentifikatsiya kerak |
| 403 | Taqiqlangan |
| 404 | Topilmadi |
| 500 | Server xatosi |

### HTTPS = HTTP + TLS
TLS handshake: kalit almashinuvi (ECDHE) → sertifikat tekshiruvi → simmetrik shifr (AES). Himoya: eshitishdan (sniffing), MITM’dan.

```bash
curl -v https://example.com           # to‘liq so‘rov/javob
openssl s_client -connect example.com:443   # sertifikat
```

## 7. Tarmoqni tahlil qilish (sniffing)

### tcpdump (CLI)
```bash
sudo tcpdump -i eth0                    # barcha trafik
sudo tcpdump -i eth0 port 80            # faqat HTTP
sudo tcpdump -i eth0 host 192.168.1.10  # bitta host
sudo tcpdump -i eth0 -w capture.pcap    # faylga yozish
```

### Wireshark (GUI)
Paketlarni vizual tahlil. Muhim filtrlar:
```
http                    # faqat HTTP
tcp.port == 443         # port bo‘yicha
ip.addr == 192.168.1.10 # host bo‘yicha
tcp.flags.syn == 1      # SYN paketlar
```
Blue team uchun: shubhali trafik, C2 beacon, ma'lumot sizishini aniqlash. "Follow TCP Stream" — butun suhbatni ko‘rish.

## 8. Mini-amaliyot

1. `ip addr` va `ip route` bilan o‘z tarmog‘ingizni chizing.
2. `dig` bilan 3 ta saytning A va MX yozuvlarini oling.
3. Wireshark’da `http` filtri bilan oddiy sayt ochib, so‘rovni ko‘ring.
4. `ss -tulpn` — kompyuteringizda qaysi portlar ochiq? Har birini tushuntiring.

---

> Keyingi: [Web va HTTP asoslari](03-web-http-asoslari.md)
