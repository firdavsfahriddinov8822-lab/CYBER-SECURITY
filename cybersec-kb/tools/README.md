# 🧰 Red Team / Pentest tool’lari katalogi

> **Qisqacha:** Kiberxavfsizlik mutaxassisi ishlatadigan tool’lar — kategoriya bo‘yicha. Har biri: **nima qiladi, qanday o‘rnatiladi, rasmiy havola**. Ko‘pchiligi Kali Linux’da oldindan bor. Kuchli (dual-use) tool’lar `⚠️` bilan belgilangan — ular faqat ruxsat berilgan muhitda.
>
> To‘liq jadvallar pastda. Umumiy qonuniy eslatma eng tagida.

**Belgilar:** 🟢 passiv/zararsiz · 🟡 aktiv (iz qoldiradi) · ⚠️ kuchli, ruxsatsiz ishlatilsa jinoyat

---

## 1. Recon va OSINT (ma'lumot yig‘ish)

| Tool | Nima qiladi | O‘rnatish / Havola |
|---|---|---|
| 🟢 **theHarvester** | Email, subdomen, host — ochiq manbalardan | `apt install theharvester` · https://github.com/laramies/theHarvester |
| 🟢 **Amass** | Subdomen enumeration (OWASP) | `apt install amass` · https://github.com/owasp-amass/amass |
| 🟢 **Subfinder** | Tez subdomen topish | https://github.com/projectdiscovery/subfinder |
| 🟢 **Maltego** | Grafik OSINT (shaxs, infratuzilma) | https://www.maltego.com/ |
| 🟢 **Shodan** | Internetga ulangan qurilmalar qidiruvi | https://www.shodan.io/ · `pip install shodan` |
| 🟢 **recon-ng** | Modulli recon freymvork | `apt install recon-ng` · https://github.com/lanmaster53/recon-ng |
| 🟢 **SpiderFoot** | Avtomatik OSINT | https://github.com/smicallef/spiderfoot |
| 🟢 **dnsrecon / dnsenum** | DNS enumeration | `apt install dnsrecon dnsenum` |
| 🟢 **whatweb** | Sayt texnologiyalarini aniqlash | `apt install whatweb` |

## 2. Skanerlash va enumeration

| Tool | Nima qiladi | O‘rnatish / Havola |
|---|---|---|
| 🟡 **Nmap** | Port/xizmat/OS skaneri (eng muhim) | `apt install nmap` · https://nmap.org/ |
| 🟡 **masscan** | Juda tez port skaner (butun internet) | `apt install masscan` · https://github.com/robertdavidgraham/masscan |
| 🟡 **RustScan** | Nmap’ni tezlashtiradi | https://github.com/RustScan/RustScan |
| 🟡 **enum4linux-ng** | SMB/Windows enumeration | https://github.com/cddmp/enum4linux-ng |
| 🟡 **nikto** | Web-server zaiflik skaneri | `apt install nikto` |
| 🟡 **nuclei** | Shablon asosida zaiflik skaneri | https://github.com/projectdiscovery/nuclei |
| 🟢 **autorecon** | Avtomatik enumeration (CTF/OSCP) | https://github.com/Tib3rius/AutoRecon |

## 3. Web application

| Tool | Nima qiladi | O‘rnatish / Havola |
|---|---|---|
| 🟡 **Burp Suite** | Web proxy — so‘rovlarni ushlash/o‘zgartirish (eng muhim) | https://portswigger.net/burp |
| 🟡 **OWASP ZAP** | Bepul web proxy/skaner | `apt install zaproxy` · https://www.zaproxy.org/ |
| 🟡 **sqlmap** ⚠️ | SQL injection avtomatlashtirish | `apt install sqlmap` · https://sqlmap.org/ |
| 🟡 **ffuf** | Web fuzzing (katalog/fayl/parametr) | `apt install ffuf` · https://github.com/ffuf/ffuf |
| 🟡 **gobuster / feroxbuster** | Katalog/subdomen brute | `apt install gobuster feroxbuster` |
| 🟡 **wpscan** | WordPress zaiflik skaneri | `apt install wpscan` |
| 🟢 **wappalyzer** | Texnologiya aniqlash (brauzer) | https://www.wappalyzer.com/ |

## 4. Parol va hash buzish

