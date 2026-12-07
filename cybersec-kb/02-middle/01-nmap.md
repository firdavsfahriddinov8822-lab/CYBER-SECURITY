# Middle · Nmap — chuqur qo‘llanma

> **Qisqacha:** Nmap (Network Mapper) — tarmoq razvedkasining asosiy quroli. Host topish, port/xizmat/OS aniqlash, NSE skriptlari. Bu yerda: scan turlari, timing, firewall chetlab o‘tish, NSE, va blue team tomondan nmap’ni aniqlash. Faqat o‘z yoki ruxsatli tarmoqda.
>
> To‘liq tafsilot pastda. Qonuniy eslatma tagida.

---

## 1. Nmap bosqichlari
1. **Host discovery** — qaysi hostlar tirik?
2. **Port scanning** — qaysi portlar ochiq?
3. **Service/version detection** — qanday xizmat, qaysi versiya?
4. **OS detection** — qaysi operatsion tizim?
5. **NSE scripts** — qo‘shimcha tekshiruv/zaiflik.

## 2. Host discovery
```bash
nmap -sn 192.168.1.0/24          # ping scan (port skanersiz)
nmap -sn 192.168.1.1-50          # diapazon
nmap -Pn 192.168.1.10            # ping’ni o‘tkazib yubor (host "o‘lik" ko‘rinsa)
nmap -sL 192.168.1.0/24          # faqat ro‘yxat (skanersiz)
```

## 3. Port scan turlari
```bash
nmap 192.168.1.10                # top 1000 port (default)
nmap -p- 192.168.1.10            # BARCHA 65535 port
nmap -p 22,80,443 192.168.1.10   # tanlangan portlar
nmap -F 192.168.1.10             # tez (top 100)
nmap --top-ports 20 192.168.1.10 # eng mashhur 20
```

### Skan texnikalari
| Flag | Tur | Izoh |
|---|---|---|
| `-sS` | SYN scan | Standart (root kerak), yarim-ochiq, tez |
| `-sT` | TCP connect | Root’siz, to‘liq handshake (iz ko‘p) |
| `-sU` | UDP scan | Sekin, lekin DNS/SNMP uchun muhim |
| `-sA` | ACK scan | Firewall qoidalarini bilish |
| `-sN/-sF/-sX` | Null/FIN/Xmas | Firewall chetlab o‘tish |

## 4. Xizmat va OS aniqlash
```bash
nmap -sV 192.168.1.10            # xizmat versiyasi
nmap -sV --version-intensity 9    # chuqurroq
nmap -O 192.168.1.10             # OS aniqlash
nmap -A 192.168.1.10             # agressiv: -sV -O + NSE + traceroute
```

## 5. Timing va tezlik
```bash
nmap -T4 192.168.1.10            # tezroq (lab uchun yaxshi)
# -T0 (sekin, yashirin) ... -T5 (juda tez, shovqinli)
nmap --min-rate 1000 TARGET      # minimal paket/sek
```
| Profil | Ishlatish |
|---|---|
| `-T0/-T1` | Yashirin (IDS chetlab) |
| `-T3` | Default |
| `-T4` | Lab/CTF (tavsiya) |
| `-T5` | Juda tez (paket yo‘qolishi mumkin) |

## 6. NSE — Nmap Scripting Engine
```bash
nmap -sC 192.168.1.10                     # default skriptlar
nmap --script=vuln 192.168.1.10           # zaiflik skriptlari
nmap --script=http-enum 192.168.1.10      # web katalog
nmap --script=smb-enum-shares -p445 TARGET
nmap --script=ssh-auth-methods -p22 TARGET
ls /usr/share/nmap/scripts/               # barcha skriptlar
```
Kategoriyalar: `auth`, `default`, `discovery`, `exploit`, `vuln`, `brute`, `safe`, `intrusive`.

## 7. Firewall/IDS chetlab o‘tish
```bash
nmap -Pn TARGET                   # ping bloklangan bo‘lsa
nmap -f TARGET                    # paketni bo‘laklash (fragment)
nmap --mtu 16 TARGET              # MTU o‘lchami
nmap -D RND:10 TARGET             # decoy (soxta manbalar)
nmap --source-port 53 TARGET      # ishonchli port’dan
nmap --data-length 25 TARGET      # paketga shovqin qo‘shish
nmap -sS -T2 TARGET               # sekin SYN (kamroq iz)
```

## 8. Natijani saqlash
```bash
nmap -oN scan.txt TARGET          # oddiy matn
nmap -oX scan.xml TARGET          # XML
nmap -oG scan.grep TARGET         # grep uchun
nmap -oA scan TARGET              # uchchala format
```

## 9. Amaliy workflow (OSCP/CTF uslubi)
```bash
# 1. Tez: ochiq portlarni top
nmap -p- --min-rate 1000 -T4 TARGET -oN ports.txt
# 2. Topilgan portlarga chuqur
nmap -p22,80,445 -sCV -A TARGET -oN deep.txt
# 3. UDP (muhim portlar)
sudo nmap -sU --top-ports 20 TARGET
```

## 10. Port holatlari
| Holat | Ma'no |
|---|---|
| **open** | Xizmat tinglayapti |
| **closed** | Javob bor, xizmat yo‘q |
| **filtered** | Firewall bloklayapti |
| **open\|filtered** | Aniqlab bo‘lmadi (UDP) |

## 11. 🛡️ BLUE TEAM — nmap’ni aniqlash
- **IDS (Suricata/Snort)**: ko‘p portga qisqa vaqtda SYN → port scan alert.
- **Firewall log**: bitta IP’dan ketma-ket ko‘p port urinishi.
- **Honeypot**: soxta portlar — kim skanerlayotganini ushlash.
```
# Suricata port scan belgisi:
#   bitta src_ip → ko‘p dst_port, SYN, qisqa vaqt
```
- Himoya: rate limiting, fail2ban, IDS, keraksiz portlarni yopish, default-deny firewall.

## 12. Mini-amaliyot (o‘z lab’ingiz)
1. Metasploitable’ni `-p- -sCV` bilan to‘liq skanerlang.
2. Topilgan har bir xizmat versiyasini `searchsploit`’da qidiring.
3. Blue team: Suricata o‘rnatib, o‘z skanningizni log’da ko‘ring.

---

---

## ⚖️ Qonuniy eslatma

Bu sahifadagi tool va texnikalar **faqat o‘zingizga tegishli yoki egasidan yozma ruxsat (Rules of Engagement) olingan** tizimlarda qo‘llanadi. Ruxsatsiz skanerlash, parol sinash, kirish yoki ma’lumot o‘g‘irlash — O‘zbekiston Jinoyat Kodeksi (272–278-moddalar) va xalqaro qonunlar bo‘yicha **jinoiy javobgarlik**. Professional pentest doim **scope hujjati + yozma ruxsat** bilan boshlanadi. Mashq uchun: o‘z VM laboratoriyangiz, TryHackMe, Hack The Box, VulnHub.
