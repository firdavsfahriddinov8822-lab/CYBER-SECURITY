# ⚔️ Red Team · C2, EDR/AMSI/ETW mexanizmlari va evasion (advanced — mexanizm + detection)

> **Qisqacha:** Advanced red team’ning yuragi — himoya **qanday ishlaydi** va uni **qanday aylanib o‘tish kategoriyalari** bor. Bu sahifa mexanizm darajasida: C2 arxitekturasi, EDR userland hooking, AMSI, ETW, process injection kategoriyalari — har biriga **blue team detection**. Maqsad: ikkala tomonni ham tushunish.
>
> ⚠️ **Eslatma:** Bu yerda muayyan mahsulotni bugun aldaydigan tayyor "copy-paste bypass" kodi **yo‘q** — bu operatsion zarar beradi. O‘rniga mexanizm, kategoriya va aniqlash. Haqiqiy engagement’da bu ishlar litsenziyali tool va yozma ruxsat bilan professional bajariladi. Qonuniy eslatma tagida.

---

## 1. C2 arxitekturasi

```
[Operator] ── [Team Server] ── [Redirector(lar)] ── [Internet] ── [Beacon/Implant @ target]
```
- **Implant/Beacon** — target’dagi agent. Davriy "check-in" (poll) qiladi.
- **Team server** — operator boshqaradigan markaz (Sliver/Mythic/Havoc/Cobalt Strike).
- **Redirector** — team server’ni yashiradi (nginx/socat/Cloudflare). Bitta "yonsa", server himoyalangan.

### Kanal turlari
| Kanal | Izoh | Detection yuzasi |
|---|---|---|
| HTTPS | Eng keng tarqalgan | JA3/JA3S, sertifikat, beacon naqsh |
| DNS | Sekin, lekin firewall’dan o‘tadi | DNS hajmi/entropiya, TXT so‘rovlar |
| SMB/named pipe | Ichki (peer-to-peer) | Pipe nomlari, SMB anomaliya |
| Domain fronting | CDN ortida yashirish (ko‘p CDN yopgan) | SNI vs Host nomuvofiqligi |

### Beacon OPSEC parametrlari (tushuncha)
- **Sleep/jitter** — check-in oralig‘i + tasodifiylik (naqshni buzish uchun).
- **Malleable profile** — trafikni qonuniy ko‘rsatish (masalan, soxta "jquery" so‘rovi).
- 🛡️ **Detection**: muntazam interval (hatto jitter bilan ham statistik), JA3 fingerprint, uzoq ulanish, "sleeping" implant xotira izi.

## 2. EDR qanday ishlaydi (buni bilmasdan evasion yo‘q)

EDR (Endpoint Detection & Response) — host’dagi harakatni kuzatuvchi sensorlar to‘plami:

| Mexanizm | Nima ko‘radi |
|---|---|
| **Userland hooking** | EDR DLL muhim WinAPI (`NtAllocateVirtualMemory`, `NtWriteVirtualMemory`...) ichiga "ilmoq" qo‘yadi, chaqiruvlarni tekshiradi |
| **Kernel callbacks** | `PsSetCreateProcessNotifyRoutine` — jarayon/thread/image yuklanishi |
| **ETW** | Event Tracing for Windows — tizim telemetriyasi |
| **AMSI** | Skript/makro kontentini antivirus’ga uzatadi |
| **Minifilter** | Fayl tizimi operatsiyalari |

**Asosiy g‘oya:** EDR ko‘p "ko‘z"ga ega. Bitta ko‘zni yopish — boshqasi ko‘radi. Shuning uchun zamonaviy detection **behavioral** (bitta API emas, butun zanjir).

## 3. AMSI (Antimalware Scan Interface)

### Mexanizm
PowerShell/VBScript/JScript/Office makro kodni **bajarishdan oldin** `AmsiScanBuffer` orqali AV’ga yuboradi. Zararli naqsh → bloklanadi.

```
PowerShell skript → AmsiScanBuffer() → Defender → "zararli" → bloklangan
```

### Evasion kategoriyalari (tushuncha, kod emas)
- **Obfuscation** — signaturani buzish (lekin behavioral baribir ko‘radi).
- **In-memory patching** — `amsi.dll`dagi funksiyani xotirada o‘zgartirish (klassik, lekin EDR buni aniqlaydi — xotira yozilishi, DLL butunligi).
- **PowerShell’dan voz kechish** — CLR’ni boshqa yo‘l bilan yuklash.

🛡️ **Detection**: AMSI bypass urinishi o‘zi telemetriya beradi — `amsi.dll` xotira modifikatsiyasi (EDR ko‘radi), AMSI "amsiInitFailed" anomaliyasi, Event log. Microsoft AMSI bypasslarni muntazam yopadi.

## 4. ETW (Event Tracing for Windows)

### Mexanizm
Windows ichidagi keng telemetriya shinasi. EDR `Microsoft-Windows-Threat-Intelligence` kabi provayderlarni tinglaydi (masalan, `NtProtectVirtualMemory` chaqiruvlari — injection belgisi).

