<a id="russian"></a>

**Русский** · [English](#english)

# Участие в Discord Bot Musics

## Ошибки и предложения

Соблюдайте [правила общения](CODE_OF_CONDUCT.md#russian). Проверьте [открытые задачи](https://github.com/Beonyst/DIscord-Bot-Musics/issues). В новой задаче укажите ОС, версии Python, discord.py, yt-dlp, FFmpeg и Deno, команду, ожидаемый и фактический результат. Уточните, использовали ли вы префикс `Kuno` или slash-команду. Об уязвимостях [сообщайте конфиденциально](SECURITY.md#russian).

## Проверка изменений

Создайте ветку от `master`. Настройте окружение по [README](README.md#russian) и проверьте синтаксис из корня проекта.

```powershell
.\.venv\Scripts\python.exe -m py_compile .\DIscord_Bot_Musics.py
```

На отдельном тестовом сервере добавьте два трека, проверьте очередь, паузу, продолжение, пропуск и выход. Для изменений очереди проверьте `Kunoremove 1` и номер за пределами списка. Если доступны slash-команды, сравните их поведение с текстовыми.

## Запрос на слияние

Опишите одно изменение, способ проверки и ограничения тестирования. Перед отправкой проверьте `git diff --cached`. Исключите файлы окружения, токены, cookies, необработанные журналы и данные участников.

---

<a id="english"></a>

[Русский](#russian) · **English**

# Contributing to Discord Bot Musics

## Bugs and suggestions

Follow the [code of conduct](CODE_OF_CONDUCT.md#english). Check [open issues](https://github.com/Beonyst/DIscord-Bot-Musics/issues). In a new report, include the OS, versions of Python, discord.py, yt-dlp, FFmpeg and Deno, the command, and expected and actual results. Specify whether you used the `Kuno` prefix or a slash command. [Report vulnerabilities privately](SECURITY.md#english).

## Checking changes

Branch from `master`. Follow the [README](README.md#english) to set up the environment and check syntax from the repository root.

```powershell
.\.venv\Scripts\python.exe -m py_compile .\DIscord_Bot_Musics.py
```

On a dedicated test server, add two tracks and check the queue, pause, resume, skip and leave commands. For queue changes, try `Kunoremove 1` and an out-of-range position. Compare slash commands with text commands when available.

## Pull requests

Describe one change, how you verified it and any testing gaps. Review `git diff --cached` before submitting. Exclude environment files, tokens, cookies, raw logs and member data.
