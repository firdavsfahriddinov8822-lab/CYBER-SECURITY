# 00. CTF va Linux asoslari

> **Qisqacha:** Bu bo‘lim — kiberxavfsizlikning amaliy poydevori. CTF nima, Linux fayl tizimi, permissionlar (r/w/x, SUID/SGID), process boshqaruvi, paket menejerlari, matn qidirish, nmap, privilege escalation, SSH va bash — barchasi **savol-javob** shaklida, imtihon va amaliyot uchun.
>
> To‘liq tafsilot pastda.

---

## 1. CTF nima?

**CTF — Capture The Flag.** Kiberxavfsizlik bo‘yicha amaliy musobaqa yoki laboratoriya. Maqsad — topshiriqlarni yechib, **flag** deb ataladigan maxsus matnni topish.

Masalan: `flag{linux_master}`

### CTF turlari
| Tur | Vazifasi |
|---|---|
| **Jeopardy** | Alohida topshiriqlarni yechish |
| **Attack & Defense** | Tizimni himoyalash va hujumlarni aniqlash |
| **King of the Hill** | Tizimdagi nazoratni qo‘lga kiritish va saqlash |
| **Boot2Root** | Zaif VM orqali root darajasiga yetish |

### CTF yo‘nalishlari
- Linux
- Web exploitation
- Cryptography
- Reverse Engineering
- Forensics
- OSINT
- Binary Exploitation
- Privilege Escalation

### Flag qayerda bo‘lishi mumkin?
```bash
find / -name "flag*" 2>/dev/null
```
Bu nomi `flag` bilan boshlanadigan fayllarni qidiradi.

### Platformalar
- OverTheWire Bandit
- pwn.college
- TryHackMe
- Hack The Box
- picoCTF

> **Imtihon uchun:** CTF — ruxsat berilgan muhitda xavfsizlik ko‘nikmalarini sinash.

---

## 2. Linux asoslari

**1. Linux nima?** — Operatsion tizim yadrosi (kernel). Kali, Ubuntu, Debian distributivlari shu kerneldan foydalanadi.

**2. Terminal nima?** — Buyruqlar orqali OT bilan ishlash interfeysi.

**3. Root nima?** — UID 0 bo‘lgan superuser. Tizim ustidan keng vakolat.

**Asosiy tekshiruv buyruqlari:**
```bash
whoami          # joriy foydalanuvchi
id              # UID, GID, guruhlar
uname -r        # kernel versiyasi
uname -a        # to‘liq tizim ma'lumoti
cat /etc/os-release   # OS ma'lumoti
df -h           # disk hajmi
free -h         # RAM holati
```

### Eng muhim Linux kataloglari
| Katalog | Vazifasi |
|---|---|
| `/` | Root — fayl tizimining boshlanishi |
| `/home` | Oddiy foydalanuvchilar fayllari |
| `/root` | Root foydalanuvchining home katalogi |
| `/etc` | Konfiguratsiya fayllari |
| `/var` | Log va o‘zgaruvchan ma'lumotlar |
| `/tmp` | Vaqtinchalik fayllar |
| `/bin` | Asosiy buyruqlar |
| `/sbin` | Tizim boshqaruv buyruqlari |
| `/usr` | Dasturlar va kutubxonalar |
| `/dev` | Qurilmalar interfeyslari |
| `/proc` | Process va kernel ma'lumotlari |
| `/sys` | Kernel va qurilmalar interfeyslari |
| `/opt` | Qo‘shimcha dasturlar |

> **Imtihon savoli:** `/etc/passwd` nima?
> **Javob:** Foydalanuvchilar haqidagi hisob ma'lumotlarini saqlaydigan fayl. Parollarning o‘zini odatda saqlamaydi (ular `/etc/shadow` da).

**Yana muhim fayllar:** `/etc/shadow`, `/etc/group`, `/etc/hosts`, `/etc/hostname`, `/etc/sudoers`

---

## 3. Absolute Path va Relative Path

- **Absolute path** — Root `/` dan boshlanadigan to‘liq manzil: `/home/cyr16/Desktop/file.txt`, `/etc/passwd`
- **Relative path** — Joriy katalogga nisbatan: `Desktop/file.txt`, `./file.txt`, `../file.txt`

