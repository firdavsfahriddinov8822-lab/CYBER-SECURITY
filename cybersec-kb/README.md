# 🛡️ Kiberxavfsizlik bilim bazasi (Cybersecurity Knowledge Base)

> O‘zbek tilidagi to‘liq kiberxavfsizlik qo‘llanmasi — **Junior** darajadan **Senior++** gacha.
> Har bir mavzu boshida **qisqacha izoh**, pastida **to‘liq tafsilot**, kod va amaliy misollar bilan.

---

## ⚖️ Muhim: etika va qonuniylik

Bu materiallar **o‘rganish va himoyalanish** uchun. Har bir hujum texnikasi shu savolga javob berish uchun yoziladi: *bu zaiflik qanday paydo bo‘ladi, qanday aniqlanadi, qanday to‘xtatiladi?*

**Qoidalar:**
- Faqat **o‘zingizga tegishli** yoki **yozma ruxsat berilgan** tizimlarda sinang.
- Mashqlar uchun qonuniy laboratoriyalar: **TryHackMe, Hack The Box, OverTheWire, pwn.college, picoCTF, DVWA** va o‘zingizning **VM** (VirtualBox/VMware) muhitingiz.
- Birovning tarmog‘ini ruxsatsiz skanerlash yoki buzish — jinoyat. O‘zbekistonda ham, xalqaro miqyosda ham.

> *Haqiqiy xavfsizlik mutaxassisi hujumni biladi, lekin uni himoya qurish uchun ishlatadi.*

---

## 🗺️ Daraja yo‘l xaritasi (Roadmap)

| Daraja | Nimani o‘zlashtirasiz | Papka |
|---|---|---|
| 🟢 **Junior** | Linux, tarmoq asoslari, HTTP, kriptografiya asoslari, atamalar | [`01-junior/`](01-junior/) |
| 🟡 **Middle** | Nmap, Bash, OWASP Top 10, privilege escalation, Docker | [`02-middle/`](02-middle/) |
| 🔴 **Senior** | Metasploit, msfvenom, Active Directory, exploit asoslari | [`03-senior/`](03-senior/) |
| ⚔️ **Red Team** | ATT&CK bo‘yicha to‘liq hujum zanjiri (recon → exfil) | [`04-red-team/`](04-red-team/) |
| 🛡️ **Blue Team** | SIEM, log tahlili, detection, incident response, hardening | [`05-blue-team/`](05-blue-team/) |

---

## 📚 Mundarija

### 00. CTF va Linux asoslari (asosiy baza)
- [`00-ctf-linux-asoslari/`](00-ctf-linux-asoslari/README.md) — CTF, Linux fayl tizimi, permissionlar, process, paketlar, nmap, SUID, SSH, bash — **amaliy savol-javob** shaklida.

### 01. Junior
- [Linux asoslari](01-junior/01-linux-asoslari.md)
- [Tarmoq asoslari](01-junior/02-tarmoq-asoslari.md)
- [Web va HTTP asoslari](01-junior/03-web-http-asoslari.md)
- [Kriptografiya asoslari](01-junior/04-kriptografiya-asoslari.md)

### 02. Middle
- [Nmap — tarmoq skanerlash](02-middle/01-nmap.md)
- [Bash scripting](02-middle/02-bash-scripting.md)
- [OWASP Top 10 — web zaifliklar](02-middle/03-owasp-top10.md)
- [Privilege Escalation (Linux + Windows)](02-middle/04-privilege-escalation.md)
- [Docker va konteyner xavfsizligi](02-middle/05-docker.md)

### 03. Senior
- [Metasploit Framework](03-senior/01-metasploit.md)
- [msfvenom — payload va himoya](03-senior/02-msfvenom.md)
- [Active Directory xavfsizligi](03-senior/03-active-directory.md)
- [Exploit development — kirish](03-senior/04-exploit-dev.md)

### ⚔️ Red Team (advanced)
- [Red Team — ATT&CK hujum zanjiri (to‘liq)](04-red-team/README.md)
- [Reverse shell va Bind shell — to‘liq ma'lumotnoma](04-red-team/02-reverse-bind-shell.md)
- [C2, EDR/AMSI/ETW mexanizmlari va evasion](04-red-team/03-evasion-opsec.md)

### 🛡️ Blue Team (advanced)
- [Blue Team — detection engineering, IR, hunting](05-blue-team/README.md)

### 🧰 Tool’lar va laboratoriya
- [Red Team / Pentest tool’lari katalogi](tools/README.md)
- [Laboratoriya qurish (lab setup)](labs/README.md)

### Qo‘shimcha
- [Atamalar lug‘ati (A–Z)](lugat.md)
- [Rasmiy manbalar](manbalar.md)
- [⚖️ Qonuniy va etik ogohlantirish](QONUNIY-OGOHLANTIRISH.md)

---

## 🚀 Qanday o‘rganish kerak

1. **O‘qib o‘tmang — sinang.** Har bir buyruqni Kali/Ubuntu VM terminalida bajarib ko‘ring.
2. **Nima uchun ishlashini tushuning.** Buyruqni yodlash emas, mexanizmni tushunish muhim.
3. **Red + Blue birga.** Har bir hujumni o‘rganganda, "buni qanday aniqlayman va to‘xtataman?" deb so‘rang.
4. **Hujjatlang.** O‘zingizning yechimlaringizni yozib boring (CTF write-up).

---

*Tuzuvchi: NOVOY ta'lim materiali · Yangilangan: 2026*
