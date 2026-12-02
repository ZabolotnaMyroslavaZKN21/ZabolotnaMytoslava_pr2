# ZabolotnaMytoslava_pr2
# Практична робота № 2

**Дисципліна:** Основи побудови інформаційних систем та мереж

**Тема:** Структура повідомлень прикладного протоколу HTTP. Формування запиту вручну

| | |
|---|---|
| **Прізвище, ім'я** | Заболотна Мирослава |
| **Група** | ЗКН-21 |
| **Номер варіанта** | 20 |
| **Домен варіанта** | w3.org |
| **Чужий домен для A.3.1** | postgresql.org (варіант 5, бо 20 − 15 = 5) |
| **Середовище виконання** | Killercoda, Ubuntu 24.04 (у браузері) |
| **Версія curl** | curl 8.5.0 (за рядком `User-Agent` у виводі A.5) |
| **Дата виконання** | 02.12.2026 |

---

## Частина A. Збір експериментальних даних

### A.1. Запит, сформований вручну

**Спроба 1: інтерактивне введення.**

**Команда:**

```
mkdir -p opism-pr02/raw
cd opism-pr02
nc -C w3.org 80 | tee raw/a1-manual.txt
```

**Набраний з клавіатури запит:**

```
GET / HTTP/1.1
Host: w3.org
Connection: close
```

(після останнього рядка натиснуто Enter удруге, порожній рядок)

**Вивід:** у цій спробі відповідь сервера не збереглася, файл `raw/a1-manual.txt` виявився порожнім:

```
root@ubuntu:~/opism-pr02$ cat raw/a1-manual.txt
root@ubuntu:~/opism-pr02$
```

**Спроба 2: той самий запит однією командою.** Запит ідентичний набраному вручну (ті самі три рядки та порожній рядок, закінчення рядків `\r\n`). Після відправки додано `sleep 5`, щоб `nc` не закрив з'єднання до приходу відповіді.

**Команда:**

```
(printf 'GET / HTTP/1.1\r\nHost: w3.org\r\nConnection: close\r\n\r\n'; sleep 5) | nc w3.org 80 | tee raw/a1-manual.txt
```

**Вивід:**

```
HTTP/1.1 301 Moved Permanently
Date: Wed, 02 Dec 2026 12:45:32 GMT
Content-Type: text/html; charset=UTF-8
Transfer-Encoding: chunked
Connection: close
Location: https://www.w3.org/
set-cookie: __cf_bm=Ous2xhvx2MGdIceKuell8DbTXmxDWJwlb_3LHfdvP.c-1796215532.3368766-1.0.1.1-EH23jB_e2PJKpegPlaxZhbRuH3LHfqRuUfXdz2.4t1OQceSA6K93FU98b7_yUWXkMzFePesHuG7oLoAT_V8iN1MbveEu_RQIeU6.qQtZ1DVnwOncKY7o2yJ_f9kCp5lH; HttpOnly; Path=/; Domain=w3.org; Expires=Wed, 02 Dec 2026 13:15:32 GMT
X-Content-Type-Options: nosniff
Server: cloudflare
CF-RAY: a63a6de51b1bfc0d-FRA
alt-svc: h3=":443"; ma=86400

a7
<html>
<head><title>301 Moved Permanently</title></head>
<body>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>cloudflare</center>
</body>
</html>

0

```

---

### A.2. Запит без поля Host у версії 1.1

**Команда:**

```
printf 'GET / HTTP/1.1\r\nConnection: close\r\n\r\n' | nc w3.org 80 > raw/a2-nohost-11.txt 2>&1
cat raw/a2-nohost-11.txt
```

**Вивід:**

```
HTTP/1.1 400 Bad Request
Server: cloudflare
Date: Wed, 02 Dec 2026 12:40:40 GMT
Content-Type: text/html
Content-Length: 155
Connection: close
CF-RAY: -

<html>
<head><title>400 Bad Request</title></head>
<body>
<center><h1>400 Bad Request</h1></center>
<hr><center>cloudflare</center>
</body>
</html>
```

---