| Belgi | Ma'nosi |
|---|---|
| `.` | Joriy katalog |
| `..` | Bir pog‘ona yuqoridagi katalog |
| `~` | Joriy foydalanuvchining home katalogi |

> **Advanced:** `/var/log` da turganingda `/etc/passwd` ga relative path?
> **Javob:** `../../etc/passwd` (sababi: `/var/log` → `/var` → `/` → `/etc/passwd`)

---

## 4. Fayl va kataloglar bilan ishlash

| Buyruq | Vazifasi |
|---|---|
| `pwd` | Joriy katalog |
| `ls` / `ls -la` | Fayllar ro‘yxati / yashirin + batafsil |
| `cd` | Katalogga o‘tish |
| `mkdir` | Katalog yaratish |
| `touch` | Fayl yaratish |
| `cp` / `cp -r` | Nusxalash / katalog bilan |
| `mv` | Ko‘chirish yoki nomini o‘zgartirish |
| `rm` / `rmdir` | O‘chirish / bo‘sh katalogni |
| `file` | Fayl turini aniqlash |
| `stat` | Fayl metama'lumotlari |
| `tree` | Katalog tuzilishi |

> **Advanced:** Linuxda fayl kengaytmasi uning haqiqiy turini kafolatlamaydi. `file` buyrug‘i fayl tarkibidagi format belgilarini (magic bytes) tekshiradi.

---

## 5. Linux File Permissions ⭐

Bu eng muhim mavzulardan biri.

### Uchta asosiy permission
| Belgi | Vazifasi | Qiymati |
|---|---|---|
| `r` | Read — o‘qish | 4 |
| `w` | Write — yozish | 2 |
| `x` | Execute — bajarish | 1 |
| `-` | Huquq yo‘q | 0 |

### Permission qanday bo‘linadi?
```
-rwxr-xr--
 rwx r-x r--
  7   5   4
```
Owner = 7, Group = 5, Others = 4 → **754**

### Eng ko‘p uchraydigan permissionlar
| Raqam | Ma'nosi |
|---|---|
| 777 | Hamma to‘liq huquqqa ega (xavfli!) |
| 755 | Owner to‘liq, boshqalar o‘qish/bajarish |
| 750 | Owner to‘liq, group o‘qish/bajarish |
| 700 | Faqat owner to‘liq |
| 644 | Owner o‘qish/yozish, boshqalar o‘qish |
| 600 | Faqat owner o‘qish/yozish |
| 400 | Faqat owner o‘qish |

### chmod, chown, chgrp
```bash
chmod 755 script.sh
chmod 600 secret.txt
chmod u+x script.sh      # u=owner, g=group, o=others, a=all
chmod g-w file.txt
sudo chown cyr16 file.txt
sudo chown cyr16:users file.txt
chgrp users file.txt
```

### Maxsus permissionlar
| Permission | Raqam | Vazifasi |
|---|---|---|
| SUID | 4000 | Executable effective UID fayl egasiga moslashadi |
| SGID | 2000 | Executable effective GID guruhga moslashadi |
| Sticky Bit | 1000 | Umumiy katalogda fayllarni o‘chirishni cheklaydi |

```bash
chmod 4755 file        # SUID
chmod 2755 directory   # SGID
chmod 1777 directory   # Sticky bit (masalan /tmp)
```

> **Advanced:** `-rwsr-xr-x` dagi `s` nima?
> **Javob:** SUID va owner execute bit bor. Katta `S` bo‘lsa — SUID bor, lekin owner execute yo‘q. `s`/`S` group qismida bo‘lsa — SGID.

---

## 6. Users va Groups

```bash
cat /etc/passwd            # foydalanuvchilar
cat /etc/group             # guruhlar
groups ; id                # joriy foydalanuvchi guruhlari
sudo useradd -m testuser   # yangi user
sudo passwd testuser
sudo groupadd lab          # yangi guruh
sudo usermod -aG lab testuser   # guruhga qo‘shish
sudo userdel testuser
sudo groupdel lab
```

- **UID** — User ID (raqamli identifikator)
- **GID** — Group ID

> **Advanced:** `usermod -aG` dagi `-a` nega kerak?
> **Javob:** Mavjud qo‘shimcha guruhlarni saqlab, yangisini qo‘shish uchun. `-a` siz `-G` ishlatilsa, boshqa supplementary guruhlar almashtirilib yuborilishi mumkin.

