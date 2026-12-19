<div align="center">
  <img src="docs/ic_logo.png" width="120" alt="Audio Haptic Deck">
  <h1>Audio Haptic Deck</h1>
  <p><b>Звук → вибрация на телефоне и геймпаде (DualSense / DualShock 4)</b></p>
  <p>
    <a href="https://github.com/Difonchik/audio-haptic-deck/releases"><img src="https://img.shields.io/badge/version-1.0.0-D0BCFF?style=flat-square" alt="Version"></a>
    <img src="https://img.shields.io/badge/Android-7.0%2B%20(API%2024%2B)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android">
    <img src="https://img.shields.io/badge/language-Java-007396?style=flat-square" alt="Java">
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License"></a>
  </p>
</div>

## Что это

Android-приложение: захватывает звук (экран, файл, микрофон), обрабатывает его DSP-пайплайном и превращает в тактильную отдачу на вибромоторе телефона и на актуаторах геймпада.

## Возможности

- **Захват звука** — системный звук приложений (Android 10+, `AudioPlaybackCapture`), медиатека устройства, микрофон.
- **DSP** — 4 полосы (Sub-Bass, Punch, Mid, High), огибающая с Attack/Release, детектор транзиентов, Gamma-кривая, пресеты: **Музыка, Кино, Игра, Бас**.
- **Геймпад** — DualSense / DualShock 4 по USB HID: моторы, адаптивные курки L2/R2, RGB-подсветка, Player LEDs. DualSense USB Audio: 4 канала (динамик + вибро-катушки).
- **Бинды** — ремаппинг кнопок, тачпад → мышь, стики и мёртвые зоны, гироскоп (Прицел / Рывок / Мышь).
- **Тесты** — моторы, микрофон, динамик, курки, паттерны (`.ahap`, HapticAI JSON).
- **OTA-обновления** — из Releases, с проверкой SHA-256.

## Установка

1. Скачайте APK из [Releases](https://github.com/Difonchik/audio-haptic-deck/releases).
2. Установите и выдайте разрешения: запись аудио, уведомления.
3. Для захвата экрана подтвердите окно MediaProjection.
4. Для биндов включите службу Accessibility.

```bash
adb install -r audio-haptic-deck-1.0.0.apk
```

## Требования

- Android 7.0 (API 24)+; для захвата системного звука — Android 10 (API 29)+
- USB OTG для DualSense / DualShock 4 (HID, курки, подсветка)

## Сборка

```bash
export ANDROID_HOME=~/android-sdk
./build.sh
# → build/sound-to-vibration.apk
```

## Лицензия

MIT — подробнее в [LICENSE](LICENSE).

Не аффилировано с Sony Interactive Entertainment. «DualSense», «DualShock» и «PlayStation» — товарные знаки их владельцев.

---

## English

**Audio Haptic Deck** turns audio into haptics on an Android phone and on a DualSense / DualShock 4 gamepad.

- **Capture** — system audio (`AudioPlaybackCapture`), media library, microphone
- **DSP** — 4 bands, envelope with Attack/Release, transient detector, Gamma, presets: Music, Cinema, Game, Bass
- **Gamepad** — USB HID: rumble, adaptive L2/R2 triggers, RGB lightbar, Player LEDs; 4-channel USB Audio haptics on DualSense
- **Binds** — button remapping, touchpad → mouse, sticks and dead zones, gyro
- **OTA** — updates from GitHub Releases with SHA-256 verification

**Install:** download the APK from [Releases](https://github.com/Difonchik/audio-haptic-deck/releases) or `adb install -r audio-haptic-deck-1.0.0.apk`.

**Requirements:** Android 7.0 (API 24)+, Android 10+ for system audio capture, USB OTG for the gamepad.

**License:** MIT.
