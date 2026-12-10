# Сборка и обновления

## Сборка (GitHub Actions)

APK подписывается личным ключом: он хранится в GitHub Secrets и в репозиторий не попадает. Ключ нужен, чтобы новые версии ставились поверх старых и чтобы никто чужой не смог выпустить «обновление».

Один раз создайте ключ (JDK 17+; Windows, PowerShell):

```
keytool -genkeypair -keystore release.keystore -alias noxis -keyalg RSA -keysize 2048 -validity 10000
[Convert]::ToBase64String([IO.File]::ReadAllBytes("release.keystore")) | Set-Clipboard
```

Файл `release.keystore` сохраните в надёжном месте: потеряете его — обновить уже установленные копии будет нельзя.

Секреты репозитория (Settings → Secrets and variables → Actions → New repository secret):

| Secret | Значение |
| --- | --- |
| `KEYSTORE_BASE64` | base64 ключа из буфера обмена |
| `KEYSTORE_PASSWORD` | пароль хранилища |
| `KEY_ALIAS` | `noxis` |
| `KEY_PASSWORD` | пароль ключа |

 Любой push в `main`/`master` собирает APK (Actions → Build APK → Artifacts). Если Secrets не заданы — подпись временная: поставить можно, обновить поверх нельзя.

Релиз создаётся автоматически при push, если задан постоянный ключ. Название — «<версия> (сборка <номер>)», тег `v<номер запуска>`, внутри `app-release.apk` и `app-release.apk.sha256`. Правки только `*.md`, LICENSE и dependabot.yml релиз не создают.

Локальная сборка: `./gradlew assembleRelease` (Windows — `gradlew.bat assembleRelease`) — без переменных окружения подпись отладочная. Тесты: `./gradlew testDebugUnitTest` — запускаются перед каждой сборкой в CI.

## Автообновление

В `app/src/main/res/values/strings.xml` → `github_repo` задан репозиторий («владелец/имя», публичный). Пусто — обновления отключены.

После публикации релиза приложение при запуске и при открытии списка каналов (не чаще раза в 6 часов) или по кнопке проверки сравнивает свой `versionCode` с номером последнего релиза. Если релиз новее, в левой полосе появляется значок **⇧ Обновление**; OK предлагает скачать и установить.

Перед установкой APK сверяется с SHA-256 релиза (поле `digest` ассета GitHub или файл `app-release.apk.sha256`). Не совпало — файл удаляется и не устанавливается.

Автообновление включено только в сборках с постоянным ключом. В локальных/CI-сборках без Secrets Android не установил бы новую версию поверх — поэтому обновления не предлагаются.

Настройки → Обновление показывают состояние: «установлена последняя сборка», «доступна сборка N», «ошибка проверки» или причину отключения.

## Структура кода

- Данные: `Iptv.kt` (сеть, M3U/XMLTV, ссылки архива), `Repository.kt` (серверы, плейлист и программа с кэшем), `EpgCache.kt`, `PrefSet.kt`, `Integrity.kt`, `Updater.kt`.
- Экраны: `MainActivity.kt` (интерфейс, пульт, плеер), `Rows.kt`, `UpdateFlow.kt`, `Session.kt`, `Logos.kt`.

## Совместимость

`minSdk 21` (Android 5). Media3 оставлен на 1.8.x: с 1.9 библиотека требует Android 6+. Если приставки с Android 5 не нужны — поднимите `minSdk` до 23 и версию Media3.

## Лицензии

- MIT (проект).
- `org.jellyfin.media3:media3-ffmpeg-decoder` — GPL-3.0; внутри Media3 под Apache 2.0 и FFmpeg под LGPL. Включается только для AC3/EAC3; нативный код собран под Android 6+, поэтому на Android 5 этот звук может не заработать.
- Анимации «жидкое стекло» — из CleanYourTV (MIT), текст в `app/src/main/assets/licenses.txt`.