---

## 7. Process va Thread

- **Process** — ishga tushgan dastur (misol: `firefox`). Har birida **PID** bor.
- **Thread** — process ichidagi oqim. Bitta process bir nechta threadga ega bo‘lishi mumkin. Har birida **TID**.

| Process | Thread |
|---|---|
| Alohida jarayon | Jarayon ichidagi oqim |
| O‘z virtual address space'iga ega | Process xotirasini bo‘lishadi |
| PID mavjud | TID mavjud |

```bash
ps aux ; ps -ef ; top ; htop      # processlar
ps -T -p PID ; top -H -p PID      # threadlar
pgrep firefox ; pidof firefox     # PID topish
kill PID ; kill -15 PID ; kill -9 PID
```

**Signallar:** SIGTERM (15) — to‘xtash so‘rovi; SIGKILL (9) — majburan; SIGSTOP (19) — to‘xtatish (davom: SIGCONT).

**Background/Foreground:** `Ctrl+Z` suspend, `bg`, `fg`, `jobs`, `&`.

**Priority:** `nice -n 10 command`, `renice 5 -p PID`.

- **Zombie** — tugagan, lekin exit statusi parent tomonidan olinmagan (`Z` holati).
- **Orphan** — parentidan ayrilgan, PID 1 tomonidan qabul qilinadi.

