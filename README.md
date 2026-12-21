# Hawk's Ascent

Автономное мобильное приложение на HTML/CSS/Vanilla JS, упаковываемое в Android через Capacitor.

## Сборка APK через GitHub Actions

1. Создайте новый GitHub-репозиторий.
2. Загрузите содержимое этого архива в корень репозитория (включая скрытую папку `.github`).
3. Откройте вкладку **Actions**. Workflow `Build Android APK` запустится после push автоматически.
4. После успешной сборки откройте запуск workflow и скачайте `hawks-ascent-debug-apk` в разделе **Artifacts**.
5. Распакуйте artifact ZIP — внутри будет `app-debug.apk`.

## Локальная сборка (необязательно)

Требуются Node.js 20, Java 17, Android SDK и Android build tools:

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

## Примечания

- Прогресс, задачи, привычки, заметки и баллы сохраняются локально в `localStorage` на устройстве.
- Google Fonts загружаются из сети; приложение и логика работают без них с системными запасными шрифтами.
- Выбранный MP3 воспроизводится в рамках текущего запуска приложения; браузерное хранилище не сохраняет сам аудиофайл.
- APK, собранный workflow, является debug-сборкой, а не подписанным релизом для Google Play.
