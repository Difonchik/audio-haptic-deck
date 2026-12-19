# Audio Haptic Deck

[![License: MIT](https://img.shields.io/badge/License-MIT-d0bcff.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B-3ddc84.svg)](https://developer.android.com/about/versions/nougat)
[![Latest Release](https://img.shields.io/github/v/release/Difonchik/audio-haptic-deck?color=d0bcff)](https://github.com/Difonchik/audio-haptic-deck/releases)
[![Downloads](https://img.shields.io/github/downloads/Difonchik/audio-haptic-deck/total?color=d0bcff)](https://github.com/Difonchik/audio-haptic-deck/releases)

**Звук → в тактильную отдачу на телефоне и геймпаде (DualSense / DualShock 4).**

Android-приложение, которое захватывает звук (систему, медиатеку, микрофон), обрабатывает его в DSP и превращает в тактильную отдачу на вибромоторе телефона и на актуаторах/вибромоторах геймпада по USB HID.

🌐 **Страница проекта:** https://difonchik.github.io/audio-haptic-deck/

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

---

## 🔗 Ссылки

- 🌐 **Страница проекта:** https://difonchik.github.io/audio-haptic-deck/
- 📦 **Releases:** https://github.com/Difonchik/audio-haptic-deck/releases
- 🐛 **Issues:** https://github.com/Difonchik/audio-haptic-deck/issues