> **Imtihon:** `kill -9` nega oxirgi chora? — Process tozalash ishlarini bajarmasdan majburan tugaydi (ma'lumot buzilishi mumkin).

---

## 8. Paket menejerlari

| Tizim | Menejer |
|---|---|
| Kali / Debian / Ubuntu | APT, dpkg |
| Fedora | DNF, RPM |
| Arch | Pacman |
| openSUSE | Zypper |

```bash
sudo apt update          # repo ro‘yxatini yangilash
sudo apt upgrade         # paketlarni yangilash
sudo apt install nmap
sudo apt remove nmap ; sudo apt purge nmap ; sudo apt autoremove
dpkg -i package.deb ; dpkg -l ; dpkg -L nmap ; dpkg -S /usr/bin/nmap
which nmap ; command -v nmap
```

> **Advanced:** APT vs dpkg — APT dependency va repolarni boshqaradi; dpkg `.deb` ni bevosita o‘rnatadi.

---

## 9. Arxivlash

| Flag | Vazifasi |
|---|---|
| `-c` | yaratish | `-x` chiqarish | `-v` ko‘rsatish | `-f` fayl nomi |
| `-z` | gzip | `-j` bzip2 | `-J` xz |

```bash
tar -czvf backup.tar.gz folder/   # yaratish
tar -xzvf backup.tar.gz           # chiqarish
tar -tzf backup.tar.gz            # tarkib
zip -r backup.zip folder/ ; unzip backup.zip ; unzip -l backup.zip
gzip file.txt ; gunzip file.txt.gz
```

> **Advanced:** `.tar.gz` avval TAR bilan birlashtiradi, keyin gzip bilan siqadi. ZIP arxivlash+siqishni bir formatda bajaradi.

---

## 10. Matn qidirish va tahlil

```bash
grep "root" /etc/passwd
# -i katta/kichik farqlamaslik, -r rekursiv, -n qator raqami,
# -v mos kelmaganlar, -E extended regex, -l mos fayl nomlari
find /home -name "*.txt" ; find /home -type f ; find /home -user cyr16
cut -d: -f1 /etc/passwd        # ustun ajratish (user nomlari)
sort names.txt ; sort -u names.txt
sort names.txt | uniq
wc -l file.txt ; wc -w ; wc -c
head -n 10 file.txt ; tail -n 10 ; tail -f /var/log/syslog
awk -F: '{print $1}' /etc/passwd   # 1-ustun
sed 's/old/new/g' file.txt         # almashtirish
```

> **Advanced:** `grep -rn "password" /etc 2>/dev/null` — `/etc` ichida `password` so‘zini rekursiv qidiradi, xatolarni yashiradi.

---

## 11. SUID, FIND va Privilege Escalation ⭐

**Privilege Escalation** — oddiy foydalanuvchidan yuqori huquqqa (root) o‘tish.
**LPE** — Local Privilege Escalation.
**SUID** — Set User ID: executable ishga tushganda effective UID fayl egasiga moslashadi.

```bash
find / -type f -perm -4000 2>/dev/null   # SUID fayllar
find / -type f -perm -2000 2>/dev/null   # SGID
find / -type d -perm -1000 2>/dev/null   # Sticky bit kataloglar
```
- `-type f` fayl, `-type d` katalog
- `-perm 4000` aynan shu, `-perm -4000` SUID bit bor, `-perm /4000` bitlardan kamida biri

**Nega SUID xavfli?** Agar SUID executable noto‘g‘ri yozilgan, xavfli fayllarni chaqirsa, foydalanuvchi boshqara oladigan konfiguratsiyadan foydalansa — privilege escalation xavfi.

**GTFOBins** — Linux binary fayllarining noto‘g‘ri sozlanishi xavfsizlikka qanday ta'sir qilishini tushuntiruvchi ma'lumotnoma (gtfobins.github.io). Ruxsat berilgan laboratoriyalarda.

> **Imtihon:** SUID egasi root bo‘lsa, har doim root shell beradimi? — **Yo‘q.** SUID faqat effective UID mexanizmini o‘zgartiradi; dastur qanday ishlashi alohida masala.

---

## 12. Linux Capabilities va GETCAP

**Capabilities** — root huquqlarining ayrim imkoniyatlarga ajratilgan shakli. Butun rootni bermasdan faqat kerakli imkoniyatni berish mumkin.

```bash
getcap /usr/bin/ping
getcap -r / 2>/dev/null     # tizim bo‘ylab
```
| Buyruq | Vazifasi |
|---|---|
| `getcap` | Capability ko‘rsatadi |
| `setcap` | Capability o‘rnatadi |
| `getpcaps` | Process capabilities |

**Muhim capabilitylar:** `CAP_NET_RAW` (raw socket), `CAP_NET_BIND_SERVICE` (privileged portlar), `CAP_DAC_OVERRIDE` (permission tekshiruvini chetlab o‘tish), `CAP_SETUID` (UID o‘zgartirish), `CAP_SYS_ADMIN` (keng vakolat).

Ko‘rinishi: `/usr/bin/example cap_net_raw=ep` (`e`=effective, `p`=permitted, `i`=inheritable).

> **Imtihon:** SUID vs Capabilities — SUID effective UID ni o‘zgartiradi; Capabilities root vakolatlarining qismlarini beradi. `CAP_SETUID` mavjudligi o‘z-o‘zidan root degani emas.

---

## 13. Linux LPE — to‘liq tekshiruv ro‘yxati

```bash
# 1. Tizim ma'lumoti
id ; whoami ; hostname ; uname -a ; cat /etc/os-release
# 2. Sudo huquqlari
sudo -l
# 3. SUID
find / -type f -perm -4000 2>/dev/null
# 4. Capabilities
getcap -r / 2>/dev/null
# 5. Yozish mumkin kataloglar
find / -writable -type d 2>/dev/null
# 6. Cron vazifalari
cat /etc/crontab ; ls -la /etc/cron.d/
# 7. Processlar
ps aux
# 8. Tarmoq xizmatlari
ss -tulpn
# 9. Kernel
uname -r
```

**LinPEAS** — Linux privilege escalation yo‘llarini aniqlovchi audit skripti (PEASS-ng). **Muhim:** natija zaiflikni avtomatik isbotlamaydi — qo‘lda tekshirish kerak.

**LPE asosiy yo‘nalishlari:** 1) Sudo 2) SUID/SGID 3) Capabilities 4) Cron 5) Kernel 6) Fayl permissionlari 7) Xizmatlar/processlar 8) Credential/konfiguratsiya.

---

## 14. Nmap va tarmoqni skanerlash

**Nmap (Network Mapper)** — tarmoqdagi host, port va xizmatlarni tekshirish vositasi.

```bash
nmap 192.168.1.10              # oddiy
nmap -p- 192.168.1.10          # barcha TCP portlar
nmap -sV 192.168.1.10          # xizmat versiyasi
sudo nmap -O 192.168.1.10      # OS detection
sudo nmap -sS 192.168.1.10     # SYN scan
nmap -sT 192.168.1.10          # TCP connect
sudo nmap -sU 192.168.1.10     # UDP scan
nmap -sn 192.168.1.0/24        # host discovery (ping scan)
nmap -p 22,80,443 192.168.1.10 # tanlangan portlar
nmap -sC 192.168.1.10          # default NSE skriptlar
nmap -A 192.168.1.10           # aggressive (OS+ver+script+traceroute)
nmap -oN scan.txt 192.168.1.10 # faylga saqlash
```

