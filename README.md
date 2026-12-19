<p align="center">
  <img src="docs/ic_logo.png" alt="Audio Haptic Deck" width="128" height="128">
</p>

<h1 align="center">Audio Haptic Deck</h1>

<p align="center">
  <b>Звук → в тактильную отдачу на телефоне и геймпаде (DualSense / DualShock 4)</b>
</p>

<p align="center">
  <a href="https://github.com/Difonchik/audio-haptic-deck/releases"><img src="https://img.shields.io/github/v/release/Difonchik/audio-haptic-deck?color=d0bcff&label=release" alt="Latest Release"></a>
  <a href="https://github.com/Difonchik/audio-haptic-deck/releases"><img src="https://img.shields.io/github/downloads/Difonchik/audio-haptic-deck/total?color=d0bcff" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Platform-Android%207.0%2B-3ddc84" alt="Platform">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-d0bcff" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="https://difonchik.github.io/audio-haptic-deck/"><b>🌐 Страница проекта</b></a> ·
  <a href="https://github.com/Difonchik/audio-haptic-deck/releases"><b>📦 Скачать APK</b></a> ·
  <a href="https://github.com/Difonchik/audio-haptic-deck/issues"><b>🐛 Issues</b></a>
</p>

---

Android-приложение, которое захватывает звук (система, медиатека, микрофон), обрабатывает его в DSP и превращает в тактильную отдачу на вибромоторе телефона и на актуаторах/вибромоторах геймпада по USB HID.

---

## ✨ Возможности

- **Захват звука** — система, медиатека, микрофон
- **DSP-пресеты** — Музыка, Кино, Игра, Бас
- **Геймпад** — моторы, актуаторы, курки L2/R2, подсветка, Player LEDs
- **Бинды** — кнопки, тачпад-мышь, стики, гироскоп
- **OTA-обновления** — из релизов GitHub с проверкой SHA-256
- **MIT License** — открытый исходный код

---

## ⚙️ Как это работает

Приложение захватывает звук и прогоняет его через DSP:

1. **Четыре полосы** — Sub-Bass, Punch, Mid, High
2. **Огибающая** с Attack/Release
3. **Детектор транзиентов**
4. **Gamma-кривая**

Готовая огибающая идёт на вибромотор телефона, а по USB HID — на моторы, актуаторы, курки и подсветку DualSense или DualShock 4.

---

## 📥 Установка

1. Скачайте APK из раздела [**Releases**](https://github.com/Difonchik/audio-haptic-deck/releases).
2. Выдайте необходимые разрешения: **запись аудио**, **уведомления**.
3. Подключите геймпад по USB OTG (для DualSense / DualShock 4).

---

## 📱 Требования

- **Android 7.0 (API 24)+**
- Для захвата **системного звука** — **Android 10+**
- **USB OTG** для DualSense / DualShock 4

---

## 🔒 Приватность

Приложение **не отправляет аудиоданные на серверы**. Весь DSP-анализ и формирование тактильной отдачи выполняются локально на устройстве. Сетевой доступ используется только для проверки обновлений из релизов GitHub.

---

## 🛠 Разработка

Проект распространяется под лицензией **MIT**. Если хотите внести вклад:

1. Сделайте **fork**
2. Создайте ветку (`git checkout -b feature/my-feature`)
3. Закоммитьте изменения (`git commit -m 'Add some feature'`)
4. Отправьте в свой fork (`git push origin feature/my-feature`)
5. Откройте **Pull Request**

Нашли баг или есть идея — откройте [**Issue**](https://github.com/Difonchik/audio-haptic-deck/issues).

---

## 📄 Лицензия

[MIT](LICENSE) © [Difonchik](https://github.com/Difonchik)
