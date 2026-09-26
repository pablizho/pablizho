<h1 align="center">Pavel</h1>

<p align="center">
  <b>QA Engineer · Mobile Games</b><br>
  Five years breaking mobile games so players don't have to — and the tools I wrote to do it faster.
</p>

<p align="center">
  <a href="https://pablizho.github.io"><img src="https://img.shields.io/badge/Portfolio-live-40d99b?style=for-the-badge&logo=github&logoColor=0a0c10" alt="Portfolio"></a>
  <a href="mailto:pavelsmirnov98@gmail.com"><img src="https://img.shields.io/badge/Email-contact-1b222e?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open%20to%20offers-yes-5eb3ff?style=for-the-badge" alt="Open to offers">
</p>

---

## What I do

I test mobile games — hyper-casual, hybrid-casual and tower defense, on Android and iOS, mostly Unity builds. Five years, six studios, 10+ releases. Test documentation, regression and exploratory passes, analytics verification, store releases, log capture, Appium automation.

The repositories below are mostly **tools I built for my own testing work**, because a day of the job was slower than it needed to be. They are real, they are used, and each one has a README that says honestly what is still wrong with it.

## Tools I built for the job

| | Project | Stack | What it solves |
|---|---|---|---|
| 🤖 | **[adb-bot](https://github.com/pablizho/adb-bot)** | Python, OpenCV, PyAV | Record an Android test path once, replay it on any device. Failed steps auto-dump a screenshot and the step definition — a bug-report attachment that assembles itself. |
| 🎬 | **[screen-recorder](https://github.com/pablizho/screen-recorder)** | Python, Win32 GDI, FFmpeg | Screen capture that **burns the real cursor into the frame**, because Windows capture APIs leave it out and a bug video without a visible click is a mystery, not evidence. |
| 📦 | **[video-compressor](https://github.com/pablizho/video-compressor)** | Batch, FFmpeg | Batch-compresses a folder of recordings so they fit in a ticket. Hardware encoding detected by actually probing NVENC / AMF / QSV, not by reading a GPU name. |

## Games and gamedev

| | Project | Stack | What it is |
|---|---|---|---|
| 💧 | **[Water Power — playable ad](https://pablizho.github.io/#playable)** | JS, Three.js, Vite | Interactive 3D playable in a single self-contained HTML file. Boot screen painted before the bundle finishes parsing. **[Play it in the browser](https://pablizho.github.io/projects/water-power/)** — it advertises a game I tested. |
| 🚀 | **[Moon Pioneer — playable ad](https://pablizho.github.io/#playable)** | JS, Three.js, Vite | Level 1 of the game as a 3D playable: rocket landing, oil pump, plastic plant, lab and takeoff — models, prices and economy taken from the original. One self-extracting HTML file, about 1 MB. **[Play it in the browser](https://pablizho.github.io/projects/moon-pioneer/)** — another game I tested. |
| 🛠 | **[factorio-cheat-panel](https://github.com/pablizho/factorio-cheat-panel)** | Lua | 60+ cheats behind a GUI instead of console commands, where every tooltip is the API call the button runs. |
| ⚙️ | **[Sorting Belt](https://github.com/pablizho/Sorting-belt)** | C#, Unity | 2D score-attack prototype. Difficulty is two lerps; correctness is decoupled from geometry entirely. |
| 🎲 | **[multiplayer-game](https://github.com/pablizho/multiplayer-game)** | FastAPI, PostgreSQL, WebSocket | Dice game with accounts, rooms and live updates. Learning project — its security and economy bugs are documented in the README rather than hidden. |

## Shipped

Titles I tested through release and live operation:

**[Oilman Tycoon](https://play.google.com/store/apps/details?id=com.lilacwoodgames.oilman)** · **[Magic Woods](https://play.google.com/store/apps/details?id=by.hitbox.magicwoods)** · **[To The Moon](https://play.google.com/store/apps/details?id=com.norwichsidegames.tothemoon)** · **[Water Power](https://play.google.com/store/apps/details?id=com.mountaincreekgames.waterpower)** · **[Tower Legends](https://play.google.com/store/apps/details?id=com.stereo7games.tl)** · **[Puzzle RPG](https://play.google.com/store/apps/details?id=com.finiki.ac.puzzlerpg)**

## Stack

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

📬 **pavelsmirnov98@gmail.com** · 🌐 **[pablizho.github.io](https://pablizho.github.io)**

Open to QA roles in games and product — remote or relocation. Test assignments welcome.

---

<details>
<summary><b>🇷🇺 По-русски</b></summary>

<br>

### Чем занимаюсь

Тестирую мобильные игры — hyper-casual, hybrid-casual и tower defense, на Android и iOS, в основном сборки на Unity. Пять лет, шесть студий, 10+ релизов. Тестовая документация, регресс и исследовательское тестирование, проверка аналитики, релизы в сторы, сбор логов, автоматизация на Appium.

Репозитории ниже — в основном **инструменты, которые я написал себе под работу**, потому что рабочий день шёл медленнее, чем мог бы. Они настоящие, ими пользуются, и в README каждого честно написано, что в нём до сих пор не так.

### Инструменты под работу

| | Проект | Стек | Что решает |
|---|---|---|---|
| 🤖 | **[adb-bot](https://github.com/pablizho/adb-bot)** | Python, OpenCV, PyAV | Один раз записать проход теста на Android — воспроизводить на любом устройстве. При падении шага скриншот и описание шага сохраняются сами: вложение к баг-репорту собирается автоматически. |
| 🎬 | **[screen-recorder](https://github.com/pablizho/screen-recorder)** | Python, Win32 GDI, FFmpeg | Запись экрана, которая **вжигает в кадр настоящий курсор**, потому что API захвата под Windows его не отдают, а видео без видимого клика — это загадка, а не доказательство. |
| 📦 | **[video-compressor](https://github.com/pablizho/video-compressor)** | Batch, FFmpeg | Пакетно сжимает папку записей, чтобы они влезали в тикет. Видеокарта определяется реальной пробой NVENC / AMF / QSV, а не чтением названия GPU. |

### Игры и геймдев

| | Проект | Стек | Что это |
|---|---|---|---|
| 💧 | **[Water Power — playable-реклама](https://pablizho.github.io/#playable)** | JS, Three.js, Vite | Интерактивный 3D-playable в одном автономном HTML. Загрузчик рисуется раньше, чем допарсится бандл. **[Поиграть в браузере](https://pablizho.github.io/projects/water-power/)** — он рекламирует игру, которую я тестировал. |
| 🚀 | **[Moon Pioneer — playable-реклама](https://pablizho.github.io/#playable)** | JS, Three.js, Vite | Первый уровень игры в виде 3D-playable: посадка ракеты, нефтекачка, завод пластика, лаборатория и взлёт — модели, цены и экономика взяты из оригинала. Один самораспаковывающийся HTML, около 1 МБ. **[Поиграть в браузере](https://pablizho.github.io/projects/moon-pioneer/)** — ещё одна игра, которую я тестировал. |
| 🛠 | **[factorio-cheat-panel](https://github.com/pablizho/factorio-cheat-panel)** | Lua | 60+ читов за интерфейсом вместо консольных команд, причём тултип каждой кнопки — это вызов API, который она выполняет. |
| ⚙️ | **[Sorting Belt](https://github.com/pablizho/Sorting-belt)** | C#, Unity | Прототип 2D-аркады. Сложность — два лерпа, правильность сортировки полностью оторвана от геометрии. |
| 🎲 | **[multiplayer-game](https://github.com/pablizho/multiplayer-game)** | FastAPI, PostgreSQL, WebSocket | Кости с аккаунтами, комнатами и живыми обновлениями. Учебный проект — дыры в безопасности и баги экономики описаны в README, а не спрятаны. |

### Игры в релизе

Проекты, которые я тестировал до релиза и на живой эксплуатации: **Oilman Tycoon** · **Magic Woods** · **To The Moon** · **Water Power** · **Tower Legends** · **Puzzle RPG**.

### Контакты

📬 **pavelsmirnov98@gmail.com** · 🌐 **[pablizho.github.io](https://pablizho.github.io)**

Открыт к позициям в игровом и продуктовом QA — удалённо или с релокацией. Тестовое задание — не проблема.

</details>
