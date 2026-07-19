# Помни (pomni-android-app)

Android-приложение на базе прототипа HTML. Сейчас UI работает через WebView (Capacitor); дальше можно постепенно переносить экраны в нативный Kotlin.

## Как поставить на телефон

### Вариант A — готовый APK с GitHub Actions (без Android Studio)

1. Запушьте репозиторий на GitHub.
2. Откройте вкладку **Actions** → дождитесь сборки **Build Android APK**.
3. Скачайте артефакт `app-debug.apk`.
4. На телефоне: разрешите установку из неизвестных источников → откройте APK.

### Вариант B — локально через Android Studio

1. Установите [Android Studio](https://developer.android.com/studio).
2. `npm install` → `npx cap sync android`
3. Откройте папку `android/` в Android Studio.
4. Подключите телефон с USB-отладкой и нажмите Run.

## Разработка

```bash
npm install
npx cap sync android
```

Веб-часть лежит в `www/index.html`.
