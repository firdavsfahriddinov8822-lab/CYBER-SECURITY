# ⚔️ Red Team — to‘liq hujum zanjiri (advanced, ATT&CK bo‘yicha)

> **Qisqacha:** Red team — tashkilotni **ruxsat bilan**, haqiqiy raqib kabi sinab, himoyaning kuchli/zaif tomonini aniqlash. Bu bo‘lim engagement lifecycle’ni MITRE ATT&CK taktikalariga bog‘laydi: Recon → Initial Access → Execution → Persistence → PrivEsc → Defense Evasion → Credential Access → Discovery → Lateral Movement → Collection → C2 → Exfiltration → Impact. Har bosqichda tool, texnika va **blue team detection**.
>
> To‘liq tafsilot pastda. Qonuniy eslatma tagida. **Red team doim yozma ruxsat (RoE) bilan boshlanadi.**

---

## 0. Red team vs Pentest vs Vuln Assessment
| | Maqsad | Ko‘lam |
|---|---|---|
| Vuln Assessment | Zaifliklarni sanash | Keng, chuqur emas |
| Pentest | Zaifliklarni tasdiqlash/ekspluatatsiya | Belgilangan scope |
| **Red Team** | **Detection/response’ni sinash** (maqsadga erishish) | Butun tashkilot, yashirin |
| Purple Team | Red+Blue birga ishlash | Detection yaxshilash |

## 1. Engagement lifecycle (boshqaruv)
1. **Scoping & RoE** — yozma ruxsat, maqsad ("flag"), cheklovlar, vaqt, kontakt.
2. **Threat modeling** — qaysi APT’ni taqlid qilamiz (TTP’lar).
3. **Recon → Impact** (pastdagi ATT&CK zanjiri).
4. **Reporting** — topilmalar, zanjir, detection gap, tavsiya.
5. **Debrief / Purple** — blue team bilan birga qayta ko‘rib chiqish.

---

## 2. ATT&CK taktikalari bo‘yicha

### TA0043 — Reconnaissance
Nishon haqida ma'lumot (passiv > aktiv).
- **Tool**: theHarvester, Amass, Shodan, LinkedIn/OSINT, Maltego.
- **Texnika**: subdomen, email format, texnologiya stacki, xodimlar.
- 🛡️ **Detection**: passiv recon’ni aniqlash qiyin; aktiv skanni IDS/honeypot ushlaydi.

### TA0042 — Resource Development
Infratuzilma tayyorlash: C2 serverlar, domenlar (categorization, domain fronting tushunchasi), phishing infra, payloadlar. OPSEC: redirectorlar, toza domenlar.

### TA0001 — Initial Access
Birinchi kirish nuqtasi.
- **Phishing** (T1566) — eng ko‘p (spearphishing, malicious attachment/link). GoPhish bilan kampaniya.
- **External service** — ochiq RDP/VPN/web zaiflik, zaif parol.
- **Valid accounts** — sizdirilgan kredentsial (breach DB).
- 🛡️ **Detection**: email filtering, MFA, web filtering, anomal login.

### TA0002 — Execution
Kodni ishga tushirish.
- **PowerShell/CMD/WMI**, LOLBAS (ishonchli Windows binarlari — `rundll32`, `mshta`, `regsvr32`).
- **Scheduled task**, service.
- 🛡️ **Detection**: Sysmon Event 1 (process), command-line logging, AMSI, script block logging.

### TA0003 — Persistence
Qayta kirishni ta'minlash.
- Registry Run keys, Scheduled Task, Service, WMI event subscription, startup folder.
- AD: DACL backdoor, ADCS persistence, Golden Ticket.
- 🛡️ **Detection**: autoruns audit, yangi task/service, registry monitoring (Sysmon 12/13).

### TA0004 — Privilege Escalation
(Batafsil: [`../02-middle/04-privilege-escalation.md`](../02-middle/04-privilege-escalation.md))
- Windows: token (SeImpersonate→Potato), service misconfig, UAC bypass tushunchasi.
- Linux: SUID, sudo, cron, capabilities, kernel.
- 🛡️ **Detection**: yangi SUID, token manipulyatsiya, privesc naqshlari.

### TA0005 — Defense Evasion
(Advanced mexanizmlar: [`03-evasion-opsec.md`](03-evasion-opsec.md))
- AMSI/ETW mexanizmi, obfuscation, in-memory execution, LOLBAS, process injection kategoriyalari, "living off the land".
- 🛡️ **Detection**: EDR behavioral, ETW (unhooking anomaliyasi), AMSI, memory scanning.

