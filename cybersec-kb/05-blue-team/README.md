# 🛡️ Blue Team — mudofaa, detection, IR (advanced)

> **Qisqacha:** Blue team — hujumni **aniqlash, to‘xtatish va javob berish**. Bu bo‘lim advanced detection engineering’ni Red Team bo‘limidagi har bir hujumga bog‘laydi: log manbalari, SIEM, Sysmon/ETW, Sigma qoidalari (detection-as-code), threat hunting, incident response (IR) lifecycle, va hardening. Red’ni o‘qidingiz — endi uni ushlang.
>
> To‘liq tafsilot pastda.

---

## 1. Blue team funksiyalari
| Funksiya | Nima |
|---|---|
| **SOC** | 24/7 monitoring, alert triage |
| **Detection Engineering** | Qoida/analitika yozish |
| **Threat Hunting** | Gipoteza asosida proaktiv qidirish |
| **Incident Response (DFIR)** | Hodisaga javob, forensika |
| **Threat Intel** | Raqib TTP’lari (IOC/TTP) |
| **Hardening** | Hujum yuzasini kamaytirish |

## 2. Log manbalari (ko‘rmasang — ushlay olmaysan)

### Windows
| Event ID | Nima |
|---|---|
| 4624 / 4625 | Logon muvaffaqiyat / xato |
| 4672 | Imtiyozli logon |
| 4688 | Jarayon yaratish (+ command line) |
| 4697 / 7045 | Service o‘rnatish |
| 4698 | Scheduled task |
| 4768 / 4769 / 4771 | Kerberos (TGT/TGS) |
| 4662 / 5136 | AD ob'ekt kirish/o‘zgarish |
| 1102 | Audit log tozalandi (❗) |

### Sysmon (eng muhim — chuqur telemetriya)
| Event | Nima |
|---|---|
| 1 | Process create (hash, cmdline, parent) |
| 3 | Network connection |
| 7 | Image/DLL load |
| 8 | CreateRemoteThread (injection) |
| 10 | ProcessAccess (LSASS!) |
| 11 | File create |
| 12/13/14 | Registry |
| 22 | DNS query |
> Konfig: **SwiftOnSecurity** yoki **Olaf Hartong** sysmon-modular.

### Linux
- **auditd** (syscall, fayl, exec), **journald**, `/var/log/auth.log`, **eBPF** (Falco, Tetragon).

### Tarmoq
- **Zeek** (conn/dns/http/ssl loglar), **Suricata** (IDS alert), NetFlow, firewall.

## 3. SIEM / analitika platformasi
- **Elastic (ELK)** + Elastic Security, **Wazuh** (bepul XDR), **Splunk**, **Microsoft Sentinel**, **OpenSearch**.
- Vazifa: barcha logni markazlashtirish → korrelyatsiya → alert → dashboard.

## 4. Detection Engineering (asosiy ko‘nikma)

### Detection as Code — Sigma
Platformadan mustaqil qoida formati. Sigma → Splunk/Elastic/Sentinel’ga konvertatsiya (sigma-cli / pySigma).

```yaml
title: LSASS Memory Access (Credential Dumping)
id: a1b2c3
status: stable
logsource: {product: windows, service: sysmon}
detection:
  selection:
    EventID: 10
    TargetImage|endswith: '\lsass.exe'
    GrantedAccess:
      - '0x1010'
      - '0x1410'
  filter:
    SourceImage|endswith:
      - '\MsMpEng.exe'      # Defender — qonuniy
  condition: selection and not filter
level: high
tags: [attack.credential_access, attack.t1003.001]
```

### Detection sifati mezoni
- **False positive** kam (aks holda "alert fatigue").
- **ATT&CK’ga bog‘langan** (qaysi texnika).
- **Behavioral** (hash emas — Pyramid of Pain).
- **Testlangan** (Atomic Red Team bilan).

## 5. Red → Blue detection xaritasi (bu KB’ning yuragi)