### Evasion tushunchasi
"ETW patching" — provayderga ma'lumot borishini to‘xtatish (`EtwEventWrite` ni neytrallash).

🛡️ **Detection**: ETW provayder to‘satdan "jim" bo‘lishi anomaliya; kernel-level ETW-TI patch qilib bo‘lmaydi; EDR o‘z sensoriga ishonadi.

## 5. Userland unhooking (tushuncha)

EDR userland hook’lari **o‘z jarayoningizda** bo‘lgani uchun, nazariy jihatdan ularni "tozalash" mumkin (`ntdll.dll`ning toza nusxasini diskdan yuklab). Kategoriyalar: direct syscalls, indirect syscalls, "Hell's Gate/Halos Gate" tushunchalari.

🛡️ **Detection**: direct syscall anomaliyasi (call stack `ntdll` dan boshlanmaydi), ETW-TI, kernel callback’lar userland’dan mustaqil. Zamonaviy EDR call-stack tahlil qiladi.

## 6. Process injection kategoriyalari

| Texnika | Tushuncha | Detection |
|---|---|---|
| Classic DLL injection | `VirtualAllocEx`+`WriteProcessMemory`+`CreateRemoteThread` | Sysmon 8, EDR — klassik, osh ushlanadi |
| Reflective DLL | Diskka yozmasdan DLL yuklash | Memory scan, RWX sahifa |
| Process Hollowing | Qonuniy jarayonni "bo‘shatib" almashtirish | Image/memory nomuvofiqligi |
| APC injection | Thread APC navbatiga | Behavioral |
| Thread hijacking | Mavjud thread kontekstini o‘zgartirish | Call-stack anomaliya |

🛡️ **Umumiy detection**: RWX (read-write-execute) xotira sahifalari, `CreateRemoteThread` (Sysmon 8), `ProcessAccess` LSASS’ga (Sysmon 10), image-memory nomuvofiqligi, unbacked memory’dan execution.

## 7. LOLBAS / Living off the Land

O‘z tool’ingni tashlamay, **ishonchli Windows binarlarini** ishlatish: `rundll32`, `mshta`, `regsvr32`, `certutil`, `msbuild`, `wmic`. Diskda yangi "zararli" fayl yo‘q → statik AV ko‘rmaydi.

🛡️ **Detection**: behavioral — `certutil` nega internetdan yuklayapti? `rundll32` nega tarmoqqa ulanyapti? Command-line va parent-child anomaliya (LOLBAS-project.github.io har biriga detection beradi).

## 8. OPSEC qoidalari (operatsion)
- **Diskka yozma** — in-memory ishla.
- **Minimal shovqin** — har action detection yuzasi.
- **Toza infra** — redirector, domen reputatsiyasi.
- **Vaqt** — ish vaqtida (shovqinga singib ketish).
- **Tool hygiene** — default sozlamalar (port 4444, default sertifikat) = ushlanish.

## 9. 🛡️ BLUE TEAM — evasionni aniqlash falsafasi

**Pyramid of Pain** (David Bianco): raqibga qancha "og‘riq" berasiz?
```
TTP           ← eng og‘riqli (xulq-atvor o‘zgartirish qiyin) ★ shu yerga qarating
Tools
Network/Host Artifacts
Domain Names
IP Addresses
Hash Values     ← eng oson (raqib soniyada o‘zgartiradi)
```
Xulosa: hash/IP’ga emas, **xulq-atvorga** (behavior) detection quring.

### Amaliy detection stacki
- **Sysmon** (to‘liq konfig — SwiftOnSecurity/Olaf config) + **ETW**.
- **EDR** (behavioral, memory scanning).
- **Sigma** qoidalari (detection-as-code).
- **Threat hunting** (gipoteza asosida qidirish).
- **Deception** (honeypot/honeytoken).
- **Purple team** — red bilan birga qoidalarni sinash va yaxshilash.

## 10. Amaliy (lab)
1. **Atomic Red Team** bilan har bir ATT&CK texnikasini o‘z lab’ingizda ishga tushiring.
2. **Blue:** Sysmon + Sigma bilan ularning har birini ushlashga harakat qiling.
3. Qaysi texnikani o‘tkazib yubordingiz? → detection gap → yangi qoida yozing.
4. Purple team hisobotini yozing (nima ushlandi, nima yo‘q, nega).

---

---

## ⚖️ Qonuniy eslatma

Bu sahifadagi tool va texnikalar **faqat o‘zingizga tegishli yoki egasidan yozma ruxsat (Rules of Engagement) olingan** tizimlarda qo‘llanadi. Ruxsatsiz skanerlash, parol sinash, kirish yoki ma’lumot o‘g‘irlash — O‘zbekiston Jinoyat Kodeksi (272–278-moddalar) va xalqaro qonunlar bo‘yicha **jinoiy javobgarlik**. Professional pentest doim **scope hujjati + yozma ruxsat** bilan boshlanadi. Mashq uchun: o‘z VM laboratoriyangiz, TryHackMe, Hack The Box, VulnHub.
