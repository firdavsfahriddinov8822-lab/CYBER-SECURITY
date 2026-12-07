# Junior · Linux asoslari (chuqurroq)

> **Qisqacha:** [`00-ctf-linux-asoslari`](../00-ctf-linux-asoslari/README.md) bazasini to‘ldiradi: foydalanuvchi modeli, fayl tizimi ierarxiyasi, I/O, environment, xizmatlar (systemd), loglar va xavfsiz standart sozlamalar. Blue team’ning poydevori shu yerda.
>
> To‘liq tafsilot pastda.

---

## 1. Linux xavfsizlik modeli

Linux xavfsizligi uchta asosda turadi:
1. **Foydalanuvchilar va guruhlar** — har bir jarayon ma'lum UID/GID ostida ishlaydi.
2. **Fayl permissionlari (DAC)** — Discretionary Access Control: fayl egasi kim nima qila olishini belgilaydi.
3. **Imtiyozlar ajratilishi** — root (UID 0) vs oddiy foydalanuvchi; SUID, capabilities, sudo.

Zamonaviy qo‘shimcha qatlamlar: **MAC** (SELinux/AppArmor), **namespaces + cgroups** (Docker asosi), **seccomp** (syscall filtrlash).

### Nega bu muhim?
Har bir buzish (breach) oxir-oqibat shu savolga keladi: *"Kim, qaysi fayl/jarayonga, qanday huquq bilan kira oldi?"* Linux modelini tushunmasangiz, na hujumni, na himoyani tushunasiz.

---

## 2. Foydalanuvchi turlari

| Tur | UID | Izoh |
|---|---|---|
| root | 0 | Superuser, to‘liq nazorat |
| Tizim (system) | 1–999 | Xizmatlar uchun (www-data, mysql...) |
| Oddiy (human) | 1000+ | Haqiqiy odamlar |
| nobody | 65534 | Eng kam huquqli, xizmatlarni izolyatsiya uchun |

```bash
cat /etc/passwd    # format: user:x:UID:GID:comment:home:shell
# masalan: www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
```
> **Xavfsizlik nuqtasi:** xizmat foydalanuvchilarining shell'i `/usr/sbin/nologin` yoki `/bin/false` bo‘lishi kerak — ular bilan interaktiv kirish bo‘lmasin.

---

## 3. /etc/shadow — parollar qayerda

`/etc/passwd` parolni saqlamaydi. Parol xeshlari `/etc/shadow` da (faqat root o‘qiy oladi):
```
user:$6$salt$hash:19000:0:99999:7:::
```
- `$6$` — SHA-512 (`$1$`=MD5 eski/zaif, `$5$`=SHA-256, `$y$`=yescrypt zamonaviy)
- `salt` — har parolga noyob tasodifiy qiymat (rainbow table’ga qarshi)
- keyingi raqamlar — parol yoshi, muddat siyosati

> **Blue team:** zaif xesh (`$1$` MD5) ko‘rsangiz — darhol yescrypt/SHA-512 ga o‘tkazing.

---

## 4. Fayl tizimi — xavfsizlik nuqtai nazaridan

| Joy | Nega e'tibor berish kerak |
|---|---|
| `/etc/shadow`, `/etc/sudoers` | Parollar, sudo huquqlari — faqat root |
| `/var/log/` | Hujum izlari shu yerda — himoyalang, zaxiralang |
| `/tmp`, `/dev/shm` | Hamma yozadi — malware shu yerga tushadi, `noexec` qiling |
| `/root/.ssh/`, `~/.ssh/` | SSH kalitlar — `600` permission |
| `/etc/cron*` | Rejalashtirilgan vazifalar — persistence joyi |
| `/proc/[pid]/` | Jarayon ichki holati, environment (`environ`) |

```bash
mount | grep tmp           # tmp qanday mount qilingan?
# Xavfsizroq /tmp: /etc/fstab da — tmpfs /tmp tmpfs noexec,nosuid,nodev 0 0
```

---

## 5. Standart I/O va fayl deskriptorlari

| FD | Nomi | Ma'nosi |
|---|---|---|
| 0 | stdin | kiruvchi ma'lumot |
| 1 | stdout | oddiy chiqish |
| 2 | stderr | xato chiqishi |

