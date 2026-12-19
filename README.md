# Audio Haptic Deck

**Version 1.0.0 (versionCode 100) — clean restart of the repository.**

Android-приложение превращает музыку и системный звук в тактильную отдачу:
анализ спектра, паттерны вибрации, поддержка DualSense / DualShock 4 по HID,
а также вибрация телефона. Лицензия MIT.

## Что нового в 1.0.0

- Репозиторий и история релизов пересозданы с нуля; публикуется только ветка `releases`.
- Полная чистая пересборка APK со сбросом версии на **1.0.0** (`versionCode 100`).
- OTA-обновления подключены по-настоящему: кнопка «Проверить обновления» работает
  и на главном экране, и в разделе «О приложении».
- В манифесте OTA указаны актуальные версия, SHA-256 и ссылка на этот APK.
- Сохранены все исправления предыдущих итераций: HID DualSense (bulk/control +
  claim fallback), DualShock 4 (моторы и RGB), темы, кривые, онбординг, аудио-движок,
  статус HID и компактная адаптивная вёрстка.

## OTA-обновления

- Манифест: https://raw.githubusercontent.com/Difonchik/audio-haptic-deck/releases/updates.json
- Ветка публикации версий: `releases` (в ней только описание, APK, `updates.json`,
  `SHA256SUMS.txt`, `CHANGELOG.md`, `LICENSE`).
- Порядок выпуска следующей версии: изменить версию в `BuildInfo.java` и
  `AndroidManifest.xml`, собрать `./build.sh`, обновить `updates.json` и
  `SHA256SUMS.txt`, положить APK в ветку `releases`, поставить тег `vX.Y.Z`.
- Установка: Android 7.0+ (minSdk 24). Для перехода со старой 2.0.3 на новый
  старт 1.0.0 требуется однократная чистая установка: номер сборки сброшен на 100.
  Последующие OTA-обновления 1.0.x устанавливаются поверх без удаления.

## Сборка из исходников

Требуются JDK, Android SDK (platform 34, build-tools 34.0.0) и `ecj.jar` в корне.

```bash
./build.sh
# результат: build/audio-haptic-deck-1.0.0.apk
```

Подпись выполняется отладочным ключом `~/.android/debug.keystore` (v2/v3),
проверка подписи и SHA-256 выполняются скриптом автоматически.

## Структура

- `app/` — исходники Android-приложения (Java, ресурсы, манифест)
- `test/` — JVM-тесты и Robolectric-аудиты цепочки вибрации и layout
- `updates.json` — OTA-манифест
- `SHA256SUMS.txt` — контрольная сумма APK
- `build.sh` — воспроизводимая сборка и подпись
- `CHANGELOG.md`, `LICENSE`, `README.md`

## English summary

Audio Haptic Deck 1.0.0 is a clean repository restart. The app converts audio into
haptic feedback with DualSense / DualShock 4 HID support, OTA updates, themes and
accessibility-first layout. The `releases` branch contains only release artifacts and
documentation; source code is not published yet. Licensed under MIT.
