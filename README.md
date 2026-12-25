# zMIX 0.3.0

[Скачать для Mac · Download DMG](https://github.com/popalvpizdarez/zMIX/releases/download/v0.3.0/zMIX-0.3.0-macOS-arm64.dmg)  |  [Руководство · Guide](zMIX-Guide.pdf)

**macOS может заблокировать первый запуск · macOS may block first launch**  
[Установка и предупреждения Apple · Installation and Apple alerts (PDF)](zMIX-Install.pdf)

![zMIX · Демо / Demo](screen.png)

## Микшер для двух приложений

### Установка на Mac

> Приложение zMIX бесплатно и не требует ключа. Эта сборка не подписана сертификатом Developer ID и не прошла нотариальную проверку Apple. При первом запуске macOS может сообщить, что не удалось проверить разработчика или проверить приложение на наличие вредоносного ПО.

1. Скачайте zMIX-0.3.0-macOS-arm64.dmg из раздела Assets этого релиза на GitHub. Закройте предыдущую версию приложения.

2. Если файл в «Загрузках», выполните команду в «Терминале». Сравните все 64 символа результата со значением SHA-256 ниже. Если они различаются, удалите файл. Совпадение подтверждает целостность файла, но не гарантирует его безопасность.

   ~~~sh
   shasum -a 256 ~/Downloads/zMIX-0.3.0-macOS-arm64.dmg
   ~~~
   SHA-256  
   `9555b1e4563b95d89f3f2668c1d7c0c5e91d77dc5f6c574d3b0488001a37854e`

3. Откройте DMG, перетащите zMIX в «Программы» и извлеките образ. Откройте zMIX из «Программ». Если приложение запустилось, установка завершена.

### Если macOS заблокировала запуск

1. Если macOS не смогла проверить разработчика или приложение, закройте предупреждение. Продолжайте только при доверии к источнику. Откройте меню Apple → «Системные настройки» → «Конфиденциальность и безопасность».

2. Прокрутите до раздела «Безопасность». Рядом с zMIX нажмите «Открыть», затем «Всё равно открыть». В некоторых версиях кнопка называется «Подтвердить вход». Подтвердите запуск и при запросе введите пароль своего Mac.

3. Кнопка доступна около часа после попытки запуска. Если её нет, снова откройте приложение и вернитесь в настройки. На рабочем Mac обратитесь к администратору. Исключение действует только для этого приложения. Отключать Gatekeeper не нужно.

> **Если macOS сообщает, что приложение повреждено, навредит компьютеру или содержит вредоносное ПО, не открывайте его и не добавляйте исключение.**

[Инструкция Apple](https://support.apple.com/ru-ru/guide/mac-help/mh40616/mac)

**Первый запуск**  
Выберите разные источники в каналах A и B. Запустите воспроизведение и перемещайте кроссфейдер между ними. Перед эфиром проверьте оба источника на небольшой громкости.

**Возможности**  
Задайте длительность автоматического перехода или сведите источники вручную. Можно закрепить окно поверх других приложений. Управление воспроизведением зависит от плеера и браузера.

**Требования и разрешения**  
Apple silicon · macOS 26.0+  /  Разрешите захват системного аудио и автоматизацию выбранных приложений по запросу macOS. Для проверки подойдут «Музыка» и браузер с воспроизводимым звуком. Интерфейс микшера на русском.

**Статистика и поддержка**  
С вашего согласия приложение отправит на kostudio.art название и случайный номер первого запуска. Счётчик хранит название и хеш номера. Отказ не влияет на функции. Крестик закрывает Donate до перезапуска. Откройте или скопируйте адрес, чтобы отключить напоминание. Donate останется в меню.

## Two-app audio mixer

### Install on Mac

> zMIX is free and requires no activation key. This build has no Apple Developer ID signature or Apple notarization. On first launch, macOS may say it cannot verify the developer or check the app for malicious software.

1. Download zMIX-0.3.0-macOS-arm64.dmg from Assets in this GitHub release. Quit the previous version of the app.

2. If the file is in Downloads, run this command in Terminal. Compare all 64 characters of the result with the SHA-256 value below. Delete the file if they differ. A match confirms file integrity but does not guarantee safety.

   ~~~sh
   shasum -a 256 ~/Downloads/zMIX-0.3.0-macOS-arm64.dmg
   ~~~
   SHA-256  
   `9555b1e4563b95d89f3f2668c1d7c0c5e91d77dc5f6c574d3b0488001a37854e`

3. Open the DMG, drag zMIX into Applications and eject the disk image. Open zMIX from Applications. If it starts, installation is complete.

### If macOS blocks the app

1. If macOS cannot verify the developer or check the app, dismiss the alert. Continue only if you trust the source. Open the Apple menu → System Settings → Privacy & Security.

2. Scroll down to Security. Find zMIX, click Open Anyway and confirm by clicking Open. Enter your Mac login password if prompted.

3. The button is available for about an hour after the launch attempt. If missing, try opening the app again and return to Settings. On a managed Mac, contact your administrator. The exception applies only to this app. Leave Gatekeeper enabled.

> **If macOS says the app is damaged, will harm your computer or contains malware, do not open it or add an exception.**

[Apple Support](https://support.apple.com/en-us/guide/mac-help/mh40616/mac)

**Getting started**  
Select different sources for channels A and B. Start playback and move the crossfader between them. Check both sources at low volume before a live show.

**Features**  
Set the automatic transition duration or mix manually. Pin the mixer above other windows. Playback control depends on the player and browser.

**Requirements and permissions**  
Apple silicon · macOS 26.0+  /  Allow system audio capture and Automation for selected apps when prompted. Try Music and a browser playing audio. The mixer interface is in Russian.

**Statistics and support**  
With consent, the app sends its name and a random first-launch ID to kostudio.art. The counter stores the name and a hash of the ID. Declining has no effect on features. Close Donate until next launch or open or copy a wallet address to stop reminders. Donate stays in the app menu.

[Apple · Безопасность macOS / macOS security](https://support.apple.com/en-us/102445)

© 2026 Kirill Kost aka 40a · KoSTudio.art
