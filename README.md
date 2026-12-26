# imakemyagent.ru

Сайт на GitHub Pages (ветка `main`, папка корень). Домен подключён через DNS (reg.ru): A-записи корня на GitHub Pages + CNAME www → woonsel.github.io.

## ВАЖНО: источник страниц

**Править страницы нужно В ДВУХ МЕСТАХ:**

1. **`E:\claude\obuchenie\база\страницы\с-чего-начать.html`** — мастер-копия страницы «С чего начать» (коммитится в репозиторий курса woonsel/obuchenie).
2. **`practicum/index.html` в ЭТОМ репозитории** — то, что реально раздаёт хостинг.

При изменении страницы: сначала правим мастер-копию в obuchenie (коммит + push), затем **копируем файл сюда** и пушим — иначе сайт останется со старой версией.

```
cp E:\claude\obuchenie\база\страницы\с-чего-начать.html practicum/index.html
git add practicum/index.html && git commit -m "..." && git push
```

## Адреса

- `http(s)://imakemyagent.ru/` — главная (index.html, пока заглушка)
- `http(s)://imakemyagent.ru/practicum/` — страница «С чего начать»
- `https://practicum.imakemyagent.ru/mcp` — MCP сервера-учителя (Amvera project teacher-mcp; домен привязан в Amvera, DNS: CNAME practicum → teacher-mcp-maart3d.waw0.amvera.dev + TXT _amvera.practicum → maart3d-teacher-mcp)
