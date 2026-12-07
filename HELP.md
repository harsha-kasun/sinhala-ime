# Sinhala IME — Setup & User Guide

## 1. Installation (Windows x64)

1. Download the latest installer:
   - [Sinhala-IME-Setup.exe](https://github.com/harsha-kasun/sinhala-ime/releases/latest/download/Sinhala-IME-Setup.exe)
2. Double-click `Sinhala-IME-Setup.exe` to run the setup wizard.
3. **If Windows SmartScreen appears:**
   - Because this is an unsigned indie release, Windows Defender SmartScreen may show *"Windows protected your PC"*.
   - Click **More info**, then click **Run anyway** to proceed with installation.
4. Once installed, Sinhala IME starts in the system tray in **English (Pass-through)** mode.

---

## 2. Switching Between English & Sinhala

- **Global Shortcut:** Press `Ctrl + Space` (default) or `Alt + Shift` (configurable in Settings).
- **System Tray:** Left-click the tray icon to toggle between **English Mode** and **Sinhala Active**, or right-click the tray icon for quick layout switching, Visual Keymap, Settings, and Quit.
- **Floating Status HUD:** A non-activating pill briefly displays `Sinhala Activated` or `English Activated` when you switch modes.

---

## 3. Input Layouts

### Standard — Wijesekara (SLS 1134)
- Supports **Normal**, **Shift**, and **AltGr** layers.
- Open **Visual Keymap** from the tray menu or app window to inspect keys and click any mapped key to copy its Sinhala character.
- **Silent Kombuwa Prefix (Optional):** Enable in Settings if you prefer buffering `ෙ` / `ෛ` silently until you type the following consonant instead of immediate visual `ෙ` placement.

### Phonetic (Singlish)
- Type Sinhala phonetically using Latin letters.
- **Phonetic Word Suggestions (Optional):** Enable in Settings to show a caret-anchored candidate popup (`1`–`5`, `Space`, or `▲`/`▼`), or leave it off for instant real-time transliteration.

---

## 4. Per-Window Memory, Excluded Apps & Compatibility

- **Remember Language per Window:** Automatically saves and restores your SI/EN state as you switch between different application windows.
- **Excluded Apps:** Add any `.exe` (from the running apps dropdown or manually) to force English pass-through and bypass the keyboard hook while that app is focused.
- **Backspace Injection Delay (`0–15 ms`):** Keep at `0 ms` (Atomic Default) for most apps. If you notice dropped characters in Electron or Adobe apps, increase to `5–15 ms` in Settings.

---

## 5. Troubleshooting & Support

- **App not typing Sinhala:** Check that the tray icon shows Sinhala Active, **Enable IME Hook** is turned on in Settings, and the current app is not listed under **Excluded Apps**.
- **Launch at Windows Startup:** Toggle **Launch at Windows Startup** in Settings to register Sinhala IME in your user startup items.
- **Support & Updates:** Visit [https://inovix.dev](https://inovix.dev) or [https://studio.eye2eye.cc/sinhala-ime](https://studio.eye2eye.cc/sinhala-ime).
