# Audio Haptic Deck

**Звук → вибрация на телефоне и геймпаде.** Android-приложение, которое превращает звук из приложений, файлов и микрофона в тактильную отдачу на вибромоторе смартфона и на актуаторах DualSense / DualShock 4.

[![Version](https://img.shields.io/badge/version-1.0.0-D0BCFF?style=flat-square)](https://github.com/Difonchik/audio-haptic-deck/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024%2B)-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![Language](https://img.shields.io/badge/Java-8-007396?style=flat-square&logo=java&logoColor=white)](https://www.java.com)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

---

## 🇷🇺 Русский

### Что это

**Audio Haptic Deck** (ранее Sound to Vibration) — приложение для Android, которое захватывает звук и превращает его в вибрацию:

- **Экран / система** (Android 10+, `AudioPlaybackCapture` + `MediaProjection`): YouTube, музыкальные приложения, игры, видео.
- **Медиатека**: локальные треки и видео с телефона.
- **Микрофон**: реакция на живой звук вокруг.
- **Геймпад**: USB HID — моторы, адаптивные курки L2/R2, RGB-подсветка и Player LEDs DualSense, моторы и подсветка DualShock 4; USB Audio (4 канала) для DualSense.

Обработка звука идёт локально, в реальном времени. Звук, микрофон и история никуда не отправляются.

### Интерфейс — 5 вкладок

| Вкладка | Что внутри |
|---|---|
| **Захват** | Живой визуализатор уровня, Старт/Стоп, источник (Экран / Файл / Микрофон), профиль DSP (Музыка / Кино / Игра / Бас), вывод (Телефон / Геймпад / Оба), Медиатека |
| **DSP Lab** | Анализатор спектра 20 Гц – 20 кГц, сила вибрации, чувствительность, акцент на басы, шумовой порог, Attack / Release / Gamma, детектор транзиентов, конструктор паттернов (`.ahap`, HapticAI JSON) |
| **Геймпад** | Подключение DualSense / DualShock 4, моторы, адаптивные курки L2/R2, RGB-подсветка и Player LEDs, аудио-маршрут (динамик, 3,5 мм, микрофон), статус HID |
| **Бинды** | Accessibility, профили раскладок (Шутер / Гонки / Стриминг / Доступность), ремаппинг кнопок, тачпад → мышь, стики и мёртвые зоны, гироскоп (Прицел / Рывок / Мышь) |
| **Система** | Диагностика, быстрые тесты (моторы, микрофон, динамик, курки, паттерны), фоновое поведение, темы, OTA-обновления, «О приложении» |

### DSP-пайплайн

Звук проходит пять этапов (PCM 48 кГц, блоки 256–512 сэмплов, задержка ~5–10 мс):

1. **Препроцессинг** — mono downmix для телефона / stereo для геймпада, noise gate, медленный soft-knee AGC.
2. **4-полосная biquad-фильтрация** — Sub-Bass (20–65 Гц), Punch/Kick (65–150 Гц), Mid/Texture (150–800 Гц), High/Crisp (800–4000 Гц).
3. **Огибающая + детектор транзиентов** — раздельные Attack и Release, сравнение быстрой и медленной огибающих.
4. **Кривая Gamma** — `out = pow(norm, gamma)`.
5. **Вывод** — телефон (LRA через `VibrationEffect`), DualSense HID (отчёт `0x02`: левый мотор — Sub + Punch, правый — Punch + Mid + High), DualSense USB Audio (4 канала: 1–2 динамик, 3–4 вибро-катушки).

### DSP-пресеты

| Параметр | Музыка | Кино | Игра | Бас |
|---|---|---|---|---|
| Sub / Punch / Mid / High, дБ | 0 / +4 / −3 / −12 | +6 / +2 / −2 / −9 | +1 / +3 / +2 / 0 | +5 / +6 / −6 / −18 |
| Attack / Release, мс | 5 / 70 | 20 / 220 | 3 / 50 | 8 / 120 |
| Gamma | 1.8 | 1.3 | 1.6 | 1.5 |
| Transient boost | 0.7 | 0.3 | 0.8 | 0.4 |

### Технологии

- **Язык**: Java 8, без внешних библиотек
- **UI**: нативные View, программная вёрстка, темы (Лавандовая, Изумрудная, Material You, свой акцент), AMOLED
- **Аудио**: `AudioRecord`, `AudioPlaybackCaptureConfiguration`, `MediaProjection`, `AudioTrack`
- **DSP**: `BiquadFilter`, `EnvelopeFollower`, `SoftAgc`, `HapticDspProcessor` (zero-allocation)
- **Геймпад**: USB HID (bulk transfer + SET_REPORT fallback), `VibrationEffect`, `VibratorManager`
- **Службы**: foreground service, `AccessibilityService`, overlay
- **Обновления**: OTA — `updates.json` в ветке `releases`, SHA-256, `PackageInstaller`

### Требования

- Android 7.0 (API 24) и выше, целевой — Android 14 (API 34)
- Для захвата системного звука — Android 10+ и подтверждение MediaProjection
- DualSense по USB OTG (HID / аудио) или Bluetooth (базовые функции)
- Разрешения: `RECORD_AUDIO`, `FOREGROUND_SERVICE`, `POST_NOTIFICATIONS`, `SYSTEM_ALERT_WINDOW`, `INTERNET`, `REQUEST_INSTALL_PACKAGES`, Accessibility (по желанию)

### Структура проекта

```text
app/src/com/hapticai/soundtovibration/
├── MainActivity.java            # 5 вкладок, экран захвата
├── HubTabs.java                 # вкладки Геймпад, Бинды, Система
├── AudioService.java            # захват звука, foreground service
├── Analyzer.java                # спектр и уровни
├── HapticDspProcessor.java      # DSP-пайплайн
├── BiquadFilter.java / EnvelopeFollower.java / SoftAgc.java / DspPresets.java
├── DualSenseHid.java            # USB HID: DualSense, DualShock 4
├── UsbHaptics.java              # 4-канальный USB Audio
├── ControllerHub.java           # состояние контроллера
├── HapticMath.java / Vibes.java / PulseEngine.java
├── BindEngine.java / GyroController.java / HapticAccessService.java / OverlayController.java
├── Ahap.java / HapticPatternsActivity.java
├── MediaLibraryActivity.java / NowPlayingActivity.java / FrequencyAnalyzerActivity.java
├── OtaUpdater.java              # OTA-обновления
├── OnboardingActivity.java / ThemeSettings.java / StudioSettings.java / Prefs.java
└── AboutActivity.java
```

### Сборка

Нужны Android SDK (build-tools 34.0.0, platform android-34) и JDK.

```bash
export ANDROID_HOME=~/android-sdk
./build.sh          # aapt2 → ecj → d8 → zipalign → apksigner
# результат: build/sound-to-vibration.apk
```

### Обновления (OTA)

Приложение читает `updates.json` из ветки `releases` этого репозитория, сравнивает `versionCode`, скачивает APK из GitHub Releases, проверяет SHA-256 и устанавливает через `PackageInstaller`.

### Лицензия

MIT — см. [LICENSE](LICENSE).

---

## 🇬🇧 English

### What it is

**Audio Haptic Deck** (formerly Sound to Vibration) captures audio and turns it into vibration:

- **System / screen audio** (Android 10+, `AudioPlaybackCapture` + `MediaProjection`): YouTube, music apps, games, video.
- **Local media library**: music and video files on the device.
- **Microphone**: live reaction to sound around you.
- **Gamepad**: USB HID — motors, adaptive L2/R2 triggers, RGB lightbar and Player LEDs on DualSense; rumble and lightbar on DualShock 4; 4-channel USB Audio haptics on DualSense.

All audio processing is local and real-time. No audio, microphone data or history leaves the device.

### UI — 5 tabs

| Tab | Contents |
|---|---|
| **Capture** | Live level visualizer, Start/Stop, source (Screen / File / Mic), DSP profile (Music / Cinema / Game / Bass), output (Phone / Gamepad / Both), Media Library |
| **DSP Lab** | 20 Hz – 20 kHz spectrum analyzer, vibration strength, sensitivity, bass emphasis, noise gate, Attack / Release / Gamma, transient detector, pattern builder (`.ahap`, HapticAI JSON) |
| **Gamepad** | DualSense / DualShock 4 connection, motors, adaptive L2/R2 triggers, RGB lightbar and Player LEDs, audio routing (speaker, 3.5 mm, mic), HID status |
| **Binds** | Accessibility, layout profiles (Shooter / Racing / Streaming / Accessibility), button remapping, touchpad → mouse, sticks and dead zones, gyro (Aim / Flick / Mouse) |
| **System** | Diagnostics, quick tests (motors, mic, speaker, triggers, patterns), background behaviour, themes, OTA updates, About |

### DSP pipeline

1. **Pre-processing** — mono downmix for the phone / stereo for the gamepad, noise gate, slow soft-knee AGC.
2. **4-band biquad filtering** — Sub-Bass (20–65 Hz), Punch/Kick (65–150 Hz), Mid/Texture (150–800 Hz), High/Crisp (800–4000 Hz).
3. **Envelope + transient detector** — separate Attack and Release, fast vs. slow envelope comparison.
4. **Gamma curve** — `out = pow(norm, gamma)`.
5. **Output** — phone LRA via `VibrationEffect`; DualSense HID report `0x02` (left motor = Sub + Punch, right = Punch + Mid + High); DualSense USB Audio (4 channels: 1–2 speaker, 3–4 haptic coils).

### Tech stack

- **Language**: Java 8, no third-party libraries
- **UI**: native Views, programmatic layout, themes (Lavender, Emerald, Material You, custom accent), AMOLED
- **Audio**: `AudioRecord`, `AudioPlaybackCaptureConfiguration`, `MediaProjection`, `AudioTrack`
- **DSP**: `BiquadFilter`, `EnvelopeFollower`, `SoftAgc`, `HapticDspProcessor` (zero-allocation)
- **Gamepad**: USB HID (bulk transfer + SET_REPORT fallback), `VibrationEffect`, `VibratorManager`
- **Services**: foreground service, `AccessibilityService`, overlay
- **Updates**: OTA via `updates.json` in the `releases` branch, SHA-256, `PackageInstaller`

### Requirements

- Android 7.0 (API 24)+, target Android 14 (API 34)
- System audio capture requires Android 10+ and MediaProjection consent
- DualSense over USB OTG (HID / audio) or Bluetooth (basic features)
- Permissions: `RECORD_AUDIO`, `FOREGROUND_SERVICE`, `POST_NOTIFICATIONS`, `SYSTEM_ALERT_WINDOW`, `INTERNET`, `REQUEST_INSTALL_PACKAGES`, Accessibility (optional)

### Build

Requires Android SDK (build-tools 34.0.0, platform android-34) and a JDK.

```bash
export ANDROID_HOME=~/android-sdk
./build.sh          # aapt2 → ecj → d8 → zipalign → apksigner
# output: build/sound-to-vibration.apk
```

### OTA updates

The app reads `updates.json` from the `releases` branch of this repository, compares `versionCode`, downloads the APK from GitHub Releases, verifies SHA-256 and installs it via `PackageInstaller`.

### License

MIT — see [LICENSE](LICENSE).

---

*Не аффилировано с Sony Interactive Entertainment. «DualSense», «DualShock» и «PlayStation» — товарные знаки их владельцев. Приложение использует открытые USB HID-отчёты и стандартные аудиоинтерфейсы Android.*
