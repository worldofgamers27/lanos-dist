# Project Lanos — установка и автообновления через Steam

Публичный канал сборок игры **Project Lanos** (сама игра в Steam не продаётся).
Исходники игры сюда не входят — только релизные файлы и обновления.

## Установка (один раз)

1. Скачай установщик: [**ProjectLanos-Setup.exe**](https://github.com/worldofgamers27/lanos-dist/releases/latest/download/ProjectLanos-Setup.exe)
2. Запусти его. Если Steam открыт, установщик предложит перезапустить Steam
   (нажми «Перезапустить Steam» — установщик сделает это сам).
3. Установщик добавит в библиотеку Steam игру **Project Lanos** с обложками,
   положит себя в `%LOCALAPPDATA%\FTeam\Lanos\launcher\LanosUpdater.exe`
   и сохранит резервную копию `shortcuts.vdf` рядом с оригиналом.
4. Открой Steam → **Project Lanos** → **Играть**.

Первый запуск скачает игру (около 780 МБ). Дальше при каждом нажатии «Играть»:

- апдейтер проверяет свежий манифест обновлений;
- если ничего не изменилось — сразу запускает игру (≈1 секунда);
- если вышло обновление — докачивает **только изменившиеся фрагменты** `.pck` и
  изменившиеся файлы, проверяет SHA-256 и запускает игру;
- пока игра запущена, апдейтер ждёт её завершения, поэтому Steam считает время игры
  и работает overlay;
- без интернета запускается уже установленная версия.

## Режим для слабых видеокарт (RX 550 и подобных)

По умолчанию игра запускается в обычном режиме. Если игра тормозит или не стартует на слабой
видеокарте, включи низкий режим (`gl_compatibility` + `--compact` + окно 1280×720):

- в Steam: **Project Lanos → Свойства → Параметры запуска** → вписать `-low`;
- или в `%LOCALAPPDATA%\FTeam\Lanos\config.json` добавить `{"low": true}`.

Чтобы вернуть обычный режим — убрать `-low` / `"low": false`.

## Ссылки

- Установщик: <https://github.com/worldofgamers27/lanos-dist/releases/latest/download/ProjectLanos-Setup.exe>
- Манифест обновлений: <https://github.com/worldofgamers27/lanos-dist/releases/latest/download/manifest.json>
- Все релизы: <https://github.com/worldofgamers27/lanos-dist/releases>

## Где что лежит

```
%LOCALAPPDATA%\FTeam\Lanos\
├─ launcher\LanosUpdater.exe   этот файл запускает ярлык Steam
├─ game\                       файлы игры
├─ state.json                  установленная версия и хеши файлов
├─ logs\updater.log            журнал обновлений
└─ config.json                 (необязательно) переопределение настроек апдейтера
```

Обложки в `launcher\art\` — временные заглушки; после замены на настоящие арт
обновится у всех при следующем запуске установщика.
