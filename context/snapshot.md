# Snapshot — tg-to-youtube — 2026-09-16

## Что это за проект
Авто-выгрузка видео из темы Telegram-группы на YouTube (Shorts) канала DortmannKids.
TikTok убран из автоматизации (см. decisions.md) — публикация в TikTok, если нужна,
делается вручную.

## Текущее состояние
- **YouTube**: GitHub Actions `.github/workflows/upload.yml`, cron `*/10 * * * *`,
  скрипт `upload.py`, состояние в `state.json` (коммитится). Работает: подхватывает
  только новые сообщения (`last_message_id` как low-water mark), грузит каждое видео
  один раз, лимит 5/день (квота YouTube API), остаток переносится на следующий день.
  Последний успешный прогон проверен 2026-09-16.
- **TikTok**: полностью удалён 2026-09-16 (по просьбе пользователя, "больше не
  актуален"). Удалено: `run_tiktok.sh`, `runner.py`, `tiktok_upload_pw.py`,
  `upload_tiktok_local.py`, TikTok-код из `upload.py`, `tiktok-uploader`/`playwright`
  из `requirements.txt`, шаг `playwright install` и секрет `TIKTOK_SESSIONID` из
  workflow, LaunchAgent `com.dortmannkids.tiktok2` (`~/Library/LaunchAgents/`) и
  `~/bin/dortmannkids-tiktok.sh`. Коммит `fc1ca93` (локально, ещё не запушен).
- В папке лежат посторонние DJ-скрипты/скриншоты (playlist, tracks.txt, result_*.png) —
  не относятся к проекту, происхождение неясно, не трогались.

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
Запушить коммит `fc1ca93` в `origin/main` (требует подтверждения пользователя) и
решить, удалять ли GitHub Secret `TIKTOK_SESSIONID`.
