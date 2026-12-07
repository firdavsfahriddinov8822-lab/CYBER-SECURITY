# Middle · Docker va konteyner xavfsizligi

> **Qisqacha:** Docker — konteyner texnologiyasi. Pentest’da: zaif lab qurish, zaif konteyner topish, noto‘g‘ri sozlangan konteynerdan "qochish" (escape). Blue team’da: konteynerni mustahkamlash. Bu yerda asoslar + xavfsizlik + escape (audit uchun).
>
> To‘liq tafsilot pastda. Qonuniy eslatma tagida.

---

## 1. Docker nima va nega
Konteyner — ilovani barcha bog‘liqliklari bilan izolyatsiya qilib ishga tushirish. VM’dan yengilroq (yadroni bo‘lishadi).

**Asos:** Linux **namespaces** (izolyatsiya) + **cgroups** (resurs limiti) + **capabilities**.

## 2. Asosiy buyruqlar
```bash
docker ps                          # ishlayotgan konteynerlar
docker ps -a                       # hammasi
docker images                      # imijlar
docker run -d -p 8080:80 nginx     # ishga tushirish
docker exec -it <id> bash          # ichiga kirish
docker logs <id>                   # loglar
docker stop/rm <id>                # to‘xtatish/o‘chirish
docker build -t myapp .            # Dockerfile’dan imij
```

## 3. Xavfsizlik lab qurish (Docker’ning foydasi)
```bash
# DVWA bir buyruq bilan
docker run -d -p 80:80 vulnerables/web-dvwa
# Juice Shop
docker run -d -p 3000:3000 bkimminich/juice-shop
```
Qulay: buzasiz, o‘chirasiz, qayta yaratasiz — host toza qoladi.

## 4. Dockerfile xavfsizligi (blue team)
```dockerfile
# ❌ ZAIF
FROM ubuntu
USER root                          # root bilan ishlaydi
COPY . /app                        # .env, kalitlar ham ketadi
# ✅ YAXSHI
FROM node:20-slim
RUN useradd -m app
USER app                           # root EMAS
COPY --chown=app package.json .
# .dockerignore bilan maxfiy fayllarni chiqarib tashlang
```

### Xavfsizlik qoidalari
- **Root bilan ishlatmang** (`USER`)
- **Minimal image** (slim/alpine/distroless)
- **Maxfiylarni image’ga solmang** (secret, .env) — runtime’da bering
- **Read-only** fayl tizimi imkon bo‘lsa (`--read-only`)
- **Capabilities’ni cheklash** (`--cap-drop ALL`)
- **Image skanerlash**: `trivy image myapp`, `docker scout`

## 5. ⚠️ Konteyner escape (noto‘g‘ri sozlanganda)

Pentest’da konteynerga tushsangiz, host’ga chiqish mumkinmi tekshiriladi. Bu **misconfiguration audit** — o‘z konteyneringizda sinang.

### Belgilar (konteyner ichida tekshirish)
```bash
# Konteynerdamizmi?
cat /proc/1/cgroup | grep -i docker
ls -la /.dockerenv

# Xavfli sozlamalar:
capsh --print                      # ortiqcha capability (CAP_SYS_ADMIN?)
mount | grep docker.sock           # docker.sock mount qilinganmi?
ls -la /var/run/docker.sock        # bo‘lsa → host nazorati
```

### Keng tarqalgan xato sozlamalar
| Xato | Oqibat |
|---|---|
| `--privileged` | Deyarli to‘liq host kirish |
| `-v /var/run/docker.sock:...` | Host’da konteyner yaratish → root |
| `--cap-add SYS_ADMIN` | Mount/escape imkoniyati |
| `-v /:/host` | Host fayl tizimi ochiq |
| `--pid=host --net=host` | Host jarayon/tarmoq |

### Himoya
- `--privileged` **ishlatmang**
- `docker.sock`ni konteynerga **bermang**
- `--cap-drop ALL`, kerakligini `--cap-add` bilan qo‘shing
- **gVisor/Kata** — kuchli izolyatsiya
- **rootless Docker** / **Podman** (root’siz)
- **Falco** — runtime threat detection (konteyner escape’ni aniqlaydi)

## 6. 🛡️ Blue team: konteyner monitoring
```bash
trivy image myapp:latest           # zaiflik skaneri
docker scout cves myapp            # CVE tahlil
# Falco — real vaqtda shubhali harakat (shell spawn, escape)
```

## 7. Docker Compose (ko‘p konteyner lab)
```yaml
version: '3'
services:
  dvwa:
    image: vulnerables/web-dvwa
    ports: ["80:80"]
  db:
    image: mysql:5
    environment:
      MYSQL_ROOT_PASSWORD: lab   # faqat lab!
```
```bash
docker compose up -d
docker compose down
```

## Amaliy
1. DVWA’ni Docker’da ishga tushiring, host toza qolishini ko‘ring.
2. `trivy` bilan 2 ta image skanerlang.
3. **Audit:** `--privileged` konteyner yaratib, escape belgilarini (o‘z lab’ingizda) ko‘ring, keyin to‘g‘ri sozlang.
4. Falco o‘rnatib, shubhali harakatni log’da kuzating.

---

---

## ⚖️ Qonuniy eslatma

Bu sahifadagi tool va texnikalar **faqat o‘zingizga tegishli yoki egasidan yozma ruxsat (Rules of Engagement) olingan** tizimlarda qo‘llanadi. Ruxsatsiz skanerlash, parol sinash, kirish yoki ma’lumot o‘g‘irlash — O‘zbekiston Jinoyat Kodeksi (272–278-moddalar) va xalqaro qonunlar bo‘yicha **jinoiy javobgarlik**. Professional pentest doim **scope hujjati + yozma ruxsat** bilan boshlanadi. Mashq uchun: o‘z VM laboratoriyangiz, TryHackMe, Hack The Box, VulnHub.
