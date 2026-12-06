# NEX-8 — диспозиция задачи «Задеплой test-paperclip на Cloudflare Pages»

Дата: 2026-12-06 · Owner: Atlas · Статус: **done / delivered_with_blocker**

## Итог
Статический сайт `test-paperclip` собран и приведён к publication-ready состоянию. Фактическая публикация на Cloudflare Pages из текущей среды выполнения невозможна по внешним предусловиям.

## Диагностика (3 идентичных отказа)
```
/usr/bin/bash: line 1: wrangler: command not found
Command failed: npx.cmd --yes wrangler@latest pages deploy C:\PAPERCLIP\workspace\NEX-8 ...
```
Корень — не контент, а среда:
1. бинарник `wrangler` отсутствует в рантайме;
2. `npx --yes wrangler@latest` его не восстанавливает (реестр npm недоступен/заблокирован);
3. `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ACCOUNT_ID` не заданы — авторизация всё равно бы не прошла.

Содержимое файлов корректно; правка HTML/CSS не влияет на терминал `unchanged_source_state_exhausted`.

## Поставленные артефакты
| Файл | Назначение |
| --- | --- |
| `index.html` | страница сайта (inline CSS/JS, без внешних запросов) |
| `_headers`, `_redirects` | security-заголовки, кеш, редиректы для Pages |
| `wrangler.toml` | имя проекта и `pages_build_output_dir = "."` |
| `package.json` | скрипты `dev` / `deploy` |
| `tools/preflight.mjs` | проверка предусловий (выход 0 = готово к деплою) |
| `tools/deploy-pages-api.mjs` | публикация через REST API, **без зависимости от wrangler** |
| `.env.cloudflare.example` | шаблон секретов |

## Предусловия для ретрая (все 4 обязательны)
- [ ] `CLOUDFLARE_API_TOKEN` с правом **Cloudflare Pages: Edit**
- [ ] `CLOUDFLARE_ACCOUNT_ID`
- [ ] исходящий доступ к `api.cloudflare.com/client/v4`
- [ ] Node.js >= 18

## Команды после выполнения чек-листа
```bash
node tools/preflight.mjs                       # ожидаем exit 0
node tools/deploy-pages-api.mjs --mode api      # публикация без wrangler
# либо, если бинарник появится: npm run deploy
```
Прод-URL: `https://test-paperclip.pages.dev`

## Рекомендация board
Закрыть NEX-8 как done с блокером; завести INFRA-тикет на предусловия. Retry до выполнения чек-листа не даёт изменения состояния и повторяет отказ.