| Flag | Vazifasi | | Flag | Vazifasi |
|---|---|---|---|---|
| `-sS` | SYN scan | | `-p-` | barcha TCP |
| `-sT` | TCP connect | | `-sn` | host discovery |
| `-sU` | UDP scan | | `-Pn` | ping bosqichini o‘tkazish |
| `-sV` | service version | | `-n` | DNS resolve qilmaslik |
| `-O` | OS detection | | `-T4` | tezroq timing |
| `-A` | aggressive | | `-oN` | normal format saqlash |

**Port holatlari:** Open (xizmat tinglayapti), Closed (javob bor, xizmat yo‘q), Filtered (firewall), Open|Filtered (aniqlash qiyin).

**Muhim portlar:** 20/21 FTP, 22 SSH, 23 Telnet, 25 SMTP, 53 DNS, 80 HTTP, 110 POP3, 139/445 SMB, 143 IMAP, 443 HTTPS, 3306 MySQL, 5432 PostgreSQL, 8080 HTTP-alt.

> **Imtihon:** `-sV` vs `-O` — `-sV` xizmat versiyasi, `-O` operatsion tizim.
> ⚠️ **Faqat o‘zingga tegishli yoki ruxsat berilgan tarmoqda skanerla.**

---

## 15. Port Forwarding

Bir qurilmadagi portga kelgan ulanishni boshqa manzil/portga yo‘naltirish. Ichki xizmatga tunnel, lab tekshirish, SSH orqali xavfsiz aloqa uchun.

```bash
ssh -L 8080:127.0.0.1:80 user@server    # Local: lokal portdan remote xizmatga
ssh -R 8080:127.0.0.1:3000 user@server  # Remote: remote portdan lokal xizmatga
ssh -D 1080 user@server                 # Dynamic: SOCKS proxy
```

| Tur | Flag | Vazifasi |
|---|---|---|
| Local | `-L` | lokal tomonda port ochadi |
| Remote | `-R` | remote tomonda port ochadi |
| Dynamic | `-D` | SOCKS proxy |

---

## 16. Bash Scripting

```bash
#!/bin/bash                    # Shebang
echo "Hello CTF"
name="cyr16"                   # = atrofida bo‘sh joy YO‘Q
echo "$name"
read -p "Ismingiz: " name
echo "Salom $name"

if [ "$x" -gt 5 ]; then echo "Katta"; else echo "Kichik"; fi

for i in 1 2 3 4 5; do echo "$i"; done
i=1; while [ "$i" -le 5 ]; do echo "$i"; i=$((i+1)); done

hello() { echo "Hello"; }; hello
```

**Taqqoslash:** `-eq` teng, `-ne` teng emas, `-gt` katta, `-lt` kichik, `-ge` ≥, `-le` ≤. String: `[ "$a" = "$b" ]`, `[ "$a" != "$b" ]`.

**Special variables:** `$0` skript nomi, `$1 $2` argumentlar, `$#` soni, `$@` barchasi, `$?` oxirgi exit code, `$$` shell PID, `$!` oxirgi background PID.

**Pipe/Redirect:** `|` chiqishni uzatish, `>` yozish, `>>` qo‘shish, `<` input, `2>` stderr, `&>` stdout+stderr.

> **Advanced:** `&&` birinchi muvaffaqiyatli bo‘lsa keyingini; `||` muvaffaqiyatsiz bo‘lsa keyingini.

---

## 17. Hydra — Brute Force (himoya nuqtai nazaridan)

**Hydra** — tarmoq xizmatlarida autentifikatsiyani tekshiruvchi password auditing vositasi. **Brute Force** — ko‘p parollarni ketma-ket sinash. **Dictionary Attack** — tayyor parollar ro‘yxati (wordlist).

Kali wordlistlar: `/usr/share/wordlists/`

