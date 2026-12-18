<a id="russian"></a>

**Русский** · [English](#english)

# Безопасность Discord Bot Musics

## Как сообщить об уязвимости

[Отправьте приватный отчёт через GitHub](https://github.com/Beonyst/DIscord-Bot-Musics/security/advisories/new). Если форма недоступна, [создайте задачу](https://github.com/Beonyst/DIscord-Bot-Musics/issues/new) только с просьбой предоставить закрытый канал связи. Не публикуйте подробности в задачах, запросах на слияние или публичных форках.

Укажите коммит, ОС, версии зависимостей, возможные последствия и минимальные шаги воспроизведения на собственном тестовом сервере. Используйте вымышленные значения вместо токенов, cookies, закрытых ссылок и данных участников. Согласуйте с сопровождающим проверку исправления и срок публикации.

## Защита токена и сеансов

Храните `DISCORD_TOKEN_2` в переменной окружения или в локальном файле `DISCORD_TOKEN_2.env`. При утечке токена сразу сбросьте его в Discord Developer Portal, обновите значение и перезапустите бота.

При повторной попытке yt-dlp может прочитать cookies Firefox. Запускайте бота в отдельной учётной записи без личных сеансов. При утечке cookies завершите затронутые сеансы в настройках соответствующего сервиса.

---

<a id="english"></a>

[Русский](#russian) · **English**

# Discord Bot Musics security policy

## Reporting a vulnerability

[Submit a private report on GitHub](https://github.com/Beonyst/DIscord-Bot-Musics/security/advisories/new). If the form is unavailable, [open an issue](https://github.com/Beonyst/DIscord-Bot-Musics/issues/new) asking only for a private contact channel. Keep details out of issues, pull requests and public forks.

Include the commit, OS, dependency versions, potential impact and minimal steps on your own test server. Substitute dummy values for tokens, cookies, private links and member data. Coordinate fix verification and disclosure timing with the maintainer.

## Protecting tokens and sessions

Store `DISCORD_TOKEN_2` in the environment or a local `DISCORD_TOKEN_2.env` file. If exposed, reset the token immediately in the Discord Developer Portal, update the value and restart the bot.

On retry, yt-dlp may read Firefox cookies. Run the bot under a separate account without personal sessions. If cookies leak, revoke affected sessions through the service’s account settings.
