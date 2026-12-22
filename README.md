<h1 align="center">Pavel</h1>

<p align="center">
  <b>QA Engineer · Mobile Games</b><br>
  Testing mobile games since 2021. Below are the tools I wrote for the job and playable ads for games I tested.
</p>

<p align="center">
  <a href="https://pablizho.github.io/?lang=en"><img src="https://img.shields.io/badge/Portfolio-live-40d99b?style=for-the-badge&logo=github&logoColor=0a0c10" alt="Portfolio"></a>
  <a href="https://t.me/Zogang"><img src="https://img.shields.io/badge/Telegram-@Zogang-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="mailto:pavelsmirnov98@gmail.com"><img src="https://img.shields.io/badge/Email-contact-1b222e?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open%20to%20offers-yes-5eb3ff?style=for-the-badge" alt="Open to offers">
</p>

---

## What I do

AI is my main tool. I understand how the things it makes work, and I check the result by measuring, not by eye.

- **Playable ads and browser games.** I bring a level of a mobile game from Unity to the browser as one HTML file under 1 MB. three.js, WebGL, GLSL, Vite, Blender, MRAID.
- **Optimisation for low-end phones.** FPS, stutters and cold start are measured on a real Redmi Note 11.
- **Development with AI agents.** Several agents in parallel, each task with a measurable criterion, checked by a separate agent and automated tests. Claude Code, Codex, MCP, my own library of 18 skills and hooks.
- **Video, images and sound with AI.** Ad videos for mobile games, more than 700 video generations since September 2026. Seedance, MiniMax, GPT Image, ElevenLabs.
- **Services on open models.** Neural networks on rented GPUs: a voice interpreter that answers in the speaker's own voice. Whisper, Qwen, llama.cpp, FastAPI.
- **Mobile game QA since 2021.** Stereo 7, Playphoria and Finiki Games, 10+ releases on Android and iOS: regression, client-server checks, analytics, store releases, log capture, Appium.

## Playable ads

I build playable ads for Playphoria. These three are in three.js, for games I also tested. Each is one self-contained HTML file under 1 MB with no network requests. Click a picture to play in the browser.

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://pablizho.github.io/projects/water-power/"><img src="https://pablizho.github.io/Image/playable-water-power.jpg" width="220" alt="Water Power playable"></a><br>
      <b>Water Power</b><br>
      <sub>Build water wheels, widen the river, put up a dam and watch the town grow. There is also a <a href="https://pablizho.github.io/projects/water-power-night/">night version</a>.</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://pablizho.github.io/projects/moon-pioneer/"><img src="https://pablizho.github.io/Image/playable-moon-pioneer.jpg" width="220" alt="Moon Pioneer playable"></a><br>
      <b>Moon Pioneer</b><br>
      <sub>Level 1 of the game: landing, oil pump, plastic plant, lab and takeoff, with the original's models and prices.</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://pablizho.github.io/projects/oil-miner/"><img src="https://pablizho.github.io/Image/playable-oil-miner.jpg" width="220" alt="Oil Miner playable"></a><br>
      <b>Oil Miner</b><br>
      <sub>Level 1 of the game: down the mine with a pick, crystals, oil pumps, upgrades and the boat out.</sub>
    </td>
  </tr>
</table>

## Tools I built for the job

