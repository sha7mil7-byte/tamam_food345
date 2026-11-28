# Абу Ясир — лендинг

## Файлы
- `index.html` — страница
- `style.css` — стили
- `hero.jpg` — фото для телефона/планшета (квадрат)
- `hero-wide.jpg` — фото для десктопа (человек справа, слева поле под текст)
- `.htaccess` — заголовки безопасности для Apache
- `robots.txt`

## Что заменить перед публикацией
1. Ссылки в блоке «Записаться» и в шапке:
   - WhatsApp: `https://wa.me/70000000000` → свой номер
   - Telegram: `https://t.me/username` → свой ник
   - Instagram: уже `abu_yasiri`
2. `<link rel="canonical" href="https://example.com/">` → реальный домен
3. `og:image` — заменить на абсолютный URL картинки после заливки на домен
4. Проверить написание учебника «Байина» (встречается в блоке «Как проходит» и в вопросах)

## Безопасность
Сайт статический: нет PHP, нет базы, нет форм и **нет ни строчки JavaScript**
(CSP стоит `script-src 'none'`) — взламывать на стороне сайта нечего.
Реальные риски лежат в хостинге и домене, поэтому:

- Включить HTTPS (Let's Encrypt) — в `.htaccess` уже есть редирект с http.
- Оставить `.htaccess` в корне: он выставляет CSP, HSTS, X-Frame-Options,
  X-Content-Type-Options, Referrer-Policy, Permissions-Policy, закрывает
  листинг папок и служебные файлы.
- Не класть на хостинг `README.md` и архивы — `.htaccess` их закрывает,
  но лучше просто не заливать.
- Пароль от панели хостинга и FTP/SSH — длинный, плюс двухфакторка.
- Не ставить CMS ради одной страницы: WordPress/Joomla — основной источник
  взломов, статике ломать нечего.
- Права на файлы: папки 755, файлы 644.
- Домен: включить защиту от смены владельца (clientTransferProhibited).

### Nginx вместо Apache
`.htaccess` не читается — добавить в server-блок:

    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header Content-Security-Policy "default-src 'none'; img-src 'self' data:; style-src 'self' https://fonts.googleapis.com; font-src https://fonts.gstatic.com; script-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'" always;
    autoindex off;
    server_tokens off;

## Шрифты
Golos Text и Amiri подключены с Google Fonts. Если нужно, чтобы страница
не обращалась наружу вообще — скачать `.woff2`, положить в `fonts/`,
подключить через `@font-face` и убрать оба `fonts.g*` из CSP.
Без них страница не ломается: подхватится системный шрифт.
