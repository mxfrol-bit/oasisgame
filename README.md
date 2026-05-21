# ЧАППИ · Тренды — Telegram Mini App

Готовый к деплою mini-app: лента трендов + wizard создания (детальный → шаг 1 загрузка → шаг 2 проверка → шаг 3 запущена → результат).

Stack: чистый HTML + CSS + ванильный JS. Никакого билда, никаких зависимостей кроме `serve` для Node-хостингов. Уже подключён Telegram WebApp SDK (`tg.expand()`, header в тон фону, haptic на кнопках).

---

## Самый быстрый деплой (30 секунд)

### Вариант 1: Surge (CLI, одна команда)

```bash
cd chappi-trends-deploy
npx surge
```

При первом запуске спросит email/пароль (бесплатно). Получишь URL вида `chappi-trends.surge.sh`. **HTTPS из коробки** — подходит для Telegram.

### Вариант 2: Vercel (CLI, привязка к домену)

```bash
cd chappi-trends-deploy
npx vercel
```

Авторизация через GitHub. URL: `chappi-xxx.vercel.app`. Бесплатно, HTTPS, есть custom-домены.

### Вариант 3: Netlify (drag-and-drop без CLI)

1. Открой https://app.netlify.com/drop
2. Перетащи в браузер всю папку `chappi-trends-deploy/`
3. Получишь URL `random-name.netlify.app`

---

## Деплой на Railway (твой основной стек)

```bash
cd chappi-trends-deploy
git init
git add .
git commit -m "init"

# Создай репо на GitHub и запушь
gh repo create chappi-trends --public --source=. --push

# Дальше через Railway dashboard:
# 1. New Project → Deploy from GitHub repo → выбери chappi-trends
# 2. Railway сам определит Node.js, запустит npm start (см. package.json)
# 3. В Settings → Networking → Generate Domain
```

Получишь `chappi-trends-production.up.railway.app`. Если нужен свой домен — там же добавляешь CNAME.

В `package.json` уже всё настроено: `serve . -l $PORT` подхватывает Railway-овский `$PORT`.

---

## GitHub Pages (бесплатно, как у тебя на chaos-vision-global)

```bash
cd chappi-trends-deploy
git init
git add .
git commit -m "init"
gh repo create chappi-trends --public --source=. --push

# В Settings → Pages → Source: Deploy from branch → main / root
```

URL: `<username>.github.io/chappi-trends`. Минус — путь не корневой, могут быть нюансы с relative-ссылками. Сейчас нет relative-ссылок, всё работает.

---

## Подключение к Telegram-боту

После деплоя у тебя есть HTTPS-URL. Дальше:

1. Открой [@BotFather](https://t.me/BotFather)
2. `/mybots` → выбери `@chappy_bot` (или какой у тебя)
3. `Bot Settings` → `Menu Button` → `Configure Menu Button`
4. Введи название кнопки (например `Тренды`) и URL твоего деплоя
5. Готово — кнопка появится в чате с ботом

Альтернативно через `/newapp` команду BotFather для регистрации WebApp с отдельной кнопкой в `tg://resolve?domain=...&appname=...`.

Открытие из кода бота (aiogram 3 — твой стек):

```python
from aiogram.types import InlineKeyboardButton, InlineKeyboardMarkup, WebAppInfo

kb = InlineKeyboardMarkup(inline_keyboard=[[
    InlineKeyboardButton(
        text="🔥 Открыть тренды",
        web_app=WebAppInfo(url="https://chappi-trends.up.railway.app")
    )
]])
await message.answer("Жми кнопку и выбирай тренд", reply_markup=kb)
```

---

## Локальный тест

```bash
cd chappi-trends-deploy
npx serve .
# Откроется http://localhost:3000
```

Telegram SDK при открытии вне Telegram просто отключается (без ошибок) — приложение работает как обычная веб-страница, удобно для отладки в Chrome DevTools (mobile view).

---

## Структура файлов

```
chappi-trends-deploy/
├── index.html       ← всё приложение (HTML + CSS + JS в одном файле)
├── package.json     ← для Railway / Node-хостингов
├── Procfile         ← для Railway (если не подхватит package.json)
├── vercel.json      ← конфиг для Vercel + правильный CSP для iframe TG
├── .gitignore
└── README.md
```

---

## Что подменить под продакшн

В `index.html`:

1. **Превью трендов** — сейчас CSS-градиенты `.th-1` … `.th-8`. Замени на:
   ```html
   <div class="trend-thumb" style="background-image: url('https://cdn.chappy.ru/trends/cyberpunk.jpg'); background-size: cover;">
   ```
   или подключи бэк со списком трендов.

2. **Аватар юзера** — сейчас inline SVG в `.avatar`. Подменишь на:
   ```javascript
   document.querySelector('.avatar').style.backgroundImage =
     `url(${tg.initDataUnsafe.user.photo_url})`;
   ```

3. **Баланс** — захардкожено `120`/`8`. Подтяни из API:
   ```javascript
   fetch('/api/balance', { headers: { 'X-Tg-Init-Data': tg.initData } })
     .then(r => r.json())
     .then(d => document.querySelector('.balance-pill').firstChild.textContent = d.balance);
   ```

4. **Cost-карточка с warning** — сейчас всегда показывает "Не хватает 7". В JS убери `.warn-line` если `balance >= cost`, и поменяй CTA текст с «Пополнить» на «Далее».

5. **Telegram authentication** — на бэке валидируй `tg.initData` через HMAC с твоим bot token. Иначе кто угодно сможет дёргать API с чужим `user.id`.

---

## Performance

- Один HTML-файл, ~54KB → gzip'нется до ~12KB, грузится мгновенно
- Все SVG-иконки inline → ноль network round-trip'ов
- Backdrop-filter для шапки → красиво, но на старых Android даёт fallback
- Анимации только CSS (нет лишних JS-кадров)

Lighthouse Mobile должен дать 95+ из коробки.