```bash
# FAQAT o‘zing yaratgan test akkaunt va izolyatsiyalangan lab xizmatida:
hydra -l TESTUSER -P test-passwords.txt ssh://LAB_IP
# -l bitta user, -L user wordlist, -p bitta parol, -P parol wordlist,
# -t parallel, -V har urinish, -o natija fayli, -f topilsa to‘xtash
```

### ⭐ Himoyalanish (eng muhim qism)
- Kuchli, noyob parol (12+ belgi)
- **MFA / 2FA** majburiy
- Login urinishlarini cheklash (rate limiting)
- SSH key authentication (parolni o‘chirish)
- **Fail2ban** — ko‘p urinishdan keyin IP'ni bloklash
- Log monitoring va ogohlantirish

> **Imtihon:** Hydra nima qiladi? — Tarmoq xizmatlarida autentifikatsiyani avtomatik ko‘p kombinatsiya orqali tekshiradi.

---

## 18. Reverse Shell va Bind Shell (tushuncha)

**Shell** — foydalanuvchi buyruqlarini bajaradigan dastur (bash, zsh, sh, fish).

- **Reverse Shell** — target tashqaridagi listener tomonga **o‘zi ulanadi**. `Target ──→ Listener (Attacker)`
- **Bind Shell** — target ma'lum portda **kutadi**, boshqa tomon ulanadi. `Attacker ──→ Target (Listener)`

| Xususiyat | Reverse | Bind |
|---|---|---|
| Ulanishni kim boshlaydi? | Target | Attacker |
| Listener qayerda? | Attacker | Target |
| Targetda port tinglash | shart emas | ha |
| Outbound aloqa | kerak | shart emas |

**Nega reverse ko‘p ishlatiladi?** Firewall odatda **chiquvchi** (outbound) ulanishni kiruvchidan ko‘ra kam bloklaydi — shuning uchun reverse shell NAT/firewall ortidan ham ishlaydi.

**Tarmoq muammolari:** firewall, NAT, routing, port filtering, interface binding, IP xatosi, listener ishlamasligi.

**pwn.college** — amaliy cybersecurity ta'lim platformasi: Linux Luminarium, Program Security, Memory Errors, Assembly, System Exploitation, Networking.

> **Advanced:** Reverse shell nega ishlamaydi? — Outbound firewall, noto‘g‘ri IP/port, routing muammosi yoki listener ishlamayapti.

---

## 19. SSH, id_rsa va Binary sanoq

### A. SSH
**SSH (Secure Shell)** — masofaviy qurilmaga shifrlangan ulanish. Port **22/TCP**.

```bash
ssh username@192.168.1.10
ssh-keygen -t rsa -b 4096        # key yaratish
ssh-keygen -t ed25519           # zamonaviyroq (tavsiya)
scp file.txt user@IP:/home/user/
ssh -v user@IP                  # batafsil diagnostika
```

| Fayl | Vazifasi |
|---|---|
| `id_rsa` | Private key (SIR — hech kimga bermang!) |
| `id_rsa.pub` | Public key |
| `authorized_keys` | Ruxsat berilgan public keylar |
| `known_hosts` | Tanilgan server host keylari |
| `config` | SSH client konfiguratsiyasi |

**Permissionlar:** `chmod 700 ~/.ssh`, `chmod 600 ~/.ssh/id_rsa`, `chmod 644 ~/.ssh/id_rsa.pub`.

**SSH agent:** `eval "$(ssh-agent -s)"`, `ssh-add ~/.ssh/id_rsa`, `ssh-add -l`.

### B. Binary (ikkilik sanoq)
Faqat `0` va `1`.

**Binary → Decimal:** `101101` → pozitsiyalar 32·1+16·0+8·1+4·1+2·0+1·1 = **45**.

**Decimal → Binary (13):** 13/2=6 q1, 6/2=3 q0, 3/2=1 q1, 1/2=0 q1 → pastdan yuqoriga: **1101**.

| Binary | Dec | | Binary | Dec |
|---|---|---|---|---|
| 0000 | 0 | | 1000 | 8 |
| 0001 | 1 | | 1001 | 9 |
| 0010 | 2 | | 1010 | 10 |
| 0100 | 4 | | 1111 | 15 |
| 0111 | 7 | | 11111111 | 255 |

**Nega muhim?** Permissionlar bitlarda: `r=4=100`, `w=2=010`, `x=1=001` → `rwx = 111₂ = 7₁₀`.

---

