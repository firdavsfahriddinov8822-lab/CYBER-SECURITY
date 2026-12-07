# 🧪 Laboratoriya qurish (Lab Setup)

> **Qisqacha:** Hech narsani o‘rganishdan oldin — **xavfsiz, izolyatsiyalangan muhit** quramiz. Barcha hujum mashqlari faqat shu lab ichida yoki ruxsat berilgan onlayn platformalarda bajariladi. Internetdagi begona tizimda emas.

---

## 1. Nega alohida lab kerak?

- Hujum tool’lari (Metasploit, nmap, Hydra) haqiqiy tarmoqda **iz qoldiradi** va ruxsatsiz ishlatilsa — jinoyat.
- Virtual mashinalar bir-biridan va asosiy kompyuteringizdan **izolyatsiya** qilinadi — zarar tarqalmaydi.
- Snapshot olib, buzilgan tizimni bir soniyada tiklash mumkin.

## 2. Virtualizatsiya platformasi

| Vosita | Platforma | Narx |
|---|---|---|
| **VirtualBox** | Windows/Mac/Linux | Bepul |
| **VMware Workstation Player** | Windows/Linux | Bepul (shaxsiy) |
| **VMware Fusion** | Mac | Bepul |
| **Proxmox** | Server (bare-metal) | Bepul |

## 3. Minimal lab tarkibi

```
┌─────────────────────────────────────────────┐
│           HOST (sizning kompyuteringiz)       │
│  ┌─────────────┐        ┌──────────────────┐ │
│  │   Kali Linux │        │  Metasploitable2 │ │
│  │  (attacker)  │◄──────►│   (zaif target)  │ │
│  │ 192.168.56.10│  Host- │  192.168.56.20   │ │
│  └─────────────┘  Only   └──────────────────┘ │
│                   Network                      │
└─────────────────────────────────────────────┘
```

**Muhim:** Target VM’larni **Host-Only** yoki **Internal Network** rejimiga qo‘ying — ular internetga chiqmasin. Shunda zaif mashina tashqaridan hujumga ochiq qolmaydi.

## 4. Kerakli VM’lar

### Hujumchi (attacker)
- **Kali Linux** — https://www.kali.org/get-kali/ (barcha tool’lar oldindan o‘rnatilgan)
- yoki **Parrot Security OS** — https://parrotsec.org/

### Nishon (intentionally vulnerable — qasddan zaif)
| VM | Nima o‘rgatadi | Havola |
|---|---|---|
| **Metasploitable 2** | Linux xizmat zaifliklari | https://sourceforge.net/projects/metasploitable/ |
| **Metasploitable 3** | Windows + Linux, zamonaviyroq | https://github.com/rapid7/metasploitable3 |
| **DVWA** | Web zaifliklar (SQLi, XSS...) | https://github.com/digininja/DVWA |
| **OWASP Juice Shop** | Zamonaviy web app xavfsizligi | https://github.com/juice-shop/juice-shop |
| **VulnHub** | Yuzlab boot2root VM | https://www.vulnhub.com/ |
| **GOAD** (Game of AD) | Active Directory laboratoriya | https://github.com/Orange-Cyberdefense/GOAD |

## 5. Onlayn platformalar (VM qurmasdan)

| Platforma | Daraja | Havola |
|---|---|---|
| **OverTheWire (Bandit)** | Boshlang‘ich Linux | https://overthewire.org/wargames/bandit/ |
| **picoCTF** | Beginner CTF | https://picoctf.org/ |
| **TryHackMe** | Beginner → Advanced (yo‘l-yo‘riqli) | https://tryhackme.com/ |
| **Hack The Box** | Intermediate → Pro | https://www.hackthebox.com/ |
| **pwn.college** | Binary/system security | https://pwn.college/ |
| **PortSwigger Web Security Academy** | Web (bepul, eng yaxshi) | https://portswigger.net/web-security |

## 6. Snapshot workflow

1. VM’ni toza o‘rnating.
2. **Snapshot oling** ("clean install").
3. Mashq qiling, buzing.
4. Tugagach — snapshot’ga qayting.

## 7. Birinchi tekshiruv

Kali’da:
```bash
ip addr                 # o‘z IP’ingizni ko‘ring
ping -c2 192.168.56.20  # target bilan aloqa bormi
nmap -sn 192.168.56.0/24 # lab tarmog‘idagi hostlar
```

---

> Keyingi qadam: [`00-ctf-linux-asoslari`](../00-ctf-linux-asoslari/README.md) — Linux poydevori.