| Project | Stack | What it solves |
|---|---|---|
| **[adb-bot](https://github.com/pablizho/adb-bot)** | Python, OpenCV, PyAV | Record an Android test path once, replay it on any device. A failed step saves a screenshot and the step definition — a ready bug-report attachment. |
| **[screen-recorder](https://github.com/pablizho/screen-recorder)** | Python, Win32 GDI, FFmpeg | Screen capture with the real cursor in the frame. Windows capture leaves it out, and a bug video without a visible click proves little. |
| **[video-compressor](https://github.com/pablizho/video-compressor)** | Batch, FFmpeg | Batch-compresses a folder of recordings so they fit in a ticket. Hardware encoding (NVENC / AMF / QSV) is found by probing, not by reading the GPU name. |

## Other projects

| Project | Stack | What it is |
|---|---|---|
| **[factorio-cheat-panel](https://github.com/pablizho/factorio-cheat-panel)** | Lua | 60+ cheats behind a GUI instead of console commands; each tooltip is the API call the button runs. |
| **[Sorting Belt](https://github.com/pablizho/Sorting-belt)** | C#, Unity | 2D arcade prototype: sort rubbish off a conveyor in 60-second rounds. |
| **[multiplayer-game](https://github.com/pablizho/multiplayer-game)** | FastAPI, PostgreSQL, WebSocket | Dice game with accounts, rooms and live updates. A learning project; its known bugs are listed in the README. |

## Games I tested

[Moon Pioneer](https://play.google.com/store/apps/details?id=com.norwichsidegames.tothemoon) · [Oil Miner](https://play.google.com/store/apps/details?id=com.lilacwoodgames.oilman) · [Idle Lumberjack 2](https://play.google.com/store/apps/details?id=by.hitbox.magicwoods) · [Water Power](https://play.google.com/store/apps/details?id=com.mountaincreekgames.waterpower) · [Camp Defense](https://play.google.com/store/apps/details?id=com.stereo7games.tl) · [Arcane Crystals](https://play.google.com/store/apps/details?id=com.finiki.ac.puzzlerpg) · Beekeeper (no longer on Google Play)

Downloaded more than 30 million times in total.

## Stack

![three.js](https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=flat-square&logo=webgl&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Appium](https://img.shields.io/badge/Appium-662D91?style=flat-square&logo=appium&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Charles](https://img.shields.io/badge/Charles-proxy-9d8cff?style=flat-square)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

## Contact

Telegram **[@Zogang](https://t.me/Zogang)** · **pavelsmirnov98@gmail.com** · **[pablizho.github.io](https://pablizho.github.io/?lang=en)** · **[pablizho.itch.io](https://pablizho.itch.io)**

Open to QA roles in games and product — remote or relocation. Test assignments welcome.

---

<details>
<summary><b>По-русски</b></summary>

<br>

### Чем занимаюсь

Мой основной инструмент сейчас: нейросети. Я понимаю, как устроено то, что они делают, и проверяю результат замерами, а не на глаз.

- **Playable-реклама и браузерные игры.** Переношу уровень мобильной игры из Unity в браузер, на выходе один HTML-файл до 1 МБ.
- **Оптимизация под слабые телефоны.** FPS, рывки и холодный запуск меряю на настоящем Redmi Note 11.
- **Разработка с ИИ-агентами.** Несколько агентов параллельно, у каждой задачи измеримый критерий, результат проверяют отдельный агент и автотесты. Своя библиотека из 18 скиллов и хуков.
- **Видео, картинки и звук нейросетями.** Рекламные ролики для мобильных игр, больше 700 генераций видео с сентября 2026.
- **Сервисы на открытых моделях.** Нейросети на арендованных видеокартах, например голосовой переводчик, который отвечает голосом говорящего.
- **QA мобильных игр с 2021 года.** Stereo 7, Playphoria и Finiki Games, 10+ релизов на Android и iOS.

### Playable-реклама

Делаю playable-рекламу для Playphoria. Вот три playable на three.js для игр, которые я тоже тестировал. Каждый — один автономный HTML до 1 МБ без сетевых запросов. Поиграть в браузере: **[Water Power](https://pablizho.github.io/projects/water-power/)** ([ночная версия](https://pablizho.github.io/projects/water-power-night/)) · **[Moon Pioneer](https://pablizho.github.io/projects/moon-pioneer/)** · **[Oil Miner](https://pablizho.github.io/projects/oil-miner/)**.

### Инструменты под работу

| Проект | Стек | Что решает |
|---|---|---|
| **[adb-bot](https://github.com/pablizho/adb-bot)** | Python, OpenCV, PyAV | Один раз записать проход теста на Android — воспроизводить на любом устройстве. При падении шага скриншот и описание шага сохраняются сами — готовое вложение к баг-репорту. |
| **[screen-recorder](https://github.com/pablizho/screen-recorder)** | Python, Win32 GDI, FFmpeg | Запись экрана с настоящим курсором в кадре. Захват Windows его не пишет, а видео бага без видимого клика мало что доказывает. |
| **[video-compressor](https://github.com/pablizho/video-compressor)** | Batch, FFmpeg | Пакетно сжимает папку записей, чтобы они влезали в тикет. Аппаратное кодирование (NVENC / AMF / QSV) определяется пробой, а не по названию видеокарты. |

### Другие проекты

| Проект | Стек | Что это |
|---|---|---|
| **[factorio-cheat-panel](https://github.com/pablizho/factorio-cheat-panel)** | Lua | 60+ читов в интерфейсе вместо консольных команд; в подсказке каждой кнопки — вызов API, который она выполняет. |
| **[Sorting Belt](https://github.com/pablizho/Sorting-belt)** | C#, Unity | Прототип 2D-аркады: сортировка мусора с конвейера, раунды по 60 секунд. |
| **[multiplayer-game](https://github.com/pablizho/multiplayer-game)** | FastAPI, PostgreSQL, WebSocket | Кости с аккаунтами, комнатами и живыми обновлениями. Учебный проект, известные баги описаны в README. |

### Игры, которые я тестировал

Moon Pioneer · Oil Miner · Idle Lumberjack 2 · Water Power · Camp Defense · Arcane Crystals · Beekeeper. Вместе их скачали больше 30 миллионов раз.

### Контакты

Telegram **[@Zogang](https://t.me/Zogang)** · **pavelsmirnov98@gmail.com** · **[pablizho.github.io](https://pablizho.github.io)**

Открыт к позициям в игровом и продуктовом QA — удалённо или с релокацией. Тестовое задание — не проблема.

</details>