## 20. Portlar, Network va Diagnostika

```bash
ip addr                    # IP manzil
ip route                   # routing jadvali
ip route | grep default    # gateway
ping -c 4 1.1.1.1
dig google.com             # DNS
ss -tulnp                  # portlar (-t TCP, -u UDP, -l listening, -n raqamli, -p process)
nc -vz 192.168.60.1 22     # netcat — port tekshirish (o‘z lab)
```

**Localhost** — `127.0.0.1` (loopback).

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Yetkazilishni nazorat qiladi | Kafolatlamaydi |
| Tartibni saqlaydi | Kafolatlamaydi |
| SSH, HTTP | DNS, ayrim streaming |

---

## 21. OverTheWire Bandit — amaliyot

Linux asoslarini amaliy o‘rgatuvchi CTF. SSH, kataloglar, fayl qidirish, permission, hidden files, text processing, pipes, encoding, networking.

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ls -la                       # yashirin fayllar
cat ./-filename              # - bilan boshlanadigan fayl
cat "spaces in filename"     # bo‘sh joyli nom
find . -type f -size 1033c   # hajm bo‘yicha (c=bayt)
echo "SGVsbG8=" | base64 -d  # → Hello
xxd file.bin                 # hex
file filename                # fayl turi
```

> **Maslahat:** Har levelda buyruqni yodlama — **nega ishlaganini tushun.**

---

## 22. Nmap + SUID — birgalikdagi amaliyot

```bash
# 1. Lab tarmog‘ini aniqlash
ip addr ; ip route
# 2. Faol hostlar (o‘z lab tarmog‘i)
nmap -sn 192.168.60.0/24
# 3. Ruxsatli host portlari
nmap -sV -sC 192.168.60.216
# 4. SUID audit
find / -type f -perm -4000 2>/dev/null
# 5. Capabilities
getcap -r / 2>/dev/null
# 6. Sudo
sudo -l
```
**Tahlil savollari:** Qaysi portlar ochiq? Qaysi xizmatlar? Qaysi SUID? Qaysi faylda capabilities? Sudo qanday ruxsat bergan? Qaysi konfiguratsiyalar xavfli?

---

## 23. Eng muhim tez-yod savol-javoblar

| Savol | Javob | | Savol | Javob |
|---|---|---|---|---|
| Root UID? | 0 | | SSH porti? | 22 |
| SUID qiymati? | 4000 | | HTTP / HTTPS? | 80 / 443 |
| SGID? | 2000 | | FTP / DNS? | 21 / 53 |
| Sticky Bit? | 1000 | | MySQL? | 3306 |
| Read/Write/Execute? | 4/2/1 | | Service detection? | `-sV` |
| OS detection? | `-O` | | SYN scan? | `-sS` |
| UDP scan? | `-sU` | | Barcha TCP? | `-p-` |
| Host discovery? | `-sn` | | SUID qidirish? | `find / -perm -4000` |
| Capabilities? | `getcap -r /` | | Sudo huquqlari? | `sudo -l` |
| Processlar? | `ps aux` | | Threadlar? | `ps -T -p PID` |
| Process to‘xtatish? | `kill` | | Fayl egasi? | `chown` |
| Permission? | `chmod` | | Matn qidirish? | `grep` |
| Fayl qidirish? | `find` | | Arxiv yaratish? | `tar -czf` |
| Oxirgi exit code? | `$?` | | Private SSH key? | `id_rsa` |
| Binary 111? | 7 | | Reverse shell? | target tashqariga ulanadi |
| Bind shell? | target port tinglaydi | | Brute Force? | ko‘p kombinatsiya |

---

## 📎 Rasmiy manbalar
- **OverTheWire Bandit** — Linux amaliyot: overthewire.org/wargames/bandit
- **pwn.college** — Linux, binary exploitation, system security
- **Nmap docs** — nmap.org/book
- **Linux man-pages** — `man <buyruq>`
- **GTFOBins** — gtfobins.github.io

> **Keyingi qadam:** Avval shu 5 mavzuni mukammal o‘zlashtiring: 1) SUID/SGID/FIND/GETCAP 2) Linux LPE 3) Nmap flaglari 4) Bash + process 5) SSH + port forwarding + reverse/bind shell. Keyin [Junior](../01-junior/) bo‘limiga o‘ting.
