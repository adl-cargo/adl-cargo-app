# Правила проекта adl-cargo-app

ADL Cargo — доска грузов Узбекистана (ООО «ADL MARKET ORG»): сайт adlcargo.uz, Telegram Mini App и бот @adl_cargo_bot. Реальный запуск, не демо (демо-объявления помечены «[ДЕМО]» и будут удалены до запуска).
Отвечать по-русски, коротко.

## Где код
- GitHub: `adl-cargo/adl-cargo-app` — **публичный** репозиторий. Никаких секретов: в клиентском коде только URL Supabase и anon-ключ.
- Mac: `~/Sites/adl-cargo/adl-cargo-app`. Работа с Claude, push — из Antigravity. Vercel выкладывает main автоматически.
- Сайт статический, без сборки: `index.html` (лендинг), `app/` (Mini App), `admin/` (админка), `call/` (страница звонка), `oferta/`, `privacy/`, `fonts/`.
- Серверная часть (база, RLS, RPC, Edge-функции bot / telegram-auth / admin-api / click-pay / click-sync / status-check / notify-drivers) — в Supabase, проект `adl-vector` (`dwzdylyalwmfmjzhmmjy`), организация ADL Cargo. Копия кода — в приватном репо `adl-cargo/adl-cargo-backend` (`~/Sites/adl-cargo/adl-cargo-backend`).

## Деплой и CSP
- `.vercelignore` — allowlist: публикуются только перечисленные папки. Новый публичный файл (favicon, robots.txt) — добавить строкой `!имя`.
- Каждая страница держит CSP в `<meta>` с sha256-хешами инлайн-скриптов. После любой правки инлайн-скрипта: `node scripts/csp-hashes.mjs`, перед push: `node scripts/csp-hashes.mjs --check`. Иначе страница станет пустой.
- HTTP-заголовки (frame-ancestors, nosniff и др.) — в `vercel.json`. X-Frame-Options не добавлять: Telegram Web открывает Mini App в iframe.
- Пользовательский текст в DOM — только через `textContent` / `esc()`, не через `innerHTML` без экранирования.

## Supabase (жёстко)
- **Новая функция в `public` по умолчанию закрыта для всех** (с 2026-11-28 снят EXECUTE для PUBLIC). Если её вызывает Mini App/сайт — в той же миграции явно: `grant execute on function public.<имя>(<типы аргументов>) to authenticated;` (или `anon`, если нужна без входа). Служебные функции (cron, `call_*`, `svc_*`, `click_*`) — без grant, только postgres/service_role.
- Каждая новая таблица: `ENABLE ROW LEVEL SECURITY` + политики через `auth.uid()` + явный `GRANT` нужным ролям. Служебные таблицы — RLS без политик.
- Записи с проверками — через RPC `SECURITY DEFINER` с `SET search_path = ''`: внутри `auth.uid()` не null, профиль не заблокирован, только свои строки, границы значений.
- Edge-функции с verify_jwt=off обязаны проверять сессию или секрет; секреты сравнивать через `safeEqual` (постоянное время).
- После DDL — security advisors: каждое новое предупреждение объяснить.
- Сумма платежа считается только в базе; клиент не может менять цену, статус оплаты, роль.

## Аудит
Аудит безопасности 2026-11-28 и список открытых задач — проект ADL Cargo в claude.ai, `claude/security-audit-todo.md`; заметки в Obsidian «ADL Market obsidian/2026-11-28 — Аудит безопасности ADL Cargo.md».