```bash
command > out.txt 2> err.txt    # stdout va stderr alohida
command > all.txt 2>&1          # ikkisini bir faylga
command 2>/dev/null             # xatolarni o‘chirish (CTF'da ko‘p)
command < input.txt             # fayldan input
```

---

## 6. Environment variables

```bash
env ; printenv           # barcha
echo $PATH               # buyruq qidiriladigan kataloglar
echo $HOME $USER $SHELL
export API_KEY="secret"  # o‘rnatish (joriy sessiya)
```
> **Xavfsizlik:** `$PATH` ga `.` (joriy katalog) qo‘shish — **xavfli**. Hujumchi `/tmp` ga soxta `ls` qo‘ysa, siz uni ishga tushirib yuborasiz. Sirlarni (parol, token) environment’da emas, secret manager’da saqlang — chunki `/proc/[pid]/environ` orqali o‘qilishi mumkin.

---

## 7. Systemd va xizmatlar

Zamonaviy Linux xizmatlarni `systemd` boshqaradi:
```bash
systemctl status ssh          # xizmat holati
systemctl start/stop/restart ssh
systemctl enable/disable ssh  # avtoyoqish
systemctl list-units --type=service --state=running
journalctl -u ssh             # xizmat loglari
journalctl -f                 # jonli (tail -f kabi)
journalctl --since "1 hour ago"
```
> **Blue team:** `systemctl list-unit-files --state=enabled` — qaysi xizmatlar avtomatik yonadi? Keraksizlarini o‘chiring (attack surface kamayadi).

---

## 8. Cron va rejalashtirilgan vazifalar

```bash
crontab -l               # joriy user cron
sudo crontab -l          # root cron
cat /etc/crontab
ls -la /etc/cron.{d,daily,hourly,weekly,monthly}/
systemctl list-timers    # systemd timerlar (zamonaviy alternativa)
```
Cron formati: `daqiqa soat kun oy hafta_kuni buyruq`
```
*/5 * * * * /opt/backup.sh    # har 5 daqiqada
0 2 * * *   /opt/clean.sh     # har kuni 02:00
```
> **Red+Blue:** Cron — persistence (hujumchi orqaga qaytish yo‘li) uchun eng ko‘p ishlatiladigan joy. Blue team notanish cron yozuvlarini muntazam tekshiradi.

---

## 9. Loglar — eng muhim blue team manbasi

| Log fayl | Nima bor |
|---|---|
| `/var/log/auth.log` (Debian) / `secure` (RHEL) | Login, sudo, SSH |
| `/var/log/syslog` / `messages` | Umumiy tizim |
| `/var/log/kern.log` | Kernel |
| `/var/log/apache2/`, `nginx/` | Web server |
| `last`, `lastb`, `w` | Login tarixi, muvaffaqiyatsiz loginlar |

```bash
grep "Failed password" /var/log/auth.log       # brute-force izlari
grep "Accepted" /var/log/auth.log               # muvaffaqiyatli loginlar
last -a                                         # kim qachon kirgan
lastb                                           # muvaffaqiyatsiz urinishlar
journalctl -p err -b                            # shu yuklanishdagi xatolar
```

---

## 10. Junior xavfsizlik checklisti (hardening asoslari)

- [ ] Root bilan to‘g‘ridan-to‘g‘ri SSH o‘chirilgan (`PermitRootLogin no`)
- [ ] SSH parol o‘rniga key authentication
- [ ] `sudo` faqat kerakli foydalanuvchilarga
- [ ] Keraksiz xizmatlar o‘chirilgan
- [ ] Avtomatik xavfsizlik yangilanishlari (`unattended-upgrades`)
- [ ] Firewall yoqilgan (`ufw enable`)
- [ ] `/tmp` noexec
- [ ] Loglar markazlashtirilgan va zaxiralangan
- [ ] Fail2ban o‘rnatilgan

---

## Mashqlar
1. `/etc/passwd` dan faqat shell'i `/bin/bash` bo‘lgan foydalanuvchilarni chiqaring (`grep`, `awk`).
2. Oxirgi 10 ta muvaffaqiyatsiz login urinishini toping.
3. Avtomatik yonadigan barcha xizmatlarni ro‘yxatlang va 3 tasining nima qilishini tushuntiring.
4. `/tmp` ni `noexec` qilib mount qiling (test VM’da).

➡️ Keyingi: [Tarmoq asoslari](02-tarmoq-asoslari.md)