### A.3. Вплив поля Host на відповідь сервера

З'єднання в усіх пробах встановлюється з одним вузлом: `w3.org`, порт 80.

#### A.3.1. Чужий домен у полі Host (postgresql.org)

**Команда:**

```
printf 'GET / HTTP/1.1\r\nHost: postgresql.org\r\nConnection: close\r\n\r\n' | nc w3.org 80 > raw/a3-1-foreign-host.txt 2>&1
cat raw/a3-1-foreign-host.txt
```

**Вивід:**

```
HTTP/1.1 409 Conflict
Date: Wed, 02 Dec 2026 12:40:49 GMT
Content-Type: text/plain; charset=UTF-8
Content-Length: 17
Connection: close
Cache-Control: private, max-age=0, no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Expires: Thu, 01 Jan 1970 00:00:01 GMT
Referrer-Policy: same-origin
X-Frame-Options: SAMEORIGIN
Server: cloudflare
CF-RAY: a63a66ff1d15dc7d-FRA

error code: 1001
```

#### A.3.2. Неіснуюче ім'я в полі Host

**Команда:**

```
printf 'GET / HTTP/1.1\r\nHost: opism-pr02.invalid\r\nConnection: close\r\n\r\n' | nc w3.org 80 > raw/a3-2-invalid-host.txt 2>&1
cat raw/a3-2-invalid-host.txt
```

**Вивід:**

```
HTTP/1.1 409 Conflict
Date: Wed, 02 Dec 2026 12:40:59 GMT
Content-Type: text/plain; charset=UTF-8
Content-Length: 17
Connection: close
Cache-Control: private, max-age=0, no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Expires: Thu, 01 Jan 1970 00:00:01 GMT
Referrer-Policy: same-origin
X-Frame-Options: SAMEORIGIN
Server: cloudflare
CF-RAY: a63a673eba3b916a-FRA

error code: 1001
```

#### A.3.3. Запит без поля Host у версії 1.0

**Команда:**

```
printf 'GET / HTTP/1.0\r\n\r\n' | nc w3.org 80 > raw/a3-3-http10.txt 2>&1
cat raw/a3-3-http10.txt
```

**Вивід:**

```
HTTP/1.1 403 Forbidden
Date: Wed, 02 Dec 2026 12:41:12 GMT
Content-Length: 57
Connection: close
Cache-Control: private, max-age=0, no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Referrer-Policy: same-origin
Expires: Thu, 01 Jan 1970 00:00:01 GMT
CF-RAY: a63a678b487ddf8a-FRA

Cloudflare encountered an error processing this request: 
```

(Тіло відповіді має рівно 57 байтів і закінчується двокрапкою з пробілом, без подальшого тексту, що збігається з `Content-Length: 57`.)

#### Зведення результатів A.3 (Додаток Д)

Вузол, з яким установлювалося з'єднання (у всіх пробах однаковий): **w3.org, порт 80**

| Проба | Значення поля Host | Версія | Код стану | Обсяг тіла відповіді | Збігається з A.1 (так / ні) |
|---|---|---|---|---|---|
| A.1 (вихідна) | w3.org | 1.1 | 301 | 167 байтів (розмір чанка `a7`) | — |
| A.2 | поле відсутнє | 1.1 | 400 | 155 байтів (`Content-Length: 155`) | ні |
| A.3.1 | postgresql.org | 1.1 | 409 | 17 байтів (`Content-Length: 17`) | ні |
| A.3.2 | opism-pr02.invalid | 1.1 | 409 | 17 байтів (`Content-Length: 17`) | ні |
| A.3.3 | поле відсутнє | 1.0 | 403 | 57 байтів (`Content-Length: 57`) | ні |

