# Скиллы для публикации игр

Скиллы для ИИ-агентов, таких как Claude Code и Codex. Каждый скилл ведёт агента через выкладку веб-игры на одну площадку: что поменять в коде игры, что заполнить в кабинете площадки, как пройти модерацию и где обычно спотыкаются.

Все скиллы написаны по реальному опыту выкладки. Шаги, которые мы сами не проходили, помечены «не проверено на практике».

## Скиллы

| Скилл | Площадка |
|---|---|
| [vk-games-publish](skills/vk-games-publish/SKILL.md) | ВК Игры и Одноклассники |
| [pikabu-publish](skills/pikabu-publish/SKILL.md) | Пикабу Игры |
| [crazygames-publish](skills/crazygames-publish/SKILL.md) | CrazyGames |
| [playgama-publish](skills/playgama-publish/SKILL.md) | Playgama |

## Установка

Скопируйте папку нужного скилла в папку скиллов вашего агента:

- **Claude Code**: `~/.claude/skills/` (для всех проектов) или `.claude/skills/` внутри проекта.
- **Codex**: `~/.codex/skills/`.

```bash
git clone https://github.com/ykurilov/game-publishing-skills.git
cp -R game-publishing-skills/skills/vk-games-publish ~/.claude/skills/
```

После этого попросите агента, например: «выложи мою игру в ВК Игры».

## Важно

Скилл не отправляет игру на модерацию и не публикует её без вашего явного «да». Договоры, налоги, реквизиты и вход в аккаунты остаются за вами.

## Лицензия

MIT
