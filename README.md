# GameLoopBoost

Инструмент для разблокировки 120 FPS / HDR и обхода матчмейкинга эмулятора в PUBG Mobile (Metro Royale) на официальном GameLoop (32-bit).

## Что делает

- Патчит конфиги GameLoop и реестр: `FPS=120`, `HDR=1`, `GraphicsQuality=3`.
- Подменяет `build.prop` эмулятора на Samsung S24 Ultra (`SM-S928B`).
- Удаляет сигнатуры эмулятора (`libqemu*`, `libgoldfish*`, `*.dat`).
- Маскирует root (`su` → `su.bak`), чтобы ACE не видел рутованное устройство.
- Перезапускает эмулятор с флагом `-vm 100`.

## Требования

- Windows 10/11 (x64).
- Официальный GameLoop (32-bit).
- Патченный `AndroidEmulatorEx.exe` (из issue #2 репозитория `VietHungDev07/Pubg-Mobile-External-ESP`).
- `adb.exe` в `C:\Program Files\TxGameAssistant\ui\`.
- **Права администратора** (запуск от имени администратора).

## Один раз настроить GameLoop

1. Запусти GameLoop → три точки → **Настройки**.
2. В левом меню нажми **7 раз** по пункту **«Производительность»**.
3. Вкладка **«Режим разработчика»** → галочка **«Отладка по ADB»**.
4. В настройках эмулятора включи **Root** (Настройки → Другие → Root → Вкл).
5. Перезапусти эмулятор.
6. Проверь:
   ```cmd
   cd "C:\Program Files\TxGameAssistant\ui"
   adb devices
   adb shell su -c id