| Tool | Nima qiladi | O‘rnatish / Havola |
|---|---|---|
| ⚠️ **Hashcat** | GPU bilan hash buzish (eng tez) | `apt install hashcat` · https://hashcat.net/ |
| ⚠️ **John the Ripper** | CPU hash buzish, ko‘p format | `apt install john` · https://www.openwall.com/john/ |
| ⚠️ **Hydra** | Tarmoq xizmatlari login brute (SSH/FTP/HTTP) | `apt install hydra` |
| ⚠️ **Medusa** | Hydra alternativi | `apt install medusa` |
| ⚠️ **CrackMapExec / NetExec** | AD/SMB ommaviy autentifikatsiya audit | https://github.com/Pennyw0rth/NetExec |
| 🟢 **hashid / hash-identifier** | Hash turini aniqlash | `apt install hashid` |
| 🟢 **CeWL** | Saytdan wordlist yasash | `apt install cewl` |
| 🟢 **crunch** | Wordlist generatsiya | `apt install crunch` |

## 5. Exploitation freymvorklar

| Tool | Nima qiladi | O‘rnatish / Havola |
|---|---|---|
| ⚠️ **Metasploit Framework** | Exploit + payload + post (eng mashhur) | `apt install metasploit-framework` · https://www.metasploit.com/ |
| ⚠️ **msfvenom** | Payload/shellcode generatori (MSF ichida) | MSF bilan birga |
| 🟢 **searchsploit** | Exploit-DB lokal qidiruv | `apt install exploitdb` · https://www.exploit-db.com/ |
| ⚠️ **Impacket** | Windows/AD protokol skriptlari (psexec, secretsdump...) | `pip install impacket` · https://github.com/fortra/impacket |
| 🟢 **pwntools** | Binary exploit yozish kutubxonasi (CTF) | `pip install pwntools` |

## 6. Shell va C2 (Command & Control)

| Tool | Nima qiladi | O‘rnatish / Havola |
|---|---|---|
| 🟡 **netcat (nc)** | "Tarmoq pichoqchasi" — listener/shell | `apt install netcat-traditional` |
| 🟡 **socat** | netcat++ (TLS, to‘liq TTY) | `apt install socat` |
| 🟡 **pwncat-cs** | Zamonaviy reverse shell handler | `pip install pwncat-cs` |
| ⚠️ **Sliver** | Ochiq kodli C2 (zamonaviy, Go) | https://github.com/BishopFox/sliver |
| ⚠️ **Mythic** | Modulli C2 platforma | https://github.com/its-a-feature/Mythic |
| ⚠️ **Havoc** | Zamonaviy C2 | https://github.com/HavocFramework/Havoc |
| ⚠️ **Villain** | Reverse shell menejeri | https://github.com/t3l3machus/Villain |
| ⚠️ **Cobalt Strike** | Tijoriy C2 (sanoatda standart, litsenziyali) | https://www.cobaltstrike.com/ |
| 🟢 **revshells.com** | One-liner shell generatori (offline) | https://www.revshells.com/ |

## 7. Post-exploitation va Privilege Escalation

| Tool | Nima qiladi | O‘rnatish / Havola |
|---|---|---|
| 🟢 **LinPEAS / WinPEAS** | Linux/Windows privesc audit (eng mashhur) | https://github.com/peass-ng/PEASS-ng |
| 🟢 **linux-smart-enumeration (lse)** | Linux privesc tekshirish | https://github.com/diego-treitos/linux-smart-enumeration |
| 🟢 **GTFOBins** | Linux binary’larni privesc uchun ma'lumotnoma | https://gtfobins.github.io/ |
| 🟢 **LOLBAS** | Windows "yashab yurgan" binarlar | https://lolbas-project.github.io/ |
| 🟢 **pspy** | Root’siz jarayon/cron kuzatish | https://github.com/DominicBreuker/pspy |
| ⚠️ **linux-exploit-suggester** | Kernel exploit tavsiya | https://github.com/The-Z-Labs/linux-exploit-suggester |

## 8. Active Directory (korxona tarmoqlari)

