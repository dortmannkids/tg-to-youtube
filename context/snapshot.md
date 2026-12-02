# Snapshot — tg-to-youtube — 2026-12-02

## Что это за проект
Авто-выгрузка видео из темы Telegram-группы на YouTube (Shorts) канала DortmannKids.
TikTok убран из автоматизации (см. decisions.md) — публикация в TikTok, если нужна,
делается вручную.

## Текущее состояние
- **YouTube**: GitHub Actions `.github/workflows/upload.yml`, cron `*/10 * * * *`,
  скрипт `upload.py`, состояние в `state.json` (коммитится). Работает: подхватывает
  только новые сообщения (`last_message_id` как low-water mark), грузит каждое видео
  один раз, лимит 5/день (квота YouTube API), остаток переносится на следующий день.
  **Простой 16.09–02.12:** фикс заголовка из многострочной подписи (`be83bbc`) не был запушен,
  каждый прогон падал на сообщении 10943 (`invalid or empty video title`), `last_message_id`
  стоял на 10934, в очереди 34 видео. Запушено 02.12 (`ee79af1..827b3bf`), ручной прогон 02.12
  загрузил 5 видео (10943–10958), очередь ~26, уходит по 5/день. Видео 11027–11029 загружены
  вручную, в `state.json` → `skip_message_ids`.
- **Ошибка загрузки = красный workflow** (с 02.12): видео пропускается, его id пишется в
  `state.json` → `failed_message_ids` (перезалить вручную), `upload.py` выходит с кодом 1,
  шаг `Save state` идёт с `if: always()`. Cron `*/10` GitHub на деле запускает 2–3 раза в сутки.
- **TikTok**: полностью удалён 2026-09-16 (по просьбе пользователя, "больше не
  актуален"). Удалено: `run_tiktok.sh`, `runner.py`, `tiktok_upload_pw.py`,
  `upload_tiktok_local.py`, TikTok-код из `upload.py`, `tiktok-uploader`/`playwright`
  из `requirements.txt`, шаг `playwright install` и секрет `TIKTOK_SESSIONID` из
  workflow, LaunchAgent `com.dortmannkids.tiktok2` (`~/Library/LaunchAgents/`) и
  `~/bin/dortmannkids-tiktok.sh`. Коммит `fc1ca93` в `origin/main`.
- DJ-скрипты Beatport перенесены 02.12 в `~/Projects/dj-alex-dort/beatport-playlists/`.

## Ключевые файлы
| Путь | Назначение |
|---|---|
| `upload.py` | загрузка Telegram → YouTube (единственный путь) |
| `state.json` | last_message_id, total_uploaded, uploads_today |
| `.github/workflows/upload.yml` | cron YouTube |

## Секреты
GitHub Secrets: `TELEGRAM_API_ID/HASH/SESSION/GROUP/TOPIC_ID`, `YOUTUBE_CLIENT_ID/SECRET/REFRESH_TOKEN`.
`TIKTOK_SESSIONID` в repo secrets больше не используется — не удалён из GitHub
(нужно подтверждение перед `gh secret delete`). Детали — в скоупе памяти этой папки.

## Следующий шаг
Решить, удалять ли GitHub Secret `TIKTOK_SESSIONID` (ещё в repo secrets).
