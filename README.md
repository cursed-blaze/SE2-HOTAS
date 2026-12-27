# SE2 HOTAS

**Space Engineers 2 · 2.3.0-beta.3 · Windows x64 · Steam**

I built this for my own setup. I wanted to steer with the stick and pedals, look around with OpenTrack and tune the whole thing without leaving the cockpit. You’ll find it under **Settings → HOTAS**.

The plugin runs inside SE2. All you need for flight controls is one DLL. No separate HOTAS app or virtual joystick driver required.

**[Download the Windows build](https://github.com/cursed-blaze/SE2-HOTAS/releases/download/v2.3.0-beta.3/SE2-HOTAS-2.3.0-beta.3-win-x64.zip)** · [Source](https://github.com/cursed-blaze/SE2-HOTAS/releases/download/v2.3.0-beta.3/SE2-HOTAS-2.3.0-beta.3-source.zip) · [Report a bug](https://github.com/cursed-blaze/SE2-HOTAS/issues)

![Axes and curves in Space Engineers 2](axes.png)

| Buttons | Head tracking | Devices |
| --- | --- | --- |
| [![Buttons](buttons.png)](buttons.png) | [![Tracking](tracking.png)](tracking.png) | [![Devices](devices.png)](devices.png) |

## Features

- Select up to three DirectInput controllers. Move an axis to bind it or pick it manually.
- Assign roll, pitch, yaw, throttle, strafe, lift, reverse and two camera trim axes.
- Adjust dead zones, response curves, smoothing and inversion for each flight axis. Roll, pitch and yaw share a rotation limit.
- Bind controller buttons and change the keys sent to the game.
- Look around independently using optional OpenTrack head tracking.
- All 13 SE2 languages. The interface follows the game. Use the language button to override it for this session.

## Installation

1. Close SE2 and any older HOTAS panel. Back up your save before testing the beta.
2. Open **Releases → Assets** and download `SE2-HOTAS-2.3.0-beta.3-win-x64.zip`.
3. Extract `SE2-HOTAS.dll` to any folder. The examples below use `D:\Mods`.
4. In Steam, open **Space Engineers 2 → Properties → General → Launch Options**. Use the full path to your copy of the DLL.

```text
-plugins:D:\Mods\SE2-HOTAS.dll
```

Already using SE2Online? Keep its path first and append HOTAS to the same `-plugins:` argument, separated by a semicolon. Keep any unrelated options.

```text
-plugins:C:\SE2Online\Y51_SE2Online.dll;D:\Mods\SE2-HOTAS.dll
```

If a path contains spaces, quote the entire argument, for example `"-plugins:D:\My Mods\SE2-HOTAS.dll"`.

## First flight

Start the game and open **Settings → HOTAS → Devices**. The clean profile starts with all device slots unused. Select your controllers, click an assignment and move one axis. Check direction and travel under **Axes & curves**, then set up **Buttons**.

Take the pilot seat, close menus, release reverse and bring the throttle to idle. Flight controls engage automatically.

Head tracking and the power switch work with ship power off. Bring the throttle back to idle after restoring power. Release any held trigger before firing. The rotation command returns to zero when you center an axis. The ship still has inertia.

For head tracking, start OpenTrack with a tracking source and select **FreeTrack 2.0** output. OpenTrack is optional and installed separately.

| Key | Action |
| --- | --- |
| End | Pause or resume all plugin controls |
| Insert | Toggle head tracking |
| Home | Recenter the view and clear camera trim |

## Updates and removal

With the game closed, replace the DLL to update. To uninstall, remove the HOTAS path from the launch options and delete its DLL. Your bindings stay in `%APPDATA%\SpaceEngineers2\SE2-HOTAS.ini`.

## Testing and bug reports

Developed with game build **4.1.1.97** with a VIRPIL CDT-AeroMAX, MongoosT-50CM3 and BRD pedals. Multiplayer sessions have not been verified.

If something breaks, please open an **Issue** with your game and plugin versions, controller models, other plugins, steps to reproduce, expected result and actual result. For input problems, mention whether the axis moves in the HOTAS tab and whether the ship has power. Attach the relevant lines from `%APPDATA%\SpaceEngineers2\Virpil.SE2Flight.log` after removing personal paths.

Unofficial community project. Uses Harmony by Andreas Pardeike under the MIT license.

---

# SE2 HOTAS

**Space Engineers 2 · 2.3.0-beta.3 · Windows x64 · Steam**

Изначально делал под свой комплект. Хотелось рулить РУСом и педалями, крутить головой через OpenTrack и тут же, сидя в кабине, подправить кривые под конкретный пепелац. В итоге всё это живёт в самой игре. Откройте **Настройки → HOTAS**.

Для управления нужна одна DLL. Отдельная панель и виртуальный джойстик не нужны.

**[Скачать для Windows](https://github.com/cursed-blaze/SE2-HOTAS/releases/download/v2.3.0-beta.3/SE2-HOTAS-2.3.0-beta.3-win-x64.zip)** · [Исходники](https://github.com/cursed-blaze/SE2-HOTAS/releases/download/v2.3.0-beta.3/SE2-HOTAS-2.3.0-beta.3-source.zip) · [Сообщить об ошибке](https://github.com/cursed-blaze/SE2-HOTAS/issues)

[Оси и кривые](axes.png) · [Кнопки](buttons.png) · [Обзор](tracking.png) · [Устройства](devices.png)

## Возможности

- До трёх контроллеров DirectInput. Ось можно назначить движением или выбрать вручную.
- Крен, тангаж, рыскание, тяга, боковое и вертикальное перемещение, реверс и две оси поправки камеры.
- Мёртвая зона, кривая отклика, сглаживание и инверсия для каждой оси полёта. Предел вращения общий для крена, тангажа и рыскания.
- Назначение кнопок контроллера и клавиш, которые плагин отправляет в игру.
- Независимый обзор головой через OpenTrack.
- Все 13 языков SE2. Плагин берёт язык из игры. Кнопкой справа вверху можно сменить его до конца сеанса.

## Установка

1. Закройте игру. Если пользовались старой панелью HOTAS, закройте и её. Перед тестированием беты сделайте копию сохранения.
2. В разделе **Releases → Assets** скачайте `SE2-HOTAS-2.3.0-beta.3-win-x64.zip`.
3. Распакуйте `SE2-HOTAS.dll` в любую удобную папку. В примерах используется `D:\Mods`.
4. В Steam откройте **Space Engineers 2 → Свойства → Общие → Параметры запуска**. Укажите полный путь к своей DLL.

```text
-plugins:D:\Mods\SE2-HOTAS.dll
```

Если уже используете SE2Online, оставьте его первым и добавьте HOTAS через точку с запятой в тот же параметр `-plugins:`. Остальные параметры запуска сохраните.

```text
-plugins:C:\SE2Online\Y51_SE2Online.dll;D:\Mods\SE2-HOTAS.dll
```

Если в пути есть пробелы, заключите весь параметр в кавычки, например `"-plugins:D:\My Mods\SE2-HOTAS.dll"`.

## Первый полёт

Запустите игру, откройте **Настройки → HOTAS** и перейдите в **Устройства**. При первом запуске устройства ещё не выбраны. Выберите контроллеры, нажмите на назначение и отклоните одну ось. Проверьте направление и ход в разделе **Оси и кривые**, затем настройте **Кнопки**.

Уберите тягу на ноль, отпустите реверс, сядьте в кресло пилота и закройте меню. Управление подхватится автоматически.

Обзор и рубильник питания работают даже на обесточенном корабле. После включения верните тягу на ноль и отпустите зажатый курок. Когда ось возвращается в центр, команда на вращение обнуляется. Инерция корабля при этом никуда не девается.

Для обзора головой запустите OpenTrack с источником отслеживания и выберите выход **FreeTrack 2.0**. OpenTrack устанавливается отдельно и для полёта необязателен.

| Клавиша | Действие |
| --- | --- |
| End | Включить или выключить управление через плагин |
| Insert | Включить или выключить отслеживание головы |
| Home | Вернуть взгляд в центр и сбросить поправку камеры |

## Обновление и удаление

Закройте игру и замените DLL для обновления. Для удаления уберите путь к HOTAS из параметров запуска и удалите DLL. Привязки останутся в `%APPDATA%\SpaceEngineers2\SE2-HOTAS.ini`.

## Тестирование и ошибки

Разрабатывал под версию игры **4.1.1.97** с VIRPIL CDT-AeroMAX, MongoosT-50CM3 и педалями BRD. Полноценная сетевая сессия пока не проверена.

Нашли баг? Заведите тему в **Issues**. Напишите, на чём летаете, какие версии игры и плагина стоят, какие ещё плагины подключены. Дальше по шагам — что сделали, чего ждали и что получилось.

Если ось видна в настройках, а корабль на неё не реагирует, так и напишите. Уточните, было ли включено питание. Очень помогут несколько строк из `%APPDATA%\SpaceEngineers2\Virpil.SE2Flight.log`. Личные пути перед отправкой лучше убрать.

Это неофициальный плагин. Используется Harmony от Andreas Pardeike под лицензией MIT.
