# Middle · Privilege Escalation (Linux + Windows)

> **Qisqacha:** Privesc — oddiy foydalanuvchidan root/SYSTEM’ga ko‘tarilish. Pentest’ning muhim bosqichi. Bu yerda: Linux (SUID, sudo, cron, capabilities, kernel) va Windows (service, token, registry) yo‘llari, avtomatik tool’lar, va blue team himoyasi. Faqat o‘z lab’ingizda.
>
> To‘liq tafsilot pastda. Qonuniy eslatma tagida.

---

## Qism A — Linux Privesc

### 1. Dastlabki ma'lumot (enumeration)
```bash
id; whoami; sudo -l
uname -a; cat /etc/os-release
cat /etc/passwd; ls -la /home
```

### 2. Sudo misconfiguration
```bash
sudo -l                           # nimaga ruxsat bor?
```
Agar biror binary’ni sudo bilan ishlata olsangiz → **GTFOBins** (https://gtfobins.github.io/) qanday privesc bo‘lishini ko‘rsatadi. Masalan `sudo vim` → `:!/bin/sh`.

### 3. SUID binaries
```bash
find / -perm -4000 -type f 2>/dev/null
```
Root egasidagi SUID binary noto‘g‘ri yozilgan bo‘lsa → root shell. GTFOBins’da tekshiring.

### 4. Capabilities
```bash
getcap -r / 2>/dev/null
# cap_setuid=ep bo‘lsa → UID o‘zgartirish mumkin
```

### 5. Cron jobs
```bash
cat /etc/crontab; ls -la /etc/cron.*
# root ishlatadigan, lekin siz yoza oladigan skript bo‘lsa → privesc
```

### 6. Yozish mumkin bo‘lgan fayllar
```bash
find / -writable -type f 2>/dev/null | grep -v /proc
# /etc/passwd yoziladigan bo‘lsa → root qo‘shish mumkin
```

### 7. Kernel exploit (oxirgi chora)
```bash
uname -r                          # versiya
# linux-exploit-suggester bilan tekshir — faqat lab’da
```

### 8. Avtomatik
```bash
./linpeas.sh                      # hamma narsani tekshiradi
./lse.sh -l1
```

## Qism B — Windows Privesc

### 1. Enumeration
```cmd
whoami /priv                      # imtiyozlar
systeminfo                        # OS, patch
net user; net localgroup administrators
```

### 2. Keng tarqalgan yo‘llar
| Yo‘l | Tekshiruv |
|---|---|
| **Unquoted service path** | `wmic service get name,pathname` |
| **Weak service perms** | Xizmatni o‘zgartirish mumkinmi |
| **AlwaysInstallElevated** | Registry’da MSI SYSTEM bilan |
| **Token privileges** | `SeImpersonate` → "Potato" oilasi |
| **Saqlangan parollar** | `cmdkey /list`, registry, fayl |

### 3. Avtomatik
```
winPEAS.exe
PowerUp.ps1 (Invoke-AllChecks)
```

## 🛡️ BLUE TEAM — privesc himoyasi
- **Least privilege** — minimal huquq, root/admin kam ishlatilsin.
- **SUID audit** — keraksiz SUID’larni olib tashlash.
- **sudo** — aniq, cheklangan ruxsat (NOPASSWD’dan ehtiyot).
- **Patch** — kernel/OS yangilash.
- **Monitoring** — `auditd`/Sysmon bilan privesc naqshlari (yangi SUID, `sudo` xatolari, token manipulyatsiya).
- **MAC** — SELinux/AppArmor.

```bash
# Blue team: SUID o‘zgarishini kuzatish (auditd)
auditctl -w /usr/bin -p wa -k suid_watch
```

## Amaliy
1. Metasploitable/VulnHub VM’da LinPEAS ishlating, har topilmani qo‘lda tekshiring.
2. GTFOBins’dan 3 ta sudo privesc’ni lab’da sinang.
3. Blue team: zaif sudo qoidasini tuzating, auditd bilan kuzating.

---

---

## ⚖️ Qonuniy eslatma

Bu sahifadagi tool va texnikalar **faqat o‘zingizga tegishli yoki egasidan yozma ruxsat (Rules of Engagement) olingan** tizimlarda qo‘llanadi. Ruxsatsiz skanerlash, parol sinash, kirish yoki ma’lumot o‘g‘irlash — O‘zbekiston Jinoyat Kodeksi (272–278-moddalar) va xalqaro qonunlar bo‘yicha **jinoiy javobgarlik**. Professional pentest doim **scope hujjati + yozma ruxsat** bilan boshlanadi. Mashq uchun: o‘z VM laboratoriyangiz, TryHackMe, Hack The Box, VulnHub.
