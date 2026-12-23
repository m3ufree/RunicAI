# RunicAI

RunicAI — Open Source-ассистент с интерфейсом в стиле Liquid Glass. Проект включает веб-версию и минимальное Android-приложение на WebView.

Текущая сборка использует локальную логику ответов; подключение внешнего AI API не настроено.

## Возможности

- чат с контекстными ответами, безопасными вычислениями и подсказками;
- выбор режима: Ley, Rex, Large, Code, Work и Ultra;
- озвучка ответов и выбор голоса;
- голосовой ввод там, где он поддерживается браузером;
- тёмная и светлая темы;
- локальный учёт дневного лимита для Free и режим Pro;
- история чатов сохраняется в localStorage на устройстве.

## Структура

- `index.html` — веб-версия приложения;
- `app/src/main/assets/runicai-glass.html` — HTML, загружаемый в Android WebView;
- `app/src/main/java/com/runicai/glass/MainActivity.java` — Android-активность;
- `app/build.gradle` — конфигурация Android-проекта.

## Веб-версия

Откройте `index.html` через локальный веб-сервер. Для загрузки React и ReactDOM с CDN нужен интернет.

## Сборка Android

Требуются JDK 17 и Android SDK с platform 35.

```bash
export ANDROID_HOME=/path/to/android-sdk
./gradlew :app:assembleDebug
```

Для сборки AAB:

```bash
./gradlew :app:bundleRelease
```

Ключы подписи и пароли не включены в репозиторий. Для production-сборки настройте собственный signing config.

## Конфиденциальность

История чатов и счётчик лимита хранятся локально в localStorage на устройстве. В репозиторий не включены ключи подписи, пароли и личные данные пользователей. Перед распространением приложения добавьте актуальную политику конфиденциальности.

## Лицензия

MIT. См. [LICENSE](LICENSE).
