# Middle · OWASP Top 10 — web zaifliklar (zaif + tuzatilgan kod)

> **Qisqacha:** OWASP Top 10 — eng keng tarqalgan web zaifliklar ro‘yxati (2021). Har biri uchun: nima, qanday topiladi, **zaif kod → tuzatilgan kod**, va himoya. Dasturchi ham, pentester ham bilishi shart.
>
> To‘liq tafsilot pastda. Mashqlar faqat DVWA/Juice Shop/PortSwigger Academy’da.

---

## A01 — Broken Access Control (buzilgan kirish nazorati)
Eng ko‘p uchraydigan. Foydalanuvchi o‘ziga ruxsat berilmagan narsaga kiradi.

### IDOR misoli
```
GET /api/invoice/1001   → o‘z hisob-fakturangiz
GET /api/invoice/1002   → BOSHQANIKI ko‘rinadi!  ← IDOR
```
```javascript
// ❌ ZAIF
app.get('/api/invoice/:id', (req, res) => {
  res.json(db.getInvoice(req.params.id));   // egasini tekshirmaydi!
});
// ✅ TUZATILGAN
app.get('/api/invoice/:id', auth, (req, res) => {
  const inv = db.getInvoice(req.params.id);
  if (inv.ownerId !== req.user.id) return res.status(403).send('Taqiqlangan');
  res.json(inv);
});
```
**Himoya:** har so‘rovda server tomonda egalik/rol tekshiruvi. Default-deny. > NOVOY POS’da `canSee/canWrite` aynan shu — server har hodisani egalik bo‘yicha tekshiradi.

## A02 — Cryptographic Failures
Zaif yoki yo‘q shifrlash. Parolni ochiq saqlash, HTTP, eski algoritm.
```python
# ❌ ZAIF
hash = hashlib.md5(password.encode()).hexdigest()
# ✅ TUZATILGAN
import bcrypt
hash = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
```
**Himoya:** TLS majburiy (HSTS), bcrypt/scrypt/Argon2 + salt, AES-256, maxfiy kalitlarni kodda saqlamaslik.

## A03 — Injection (SQL, NoSQL, Command)
Foydalanuvchi kiritmasi kod sifatida bajariladi.

### SQL Injection
```php
// ❌ ZAIF
$q = "SELECT * FROM users WHERE name='$name'";
// kirish: ' OR '1'='1  →  hamma yozuv qaytadi
// ✅ TUZATILGAN (parametrli so‘rov)
$stmt = $pdo->prepare("SELECT * FROM users WHERE name=?");
$stmt->execute([$name]);
```
### Command Injection
```python
# ❌ ZAIF
os.system(f"ping {host}")        # host="8.8.8.8; rm -rf /"
# ✅ TUZATILGAN
subprocess.run(["ping","-c1",host], shell=False)
```
**Himoya:** parametrli so‘rov (prepared statements), input validatsiya, ORM, `shell=False`.

## A04 — Insecure Design
Arxitektura darajasidagi xato. Masalan: parol tiklashda limit yo‘q, biznes mantiq zaif. **Himoya:** threat modeling, xavfsiz dizayn namunalari.

## A05 — Security Misconfiguration
Default parol, ochiq xato xabarlari, keraksiz xizmatlar, yo‘q xavfsizlik headerlari.
```
# ❌ Default admin/admin, debug=True production’da, ochiq .git/
# ✅ Default’larni o‘zgartirish, debug off, headerlar, minimal sath
```

## A06 — Vulnerable and Outdated Components
Eski kutubxona/framework (Log4Shell, eski WordPress plagin).
```bash
npm audit            # Node zaifliklari
pip-audit            # Python
```
**Himoya:** muntazam yangilash, SBOM, Dependabot.

## A07 — Identification and Authentication Failures
Zaif parol siyosati, brute force’ga ochiq login, zaif sessiya.
```javascript
// ✅ Himoya: rate limit + lockout
if (failedAttempts[ip] > 5) return res.status(429).send('Keyinroq urining');
```
**Himoya:** MFA, kuchli parol, rate limit, xavfsiz sessiya (HttpOnly, Secure, SameSite), bcrypt.

## A08 — Software and Data Integrity Failures
Imzosiz yangilanish, ishonchsiz deserializatsiya, CI/CD buzilishi.
**Himoya:** imzo tekshirish, SRI, ishonchli manba.

## A09 — Security Logging and Monitoring Failures
Log yo‘q → hujum sezilmaydi. **Himoya:** barcha auth/kirish hodisalarini log qilish, SIEM, alert. (Blue team bo‘limiga qarang.)

## A10 — Server-Side Request Forgery (SSRF)
Server foydalanuvchi bergan URL’ga so‘rov yuboradi → ichki tarmoqqa kirish.
```python
# ❌ ZAIF
requests.get(user_url)    # user_url=http://169.254.169.254/ (cloud metadata!)
# ✅ TUZATILGAN: allowlist, ichki IP’larni bloklash
if urlparse(user_url).hostname in ALLOWED_HOSTS: ...
```

## Amaliy
1. **DVWA** — har bir zaiflikni "low→high" darajada sinang.
2. **PortSwigger Academy** (bepul) — eng yaxshi web lab.
3. Har zaiflikni topgach: "qanday kod bilan tuzataman?" deb yozing.

---

---

## ⚖️ Qonuniy eslatma

Bu sahifadagi tool va texnikalar **faqat o‘zingizga tegishli yoki egasidan yozma ruxsat (Rules of Engagement) olingan** tizimlarda qo‘llanadi. Ruxsatsiz skanerlash, parol sinash, kirish yoki ma’lumot o‘g‘irlash — O‘zbekiston Jinoyat Kodeksi (272–278-moddalar) va xalqaro qonunlar bo‘yicha **jinoiy javobgarlik**. Professional pentest doim **scope hujjati + yozma ruxsat** bilan boshlanadi. Mashq uchun: o‘z VM laboratoriyangiz, TryHackMe, Hack The Box, VulnHub.
