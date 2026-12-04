# S.T.A.L.K.E.R. Cinema Studio 1.04b

**Русский** · [English](#english)

<p align="center">
  <a href="https://www.youtube.com/watch?v=6HtkkE6ZUx4"><img src="images/logo.jpg" alt="S.T.A.L.K.E.R. Cinema Studio" width="100%"></a>
</p>
<p align="center"><a href="https://www.youtube.com/watch?v=6HtkkE6ZUx4"><b>▶ Трейлер на YouTube · Watch the trailer</b></a></p>
<p align="center">
  <img src="images/ui_scene.jpg" alt="Scene layout" width="100%">
</p>
<p align="center">
  <img src="images/ui_npc.jpg" alt="NPC properties" width="49%">
  <img src="images/ui_props.jpg" alt="Directing NPCs" width="49%">
</p>
<p align="center">
  <img src="images/ui_camera_path.jpg" alt="Camera flythrough" width="100%">
</p>
<p align="center"><sub>Интерфейс Киностудии в игре · Cinema Studio in-game interface</sub></p>

## Скачать

[Releases → latest](https://github.com/TRUESTALKERyt/cinema-studio-release/releases/latest): файл **CinemaStudio-1.04b-Installer.zip**.

## Руководство

**[Руководство по студии](docs/guide_ru.md)** — все меню, кнопки и клавиши со скриншотами.

## Требования

- Windows 10 или 11. 
- **S.T.A.L.K.E.R. G.A.M.M.A.**, установленная через Mod Organizer, со штатными exe GAMMA. 
- Рассчитана на **чистую G.A.M.M.A.** — без сторонних модов поверх сборки. С другими модами работа не проверялась.
- Около 3 ГБ свободного места на диске с GAMMA (сам мод — около 1,1 ГБ).

## Установка

1. Распакуйте архив.
2. Закройте игру и Mod Organizer.
3. Запустите **«Установить Киностудию.cmd»** (или **«Install Cinema Studio.cmd»**). Окно установщика на русском и английском, язык переключается флагами справа вверху.
4. Установщик сам найдёт папку GAMMA (папку с `ModOrganizer.exe`). Если не нашёл или нашёл не ту, укажите её кнопкой «Обзор...».
5. Нажмите **«Установить»**.

Что делает установщик:
- проверяет папку GAMMA, exe игры, место на диске и целостность архива (SHA256);
- если студия уже стоит, переносит её в `GAMMA\cinema_studio_backup\<дата>`;
- распаковывает мод в `GAMMA\mods\Cinema Studio`;
- ставит «Cinema Studio» первым в списке модов всех профилей Mod Organizer. Прежний `modlist.txt` остаётся рядом копией `modlist.txt.cstudio-<дата>`.

Журнал установки: `GAMMA\cinema_studio_installer.log`.

## Как открыть студию

1. Запустите игру через Mod Organizer и загрузите сохранение.
2. Откройте оверлей: клавиша действия «Редактор» в настройках управления (в GAMMA по умолчанию **F11**, в настройках продублируйте во второй слот удобную клавишу. У меня стояла **F8**).
3. В меню оверлея выберите **Mods → Cinema Studio**.

Интерфейс студии открывается на русском. Английский включается в верхнем меню: **«Настройки» → English**, выбор запоминается. Английский перевод интерфейса сделан с помощью нейросети и местами может быть неточным.

Если снимаете в отдельном сохранении, в меню «Сцена» есть пункт **«Сделать текущее сохранение «Киностудией»»**. Он прячет массовку, замораживает время и отключает переходы между локациями. Отметка записывается в сохранение навсегда, поэтому сохраняйтесь в отдельный слот.

Сцены хранятся в `Anomaly\appdata\cinema`.

## Основные клавиши

| Клавиша | Действие |
|---|---|
| F3 | Свободная камера |
| WASD, Q / E | Полёт, вверх / вниз |
| Нумпад 4 / 6 / 8 / 5 | Поворот камеры |
| Insert / Delete | Объектив (FOV) в свободной камере |
| Ctrl+F10 | Ключ камеры |
| F4 | Окно «Камера» в режиме «Съёмка» |
| Пробел | Старт / стоп |
| Ctrl+Shift+F12 | Запись пролётки |
| Ctrl+Z / Ctrl+Y | Отменить / повторить |
| Delete | Удалить выделенное |
| Ctrl+S | Сохранить сцену |
| Ctrl+B | Запечь сцену |
| Shift+F1 | Спрятать панели |

## Совместимость с модами

Киностудия разрабатывается для ванильной S.T.A.L.K.E.R. Anomaly 1.5.3 и затем адаптируется под конкретные готовые сборки (сейчас это G.A.M.M.A.). Вместе с другими модами и аддонами она не проверяется. Если у вас свой набор аддонов, особенно кооп-моды или моды, которые меняют спавн NPC, студия может работать неправильно. Такие случаи мы смотрим, но исправление для любой комбинации модов не обещаем.

## Если что-то сломалось

Лог студии — `Anomaly\appdata\cinema_studio.log`. Он начинается заново при каждом запуске, три прошлых лежат рядом: `cinema_studio.1.log` (предыдущий), `cinema_studio.2.log`, `cinema_studio.3.log`. Если игра вылетела и вы её перезапустили, лог упавшего запуска — `cinema_studio.1.log`.

Вылеты движка пишутся в `Anomaly\appdata\logs\xray_<имя>.log`.

Присылайте эти файлы вместе с описанием, что делали перед сбоем.

## Удаление

Запустите **«Установить Киностудию.cmd»** и нажмите **«Удалить»**. Мод удаляется из `GAMMA\mods`, строка — из списков модов. Ваши сцены остаются, если не отметить «при удалении стереть и мои сцены».

---

<a name="english"></a>
# English

Cinema Studio is a filmmaking mod for S.T.A.L.K.E.R. G.A.M.M.A.: shoot films right inside the game. Keyframe timeline, cameras and flythroughs, cameras attached to character and vehicle bones, depth of field, NPCs driven by commands (running, cover, firing, deaths, squads), battles handed to the game's own AI and recorded into takes, vehicles, weather and time of day on keys, emissions, lightning, props, lights and effects.

This is a beta (1.04b).

## Download

[Releases → latest](https://github.com/TRUESTALKERyt/cinema-studio-release/releases/latest): **CinemaStudio-1.04b-Installer.zip**.

## User guide

**[Cinema Studio user guide](docs/guide_en.md)** — every menu, button and hotkey with screenshots. The same as one file: [PDF](docs/CinemaStudio_Guide_EN.pdf).

## Requirements

- Windows 10 or 11.
- **S.T.A.L.K.E.R. G.A.M.M.A.** installed with Mod Organizer, with the stock GAMMA exes
- Made for a **clean G.A.M.M.A.** — no extra mods on top of the modpack. It has not been tested with other mods.
- About 3 GB free on the GAMMA drive (the mod itself is about 1.1 GB).

## Install

1. Unpack the whole package into any folder.
2. Close the game and Mod Organizer.
3. Run **«Install Cinema Studio.cmd»** (or «Установить Киностудию.cmd» — the same installer). The installer window is in English and Russian; switch with the flags at the top right.
4. The installer finds your GAMMA folder (the one with `ModOrganizer.exe`). If it doesn't, pick it with «Browse...».
5. Press **«Install»**.

What the installer does:
- checks the GAMMA folder, the game exes, free space and the archive (SHA256);
- if the studio is already installed, moves it to `GAMMA\cinema_studio_backup\<date>`;
- unpacks the mod into `GAMMA\mods\Cinema Studio`;
- puts «Cinema Studio» first in the mod list of every Mod Organizer profile. The old `modlist.txt` is kept as `modlist.txt.cstudio-<date>`.

Install log: `GAMMA\cinema_studio_installer.log`.

## Opening the studio

1. Start the game through Mod Organizer and load a save.
2. Open the overlay: the «Editor» action key in the controls settings (**F11** by default in GAMMA).
3. In the overlay menu choose **Mods → Cinema Studio**.

The studio UI starts in Russian. Switch to English in the top menu: **«Настройки» (Settings) → English** — it remembers your choice. The English translation was made with the help of AI and may be inaccurate in places.

To film in a separate save, the «Scene» menu has **«Turn the current save into Cinema Studio»**. It hides the extras, freezes time and disables level transitions. The mark is written into the save for good, so use a separate save slot.

Scenes are stored in `Anomaly\appdata\cinema`.

## Main keys

| Key | Action |
|---|---|
| F3 | Free camera |
| WASD, Q / E | Fly, up / down |
| Numpad 4 / 6 / 8 / 5 | Turn the camera |
| Insert / Delete | Lens (FOV) in the free camera |
| Ctrl+F10 | Camera key |
| F4 | Camera window in Shoot mode |
| Space | Start / stop |
| Ctrl+Shift+F12 | Record a flythrough |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Delete | Delete the selection |
| Ctrl+S | Save the scene |
| Ctrl+B | Bake the scene |
| Shift+F1 | Hide the panels |

## Compatibility with mods

Cinema Studio is developed for vanilla S.T.A.L.K.E.R. Anomaly 1.5.3 and then adapted to specific ready-made modpacks (right now G.A.M.M.A.). It is not tested together with other mods and addons. With your own set of addons, especially co-op mods or mods that change NPC spawning, the studio may not work correctly. We do look into such cases, but we can't promise a fix for every mod combination.

## If something breaks

The studio log is `Anomaly\appdata\cinema_studio.log`. It starts fresh on every launch; the three previous ones sit next to it: `cinema_studio.1.log` (the last one), `cinema_studio.2.log`, `cinema_studio.3.log`. If the game crashed and you started it again, the crashed run is in `cinema_studio.1.log`.

Engine crashes go to `Anomaly\appdata\logs\xray_<name>.log`.

Send these files together with what you were doing when it broke.

## Uninstall

Run **«Install Cinema Studio.cmd»** and press **«Remove»**. The mod is removed from `GAMMA\mods` and from the mod lists. Your scenes stay unless you tick «also erase my scenes on remove».