| Tool | Nima qiladi | O‘rnatish / Havola |
|---|---|---|
| 🟡 **BloodHound** | AD hujum yo‘llarini grafik ko‘rsatish | https://github.com/SpecterOps/BloodHound |
| 🟡 **SharpHound** | BloodHound uchun ma'lumot yig‘uvchi | BloodHound bilan |
| ⚠️ **Mimikatz** | Windows xotira/kredentsial audit (parol, hash, ticket) | https://github.com/gentilkiwi/mimikatz |
| ⚠️ **Rubeus** | Kerberos hujum/audit (kerberoasting, AS-REP) | https://github.com/GhostPack/Rubeus |
| ⚠️ **Responder** | LLMNR/NBT-NS poisoning (hash tutish) | `apt install responder` · https://github.com/lgandx/Responder |
| ⚠️ **Certipy** | AD CS (sertifikat) hujum/audit | https://github.com/ly4k/Certipy |
| 🟢 **PingCastle** | AD xavfsizlik auditi (blue team ham) | https://www.pingcastle.com/ |
| 🟢 **PowerView / PowerSploit** | AD enumeration (PowerShell) | https://github.com/PowerShellMafia/PowerSploit |

## 9. Tarmoq / MITM / Wireless

| Tool | Nima qiladi | O‘rnatish / Havola |
|---|---|---|
| 🟢 **Wireshark** | Paket tahlili (GUI) | `apt install wireshark` |
| 🟡 **tcpdump** | Paket tahlili (CLI) | `apt install tcpdump` |
| ⚠️ **bettercap** | MITM, ARP spoof, tarmoq hujum freymvorki | `apt install bettercap` · https://www.bettercap.org/ |
| ⚠️ **Ettercap** | Klassik MITM | `apt install ettercap-graphical` |
| ⚠️ **aircrack-ng** | Wi-Fi audit (WPA handshake) | `apt install aircrack-ng` |
| ⚠️ **Wifite** | Wi-Fi hujumni avtomatlashtirish | `apt install wifite` |
| 🟡 **mitmproxy** | HTTP(S) intercept (dasturchi do‘sti) | `pip install mitmproxy` |

## 10. Wordlist va yordamchi

| Tool | Nima | Havola |
|---|---|---|
| **SecLists** | Barcha turdagi wordlist’lar (eng muhim) | https://github.com/danielmiessler/SecLists |
| **rockyou.txt** | Mashhur parol wordlist | Kali: `/usr/share/wordlists/rockyou.txt.gz` |
| **PayloadsAllTheThings** | Har xil payload/texnika to‘plami | https://github.com/swisskyrepo/PayloadsAllTheThings |
| **HackTricks** | Pentest metodologiya ensiklopediyasi | https://book.hacktricks.xyz/ |

## 11. 🛡️ Blue Team / Defensive

| Tool | Nima qiladi | Havola |
|---|---|---|
| **Wireshark/Zeek** | Tarmoq monitoring | https://zeek.org/ |
| **Suricata / Snort** | IDS/IPS (hujum aniqlash) | https://suricata.io/ |
| **Wazuh** | Ochiq kodli XDR/SIEM | https://wazuh.com/ |
| **Elastic (ELK)** | Log yig‘ish/tahlil | https://www.elastic.co/ |
| **Sysmon** | Windows chuqur logging | https://learn.microsoft.com/sysinternals/downloads/sysmon |
| **auditd** | Linux audit log | `apt install auditd` |
| **Velociraptor** | Endpoint DFIR/threat hunting | https://docs.velociraptor.app/ |
| **YARA** | Zararli fayl signaturasi | https://virustotal.github.io/yara/ |
| **Sigma** | Detection-as-code qoidalari | https://github.com/SigmaHQ/sigma |
| **OSQuery** | Hostni SQL bilan so‘roqlash | https://www.osquery.io/ |

---

## Tool o‘rnatish bo‘yicha umumiy maslahat

- **Kali/Parrot** — ko‘pchiligi oldindan bor. `apt update && apt install <tool>`.
- **Python tool’lar** — alohida muhitda: `pipx install <tool>` (tavsiya) yoki `pip install`.
- **Go tool’lar** — `go install github.com/.../tool@latest`.
- **GitHub tool’lar** — `git clone` + README’dagi ko‘rsatma.

---

---

## ⚖️ Qonuniy eslatma

Bu sahifadagi tool va texnikalar **faqat o‘zingizga tegishli yoki egasidan yozma ruxsat (Rules of Engagement) olingan** tizimlarda qo‘llanadi. Ruxsatsiz skanerlash, parol sinash, kirish yoki ma’lumot o‘g‘irlash — O‘zbekiston Jinoyat Kodeksi (272–278-moddalar) va xalqaro qonunlar bo‘yicha **jinoiy javobgarlik**. Professional pentest doim **scope hujjati + yozma ruxsat** bilan boshlanadi. Mashq uchun: o‘z VM laboratoriyangiz, TryHackMe, Hack The Box, VulnHub.