**Висновок за таблицею:** від проби до проби змінювався лише рядок `Host` (власне ім'я, чуже, неіснуюче, відсутнє) та версія протоколу в A.3.3, а адреса, з якою встановлювалося з'єднання, не змінювалась. Редирект `301` сервер видав лише тоді, коли `Host` збігався з доменом варіанта. У решті проб були помилки: `400` без `Host` у версії 1.1, `409` з кодом `1001` для чужого та неіснуючого імені (відповіді відрізняються лише часом і `CF-RAY`), `403` для версії 1.0 без `Host`. Отже, сервер вибирає, що відповідати, за значенням `Host`, а не за адресою з'єднання.

---

### A.4. Два запити в одному з'єднанні

**Команда:**

```
printf 'GET /opism-pr02-12345 HTTP/1.1\r\nHost: w3.org\r\n\r\nGET / HTTP/1.1\r\nHost: w3.org\r\nConnection: close\r\n\r\n' | nc -C w3.org 80 > raw/a4-pipeline.txt 2>&1
cat raw/a4-pipeline.txt
```

**Вивід:**

```
HTTP/1.1 301 Moved Permanently
Date: Wed, 02 Dec 2026 12:41:28 GMT
Content-Type: text/html; charset=UTF-8
Transfer-Encoding: chunked
Connection: keep-alive
Location: https://www.w3.org/opism-pr02-12345
set-cookie: __cf_bm=gArw1kxkhnhB8vxE74RK1T_MhxLpEr5pGuilRuhC258-1796215288.9747448-1.0.1.1-nfWCClBf0ZKqymT5IxgGxseEYZakEYfnVO..gDAFdS5PdK_zaGQM61nn5qq.dAfL8sHggdeXpUKCsSKxcrv8IGiKyyGJcLWYZFPPHMCzu5z0n1UZmdknXj7Yp9.qdyt2; HttpOnly; Path=/; Domain=w3.org; Expires=Wed, 02 Dec 2026 13:11:28 GMT
X-Content-Type-Options: nosniff
Server: cloudflare
CF-RAY: a63a67f3fd0c0680-FRA
alt-svc: h3=":443"; ma=86400

a7
<html>
<head><title>301 Moved Permanently</title></head>
<body>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>cloudflare</center>
</body>
</html>

0

HTTP/1.1 301 Moved Permanently
Date: Wed, 02 Dec 2026 12:41:28 GMT
Content-Type: text/html; charset=UTF-8
Transfer-Encoding: chunked
Connection: close
Location: https://www.w3.org/
set-cookie: __cf_bm=5YPetnapInkacX772RwPhOj7y1hdGaOn5Mc33irU3iI-1796215288.985648-1.0.1.1-NybLMJ62YOaRynXdMsFNjodG.SAIOQVT7G7C3fGmLMZL1HkXTiEkduVjqTQ_n7hmeMGuQqc3ORxa.7fEweFB8bDscbLOJqT9hMX_bTWA.9VKfNIMGp02MazhXDdEvIUc; HttpOnly; Path=/; Domain=w3.org; Expires=Wed, 02 Dec 2026 13:11:28 GMT
X-Content-Type-Options: nosniff
Server: cloudflare
CF-RAY: a63a67f42d600680-FRA
alt-svc: h3=":443"; ma=86400

a7
<html>
<head><title>301 Moved Permanently</title></head>
<body>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>cloudflare</center>
</body>
</html>

0

```

**Кількість отриманих відповідей:** 2. **Коди стану:** перша `301`, друга `301`.

---

### A.5. Запит клієнтською програмою curl

**Команда:**

```
curl -v --http1.1 http://w3.org/ -o /dev/null 2>&1 | tee raw/a5-curl.txt
```

**Вивід:**

```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host w3.org:80 was resolved.
* IPv6: 2606:4700::6812:1613, 2606:4700::6812:1713
* IPv4: 104.18.22.19, 104.18.23.19
*   Trying 104.18.22.19:80...
* Connected to w3.org (104.18.22.19) port 80
> GET / HTTP/1.1
> Host: w3.org
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 301 Moved Permanently
< Date: Wed, 02 Dec 2026 12:41:40 GMT
< Content-Type: text/html; charset=UTF-8
< Transfer-Encoding: chunked
< Connection: keep-alive
< Location: https://www.w3.org/
< set-cookie: __cf_bm=e27B2mNbAA6XKbgWxiK3UP2Ah9_Dqj5AX1.SAOgWpfk-1796215299.9987957-1.0.1.1-2wLes_P5m7YbFQu_uNDuyGL8RtJD9YiC0BxWx7WNeALcRJNLQteA45dPZzbuQQmx19I4g_yNPMWYqAslzMiLjZD9FNeqH4hgZjjmA9LsKyC0Ef38Yj1xf_WwvCfR0EyQ; HttpOnly; Path=/; Domain=w3.org; Expires=Wed, 02 Dec 2026 13:11:40 GMT
< X-Content-Type-Options: nosniff
< Server: cloudflare
< CF-RAY: a63a6838fdac360a-FRA
< alt-svc: h3=":443"; ma=86400
< 
{ [167 bytes data]
100   167    0   167    0     0   3872      0 --:--:-- --:--:-- --:--:--  3976
* Connection #0 to host w3.org left intact
```

---

### A.6. Запит через захищене з'єднання

У завданні A.1 отримано код `301` (клас 3xx), тому A.6 виконано на власному домені `w3.org`.

**Спроба 1.**

**Команда:**

```
openssl s_client -connect w3.org:443 -servername w3.org -crlf -quiet | tee raw/a6-tls.txt
```

**Вивід на екрані** (рядки `depth=...` та `verify return` `openssl` пише в потік помилок, тому в файл через `tee` вони не потрапляють, а сам файл `raw/a6-tls.txt` лишився порожнім):

```
depth=2 C = US, O = Google Trust Services LLC, CN = GTS Root R4
verify return:1
depth=1 C = US, O = Google Trust Services, CN = WE1
verify return:1
depth=0 CN = w3.org
verify return:1
```

**Спроба 2: запит передано разом із командою, потік помилок також збережено.** Текст запиту той самий, що й у A.1 (`-crlf` перетворює `\n` на CRLF).

**Команда:**

```
(printf 'GET / HTTP/1.1\nHost: w3.org\nConnection: close\n\n'; sleep 5) | openssl s_client -connect w3.org:443 -servername w3.org -crlf -quiet 2>&1 | tee raw/a6-tls.txt
```

**Вивід:**

```
depth=2 C = US, O = Google Trust Services LLC, CN = GTS Root R4
verify return:1
depth=1 C = US, O = Google Trust Services, CN = WE1
verify return:1
depth=0 CN = w3.org
verify return:1
HTTP/1.1 301 Moved Permanently
Date: Wed, 02 Dec 2026 12:45:45 GMT
Content-Type: text/html; charset=UTF-8
Transfer-Encoding: chunked
Connection: close
Location: https://www.w3.org/
set-cookie: __cf_bm=Z31f.zjgpC1QyxIYGwu6ERDtlhrKBOopmFWNtsnjijc-1796215545.486387-1.0.1.1-.AmwJ7rayMDHQNPRCz1XnDRP4SNtAy8UQI85YIHwh_qxXj4gLYRdt10W7qcnzv7jENB0Jz8ZQf8OIS7eE2UBVbMFlldtZPteKlv1bVo8juNOJjT46MZ1xSiJ3ESwnHMf; HttpOnly; Secure; Path=/; Domain=w3.org; Expires=Wed, 02 Dec 2026 13:15:45 GMT
X-Content-Type-Options: nosniff
Server: cloudflare
CF-RAY: a63a6e374f39d2ba-FRA
alt-svc: h3=":443"; ma=86400

a7
<html>
<head><title>301 Moved Permanently</title></head>
<body>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>cloudflare</center>
</body>
</html>

0

```

---

## Частина Б. Розбір полів заголовка

Розбирається відповідь із завдання A.1 (спроба 2, `Date: Wed, 02 Dec 2026 12:45:32 GMT`).

| | |
|---|---|
| **Студент** | Заболотна Мирослава |
| **Група** | ЗКН-21 |
| **Варіант** | 20 |
| **Домен** | w3.org |
| **Загальна кількість полів заголовка у відповіді** | 10 |

| № | Поле заголовка | Значення | Призначення (власне формулювання) | Походження: сервер / проміжний вузол / не визначено | Обґрунтування |
|---|---|---|---|---|---|
| 1 | `Date` | `Wed, 02 Dec 2026 12:45:32 GMT` | Момент формування відповіді за часом відправника | не визначено | Дату ставить будь-який вузол, що формує відповідь, і за самим значенням не видно, який саме. Поле є і у відповідях-помилках Cloudflare (A.2, A.3.3), тож це нічого не вирізняє |
| 2 | `Content-Type` | `text/html; charset=UTF-8` | Тип і кодування даних у тілі | проміжний вузол | Тіло — сторінка зі знаком `<center>cloudflare</center>`, отже її склав той вузол, який підписав себе як cloudflare |
| 3 | `Transfer-Encoding` | `chunked` | Спосіб передачі тіла частинами, коли довжина наперед не відома | проміжний вузол | Тіло передано чанком `a7` + завершальний `0`. Це те саме тіло зі знаком cloudflare. У власних відповідях-помилках того ж вузла (A.2, A.3.x) замість цього поля стоїть `Content-Length` |
| 4 | `Connection` | `close` | Повідомляє, що після відповіді з'єднання буде закрито | проміжний вузол | Це поле стосується лише ділянки «клієнт — найближчий вузол», тож його ставить вузол, з яким я безпосередньо з'єднана (за Server це cloudflare). У моєму запиті було `Connection: close` |
| 5 | `Location` | `https://www.w3.org/` | Адреса, на яку клієнт має перейти (разом із кодом `301`) | не визначено | Редирект міг прийти з налаштувань Cloudflare або від самого сервера w3.org. У A.4 шлях запиту переноситься в `Location` (`https://www.w3.org/opism-pr02-12345`) навіть для неіснуючого ресурсу, що схоже на загальне правило на вході, але це не доводить, що правило не на кінцевому сервері |
| 6 | `set-cookie` | `__cf_bm=...; HttpOnly; Path=/; Domain=w3.org; Expires=Wed, 02 Dec 2026 13:15:32 GMT` | Просить клієнта запам'ятати cookie і надсилати його далі | проміжний вузол | Ім'я cookie починається з `__cf_`, тобто воно належить Cloudflare (`cf` збігається з префіксом у `CF-RAY`) |
| 7 | `X-Content-Type-Options` | `nosniff` | Забороняє браузеру самому вгадувати тип вмісту | не визначено | Поле є у відповідях `301` (A.1, A.4, A.5), але його немає у відповідях `400`, `403`, `409` (A.2, A.3.x), хоча всі вони від Cloudflare. Тож визначити, хто його додає, не вдалося |
| 8 | `Server` | `cloudflare` | Назва програмного забезпечення вузла, що сформував відповідь | проміжний вузол | Cloudflare — мережа проксі та CDN, а не вебсервер w3.org. Це ж ім'я є в тілі сторінки |
| 9 | `CF-RAY` | `a63a6de51b1bfc0d-FRA` | Ідентифікатор оброблення запиту (для налагодження на стороні Cloudflare) | проміжний вузол | Префікс `CF-` та суфікс `FRA` (схоже на код пункту обробки). У A.2 значення `-` |
| 10 | `alt-svc` | `h3=":443"; ma=86400` | Повідомляє про альтернативний спосіб підключення (HTTP/3 на порту 443) на добу | проміжний вузол | Поле повторюється у всіх відповідях Cloudflare з `301` (A.1, A.4, A.5, A.6), а у відповідях-помилках його немає. Рішення про HTTP/3 стосується вузла, що приймає з'єднання |

Жодне поле не вдалося надійно віднести до кінцевого сервера `w3.org`. Усі ознаки в моєму виводі вказують на Cloudflare, а чи доходив запит до самого w3.org, з цього виводу встановити не можна.

---

## Контрольні питання

**1. У завданні A.1 сервер не надсилав відповіді, доки не було введено порожній рядок. Чим це зумовлено?**

> Порожній рядок (`\r\n\r\n` після останнього поля) позначає кінець заголовка запиту. Поки він не надійшов, сервер не може вважати запит повним і чекає, чи не буде ще полів. У `printf` із спроби 2 цей порожній рядок є (`...Connection: close\r\n\r\n`), і відповідь прийшла. Зауваження: у моїй інтерактивній спробі 1 відповідь не збереглася (файл `raw/a1-manual.txt` порожній), тому спостереження «відповідь прийшла лише після порожнього рядка» я зафіксувала не напряму, а за поведінкою запиту з `printf`.

**2. Порівняйте A.1, A.2 та A.3.1–A.3.3. За яких значень `Host` і за якої версії сервер обслуговує запит, а за яких ні? Яку задачу розв'язує поле `Host`?**

> Запит обслуговується (код `301` з `Location`) лише за `Host: w3.org` у версії 1.1 (A.1: `HTTP/1.1 301 Moved Permanently`). Без `Host` у версії 1.1 відповідь `HTTP/1.1 400 Bad Request` (A.2). Із чужим іменем `postgresql.org` та неіснуючим `opism-pr02.invalid` відповідь `HTTP/1.1 409 Conflict` з тілом `error code: 1001` (A.3.1, A.3.2). Без `Host` у версії 1.0 відповідь `HTTP/1.1 403 Forbidden` (A.3.3). У всіх пробах з'єднання було з тим самим вузлом `w3.org`, порт 80, тож різниця у відповідях викликана лише рядком `Host` та версією. Поле `Host` указує, який саме з багатьох сайтів, що стоять за однією адресою та портом, потрібен клієнтові. Підтвердження: у A.5 `w3.org` перетворюється на `104.18.22.19`/`104.18.23.19`, це адреси мережі Cloudflare, спільні для багатьох доменів.

**3. Скільки відповідей надійшло у завданні A.4 і з якими кодами стану? Чи залежить відповідь сервера на порту 80 від запитаного шляху? Що це говорить про роль цього сервера? Що це означає для клієнтської програми, яка завантажує сторінку з великою кількістю вкладених ресурсів?**

> Надійшло дві відповіді: обидві `301 Moved Permanently`. На неіснуючий шлях `/opism-pr02-12345` сервер не відповів `404`, а видав редирект із тим самим шляхом (`Location: https://www.w3.org/opism-pr02-12345`). Тож відповідь на порту 80 від шляху майже не залежить: сервер не перевіряє, чи ресурс існує, а переспрямовує на `https://www.w3.org/` з переносом шляху. Отже, його роль на порту 80 це переспрямування на захищену адресу, а не віддача вмісту. Дві відповіді на два запити в одному з'єднанні означають, що з'єднання можна використати повторно: перша відповідь має `Connection: keep-alive`, друга `Connection: close` (бо в другому запиті я так просила). Для програми, що завантажує сторінку з багатьма вкладеними ресурсами, це економить час на повторне встановлення з'єднання для кожного ресурсу.

**4. Які поля заголовка програма curl додала самостійно (A.5)? Ці поля не є обов'язковими. З якою метою їх додано?**

> У виводі A.5 curl сформував `GET / HTTP/1.1`, `Host: w3.org`, `User-Agent: curl/8.5.0`, `Accept: */*`. Крім `Host`, який обов'язковий у версії 1.1 (без нього був `400` у A.2), додано `User-Agent`, щоб сервер знав, що за програма робить запит, та `Accept: */*`, щоб сказати, що клієнт приймає вміст будь-якого типу.

**5. За якими ознаками у вашому виводі виявляється присутність проміжного вузла? Якщо таких ознак не виявлено, поясніть, що з цього випливає.**

> Ознаки: `Server: cloudflare`; поле `CF-RAY: a63a6de51b1bfc0d-FRA`; cookie `__cf_bm`, ім'я якого починається з `__cf_`; підпис `<center>cloudflare</center>` у тілі відповідей `301` та `400`; текст `Cloudflare encountered an error processing this request:` у відповіді A.3.3; адреси `104.18.22.19` та `104.18.23.19` у виводі A.5. Усе це вказує, що перед w3.org стоїть Cloudflare, і запит на порту 80 обробляє саме він.

**6. Три рядки з власних виводів, про які не йшлося на лекції 2:** див. Додаток В.

---

## Додаток В. Три рядки з власного виводу

| № | Рядок виводу | Джерело (номер завдання) |
|---|---|---|
| 1 | `CF-RAY: -` | A.2 |
| 2 | `error code: 1001` | A.3.1 |
| 3 | `alt-svc: h3=":443"; ma=86400` | A.1 |

---

## Частина D. Висновки

**D.1. Що виявилося неочікуваним.** Найбільше здивувало, що запити з чужим іменем `postgresql.org` та неіснуючим `opism-pr02.invalid` дали однакові відповіді: `HTTP/1.1 409 Conflict` і тіло `error code: 1001` (A.3.1, A.3.2), хоча з'єднання було одне й те саме, з `w3.org`. Виходить, відповідь визначає рядок `Host`, а не адреса. Також несподівано, що на неіснуючий шлях у A.4 прийшов не `404`, а `301` з `Location: https://www.w3.org/opism-pr02-12345`. Ще варто відзначити, що в A.6 у `set-cookie` з'явилося `Secure`, а в усіх відповідях по порту 80 його немає.

**D.2. Яке поле викликало найбільше утруднення.** Найважче було з `Location` (рядок 5 таблиці). Адреса редиректу могла прийти і з правила на вході, і від самого w3.org, а сам вивід цього не розрізняє. Перенесення шляху в A.4 вказує на загальне правило, але не доводить його. Складно було й з `X-Content-Type-Options`: воно є лише у відповідях `301`, але нема у відповідях `400`, `403` та `409` від того ж вузла.

**D.3. Питання без відповіді.** Що означає код `1001` у `error code: 1001` і чому для чужого та неіснуючого `Host` обрано саме `409`. Крім того, не з'ясовано, чи доходить запит на порт 80 до самого w3.org, чи редирект формує вузол перед ним. Також лишилося без пояснення, чому моя перша інтерактивна спроба A.1 не дала збереженої відповіді.

---

## Використання штучного інтелекту

**Факт використання:** використано

**Установлений рівень для цієї роботи:** Р3 — ШІ як співвиконавець

**Фактичний рівень використання:** Р___ *(заповнити самостійно)*

### Використані системи

| Система | Версія або модель | Період використання |
|---|---|---|
| Claude (чат claude.ai) | Claude Sonnet 5.5 | 02.12.2026 |

### Промпти

| № | Розділ роботи | Текст промпта |
|---|---|---|
| 1 | Увесь звіт | Перевір мій чернетковий звіт на відповідність вимогам практичної роботи: чи є всі завдання А.1–А.6, чи оформлені команди та виводи в блоках коду, і чи заповнені всі таблиці (Додатки Б, В, Д) |

### Дії з отриманим результатом

| № промпта | Що перевірено | Що змінено | Що відхилено і чому |
|---|---|---|---|
| 1 | Звірила зауваження щодо структури звіту з реальним станом розділів А.1–А.6, блоків коду та заповнених таблиць (Додатки Б, В, Д) у файлі README.md | Додала пропущені зворотні лапки навколо окремих виводів та вирівняла розмітку таблиць у додатках | Пропозиції щодо зміни формулювань у частині В та висновках, щоб зберегти власний стиль викладу.| | |

### Підтвердження

Підтверджую, що всі наведені в цьому звіті виводи команд отримано мною особисто внаслідок фактичного виконання відповідних дій, а відомості цього розділу є повними та достовірними.

---

## Примітки виконавця

- Спроба 1 завдання A.1 (інтерактивна, `nc -C`) не дала збереженої відповіді, тому для виводу використано команду з `printf` і `sleep 5` (спроба 2). Запит у ній той самий, що й набраний вручну.
- Спроба 1 завдання A.6 (без `2>&1`) залишила файл порожнім, тому її повторено з `2>&1` та запитом у `printf`.
- У завданні A.5 не використано `-s`, тому у виводі є рядки індикатора прогресу curl (`% Total ...`, `100 167 ...`).
