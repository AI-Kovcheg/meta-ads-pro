# meta-ads-pro

AI-таргетолог по **Meta (Facebook / Instagram)** на актуальній (post-Andromeda) методології Ben Heath — як **скіл для Claude Code**. Аналізує рекламний кабінет / креативи / відео / лендинги / налаштування → **дієвий звіт**; безпечно оптимізує. Не вигадує цифр.

🔗 **Презентація методології:** https://meta-ads-pro-methodology.vercel.app

## Встановлення
```bash
git clone <repo-url> ~/.claude/skills/meta-ads-pro
```
Потрібен **Claude Code**. Скіл тригериться сам на питання про Meta / Facebook / Instagram рекламу. Для живих даних — підключи MCP `meta-ads` (Meta Marketing API).

## Структура
- `SKILL.md` — роутер / точка входу
- `knowledge/` — **47 файлів, 13 категорій** (методологія, формат §6: принципи/тактики/era/джерело)
- `playbooks/` — аналіз→звіт: `audit-account` · `analyze-creative/video/landing/settings` · `report-template`
- `guardrails/` — безпека (read-before-write, KNOWLEDGE≠DATA) + визначення метрик
- `sources/INDEX.md` — 216 відео-джерел
- `HOWTO.md` — як користуватись · `methodology.html` — презентація

## База знань
Синтез **публічних відео Ben Heath** (@BenHeath), 216 відео (2023–2026), своїми словами + атрибуція `⟦video_id @date⟧`. Конфлікт «старе/нове» знято era-тегами: свіже перетирає тактики, принципи консолідуються.

## Безпека
Аналітика — **read-only**. Зміни в кабінеті — лише після підтвердження. Мало даних → «недостатньо даних», без вигадок.

---
*Внутрішній методологічний синтез з публічних джерел (з атрибуцією). Не для перепродажу.*
