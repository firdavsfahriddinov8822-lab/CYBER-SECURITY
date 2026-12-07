# Middle · Bash Scripting (xavfsizlik uchun)

> **Qisqacha:** Bash — pentester va blue team’ning kundalik tili. Avtomatlashtirish, log tahlili, tezkor tool’lar. Bu yerda: o‘zgaruvchi, shart, tsikl, funksiya, I/O, va amaliy xavfsizlik skriptlari (port skaner, log tahlil).
>
> To‘liq tafsilot pastda.

---

## 1. Skript asoslari
```bash
#!/bin/bash                        # shebang
echo "Salom"
```
```bash
chmod +x script.sh
./script.sh
```

## 2. O‘zgaruvchilar
```bash
name="ali"                         # = atrofida BO‘SH JOY YO‘Q
echo "$name"
echo "${name}_test"                # chegara aniq
num=$((5 + 3))                     # arifmetika
files=$(ls)                        # buyruq natijasi
```

### Maxsus o‘zgaruvchilar
| | Ma'no |
|---|---|
| `$0` | Skript nomi |
| `$1,$2` | Argumentlar |
| `$#` | Argumentlar soni |
| `$@` | Barcha argument |
| `$?` | Oxirgi exit code |
| `$$` | Joriy PID |
| `$!` | Oxirgi background PID |

## 3. Shartlar
```bash
if [ "$x" -gt 5 ]; then
    echo "katta"
elif [ "$x" -eq 5 ]; then
    echo "teng"
else
    echo "kichik"
fi
```
### Taqqoslash
- Sonlar: `-eq -ne -gt -lt -ge -le`
- Satrlar: `=` `!=` `-z` (bo‘sh) `-n` (bo‘sh emas)
- Fayllar: `-f` (fayl) `-d` (katalog) `-e` (mavjud) `-r/-w/-x`

```bash
[ -f /etc/passwd ] && echo "bor"
[ -z "$1" ] && { echo "argument kerak"; exit 1; }
```

## 4. Tsikllar
```bash
for i in 1 2 3; do echo "$i"; done
for ip in 192.168.1.{1..10}; do ping -c1 -W1 $ip &>/dev/null && echo "$ip tirik"; done

while read line; do echo "$line"; done < file.txt

i=1; while [ $i -le 5 ]; do echo $i; i=$((i+1)); done
```

## 5. Funksiyalar
```bash
scan_port() {
    local host=$1 port=$2
    timeout 1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null \
        && echo "$port ochiq"
}
scan_port 192.168.1.10 80
```

## 6. I/O va pipe
```bash
command > out.txt          # yoz (almashtir)
command >> out.txt         # qo‘sh
command 2>/dev/null        # xatoni yashir
command &>all.txt          # stdout+stderr
cat file | grep root | wc -l   # pipe zanjiri
command1 && command2       # 1 muvaffaqiyatli bo‘lsa 2
command1 || command2       # 1 muvaffaqiyatsiz bo‘lsa 2
```

## 7. Amaliy skript: oddiy port skaner
```bash
#!/bin/bash
# Faqat o‘z lab’ingizda!
host=${1:-127.0.0.1}
echo "[*] $host skanerlanmoqda..."
for port in 21 22 23 25 53 80 443 445 3306 8080; do
    timeout 1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null \
        && echo "[+] $port ochiq"
done
```

## 8. Amaliy skript: log tahlil (blue team)
```bash
#!/bin/bash
# auth.log’dan muvaffaqiyatsiz SSH loginlarni sanash
log=/var/log/auth.log
echo "[*] Eng ko‘p urinilgan IP’lar:"
grep "Failed password" $log \
  | grep -oE "[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+" \
  | sort | uniq -c | sort -rn | head
```

## 9. Matn qayta ishlash (grep/awk/sed/cut)
```bash
grep -i "error" log.txt            # qidirish
grep -rn "password" /etc 2>/dev/null
cut -d: -f1 /etc/passwd            # foydalanuvchi nomlari
awk -F: '$3>=1000 {print $1}' /etc/passwd   # oddiy foydalanuvchilar
sed 's/old/new/g' file.txt         # almashtirish
sort file | uniq -c | sort -rn     # chastota
```

## 10. Mini-amaliyot
1. Argument olib, 1–254 host’ni ping qiladigan tarmoq skaner yozing.
2. auth.log tahlil skriptini kengaytiring (sana, foydalanuvchi bo‘yicha).
3. Katalogdagi barcha `.conf` fayllarda "password" so‘zini qidiradigan skript.

---