| Red texnika | Qanday ushlanadi (Blue) |
|---|---|
| Nmap scan | Suricata port-scan, firewall korrelyatsiya |
| Reverse shell | Sysmon 1 (parent=web→bash/powershell), 3 (outbound), /dev/tcp |
| Reverse shell (Linux) | auditd: `bash -i`, `/dev/tcp/`, mkfifo+nc |
| Mimikatz / LSASS | Sysmon 10 (lsass access), Credential Guard |
| Kerberoasting | Event 4769 RC4, bitta akkaunt ko‘p SPN |
| AS-REP Roasting | Event 4768 preauth=0 |
| DCSync | Event 4662 replication GUID, DC bo‘lmagan hostdan |
| Pass-the-Hash | 4624 Type 3 + NTLM, anomal admin |
| Responder/LLMNR | LLMNR/NBT-NS trafik, ko‘p NTLMv2 |
| NTLM relay | SMB signing xato, relay naqsh |
| Lateral (PsExec) | Event 7045 (service), named pipe |
| Persistence (Run key) | Sysmon 12/13, autoruns |
| Process injection | Sysmon 8, RWX memory, call-stack |
| C2 beacon | JA3, interval, uzoq ulanish, DNS tunnel |
| LOLBAS (certutil) | Command-line: certutil + URL |
| AMSI bypass | amsi.dll memory mod, amsiInitFailed |
| Log tozalash | Event 1102 / auditd stop |
| ADCS (ESC) | Event 4886/4887, anomal SAN |
| Exfiltration | Katta outbound, DNS hajmi, DLP |

## 6. Threat Hunting (proaktiv)
Gipoteza → ma'lumot → tahlil → qoida.
- **Model**: MITRE ATT&CK, "Hunting Maturity Model".
- **Namuna gipoteza**: "Agar raqib Kerberoasting qilsa, 4769 RC4 anomaliyasi bo‘ladi."
- **Tool**: Velociraptor, OSQuery, Jupyter + Sigma, Elastic.
- **Stack counting**: kam uchraydigan (noyob) jarayon/ulanishlarni topish.

## 7. Incident Response (DFIR) lifecycle
**PICERL** (NIST):
1. **Preparation** — plan, tool, ruxsat, playbook.
2. **Identification** — hodisani aniqlash, ko‘lam.
3. **Containment** — izolyatsiya (tarmoqdan uzish).
4. **Eradication** — zararli komponentni yo‘qotish.
5. **Recovery** — tiklash, monitoring.
6. **Lessons Learned** — postmortem, detection yaxshilash.

### Forensika artefaktlari
- Windows: MFT, $UsnJrnl, Prefetch, ShimCache/AmCache, registry hives, Event logs, memory dump.
- Linux: bash_history, auth.log, cron, `/tmp`, systemd, memory.
- Tool: **Velociraptor**, **KAPE**, **Volatility** (memory), **Autopsy**, **plaso/log2timeline** (timeline).

## 8. Hardening (prevention — eng arzon himoya)
- **Patch management** (ko‘p hujum eski CVE).
- **Least privilege** + tiering (Tier 0/1/2).
- **MFA** hamma joyda.
- **Application allowlisting** (AppLocker/WDAC).
- **LAPS** (lokal admin parol), **gMSA**.
- **Network segmentatsiya** (lateral’ni cheklash).
- **LLMNR/NBT-NS off**, **SMB signing on**.
- **EDR** + to‘liq Sysmon.
- **Backup** (3-2-1, offline) — ransomware’ga qarshi.
- **Benchmark**: CIS Benchmarks, DISA STIG, Microsoft Security Baseline.

## 9. Deception (advanced)
- **Honeypot** (soxta server), **Honeytoken** (soxta SPN/akkaunt/fayl), **Canary** (canarytokens.org).
- Kam false positive, yuqori signal: honeytokenga tegsa — deyarli har doim buzilish.

## 10. Amaliy lab
1. **Wazuh** yoki **ELK** o‘rnating, Sysmon log yig‘ing.
2. **Atomic Red Team** bilan 10 ta texnikani ishga tushiring.
3. Har biriga **Sigma qoida** yozing, false positive’ni kamaytiring.
4. **DetectionLab** (https://github.com/clong/DetectionLab) — tayyor blue team lab.
5. IR mashqi: buzilgan VM’dan timeline tuzing (Velociraptor/KAPE).

## 11. Sertifikatlar (blue yo‘l)
BTL1/BTL2 (Blue Team Level), GCIA/GCIH/GCFA (SANS), CySA+, Elastic/Splunk sertifikatlari.

---

> Red’ni o‘qidingiz, Blue’ni o‘qidingiz — endi **Purple team**: ikkalasini birga mashq qiling. Eng tez o‘sish shu yerda.
