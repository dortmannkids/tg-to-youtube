# Decisions — tg-to-youtube

## 2026-09-16 — TikTok убран из автоматизации
Решение: убрать TikTok полностью из пайплайна, оставить только Telegram → YouTube.
Причина: прямое указание пользователя ("тикток не актуален в автоматизации заливки
видео"). Дополнительно на момент решения TikTok-часть и так была нерабочей: локальный
LaunchAgent-процесс висел 16 дней (с 2026-08-31) из-за мёртвого лок-файла
`tiktok.lock`, оставшегося после зависшего Playwright-клика; ветка в GitHub Actions
не работала никогда (TikTok блокирует IP GitHub).
Последствия: удалены все TikTok-скрипты, TikTok-код из `upload.py`, зависимости
`tiktok-uploader`/`playwright` из `requirements.txt`, шаг установки Playwright и env
`TIKTOK_SESSIONID` из workflow, LaunchAgent `com.dortmannkids.tiktok2` и его runner-скрипт
в `~/bin/`. GitHub Secret `TIKTOK_SESSIONID` оставлен как есть (удаление секрета —
отдельное подтверждаемое действие).
