<a id="russian"></a>

**Русский** · [English](#english)

# Discord Bot Musics

Музыкальный бот для голосовых каналов Discord. На каждом сервере своя очередь. Бот находит треки через yt-dlp и передаёт звук через FFmpeg. После перезапуска очереди сбрасываются.

[Участие в проекте](CONTRIBUTING.md#russian) · [Правила общения](CODE_OF_CONDUCT.md#russian) · [Безопасность](SECURITY.md#russian) · [Лицензия MITNC-1.0](LICENSE.md#russian)

## Установка в Windows

1. Установите [Python](https://www.python.org/downloads/), [FFmpeg](https://ffmpeg.org/download.html) (ffmpeg, ffprobe) и [Deno](https://deno.com/). Добавьте папки с исполняемыми файлами FFmpeg и Deno в `PATH`.
2. В [Discord Developer Portal](https://discord.com/developers/applications) создайте приложение с ботом. На вкладке **Bot** включите **Message Content Intent** для текстовых команд.
3. Пригласите бота на тестовый сервер с областями доступа `bot` и `applications.commands`. Дайте ему права видеть канал, отправлять сообщения, встраивать ссылки, подключаться к голосовому каналу и говорить.
4. В корне проекта откройте PowerShell, установите зависимости и проверьте доступность программ.

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -U "yt-dlp[default]" "discord.py[voice]" PyNaCl python-dotenv
ffmpeg -version
ffprobe -version
deno --version
```

## Токен и запуск

Рядом с `DIscord_Bot_Musics.py` создайте файл `DISCORD_TOKEN_2.env`. Замените `YOUR_BOT_TOKEN` токеном бота. Можно также задать переменную окружения `DISCORD_TOKEN_2` без файла.

```dotenv
DISCORD_TOKEN_2=YOUR_BOT_TOKEN
```

Не добавляйте файл с токеном в Git. При некоторых ошибках извлечения аудио бот повторяет запрос с cookies Firefox. Запускайте его под отдельной учётной записью без личных сеансов браузера.

```powershell
.\.venv\Scripts\python.exe .\DIscord_Bot_Musics.py
```

Войдите в голосовой канал и отправьте в текстовый канал `Kunoplay lofi`, затем `Kunoqueue`. Между `Kuno` и командой нет пробела.

## Команды

| Текстовая команда | Slash-команда | Действие |
| --- | --- | --- |
| `Kunoplay query` | `/play` | Добавить трек по ссылке или поисковому запросу |
| `Kunoqueue` | `/queue` | Показать текущий трек и до 10 следующих |
| `Kunonowplaying` | `/nowplaying` | Показать текущий трек |
| `Kunopause` | `/pause` | Приостановить воспроизведение |
| `Kunoresume` | `/resume` | Продолжить воспроизведение |
| `Kunoskip` | `/skip` | Перейти к следующему треку |
| `Kunoremove 1` | `/remove` | Удалить первый трек из очереди. Нумерация начинается с 1 |
| `Kunoshuffle` | `/shuffle` | Перемешать очередь |
| `Kunoclear` | `/clear` | Очистить очередь |
| `Kunostop` | `/stop` | Остановить музыку и очистить очередь |
| `Kunoleave` | `/leave` | Отключиться от голосового канала |

Только через меню Discord доступны `/help`, `/ping` и `/rules`. В текущем коде `bot.tree.sync()` вызывается до входа через `bot.start()`. Если синхронизация завершилась ошибкой и команды не появились, используйте текстовые команды из таблицы.

## Если что-то не работает

- **Бот не отвечает.** Проверьте имя переменной `DISCORD_TOKEN_2`, настройку Message Content Intent и доступ к каналу.
- **Нет звука.** Проверьте права Connect и Speak, а затем выполните `ffmpeg -version` в том же окне PowerShell.
- **Трек не загружается.** Проверьте `deno --version` и обновите yt-dlp командой установки выше. Для проверки выберите общедоступный ролик.

---

<a id="english"></a>

[Русский](#russian) · **English**

# Discord Bot Musics

A music bot for Discord voice channels. Each server has its own queue. The bot uses yt-dlp to find tracks and FFmpeg to stream audio. Queues reset on restart.

[Contributing](CONTRIBUTING.md#english) · [Code of conduct](CODE_OF_CONDUCT.md#english) · [Security](SECURITY.md#english) · [MITNC-1.0 License](LICENSE.md#english)

## Install on Windows

1. Install [Python](https://www.python.org/downloads/), [FFmpeg](https://ffmpeg.org/download.html) (ffmpeg, ffprobe) and [Deno](https://deno.com/). Add the FFmpeg and Deno executable directories to `PATH`.
2. Create an application with a bot in the [Discord Developer Portal](https://discord.com/developers/applications). Under **Bot**, enable **Message Content Intent** for text commands.
3. Invite the bot to a test server with the `bot` and `applications.commands` scopes. Grant View Channel, Send Messages, Embed Links, Connect and Speak.
4. Open PowerShell in the repository root, install the dependencies and check the external tools.

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -U "yt-dlp[default]" "discord.py[voice]" PyNaCl python-dotenv
ffmpeg -version
ffprobe -version
deno --version
```

## Token and startup

Create `DISCORD_TOKEN_2.env` next to `DIscord_Bot_Musics.py`. Replace `YOUR_BOT_TOKEN` with the bot token. You can also set the `DISCORD_TOKEN_2` environment variable directly.

```dotenv
DISCORD_TOKEN_2=YOUR_BOT_TOKEN
```

Keep the token file out of Git. After some audio extraction errors the bot retries with Firefox cookies. Use a separate operating system account without personal browser sessions.

```powershell
.\.venv\Scripts\python.exe .\DIscord_Bot_Musics.py
```

Join a voice channel and send `Kunoplay lofi` followed by `Kunoqueue` in a text channel. There is no space between `Kuno` and the command.

## Commands

| Text command | Slash command | Action |
| --- | --- | --- |
| `Kunoplay query` | `/play` | Queue a URL or search query |
| `Kunoqueue` | `/queue` | Show the current track and up to 10 upcoming tracks |
| `Kunonowplaying` | `/nowplaying` | Show the current track |
| `Kunopause` | `/pause` | Pause playback |
| `Kunoresume` | `/resume` | Resume playback |
| `Kunoskip` | `/skip` | Skip to the next track |
| `Kunoremove 1` | `/remove` | Remove the first queued track. Positions start at 1 |
| `Kunoshuffle` | `/shuffle` | Shuffle the queue |
| `Kunoclear` | `/clear` | Clear the queue |
| `Kunostop` | `/stop` | Stop playback and clear the queue |
| `Kunoleave` | `/leave` | Leave the voice channel |

The Discord command menu also offers `/help`, `/ping` and `/rules`. The current code calls `bot.tree.sync()` before logging in with `bot.start()`. If sync fails and slash commands do not appear, use the text commands above.

## Troubleshooting

- **No response.** Check the `DISCORD_TOKEN_2` variable name, Message Content Intent and channel access.
- **No sound.** Check Connect and Speak permissions, then run `ffmpeg -version` in the same PowerShell window.
- **Track unavailable.** Check `deno --version` and update yt-dlp using the install command above. Test with a publicly available video.
