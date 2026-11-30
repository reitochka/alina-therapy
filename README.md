# Сайт-визитка

Статичная страница без сборки и зависимостей: `index.html`, `style.css`, шрифты IBM Plex Mono лежат локально в `fonts/` (лицензия SIL OFL, `fonts/OFL.txt`). Сайт не обращается ни к одному стороннему сервису и не ставит cookies.

## Структура

- `index.html` — вся страница
- `style.css` — стили
- `photo.jpg` — фото, 800×1000, sRGB
- `favicon.svg` — иконка вкладки
- `fonts/` — IBM Plex Mono (кириллица и латиница)

## Публикация на GitHub Pages

1. Создать публичный репозиторий и запушить туда содержимое этой папки.
2. Settings → Pages → Source: *Deploy from a branch*, ветка `main`, папка `/ (root)`.
3. Через минуту сайт будет на `https://<username>.github.io/<repo>/`.

### Свой домен
1. Купить домен у регистратора.
2. В DNS добавить записи `A` на IP GitHub Pages (актуальный список в документации GitHub) или `CNAME` для `www` на `<username>.github.io`.
3. Settings → Pages → Custom domain, затем включить *Enforce HTTPS*.

## Проверить локально

```bash
python3 -m http.server 8000
```
и открыть http://localhost:8000
