# Metro 2026 Launcher (Android Studio Project)

Готовый проект WebView-лаунчера в стиле современного Windows Phone.

## Как собрать APK
1. Распакуй архив.
2. Открой папку `Metro2026Launcher` в **Android Studio**.
3. Дождись синхронизации Gradle.
4. Нажми **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Готовый `.apk` появится в `app/build/outputs/apk/debug/app-debug.apk`.

## Как заменить интерфейс
Файл интерфейса лежит по пути:
`app/src/main/assets/index.html`

Можешь заменить его на свой скачанный `metro_2026_launcher.html` (переименовав в `index.html`).
Мост с Android уже подключён:
- `window.AndroidLauncher.getInstalledApps()` — возвращает JSON-список установленных приложений (`label`, `packageName`).
- `window.AndroidLauncher.launchApp(packageName)` — запускает выбранное приложение.