### TA0006 — Credential Access
- **Mimikatz** (LSASS), DCSync, Kerberoasting/AS-REP, Responder+relay, credential in files/registry.
- 🛡️ **Detection**: LSASS access (Sysmon 10), Credential Guard, Event 4769/4662, honeytokens.

### TA0007 — Discovery
Ichki tarmoqni o‘rganish: `net`, `nltest`, BloodHound, port scan, AD enum.
- 🛡️ **Detection**: ommaviy LDAP so‘rov, internal scan, BloodHound kollektor naqshi.

### TA0008 — Lateral Movement
- PtH/PtT, PsExec/WMI/WinRM, RDP, SMB.
- **Tool**: Impacket (psexec/wmiexec), evil-winrm, CrackMapExec/NetExec.
- 🛡️ **Detection**: anomal admin logon (4624 type 3), yangi service (7045), "impossible travel", segmentatsiya.

### TA0009 — Collection
Maqsadli ma'lumotni yig‘ish (fayl, email, DB, screenshot, keylog tushunchasi).
- 🛡️ **Detection**: ommaviy fayl kirishi, arxivlash anomaliyasi (DLP).

### TA0011 — Command & Control
(Advanced: [`03-evasion-opsec.md`](03-evasion-opsec.md))
- C2 freymvork (Sliver/Mythic/Havoc/Cobalt Strike), beacon, HTTPS/DNS/malleable profile tushunchasi, redirectorlar, domain fronting.
- 🛡️ **Detection**: beacon jitter/interval, JA3/JA3S, DNS tunnel, nonstandart TLS, uzoq ulanish.

### TA0010 — Exfiltration
Ma'lumotni chiqarish: C2 kanali, DNS/HTTPS, bulut (legitimate service abuse).
- 🛡️ **Detection**: katta outbound, DNS hajmi, DLP, bulutga anomal yuklash.

### TA0040 — Impact
Maqsad (red team’da odatda "flag", real zarar emas): ransomware simulyatsiya, ma'lumot buzish — faqat RoE ruxsat bergan darajada.

---

## 3. OPSEC (red team)
- **Minimal iz**: in-memory, LOLBAS, keraksiz tool tashlamaslik.
- **Attribution**: toza infra, vaqt zonasi, til izlari.
- **Logla**: har harakatni (keyin blue team bilan solishtirish uchun).
- **Blast radius**: zararni cheklash, production ehtiyot.

## 4. Hujjatlash va hisobot
- **Executive summary** (rahbarlar uchun, texniksiz).
- **Attack narrative** (zanjir, qadamba-qadam).
- **Detection gap** (blue team nimani o‘tkazib yubordi).
- **Remediation** (aniq, ustuvorlashtirilgan tavsiyalar).

## 5. APT emulation (advanced)
Haqiqiy guruhlarning TTP’larini taqlid (ATT&CK Navigator bilan xaritalash). **Atomic Red Team** (https://github.com/redcanaryco/atomic-red-team) — har bir texnikani test qilish uchun.

## 6. Bu bo‘limdagi sahifalar
- [`02-reverse-bind-shell.md`](02-reverse-bind-shell.md) — shell’lar (to‘liq)
- [`03-evasion-opsec.md`](03-evasion-opsec.md) — C2, EDR/AMSI/ETW mexanizmlari, evasion kategoriyalari (+ detection)
- Tool’lar: [`../tools/README.md`](../tools/README.md)

## 7. Kasbiy sertifikatlar (advanced yo‘l)
OSCP → OSEP (evasion/AD) → CRTO (red team ops) → OSED (exploit dev) → CRTP/CRTE (AD).

---

---

## ⚖️ Qonuniy eslatma

Bu sahifadagi tool va texnikalar **faqat o‘zingizga tegishli yoki egasidan yozma ruxsat (Rules of Engagement) olingan** tizimlarda qo‘llanadi. Ruxsatsiz skanerlash, parol sinash, kirish yoki ma’lumot o‘g‘irlash — O‘zbekiston Jinoyat Kodeksi (272–278-moddalar) va xalqaro qonunlar bo‘yicha **jinoiy javobgarlik**. Professional pentest doim **scope hujjati + yozma ruxsat** bilan boshlanadi. Mashq uchun: o‘z VM laboratoriyangiz, TryHackMe, Hack The Box, VulnHub.
