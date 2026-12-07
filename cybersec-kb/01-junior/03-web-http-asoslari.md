# Junior · Web va HTTP asoslari

> **Qisqacha:** Web — eng ko‘p hujum qilinadigan sath. Bu bo‘lim: HTTP so‘rov/javob, cookie va sessiya, autentifikatsiya, same-origin, REST API, va brauzer DevTools + curl bilan ishlash. OWASP Top 10’ni tushunish uchun poydevor.
>
> To‘liq tafsilot pastda.

---

## 1. Mijoz-server modeli

```
Brauzer ──HTTP so‘rov──►  Web server (nginx/Apache) ──► App (PHP/Node/Python) ──► DB (MySQL)
Brauzer ◄──HTTP javob──   (HTML/JSON)
```
Har bir qatlamning o‘z zaifligi bor: server (misconfiguration), app (injection, auth), DB (SQLi).

## 2. HTTP so‘rov anatomiyasi
```http
POST /login HTTP/1.1
Host: shop.example.com
User-Agent: Mozilla/5.0
Content-Type: application/x-www-form-urlencoded
Cookie: session=a1b2c3
Content-Length: 29

username=ali&password=secret
```
- **Metod** (POST), **yo‘l** (/login), **versiya** (HTTP/1.1)
- **Sarlavhalar** (headers)
- Bo‘sh qator
- **Tana** (body)

## 3. Muhim sarlavhalar (headers)

| Header | Vazifasi |
|---|---|
| `Host` | Qaysi sayt (virtual hosting) |
| `User-Agent` | Mijoz brauzeri |
| `Cookie` | Sessiya/holat |
| `Authorization` | Token/parol (`Bearer ...`, `Basic ...`) |
| `Content-Type` | Tana formati (`json`, `form`) |
| `Referer` | Qaysi sahifadan keldi |
| `X-Forwarded-For` | Asl IP (proxy ortida) |

### Xavfsizlik headerlari (blue team)
| Header | Himoya |
|---|---|
| `Content-Security-Policy` | XSS’ni cheklaydi |
| `Strict-Transport-Security` | HTTPS majburiy (HSTS) |
| `X-Frame-Options: DENY` | Clickjacking |
| `X-Content-Type-Options: nosniff` | MIME sniffing |
| `Set-Cookie: HttpOnly; Secure; SameSite` | Cookie o‘g‘irlashdan |

> NOVOY POS serverida aynan shular qo‘yilgan — bu amaliy misol.

## 4. Cookie va sessiya

- **Cookie** — brauzerda saqlanadigan kichik ma'lumot. Har so‘rovda avtomatik yuboriladi.
- **Session** — serverdagi holat; cookie’dagi `session_id` orqali bog‘lanadi.
- **Token (JWT)** — o‘zi ichida ma'lumot saqlaydigan imzolangan token.

### Cookie bayroqlari (muhim!)
- `HttpOnly` — JavaScript o‘qiy olmaydi (XSS himoyasi)
- `Secure` — faqat HTTPS orqali
- `SameSite=Strict/Lax` — CSRF himoyasi

## 5. Autentifikatsiya turlari

| Tur | Qanday | Zaiflik |
|---|---|---|
| **Basic Auth** | `Authorization: Basic base64(user:pass)` | Base64 = shifr emas! |
| **Session cookie** | Server sessiya saqlaydi | Session hijacking |
| **JWT** | Imzolangan token | Zaif imzo, `alg:none` |
| **OAuth 2.0** | Uchinchi tomon (Google...) | Redirect, token sizishi |
| **API key** | `Authorization: Bearer KEY` | Kod ichida qolib ketish |

## 6. Same-Origin Policy (SOP) va CORS

- **Origin** = protokol + domen + port. `https://shop.com:443`.
- **SOP**: bir origin’dagi JS boshqa origin’ning ma'lumotini o‘qiy olmaydi.
- **CORS**: server `Access-Control-Allow-Origin` bilan ruxsat berib, cheklovni yumshatadi. Noto‘g‘ri CORS (`*` + credentials) — zaiflik.

## 7. REST API va JSON

```http
GET /api/users/42 HTTP/1.1
Authorization: Bearer eyJhb...

200 OK
{"id":42,"name":"Ali","role":"user"}
```
Zaiflik: `/api/users/43` — boshqa foydalanuvchini ko‘rsa? → **IDOR** (Broken Access Control).

## 8. Amaliy: curl va DevTools

### curl
```bash
curl -v https://example.com                    # to‘liq so‘rov/javob
curl -X POST -d "user=ali&pass=123" URL         # POST
curl -H "Authorization: Bearer TOKEN" URL        # header
curl -b "session=abc" URL                        # cookie
curl -i URL                                       # javob headerlari
curl -L URL                                        # redirect’ni kuzatish
```

### Brauzer DevTools (F12)
- **Network** — har bir so‘rov/javob, header, cookie
- **Application** — cookie, localStorage, sessiya
- **Console** — JS ishga tushirish
- **Sources** — frontend kod

## 9. Mini-amaliyot

1. DevTools → Network ochib, biror saytga kiring. `Set-Cookie` va xavfsizlik headerlarini toping.
2. `curl -i` bilan 3 ta saytni tekshiring — qaysilarida HSTS, CSP bor?
3. DVWA yoki Juice Shop o‘rnatib, login so‘rovini Burp bilan ushlang.

---

> Keyingi: [Kriptografiya asoslari](04-kriptografiya-asoslari.md)
