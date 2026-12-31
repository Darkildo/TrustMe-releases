# История версий

Те же заметки, что и в [Releases](https://github.com/Darkildo/TrustMe-releases/releases), собранные в один файл. Новые версии сверху. Каждая запись: сначала по-русски, затем по-английски.


## 14.1.3 (2027-01-01)

**Android · Windows · Linux**

**Что изменилось в 14.1.3**

- Если восстановление из резервной копии прервётся, прежние данные и файлы останутся на месте.
- Режим «Заменить» убран: отправленные сообщения и группы в копию не входят, и он стирал их с устройства. Теперь об этом сказано на экранах резервной копии.
- После восстановления заблокированные контакты остаются заблокированными, а сообщения групп не попадают в личные чаты. В старых копиях группа, где писал один человек, всё ещё может открыться как личный чат с ним.
- Если сеть пропала сразу после отправки, сообщение ждёт в очереди и не уходит дважды.
- Можно изменить и удалить любое своё сообщение, а не только одно из последних 200.
- Если ответ на сообщение не отправился, его текст возвращается в поле ввода.
- Заблокированный контакт больше не остаётся в списке тех, кто делится геопозицией.
- Когда вы отклоняете групповой звонок при закрытом приложении, об этом узнают все участники, а не только звонивший.

---

**What's changed in 14.1.3**

- If restoring a backup is interrupted, your existing data and files stay in place.
- The "Replace" mode is gone. Backups don't include sent messages or groups, so it erased them from the device. The backup screens now say so.
- After a restore, blocked contacts stay blocked and group messages no longer end up in private chats. In older backups, a group where only one person wrote may still open as a private chat with them.
- If the network drops right after you send a message, it waits in the queue and isn't sent twice.
- You can edit and delete any message you sent, not just one of the latest 200.
- If a reply fails to send, its text returns to the input field.
- Blocked contacts no longer stay in the list of people sharing their location.
- When you decline a group call while the app is closed, every participant is notified, not just the caller.

---

Build: `14.1.3+351` · Source: `d53d9fc9acc5eca65985b7497f44f2d6b7c1f1ac`

Каждый файл SHA256SUMS подписан ключом Ed25519. Получите открытый ключ по доверенному каналу и проверьте подпись перед установкой.

Each SHA256SUMS file has a detached Ed25519 signature. Obtain the public key through a trusted channel and verify the signature before installation.


## 14.1.2 (2026-12-21)

**Android · Windows · Linux**

**Что изменилось в 14.1.2**

- Перед заменой данных при восстановлении из резервной копии приложение запрашивает подтверждение.
- Исправлена доставка сообщений на другие устройства того же аккаунта.
- В групповых звонках усилена проверка состава участников.
- Одноразовое медиа отмечается просмотренным перед показом. Если сохранить отметку не удалось, приложение не открывает файл.
- Windows: обновлён встроенный видеоплеер, архив стал больше.
- К спискам контрольных сумм для Android, Windows и Linux добавлены цифровые подписи.

---

**What's changed in 14.1.2**

- The app asks for confirmation before replacing your data when restoring a backup.
- Fixed message delivery to other devices on the same account.
- Group calls now check participant membership more strictly.
- The app records a view before displaying view-once media. If it cannot save that record, the file stays closed.
- Windows: the built-in media player was updated, so the archive is larger.
- The checksum lists for Android, Windows and Linux now include digital signatures.

---

Build: `14.1.2+350` · Source: `ffdde45b36cf47c8c05fbd9a7f4688a64d4bad41` (Android, Linux) · `47ce06edd1d7a3e5941b0b00cd1a7fb447ee3ecb` (Windows)

Каждый файл SHA256SUMS подписан ключом Ed25519. Получите открытый ключ по доверенному каналу и проверьте подпись перед установкой.

Each SHA256SUMS file has a detached Ed25519 signature. Obtain the public key through a trusted channel and verify the signature before installation.


## 14.1.1 (2026-12-07)

Исправление: в 14.1.0 на телефонах не создавался новый аккаунт.

**Что изменилось в 14.1.1**
- Новый аккаунт снова создаётся на Android и iOS. В 14.1.0 после генерации ключа экран долго показывал «Создание хранилища…», а затем сообщал, что генерацию завершить не удалось. Причина была в приложении, а не в сети или в устройстве.
- Так же исправлены перенос аккаунта на новое устройство, смена PIN-кода и создание кода восстановления на аккаунтах, привязанных к устройству.
- Если вы обновились с 14.0 на 14.1.0 и вошли, ключ аккаунта мог остаться в прежнем формате, без привязки к устройству. В 14.1.1 привязка выполнится сама при следующем входе по PIN-коду.
- Если сохранить ключ аккаунта всё же не удалось, приложение сразу показывает понятную ошибку с кнопкой «Попробовать снова», а не ждёт полминуты.

---

A fix: in 14.1.0 a new account could not be created on phones.

**What's changed in 14.1.1**
- Creating a new account works again on Android and iOS. In 14.1.0, after the key was generated the screen showed "Creating storage…" for a long time and then said generation could not be completed. The cause was in the app, not in the network or the device.
- Account transfer to a new device, changing the PIN and creating a recovery code on device-bound accounts are fixed as well.
- If you updated from 14.0 to 14.1.0 and signed in, your account key may have stayed in the old format, not bound to the device. In 14.1.1 the binding happens automatically the next time you sign in with your PIN.
- If the account key still cannot be stored, the app shows a clear error with a "Try again" button right away instead of waiting half a minute.


## 14.1.0 (2026-12-07)

Обновление защиты: ключ аккаунта теперь привязан к устройству, аватары и данные фоновых уведомлений больше не лежат на диске открытыми, а видеостикеры разбираются в изолированной песочнице.

**Важно перед обновлением**
- После обновления вернуться на 14.0 нельзя: ключ аккаунта переводится в новый формат, и прежняя версия его не откроет.
- Обновление проходит само при первом входе по PIN-коду, заново создавать аккаунт не нужно. С собеседниками на 14.0 связь сохраняется.

**Что изменилось в 14.1.0**
- Ключ аккаунта привязан к устройству. Для входа теперь нужны и PIN-код, и ключ, который хранится в защищённом модуле устройства (StrongBox или TEE на Android, Secure Enclave на iOS, TPM на Windows). Копия папки с данными приложения без самого устройства не поддаётся подбору PIN-кода. На Linux и на компьютерах с Windows без TPM ключ хранится программно в системном хранилище, об этом сказано в настройках.
- Код восстановления (по желанию): «Безопасность → Защита ключа». Код показывается один раз, его нужно записать. Он позволяет снова войти в аккаунт, если ключ устройства потерян, например после сброса системного хранилища ключей. Пока код не создан, в настройках висит напоминание.
- Если ключ устройства недоступен, приложение говорит об этом прямо и предлагает вход по коду восстановления, а не сообщает о неверном PIN-коде. Неверные попытки ввода PIN-кода в этом случае не накапливаются.
- В «Безопасность → Защита ключа» видно, как защищён ключ: аппаратно или программно.
- Аватары контактов, групп и ваш собственный хранятся только в зашифрованном виде. Прежние открытые копии удаляются при первом запуске.
- Данные фоновых уведомлений шифруются отдельным ключом, который регулярно меняется. Перенастройка проходит сама.
- Видеостикеры разбираются в изолированной песочнице, поэтому повреждённый или специально подготовленный стикер не может навредить приложению. Видеостикер в группе от человека, которого нет в ваших контактах, показывается после нажатия.
- Список чатов и счётчики непрочитанных открываются заметно быстрее на больших историях.
- При удалении аккаунта ключ устройства стирается первым.

---

A security update: your account key is now bound to the device, avatars and background notification data are no longer stored unencrypted on disk, and video stickers are decoded in an isolated sandbox.

**Important before updating**
- After updating you cannot go back to 14.0: the account key is converted to a new format that the earlier version cannot open.
- The upgrade happens automatically the first time you sign in with your PIN; you do not need to create the account again. Contacts on 14.0 can still reach you.

**What's changed in 14.1.0**
- The account key is bound to the device. Signing in now needs both your PIN and a key kept in the device's secure hardware (StrongBox or TEE on Android, Secure Enclave on iOS, TPM on Windows). A copy of the app's data folder cannot be used to guess the PIN without the device itself. On Linux and on Windows computers without a TPM, the key is stored in software in the system keystore, and settings say so.
- Recovery code (optional): "Security → Key protection". The code is shown once, so write it down. It lets you sign in again if the device key is lost, for example after the system keystore is reset. Until you create one, settings show a reminder.
- If the device key is unavailable, the app says so plainly and offers to sign in with the recovery code instead of reporting a wrong PIN. Wrong PIN attempts are not counted in this case.
- "Security → Key protection" shows how the key is protected: in hardware or in software.
- Avatars of contacts, groups and your own are stored only in encrypted form. Old unencrypted copies are removed on first launch.
- Background notification data is encrypted with a separate key that is rotated regularly. This is set up automatically.
- Video stickers are decoded in an isolated sandbox, so a damaged or crafted sticker cannot harm the app. A video sticker in a group from someone who is not in your contacts is shown after you tap it.
- The chat list and unread counters open noticeably faster with long histories.
- When you delete your account, the device key is erased first.


## 14.0.0 (2026-12-06)

Большое обновление: новый протокол связи и новое защищённое хранилище. Сообщения, группы и звонки стали надёжнее защищены от подделки, а удаление теперь стирает данные сразу.

**Важно перед обновлением**
- Аккаунт на устройстве создаётся заново. Старые переписки, контакты и резервные копии из прежних версий не переносятся: у новой версии другой протокол и другой формат защищённого хранилища, прочитать старые данные она не может. При первом запуске приложение предложит «Начать заново» и удалит с устройства все локальные данные прежней версии, включая резервные копии в приложении. Если они вам нужны, не обновляйтесь.
- Обновиться должны все собеседники. Со старыми версиями связи не будет: их сообщения не дойдут. Приложение один раз предупредит, что сообщение пришло от старой версии, а при сканировании QR-кода, созданного старой версией, покажет сообщение с просьбой к собеседнику обновить приложение.

**Что изменилось в 14.0.0**
- Новый постоянный идентификатор пользователя. Контакт опознаётся не только по ключу, но и по идентификатору, который не меняется. Если идентификатор контакта не совпал с тем, что известно приложению, в чате и в профиле контакта появляется предупреждение о возможной подмене ключа с предложением встретиться и заново отсканировать QR-код.
- Группы защищены сильнее. Состав и роли группы подписаны, сообщения и медиа в группе подписывает их автор. Подделать участника, роль или чужое сообщение стало заметно сложнее.
- Защита от поддельных приглашений и знакомств: приглашения и рукопожатия скрыты от сервера, QR-код обязательно подписан, ответ на приглашение тоже подписан, а знакомство участников возможно только в общей группе.
- Удаление стирает сразу. Удалённое сообщение, чат или группа исчезают вместе с медиа и ключами, а не живут в хранилище до очистки. Копии файлов в кэше приложения удаляются вместе с ними, а оставшиеся без сообщения файлы убирает автоматическая уборка кэша.
- Новые резервные копии. Копии теперь делаются в новом формате, а при восстановлении приложение точнее сообщает о неверном пароле или повреждённом файле. Копии из версий до 14.0 восстановить нельзя: создайте новую.
- Защищённые чаты: в настройках можно выбрать, показывать ли у собеседника в уведомлении текст ваших сообщений (если выключить, он увидит только «Новое сообщение»). Выключение защиты можно применить только к новым чатам или и к уже работающим.
- Данные приложения (ключи, база сообщений, медиа, журнал) не попадают в облачные и системные резервные копии iOS и Android и не переносятся при смене телефона средствами системы. Перенос аккаунта выполняется внутри приложения.
- Если перенос аккаунта на другое устройство оборвался, приложение объясняет, что произошло, и предлагает начать заново.
- У неотправленного сообщения в подробностях указана причина: например, оно слишком долго ждало отправки, либо у контакта нет подтверждённого идентификатора.
- Журнал приложения хранится в зашифрованном виде и не дольше 7 дней.
- Автозагрузка медиа ограничена 500 МБ в сутки: после лимита файлы подгружаются только по нажатию, до следующих суток.
- Для работы нужен сервер (нода) с поддержкой нового протокола: приложение сообщит, если сервер устарел.

---

A major update: a new communication protocol and a new protected storage. Messages, groups and calls are better protected against forgery, and deleting now erases data immediately.

**Important before updating**
- Your account on the device is created from scratch. Old chats, contacts and backups from earlier versions are not carried over: the new version uses a different protocol and a different protected storage format, and it cannot read the old data. On first launch the app offers "Start over" and deletes all local data of the earlier version from the device, including backups stored in the app. If you still need that data, do not update.
- All of your contacts must update. There is no connection with old versions: their messages will not arrive. The app warns you once that a message came from an old version, and when you scan a QR code created by an old version it shows a message asking your contact to update the app.

**What's changed in 14.0.0**
- A new permanent user identifier. A contact is recognized not only by a key but also by an identifier that never changes. If a contact's identifier does not match what the app knows, a warning about a possible key substitution appears in the chat and in the contact's profile, suggesting you meet and scan the QR code again.
- Groups are better protected. Group membership and roles are signed, and group messages and media are signed by their author. Forging a participant, a role or someone else's message is now much harder to get away with.
- Protection against forged invitations and introductions: invitations and handshakes are now hidden from the server, the QR code must be signed, the reply to an invitation is signed too, and participants can be introduced only within a shared group.
- Deleting erases immediately. A deleted message, chat or group disappears together with its media and keys instead of lingering in storage until a cleanup. Cached file copies are removed with it, and files left without a message are removed by the automatic cache cleanup.
- New backups. Backups now use a new format, and when restoring the app reports a wrong password or a damaged file more precisely. Backups made by versions before 14.0 cannot be restored: create a new one.
- Protected chats: in settings you can choose whether your contact sees the text of your messages in their notification (if turned off, they see only "New message"). Turning protection off can apply to new chats only, or to existing ones too.
- App data (keys, message database, media, log) is excluded from iOS and Android cloud and system backups and is not carried over by the system when you switch phones. Account transfer is done inside the app.
- If an account transfer to another device was interrupted, the app explains what happened and offers to start over.
- A message that was not sent now shows the reason in its details: for example, it waited too long to be sent, or the contact has no confirmed identifier.
- The app log is stored encrypted and for no more than 7 days.
- Media auto-download is limited to 500 MB per day: after the limit, files download only when you tap them, until the next day.
- A server (node) that supports the new protocol is required: the app will tell you if the server is out of date.


## 13.5.4 (2026-12-02)

Обновление безопасности: ядро приложения строже проверяет данные от собеседника, доставка устойчивее к сбоям, а в библиотеках шифрования соединения и базы сообщений исправлены уязвимости.

**Что изменилось в 13.5.4**
- Точка на карте и превью ссылки снова доходят до собеседника: раньше получатель видел только текст сообщения.
- Отметки «прочитано» и «просмотрено» от собеседника действуют только на ваши отправленные сообщения. Собеседник больше не может пометить прочитанным сообщение, которое пришло вам, сбить таймер исчезающих сообщений или «сжечь» одноразовое медиа.
- Неверные часы на устройстве собеседника больше не сбивают состав группы, роли и таймер исчезающих сообщений.
- Заблокированный контакт не получает ваш профиль и аватар, не может добавить вас в группу и не дозвонится.
- Удаление сообщения стирает связанные данные только в его чате и не задевает другие чаты.
- Сообщение, которое приложение не смогло обработать с первого раза, приходит повторно, а не теряется. Остановка соединения, пока приложение ещё подключается к серверу, срабатывает сразу.
- Видео-стикер с испорченным кадром больше не может занять много памяти.
- Исправлены уязвимости в библиотеках шифрования соединения и базы сообщений. Ваши данные остаются на месте: база открывается тем же ключом, ничего переносить не нужно.
- Приложение собрано на Flutter 3.50.1 и Dart 3.14.0 (было 3.47.8), последняя стабильная версия.

---

Security update: the app core checks data from your contact more strictly, delivery copes better with failures, and vulnerabilities in the connection and message database encryption libraries are fixed.

**What's changed in 13.5.4**
- Locations and link previews reach your contact again: previously the recipient saw only the message text.
- "Read" and "viewed" receipts from a contact now apply only to messages you sent. A contact can no longer mark a message sent to you as read, throw off the disappearing-messages timer or "burn" view-once media.
- A wrong clock on your contact's device no longer throws off group membership, roles or the disappearing-messages timer.
- A blocked contact doesn't get your profile or avatar, can't add you to a group and can't call you.
- Deleting a message erases its related data only in its own chat and leaves other chats untouched.
- A message the app couldn't process the first time arrives again instead of being lost. Stopping the connection while the app is still connecting to the server now takes effect right away.
- A video sticker with a corrupted frame can no longer take up a lot of memory.
- Vulnerabilities in the connection and message database encryption libraries are fixed. Your data stays in place: the database opens with the same key, nothing needs to be migrated.
- The app is built with Flutter 3.50.1 and Dart 3.14.0 (previously 3.47.8), the latest stable release.



## 13.5.3 (2026-11-29)

Обновление безопасности: блокировка, скрытые чаты, звонки и удаление аккаунта стали надёжнее.

**Что изменилось в 13.5.3**
- Скрытые чаты открываются только через раздел «Безопасность». Поиск больше не подсказывает, верный ли введённый код, а скрытый чат нельзя открыть в обход раздела — из контактов, с карты или из итога звонка.
- На экране входящего звонка при заблокированном приложении не показывается имя собеседника из скрытого чата.
- Пока приложение заблокировано, запросы разрешений и уведомления о правах ждут разблокировки и не появляются поверх экрана PIN.
- Биометрия привязана к текущему набору лиц и отпечатков: если на устройстве добавили новое лицо или палец, вход по биометрии отключается и нужно ввести PIN.
- Android: после устаревшего уведомления о звонке приложение больше не остаётся поверх экрана блокировки.
- Заблокированные контакты и контакты без права «Звонки» больше не могут вам дозвониться. Посторонний не может подключиться к групповому звонку, подставив другую группу.
- Если вы и собеседник позвонили друг другу одновременно, камера не включится, когда вы звонили голосом.
- Смена PIN больше не перешифровывает базу сообщений: раньше, если приложение закрывалось в этот момент, переписку можно было потерять.
- Удаление аккаунта спрашивает PIN и действительно стирает с устройства ключи, базу и данные приложения; локальное стирание (тревожный код, лимит попыток) удаляет полный список данных.
- После удаления аккаунта и новой регистрации без перезапуска сообщения больше не уходят контактам прежнего аккаунта.
- Копии выбранных фото и файлов удаляются из кеша после отправки.
- Точка на карте в чате показывает заглушку и загружает карту только по нажатию: поставщик карт не узнаёт ваш IP и район без вашего действия.

---

Security update: app lock, hidden chats, calls and account deletion are more robust.

**What's changed in 13.5.3**
- Hidden chats open only from the Security section. Search no longer reveals whether a typed code is correct, and a hidden chat can no longer be opened by going around the section — from contacts, the map or a call summary.
- The incoming call screen of a locked app no longer shows the name of a hidden-chat contact.
- While the app is locked, permission requests and rights notifications wait for unlock instead of appearing over the PIN screen.
- Biometrics are bound to the current set of faces and fingerprints: if a new face or finger is added on the device, biometric login is turned off and the PIN is required.
- Android: after a stale call notification the app no longer stays on top of the lock screen.
- Blocked contacts and contacts without the "Calls" permission can no longer call you. An outsider can no longer join a group call by naming a different group.
- If you and your contact call each other at the same moment, the camera won't turn on when you placed a voice call.
- Changing the PIN no longer re-encrypts the message database: previously, if the app was closed at that moment, conversations could be lost.
- Account deletion asks for the PIN and really erases keys, the database and app data from the device; local wipe (panic code, attempt limit) removes the full list of data.
- After deleting an account and registering again without restarting, messages no longer go to contacts of the previous account.
- Copies of picked photos and files are removed from the cache after sending.
- A location in a chat shows a placeholder and loads the map only when tapped: the map provider no longer learns your IP and area without your action.



## 13.5.2 (2026-10-27)

Видео-стикеры в панели появляются быстрее и больше не теряют прозрачность.

**Что изменилось в 13.5.2**
- Видео-стикеры в панели и в редакторе набора появляются заметно быстрее: для миниатюры приложение готовит только первый кадр, а не весь стикер целиком.
- Видео-стикер больше не может стать полностью прозрачным посреди анимации, если в файле не хватает данных о прозрачности для отдельного кадра.
- Обновлены библиотека шифрования базы сообщений и другие компоненты ядра. Ваши данные остаются на месте: база открывается тем же ключом, ничего переносить не нужно.
- Обновлены криптографические библиотеки приложения. Ключи, контакты и переписка остаются прежними, совместимость с собеседниками на старых версиях сохраняется.

---

Video stickers in the panel appear faster and no longer lose their transparency.

**What's changed in 13.5.2**
- Video stickers in the panel and in the pack editor appear noticeably faster: for a thumbnail the app now prepares only the first frame instead of the whole sticker.
- A video sticker can no longer turn fully transparent in the middle of its animation when the file lacks transparency data for a single frame.
- The message database encryption library and other core components are updated. Your data stays where it is: the database opens with the same key, nothing needs to be migrated.
- The app's cryptographic libraries are updated. Your keys, contacts and conversations stay the same, and you can keep chatting with people on older versions.



## 13.5.1 (2026-10-27)

Анимированные стикеры больше не замирают и не пропадают, а новая плавная анимация переходов между экранами теперь в цветах вашей темы.

**Что изменилось в 13.5.1**
- В 13.5.0 при переходе между экранами в тёмной теме экран на мгновение становился белым. Теперь новая анимация перехода идёт на фоне текущей темы, без вспышки.
- Анимированные стикеры больше не застывают на первом кадре после просмотра набора или превью и когда в чате их много. Как только освобождается место, они снова оживают.
- Видео-стикеры не мигают пустым квадратом, когда останавливаются или снова запускаются. Если стикер не удалось открыть, вместо пустого места виден значок.
- Видео-стикеры в панели появляются быстрее: сначала готовятся те, что на экране, и только что отправленные в чате.
- Входящие стикеры до 512 КБ загружаются сами при любой сети, в том числе в роуминге и в режиме экономии трафика.
- Анимированные стикеры в формате WebP (например, из WhatsApp) распознаются и анимируются наравне с остальными.
- Анимированные стикеры занимают меньше памяти. При сбросе и тревожном коде из памяти стираются и уже показанные стикеры.

---

Animated stickers no longer freeze or disappear, and the new smooth screen transition now uses your theme's colors.

**What's changed in 13.5.1**
- In 13.5.0, the screen briefly turned white when moving between screens in the dark theme. The new transition now runs over the background of your current theme, without the flash.
- Animated stickers no longer get stuck on the first frame after you view a pack or a preview, or when a chat has many of them. They come back to life as soon as there is room.
- Video stickers no longer flash an empty square when they pause or start again. If a sticker can't be opened, you now see an icon instead of an empty space.
- Video stickers in the panel appear faster: the ones on screen and the ones you just sent in a chat are prepared first.
- Incoming stickers up to 512 KB download on their own on any network, including roaming and data saver mode.
- Animated WebP stickers (for example, from WhatsApp) are recognized and animated like the rest.
- Animated stickers use less memory. A reset or the duress code now also erases stickers already shown from memory.


## 13.5.0 (2026-10-26)

Приложение переведено на свежий Flutter и обновлённые библиотеки, а новые проверки помогли найти и исправить три скрытые ошибки в обработке сбоев.

**Что изменилось в 13.5.0**
- Приложение собрано на Flutter 3.47.8 и Dart 3.13.7 (было 3.44.2), последняя стабильная версия.
- Обновлены библиотеки уведомлений, видео, камеры, редактора изображений, Firebase и другие, всего около 150 пакетов.
- Исправлены три места, где ошибка при публикации аватара, пересылке сообщений или определении размеров медиа могла пройти мимо обработчика и оборвать операцию. Теперь такие ошибки перехватываются, а операция завершается корректно.
- Края скруглённых элементов интерфейса рисуются немного аккуратнее: так рендерит новый движок.

---

TrustMe now runs on a current Flutter with updated libraries, and the new checks helped find and fix three hidden bugs in error handling.

**What's changed in 13.5.0**
- The app is built with Flutter 3.47.8 and Dart 3.13.7 (previously 3.44.2), the latest stable release.
- Updated notification, video, camera, image editor, Firebase and other libraries, about 150 packages in total.
- Fixed three places where an error while publishing an avatar, forwarding messages or reading media dimensions could bypass its handler and break the operation. These errors are now caught and the operation finishes cleanly.
- Rounded edges in the interface are drawn slightly more cleanly, as rendered by the new engine.


## 13.4.2 (2026-10-26)

Стикеры стали безопаснее и легче, «Поделиться» на Android работает, а связь с нодой восстанавливается сама после любого обрыва.

**Что изменилось в 13.4.2**
- «Поделиться → TrustMe» на Android теперь открывает выбор чата и после ввода кода, и когда приложение было свёрнуто.
- После обрыва связи приложение переподключается к ноде само, даже если до этого работало долго. Раньше после 15 минут работы переподключение могло остановиться до возврата в приложение.
- Стикеры и наборы хранятся на устройстве в зашифрованном виде и удаляются вместе с данными при сбросе или тревожном коде.
- Испорченный стикер или архив набора больше не может уронить приложение: файлы проверяются до показа, а архив открывается только по нажатию.
- Наборы подписываются: обновить набор может только его автор. Чужой архив с тем же набором устанавливается отдельной копией. В карточке набора видно, от кого он.
- Набор, который вы отправляете по запросу, всегда уходит отдельным файлом.
- Стикеры в чатах и на панели работают плавнее: анимируются только те, что видны на экране.
- Порядок стикеров в своём наборе можно менять перетаскиванием. Программы чтения с экрана называют стикер по его эмодзи.

---

Stickers are safer and lighter, Share on Android works, and the connection to your node now recovers on its own after any drop.

**What's changed in 13.4.2**
- On Android, Share → TrustMe now opens the chat picker both after you enter your code and when the app was in the background.
- After a connection drop the app reconnects to the node on its own, even after a long session. Previously, after 15 minutes of use, reconnecting could stop until you returned to the app.
- Stickers and sticker packs are stored encrypted on the device and are erased together with your data on reset or with the duress code.
- A broken sticker or pack archive can no longer crash the app: files are checked before they are shown, and an archive is opened only when you tap it.
- Packs are signed: only the author can update a pack. Someone else's archive of the same pack installs as a separate copy. The pack card shows who it is from.
- A pack you send on request always goes as a separate file.
- Stickers in chats and in the panel run more smoothly: only the ones visible on screen are animated.
- You can reorder stickers in your own pack by dragging. Screen readers name a sticker by its emoji.


## 13.4.0 (2026-10-26)

Скрытые чаты, свои папки, отправка в TrustMe из других приложений и понятное ожидание, пока новый контакт подтвердит приглашение.

**Что изменилось в 13.4.0**
- Скрытые чаты. Любой чат можно убрать в скрытый раздел: он пропадает из списка, поиска и пересылки, а уведомления от него приходят без имени и текста. Раздел открывается своим кодом в настройках безопасности или в поиске. Неверный код открывает пустой раздел, поэтому со стороны не видно, есть ли там что-то.
- Свои папки чатов: до 10 вкладок рядом со «Всеми» и «Непрочитанными». Чат можно пометить непрочитанным, собеседник об этом не узнает.
- На Android TrustMe появился в меню «Поделиться» других приложений: фото, видео, файлы и текст отправляются в выбранный чат.
- После сканирования QR чат показывает, что контакт ещё не подтвердил приглашение. Писать уже можно, сообщения дойдут после подтверждения, а звонки станут доступны, когда контакт подтвердит. Неподтверждённое приглашение можно отменить.
- Новые заявки в контакты видны прямо над списком чатов.
- Тревожный код: если ввести его вместо обычного, все данные на устройстве стираются, а снаружи это выглядит как обычный вход.
- Связь с нодами стала надёжнее: соединение с контактом на другой ноде больше не обрывается, если подключение идёт медленно.

---

Hidden chats, your own folders, sharing into TrustMe from other apps, and a clear waiting state until a new contact confirms the invitation.

**What's changed in 13.4.0**
- Hidden chats. Any chat can be moved to a hidden section: it disappears from the chat list, search and forwarding, and its notifications arrive without a name or text. The section opens with its own code in security settings or in search. A wrong code opens an empty section, so nobody can tell whether anything is there.
- Your own chat folders: up to 10 tabs next to "All" and "Unread". You can mark a chat as unread, and the other person won't know.
- On Android, TrustMe now appears in the Share menu of other apps: photos, videos, files and text go to the chat you pick.
- After you scan a QR code, the chat shows that the contact hasn't confirmed the invitation yet. You can already write; messages arrive once they confirm, and calls become available after confirmation. An unconfirmed invitation can be cancelled.
- New contact requests now appear right above the chat list.
- Duress code: if you enter it instead of your usual code, all data on the device is erased, and it looks like a normal unlock.
- Connections between nodes are more reliable: a connection to a contact on another node no longer drops when it is slow to set up.


## 13.3.1 (2026-10-25)

Экран блокировки стал проще, а на компьютере звук больше не затихает во время звонка.

**Что изменилось в 13.3.1**
- Экран блокировки без лишнего: только точки кода, клавиатура и кнопка Face ID или отпечатка. Вход по коду, по паролю и после автоблокировки выглядят одинаково.
- Face ID или отпечаток предлагается сразу при открытии приложения.
- Сбросить аккаунт теперь можно по ссылке «Забыли PIN-код?» внизу экрана, а не долгим нажатием.
- Ошибка ввода кода показывается на одном месте, клавиатура больше не сдвигается.
- На Windows звук других приложений больше не затихает, когда вы в звонке или показываете экран со звуком.
- Когда вы удаляете своё сообщение с фото или видео, файл тоже удаляется с устройства.
- Приложение раз в неделю убирает файлы, которые уже нельзя открыть, и недокачанные остатки.

---

The lock screen is simpler, and on desktop other sounds no longer fade during a call.

**What's changed in 13.3.1**
- A cleaner lock screen: just the code dots, the keypad and a Face ID or fingerprint button. Unlocking with a code, a password or after auto-lock now looks the same.
- Face ID or fingerprint is offered as soon as the app opens.
- To reset your account, use the "Forgot your PIN?" link at the bottom of the screen instead of a long press.
- A wrong-code message always appears in the same place, so the keypad no longer jumps.
- On Windows, other apps no longer get quieter while you are in a call or sharing your screen with sound.
- When you delete your own message with a photo or video, the file is removed from your device too.
- Once a week the app clears out files that can no longer be opened and leftovers of unfinished downloads.


## 13.3.0 (2026-10-25)

Видео показываются в своих пропорциях, карта точнее считает дни, а звонки и медиа работают надёжнее.

**Что изменилось в 13.3.0**
- Видео в чате показываются в своих пропорциях: вертикальное — вертикально, широкое — широко. Видеокружки остаются кругами.
- Своё фото или видео сохраняется в «Избранное» быстрее и без лишней нагрузки на память. Скачанное медиа собеседника теперь сохраняется в «Избранное» вместе с файлом.
- Если медиа не открывается, пока приложение заблокировано, в сообщении видно, что нужно открыть приложение. После разблокировки медиа загружается само.
- Видео больше не перестаёт воспроизводиться при быстрой прокрутке чата.
- В групповом чате файл, который пропал с вашего устройства, приложение просит у участников, которые его получили.
- Звонок больше не обрывается из-за короткого сбоя связи в момент соединения.
- На компьютере выбранный микрофон больше не сбрасывается на системный во время звонка.
- Если в чате с защитой прошлых сообщений пришло сообщение без этой защиты, оно не принимается, и в чате появляется строка об этом.
- Карта: история перемещений правильно делит дни, в том числе в день перевода часов. При просмотре недели или месяца ползунок не уходит за выбранный день.
- Карта: в карточке контакта видно расстояние до него. Кнопка «Поделиться» в карточке сразу отмечает этого контакта, а на экране «Поделиться» видно превью карты с вашей позицией.

---

Videos keep their own proportions, the map counts days more accurately, and calls and media are more reliable.

**What's changed in 13.3.0**
- Videos in a chat keep their own proportions: a portrait video is shown upright and a wide one is shown wide. Video notes stay round.
- Saving your own photo or video to Saved Messages is faster and uses less memory. Downloaded media from a contact is now saved to Saved Messages together with its file.
- If media cannot be opened while the app is locked, the message now says to open the app. After unlocking, the media loads on its own.
- Videos no longer stop playing when you scroll a chat quickly.
- In a group chat, a file that is missing from your device is now requested from the members who received it.
- A short connection glitch while a call is connecting no longer ends the call.
- On desktop, the selected microphone is no longer reset to the system default during a call.
- In a chat with forward secrecy, a message that arrives without it is rejected, and the chat shows a line about it.
- Map: location history splits days correctly, including the day the clocks change. When viewing a week or a month, the slider stays within the selected day.
- Map: a contact's card shows the distance to them. The Share button in the card selects that contact right away, and the Share screen shows a map preview with your position.


## 13.2.0 (2026-10-24)

Видеокружки и голосовые теперь играют подряд, продолжаются в мини-плеере и не звучат одновременно.

**Что изменилось в 13.2.0**
- Кружки и голосовые идут цепочкой: когда сообщение доиграло, сразу начинается следующее, если это тоже кружок или голосовое. Цепочка продолжается, даже если вы вышли из чата.
- Мини-плеер: если прокрутить чат или выйти из него, кружок доигрывает в плавающем круге, а голосовое в плашке сверху. Круг можно перетащить в любой угол, поставить на паузу, закрыть или вернуться к сообщению в чате.
- Одновременно звучит что-то одно: голосовое останавливает кружок и наоборот, видео в галерее останавливает то, что играло в чате, а начало записи останавливает воспроизведение.
- Кружок встаёт на паузу при звонке и при сворачивании приложения. Прерванный кружок продолжается с того же места.
- Скорость воспроизведения общая для кружков и голосовых. Обычные видео всегда играют с обычной скоростью.
- На компьютере и планшете кружок при просмотре больше не растягивается на всю ширину чата.
- Если кружок не удалось воспроизвести, приложение сообщает об этом, а не молчит.

---

Video notes and voice messages now play one after another, keep playing in a mini player and never sound at the same time.

**What's changed in 13.2.0**
- Video notes and voice messages play as a chain: when one finishes, the next one starts right away if it is also a video note or a voice message. The chain keeps going even after you leave the chat.
- Mini player: if you scroll the chat or leave it, a video note keeps playing in a floating circle and a voice message in a bar at the top. You can drag the circle to any corner, pause it, close it or jump back to the message in the chat.
- Only one thing plays at a time: a voice message stops a video note and vice versa, a video in the gallery stops whatever was playing in the chat, and starting a recording stops playback.
- A video note pauses during a call and when the app is minimized. An interrupted video note resumes where it stopped.
- Playback speed is shared between video notes and voice messages. Regular videos always play at normal speed.
- On desktop and tablets a playing video note no longer stretches to the full width of the chat.
- If a video note cannot be played, the app now tells you instead of staying silent.


## 13.1.0 (2026-10-21)

Карту и геолокацию теперь можно выключить целиком, если они вам не нужны.

**Что изменилось в 13.1.0**
- Новый переключатель «Карта и геолокация» в настройках приватности. Когда он выключен, нет вкладки карты, приложение не просит доступ к геолокации и не записывает вашу позицию, а пункты «Локация» и «Точка» пропадают из вложений.
- При выключении активные трансляции геопозиции останавливаются. По желанию можно сразу отозвать у контактов доступ к истории локаций и стереть геоданные с устройства.
- Точки и трансляции, которые присылают собеседники, по-прежнему открываются на карте, отдельным экраном.
- Предупреждение о доступе к геолокации на карте больше не мигает и предлагает сразу выключить карту.

---

The map and location features can now be turned off entirely if you don't need them.

**What's changed in 13.1.0**
- A new "Map and location" switch in privacy settings. When it is off, there is no map tab, the app does not ask for location access or record your position, and "Location" and "Pin" disappear from attachments.
- Turning it off stops active live location shares. You can also revoke location history access from contacts and erase location data from the device right away.
- Locations and live shares sent by your contacts still open on a map, in a separate screen.
- The location access warning on the map no longer flickers and offers to turn the map off.


## 13.0.3 (2026-10-20)

Исправлена работа в фоне: уведомления и звонки снова доходят, когда приложение закрыто.

**Что изменилось в 13.0.3**
- Приложение снова просыпается по уведомлению, когда оно выгружено: новые сообщения приходят без открытия приложения.
- Входящий звонок снова можно принять с экрана блокировки.
- Завершение звонка из фона снова доходит до собеседника.

Ошибка появилась в 12.0: фоновая часть не могла открыть свои данные и сбрасывала их. Обновление исправляет это без действий с вашей стороны: достаточно один раз открыть приложение после установки.

---

Background operation is fixed: notifications and calls arrive again while the app is closed.

**What's changed in 13.0.3**
- The app wakes up on a notification again when it is not running: new messages arrive without opening the app.
- An incoming call can be answered from the lock screen again.
- Ending a call from the background reaches the other side again.

The bug was introduced in 12.0: the background part could not open its data and reset it. The update fixes this with no action needed: just open the app once after installing.


## 13.0.2 (2026-10-20)

Исправления после 13.0.1: свои устройства, перенос аккаунта, сопряжение по QR и голосовые сообщения.

**Что изменилось в 13.0.2**
- Удалённое своё устройство выходит из аккаунта сразу: сверка происходит при открытии приложения и по сигналу от других устройств.
- Перенос аккаунта на устройство, где уже был другой аккаунт: история и медиа приходят.
- Сопряжение по QR переживает кратковременный обрыв сети.
- Голосовое: запись больше не обрывается молча при звуке другого приложения; при звонке или прерывании она превращается в черновик.
- Длительность голосового сообщения теперь точная.

---

Fixes after 13.0.1: own devices, account transfer, QR pairing and voice messages.

**What's changed in 13.0.2**
- A removed own device now signs out of the account right away: the registry is checked when the app opens and on a signal from other devices.
- Transferring an account to a device that already had another account: history and media arrive.
- QR pairing survives a brief network drop.
- Voice: recording no longer stops silently when another app plays sound; on a call or interruption it becomes a draft.
- Voice message duration is now exact.


## 13.0.1 (2026-10-20)

Исправления после выхода 13.0: просмотр фото и видео, запуск приложения и исчезающие сообщения.

**Что изменилось в 13.0.1**
- Фото и видео, которые ещё не скачаны, открываются по тапу сразу в полноэкранном просмотре: видна миниатюра и прогресс, скачивание начинается само, а по готовности картинка становится чёткой без переоткрытия. Соседние фото можно листать, пока текущее грузится.
- В просмотре истёкшего файла есть кнопка «Попросить заново», у отозванного пометка «Файл удалён отправителем», при ошибке кнопка «Повторить».
- Исправлена ошибка при запуске, из-за которой журнал приложения не записывался до перезапуска.
- После исчезновения сообщения с медиа приложение больше не пытается читать удалённый файл.

---

Fixes after the 13.0 release: photo and video viewing, app startup and disappearing messages.

**What's changed in 13.0.1**
- Photos and videos that are not downloaded yet now open full-screen right away on tap: you see the thumbnail and progress, the download starts by itself, and the picture sharpens when ready without reopening. You can swipe to neighbouring photos while the current one is loading.
- The viewer offers "Ask again" for an expired file, shows "File deleted by sender" for a revoked one, and "Retry" after an error.
- Fixed a startup error that stopped the app log from being written until restart.
- After a disappearing message with media is removed, the app no longer tries to read the deleted file.


## 13.0.0 (2026-10-19)

Файлы в чатах теперь хранятся на вашей ноде и скачиваются по правилам, которые вы задаёте. Звонки получают временные учётки для ретрансляции от ноды.

**Что нового в 13.0**
- Фото, видео, голосовые и файлы загружаются на ноду и приходят получателю указателем. Крупные файлы больше не режутся на куски в чате: загрузка и скачивание идут отдельно, с понятным прогрессом.
- У каждого файла видно состояние: загружается, ждёт сети, скачивается, скачан, срок хранения истёк, отозван. Если файл истёк, можно попросить отправителя выложить его заново.
- «Настройки медиа»: автозагрузка по типу сети (Wi-Fi, мобильная, роуминг), срок хранения файлов на ноде и разрешение перевыкладывать файл по запросу.
- При отправке можно выбрать срок хранения файла на ноде.
- Свой файл можно отозвать у всех («Отозвать файл»).
- Видео и аудио проигрываются без расшифрованных копий на диске.
- Аватары контактов и групп приходят компактным указателем и не качаются в роуминге.
- Звонки: серверы и временные учётки для ретрансляции выдаёт нода; в долгом звонке учётки продлеваются без разрыва. Если нода серверы не выдаёт, остаётся прямое соединение через STUN.

**Важно**
- Файлы 13.0 несовместимы с 8.x и ранее: чтобы обмениваться медиа, обновитесь на обеих сторонах.
- Расшифрованные копии файлов из старых версий в кэше автоматически не удаляются; очистить их можно в «Хранилище».

---

Files in chats are now stored on your node and downloaded under rules you control. Calls get temporary relay credentials from the node.

**What's new in 13.0**
- Photos, videos, voice messages and files are uploaded to the node and delivered to the recipient as a pointer. Large files are no longer split into chunks inside the chat: upload and download run separately, with clear progress.
- Every file shows its state: uploading, waiting for network, downloading, downloaded, expired, revoked. If a file has expired, you can ask the sender to upload it again.
- "Media settings": auto-download by network type (Wi-Fi, mobile, roaming), how long files are kept on the node, and whether re-uploading on request is allowed.
- When sending, you can choose how long the file is kept on the node.
- You can revoke your own file for everyone ("Revoke file").
- Video and audio play without decrypted copies on disk.
- Contact and group avatars arrive as a compact pointer and are not downloaded while roaming.
- Calls: the node issues the servers and temporary relay credentials; in a long call the credentials are renewed without dropping the call. If the node issues no servers, the call falls back to a direct STUN connection.

**Important**
- 13.0 files are not compatible with 8.x and earlier: both sides must update to exchange media.
- Decrypted file copies left by older versions are not removed automatically; you can clear them in "Storage".


## 12.1.0 (2026-10-18)

Обновлены экраны своих устройств, нод и переноса аккаунта: статусы читаются с первого взгляда, а перенос идёт по понятным шагам.

**Что нового в 12.1**
- «Мои устройства»: у каждого устройства понятный статус: «Это устройство», «Подтверждено» или «Не подтверждено» с пояснением, что делать. Видно, сколько устройств из 8 уже занято. Удалённые устройства собраны в отдельный свёрнутый список. Своё устройство переименовывается тапом по нему.
- Пока устройство удаляется или переименовывается, на нём видно, что операция идёт.
- «Мои ноды»: роль ноды («Главная», «Авто», «Своя») и её состояние («На связи», «Нет сессии», «Недоступна», «Отключена») показаны отдельно. Длинные адреса не теряют порт. Размер пула и строгий режим выбираются переключателем. Кнопка «Добавить ноду» не пропадает при полном пуле, а объясняет, почему недоступна. Пока адрес новой ноды проверяется, повторно нажать кнопку нельзя.
- В настройках сервера сразу видно, сколько нод в пуле и какой строгий режим включён.
- Перенос аккаунта: сверху видно, на каком вы шаге: «Роль», «Код», «Передача», «Готово». Коды вводятся и показываются по ячейкам, их проще сверить. Виден размер файла переноса. После переноса со старого устройства можно сразу открыть «Мои устройства».
- Тексты переноса и сообщений об удалении аккаунта и прерванном переносе стали короче и понятнее.
- Диалоги стали шире и аккуратнее. Если подписи кнопок не помещаются в одну строку, кнопки встают друг под другом.

---

The screens for your devices, nodes and account transfer have been redesigned: statuses are clear at a glance, and the transfer goes through clear steps.

**What's new in 12.1**
- "My devices": every device has a clear status: "This device", "Verified", or "Not verified" with a hint on what to do. You can see how many of the 8 slots are used. Removed devices are grouped in a separate collapsed list. Rename your own device by tapping it.
- While a device is being removed or renamed, it shows that the operation is in progress.
- "My nodes": a node's role ("Primary", "Auto", "Custom") and its state ("Connected", "No session", "Unreachable", "Disabled") are shown separately. Long addresses keep their port visible. Pool size and strict mode are chosen with a switch. The "Add node" button no longer disappears when the pool is full: it explains why it is unavailable. While a new node address is being checked, the button cannot be pressed again.
- Server settings show right away how many nodes are in the pool and which strict mode is on.
- Account transfer: the top of the screen shows which step you are on: "Role", "Code", "Transfer", "Done". Codes are entered and shown cell by cell, so they are easier to compare. The transfer file size is shown. After a transfer, the old device can open "My devices" right away.
- Texts for the transfer and for the account-removed and interrupted-transfer messages are shorter and clearer.
- Dialogs are wider and tidier. When button labels do not fit on one line, the buttons stack.


## 12.0.1 (2026-10-17)

Промежуточная сборка для Android с исправлениями после 12.0.

**Что изменилось в 12.0.1**
- Потеря сети больше не обрывает соединение целиком: после восстановления сети приложение продолжает работать без перезапуска.
- Автоблокировка по времени срабатывает правильно после возврата из фона.
- Раздел защиты прошлых сообщений (Forward Secrecy) доступен в профиле.
- В «Моих устройствах» у подтверждённых устройств виден бейдж «Подтверждено».

---

An interim Android build with fixes after 12.0.

**What's changed in 12.0.1**
- Losing the network no longer drops the connection entirely: once the network is back, the app carries on without a restart.
- Timed auto-lock works correctly after returning from the background.
- The forward secrecy section is available in the profile.
- "My devices" shows the "Verified" badge on verified devices.


## 12.0.0 (2026-10-16)

Один аккаунт теперь работает на нескольких устройствах, а сообщения принимает пул из нескольких нод.

**Что нового в 12.0**
- До 8 устройств в одном аккаунте: телефон, планшет, компьютер. Контакты, чаты, переписка, группы, медиа, настройки и звонки синхронизируются между ними в зашифрованном виде. Новое устройство добавляется переносом с любого из уже подключённых.
- «Мои устройства»: список устройств аккаунта, переименование и удаление. Удалённое устройство выходит из аккаунта.
- «Мои ноды»: пул до 3 нод с приоритетом. Сообщения принимаются со всех включённых нод; если главная молчит, отправитель переходит к следующей. При добавлении ноды проверяется её отпечаток.
- Строгий режим: нода принимает сообщения только по очередям, которые вы выдали контактам. Режимы «Авто», «Вкл» и «Выкл».
- Усилена защита: ключ новых пар контактов выводится через HKDF, состав группы подписан владельцем, параметры Argon2id подняты до рекомендаций OWASP, удаление аккаунта стирает все данные, включая фоновые.

**Важно**
- 12.0 несовместима с 11.x: собеседники на старых версиях ваших сообщений не получат. Обновитесь сами и попросите обновиться контакты.
- Аккаунт при обновлении сохраняется. Перенос между 11.x и 12.0 не работает: обновите оба устройства.

---

One account now works on several devices, and messages are received by a pool of nodes.

**What's new in 12.0**
- Up to 8 devices in one account: phone, tablet, computer. Contacts, chats, messages, groups, media, settings and calls sync between them encrypted. A new device is added by a transfer from any device already in the account.
- "My devices": the list of the account's devices, rename and remove. A removed device signs out of the account.
- "My nodes": a pool of up to 3 nodes with priority. Messages are accepted on every enabled node; if the primary one is silent, the sender moves on to the next. A node's fingerprint is checked when it is added.
- Strict mode: a node accepts messages only through the queues you issued to your contacts. Modes "Auto", "On" and "Off".
- Hardening: the key of new contact pairs is derived via HKDF, group membership is signed by the owner, Argon2id parameters are raised to the OWASP recommendations, deleting the account wipes all data including the background parts.

**Important**
- 12.0 is incompatible with 11.x: contacts on older versions will not receive your messages. Update yourself and ask your contacts to update.
- Your account is kept when updating. A transfer between 11.x and 12.0 does not work: update both devices.


## 11.8.0 (2026-10-13)

Перенос аккаунта стал безопаснее, а в группах администраторы могут удалять чужие сообщения.

**Что нового в 11.8**
- Перенос аккаунта на новое устройство подтверждается кодом: новое устройство показывает 4 цифры, старое после их ввода показывает 6 цифр, их нужно ввести на новом. Так посторонний, увидевший QR, не сможет подсунуть чужой аккаунт. Перенесённый аккаунт теперь действительно становится аккаунтом нового устройства. Обновите TrustMe на обоих устройствах: старая и новая версии переносить друг другу не могут.
- Владелец и администраторы группы могут удалить чужое сообщение у всех. На его месте остаётся пометка «Сообщение удалено администратором». Админ не может удалить сообщения владельца и других админов. Участникам групп нужна эта же версия приложения.
- Для групп, созданных раньше, владелец один раз нажимает «Обновить права участников» в настройках группы, чтобы у остальных заработала модерация.
- Ответ на запрос прав больше не снимает уже выданные права. История геопозиции выдаётся только явно: диалог и окно создания QR прямо об этом предупреждают, а в правах контакта видно, что выдали вы.
- Выдача истории геопозиции у уже существующих контактов снята: после обновления её нужно выдать заново (ответом на запрос прав). Остальные права не тронуты. Перенос аккаунта с устройства на версии 11.7 и старше работает, но выдача истории геопозиции при этом снимается и её нужно выдать заново; чтобы выдача переносилась как есть, обновите оба устройства.
- Если перенос аккаунта прервался на середине, при следующем входе приложение скажет начать его заново. После успешного переноса остаётся одно действие: «Войти».
- Если данные на устройстве записаны более новой версией приложения, при входе появится просьба обновиться, а не ошибка кода доступа.

---

Account transfer is safer, and group admins can delete other people's messages.

**What's new in 11.8**
- Moving your account to a new device is now confirmed with a code: the new device shows 4 digits, the old one then shows 6 digits that you enter on the new device. Someone who merely saw the QR can no longer slip in a foreign account. The transferred account now really becomes the account of the new device. Update TrustMe on both devices: the old and new versions cannot transfer to each other.
- The group owner and admins can delete another member's message for everyone. A "Message deleted by an administrator" note stays in its place. An admin cannot delete messages of the owner or of other admins. Group members need this version of the app too.
- For groups created earlier, the owner taps "Refresh member permissions" once in the group settings so that moderation works for everyone else.
- Answering a permission request no longer removes rights you already granted. Location history is granted only explicitly: the dialog and the QR creation sheet warn about it, and a contact's permissions show what you granted.
- Location history grants for existing contacts have been cleared: after updating you need to grant it again (by answering a permission request). Other rights are untouched. Transfer from a device running app version 11.7 or older still works, but the location history grant is cleared and has to be granted again; to carry the grant over as is, update both devices.
- If an account transfer was interrupted midway, the next sign-in tells you to start it again. After a successful transfer the only action left is "Sign in".
- If the data on the device was written by a newer app version, sign-in asks you to update instead of reporting a wrong access code.


## 11.7.3 (2026-10-12)

Первая сборка, опубликованная в этом репозитории.

**Что нового в 11.7**
- Фото, видео и файлы на устройстве теперь шифруются по умолчанию, а их ключи открываются только после ввода PIN-кода или пароля.
- Пересылка больших файлов больше не загружает их целиком в память.
- Чат с защитой прошлых сообщений (FS) сам выходит из состояния «сломано», без ручного сброса.
- На компьютере новый экран ввода PIN-кода: можно вводить с клавиатуры, а экранная клавиатура стала компактнее.
- Заголовки разделов, чипсы и шторки оформлены единообразно; жест «назад» работает на Android 16.

---

First build published in this repository.

**What's new in 11.7**
- Photos, videos and files on the device are now encrypted by default; their keys unlock only after you enter your PIN or password.
- Forwarding large files no longer loads them into memory in full.
- A chat with forward secrecy (FS) now recovers from the "broken" state by itself, without a manual reset.
- Desktop: a new PIN entry screen with keyboard input and a compact on-screen keypad.
- Section headers, chips and sheets look consistent; the back gesture works on Android 16.
