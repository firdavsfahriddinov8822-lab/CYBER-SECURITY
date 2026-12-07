# Junior · Kriptografiya asoslari

> **Qisqacha:** Shifrlash — maxfiylik, yaxlitlik va autentifikatsiyaning poydevori. Bu bo‘lim: encoding vs hashing vs encryption farqi, simmetrik/asimmetrik shifr, hash funksiyalar, parol saqlash (bu eng muhim!), TLS, va amaliy misollar. CTF’dagi "crypto" bo‘limi uchun ham.
>
> To‘liq tafsilot pastda.

---

## 1. Uchta tushunchani ajrating (eng ko‘p chalkashlik)

| | Encoding | Hashing | Encryption |
|---|---|---|---|
| Maqsad | Format o‘zgartirish | Barmoq izi (fingerprint) | Maxfiylik |
| Qaytariladimi | ✅ Ha (kalit kerak emas) | ❌ Yo‘q (bir tomonlama) | ✅ Ha (kalit bilan) |
| Misol | Base64, URL, Hex | MD5, SHA-256, bcrypt | AES, RSA |
| Xavfsizlik | **Yo‘q!** | Yaxlitlik | Maxfiylik |

> ⚠️ **Base64 — shifrlash EMAS.** `echo "SGVsbG8=" \| base64 -d` → hammaga ochiq. Parolni base64 bilan "himoya qilish" — xato.

## 2. Encoding

```bash
echo -n "Hello" | base64              # SGVsbG8=
echo "SGVsbG8=" | base64 -d           # Hello
echo -n "Hello" | xxd                 # hex
python3 -c "print('salom'.encode().hex())"
```
CTF’da: base64, hex, ROT13, URL-encode, Base32 — ketma-ket qatlamlangan bo‘lishi mumkin. **CyberChef** (https://gchq.github.io/CyberChef/) — eng yaxshi vosita.

## 3. Hashing (bir tomonlama)

| Algoritm | Holat | Ishlatish |
|---|---|---|
| MD5 | ❌ Buzilgan (collision) | Faqat checksum |
| SHA-1 | ❌ Buzilgan | Ishlatmang |
| SHA-256 | ✅ Yaxshi | Yaxlitlik, imzo |
| SHA-512 | ✅ Yaxshi | Yaxlitlik |

```bash
echo -n "salom" | sha256sum
md5sum fayl.iso                        # yuklab olingan faylni tekshirish
```

### Hash xossalari
- Bir xil kirish → bir xil hash
- Kichik o‘zgarish → butunlay boshqa hash (avalanche)
- Hash’dan asl matnni tiklab bo‘lmaydi (faqat brute/rainbow bilan taxmin)

## 4. Parol saqlash — ENG MUHIM mavzu

❌ **Hech qachon:** parolni ochiq yoki oddiy hash (MD5/SHA) bilan saqlamang.

✅ **To‘g‘ri:** maxsus **sekin** parol-hash algoritmi + **salt**:

| Algoritm | Izoh |
|---|---|
| **bcrypt** | Klassik, ishonchli |
| **scrypt** | Xotira-og‘ir (GPU’ga qarshi) |
| **Argon2** | Zamonaviy standart (tavsiya) |
| **PBKDF2** | Eski, lekin hali ishlatiladi |

### Nega "sekin"?
Hashcat GPU bilan soniyasiga **milliardlab** SHA-256 sinaydi. bcrypt/scrypt esa ataylab sekin — soniyasiga mingtacha. Shuning uchun brute force amalda imkonsiz bo‘ladi.

### Salt nima?
Har parolga qo‘shiladigan tasodifiy qiymat. Bir xil parollar ham turli hash beradi → rainbow table ishlamaydi.

```python
# To‘g‘ri misol (Python)
import bcrypt
hash = bcrypt.hashpw(b"parol123", bcrypt.gensalt())
bcrypt.checkpw(b"parol123", hash)   # True
```

> NOVOY POS’da aynan **scrypt + salt** ishlatilgan — real misol. Parolni hech kim, hatto server ham, ochiq ko‘ra olmaydi.

## 5. Simmetrik shifrlash (bitta kalit)

Bir kalit — ham shifrlash, ham ochish. Tez. Katta ma'lumot uchun.

| Algoritm | Izoh |
|---|---|
| **AES-256** | Standart (AES-GCM — shifr + yaxlitlik) |
| ChaCha20 | AES alternativi (mobil) |
| DES/3DES | ❌ Eskirgan |

```bash
# AES bilan fayl shifrlash (OpenSSL)
openssl enc -aes-256-cbc -salt -in fayl.txt -out fayl.enc
openssl enc -aes-256-cbc -d -in fayl.enc -out fayl.txt
```
Muammo: kalitni qanday xavfsiz almashish? → asimmetrik shifr yechadi.

## 6. Asimmetrik shifrlash (kalit juftligi)

Ikki kalit: **public** (ochiq) va **private** (maxfiy).
- Public bilan shifrlangan — faqat private bilan ochiladi (maxfiylik).
- Private bilan imzolangan — public bilan tekshiriladi (autentifikatsiya).

| Algoritm | Ishlatish |
|---|---|
| **RSA** | Klassik (2048/4096 bit) |
| **ECC (ECDSA/Ed25519)** | Zamonaviy, qisqa kalit, tez |

```bash
# RSA kalit juftligi
ssh-keygen -t ed25519                  # SSH uchun (tavsiya)
openssl genrsa -out private.pem 4096
openssl rsa -in private.pem -pubout -out public.pem
```

## 7. TLS/HTTPS — hammasi birga

TLS handshake simmetrik va asimmetrikni birlashtiradi:
1. Server sertifikatini yuboradi (public key + CA imzosi)
2. Kalit almashinuvi (ECDHE) — vaqtinchalik simmetrik kalit
3. Keyingi barcha trafik AES bilan shifrlanadi

Himoya: eshitish (sniffing), MITM, soxtalashtirish.

## 8. Imzo (digital signature) va MAC
- **HMAC** — simmetrik kalit bilan yaxlitlik (JWT imzosi)
- **Digital signature** — private key bilan imzo, public bilan tekshiruv

## 9. CTF crypto uchun maslahatlar
- Avval **encoding**ni aniqlang (base64/hex/ROT) — CyberChef
- Hash bo‘lsa — `hashid`, keyin `hashcat`/`john` (faqat o‘z lab’ingiz)
- Zaif RSA (kichik `n`, bir xil modul) — maxsus texnikalar
- XOR — eng ko‘p uchraydigan oddiy shifr

## 10. Mini-amaliyot

1. `echo -n "parol" | md5sum` va `sha256sum` — farqni ko‘ring.
2. Python’da bcrypt bilan parol hashlang, tekshiring.
3. SSH kalit juftligi yarating, qismlarini tushuntiring.
4. CyberChef’da 3 qatlamli (base64→hex→ROT13) matnni yeching.

---

> Junior bo‘limi tugadi. Keyingi daraja: [Middle →](../02-middle/01-nmap.md)
