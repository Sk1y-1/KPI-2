# Домен: одиночна 2D survivors-like гра

Модель даних: `Lab3/EDR_v3.md`. Вимоги: `Lab3/EARS_v2.md`. Сценарії: `Lab2/Gherkin.md`. Послідовності: `Lab3/SC/SC-1…SC-7`.
Супутні файли: 

## Мета

Описати одним артефактом процес UC-3 «Завершити забіг»: стани, переходи, розгалуження, паралельну гілку та повідомлення між учасниками.

## Процес і форма

Процес: UC-3 «Завершити забіг» із Lab2 разом із включеним UC-4 (підсумок) і розширенням UC-7 (Steam) у межах REQ-09.

Форма: **машина станів** Обґрунтування:

| Властивість процесу | Чому підходить машина станів |
|---|---|
| Результат забігу живе між запусками гри (`PENDING_SAVE`, `attempts`) | стан `AwaitingRetry` і лічильник спроб є частиною моделі, в activity-діаграмі це лише цикл |
| Очікування Steam із таймером 5 с | стан `Uploading` має два виходи за подією: `ack` або таймер |
| Помилка запису може статися на будь-якому кроці транзакції | кожен крок є станом, а скасування одним правилом описується переходами |
| Ролі не змінюють керування | роль вказано префіксом відправника в підписі переходу, окремі swimlanes не потрібні |

Activity відкинуто: цикл повтору через наступні запуски гри не вкладається в один потік керування. BPMN відкинуто: один виконавець (`RunService`), pools не потрібні.

### Легенда

| Позначення | Значення |
|---|---|
| Помаранчевий вузол | `GameLoop` |
| Синій вузол | `RunService` |
| Фіолетовий вузол | `SaveQueue`, `GameLauncher` |
| Зелений вузол | `UI`, гравець |
| Червоний вузол | `Steam` |
| Ромб | рішення (D1…D6) |
| Чорна смуга | fork `F1` після `commit`, join `J1` перед `runFinished` |
| Суцільна дуга | потік керування |
| Пунктирна дуга | повідомлення між учасниками |
| Подвійне коло | кінець: `ENDOK`, `ENDLOST`, `ENDFAIL` |

## Ролі

| Роль | Тип | Відповідність |
|---|---|---|
| GameLoop | компонент | визначає причину, викликає `finishRun` |
| RunService | сервіс | оркеструє процес |
| DB | сервіс | `begin`, `commit`, `rollback` |
| Game_Session, Player, Bestiary, Skill_Card, Player_Skill_Card | сутності | таблиці з `EDR_v3.md` |
| SaveQueue | сервіс | `PENDING_SAVE` |
| GameLauncher | компонент | запуск гри, ініціює `retryPending` |
| UI | компонент | підсумок і помилки (UC-4) |
| Steam | зовнішня система | приймає прогрес (UC-7) |
| Гравець | актор | отримує підсумок |

## Кроки

1. `InRun`: забіг триває, `KillTracker` рахує вбивства (REQ-03).
2. Подія `PlayerDied`, `ManualExit` або `LastWaveCleared` переводить у `Finishing`; `GameLoop` викликає `RunService.finishRun`.
3. Транзакція: `ClosingSession` → `AddingExperience` → `Unlocking` → `UpdatingBestiary` → `Committed`. `Unlocking` стоїть перед `UpdatingBestiary`, бо ознака «вперше вбито» береться з `Bestiary` до її оновлення.
4. Будь-яка `DBWriteError` веде в `RolledBack`, далі `enqueue` у `SaveQueue`.
5. Після `Committed` fork: гілка підсумку (`Summary`) і гілка хмари (`CloudCheck` → `Uploading` → `Synced` або `SyncPending`).
6. Join → `RunClosed` і `runFinished` у `GameLoop`.
7. Черга: `AwaitingRetry` → `Retrying` при запуску гри; успіх закриває забіг, помилка повертає в очікування, третя помилка веде в `RetryExhausted`.

## Розгалуження і паралельність

| Елемент | Де | Умови |
|---|---|---|
| if/else | `cloudEnabled` | `cloud_sync_enabled` = true або false |
| if/else/else | `retryResult` | успіх; помилка і `attempts + 1` менше 3; помилка і `attempts + 1` = 3 |
| if/else | `enqueueResult` | черга прийняла або відмовила |
| fork/join | `afterCommit` → `allDone` | гілка UI ‖ гілка Steam |
| таймер | `Uploading` | 5 секунд |

## Повідомлення

| № | Повідомлення | Відправник | Одержувач | Реакція | Без відповіді |
|---|---|---|---|---|---|
| M1 | `finishRun` | GameLoop | RunService | `runFinished` | виклик в одному процесі, відповідь повертається завжди, помилки подаються як `DBWriteError` |
| M2 | `begin`, `commit`, `rollback` | RunService | DB | підтвердження або `DBWriteError` | помилка веде в `RolledBack` |
| M3 | `closeSession`, `addExperience`, `insertIfAbsent`, `create`, `incrementCounter` | RunService | сутності | `sessionClosed`, `totalExperience`, `unlocked`, `created`, `updated` | `DBWriteError` веде в `RolledBack` |
| M4 | `enqueue` | RunService | SaveQueue | `queued` | помилка черги веде в `ResultLost`, показується `showError` |
| M5 | `showSummary` | RunService | UI | відповіді немає | процес іде далі без очікування (гілка fork) |
| M6 | `isCloudSyncEnabled` | RunService | Player | `cloudSyncEnabled` | значення лежить у локальній БД, відповідь завжди є |
| M7 | `uploadProgress` | RunService | Steam | `ack` за 5 с або швидше | таймер 5 с, `cancel`, `cloud_sync_pending` = true, решта дій гравця не блокується (NFR-07) |
| M8 | `retryPending` | GameLauncher | SaveQueue | `applyResult` | немає записів із `attempts` менше 3, нічого не відбувається |
| M9 | `applyResult` | SaveQueue | RunService | `applied` або `failed` | трактується як `failed` |
| M10 | `showError` | RunService, SaveQueue | UI | відповіді немає | процес завершується, результат лишається в черзі |
| M11 | `runFinished` | RunService | GameLoop | відповіді немає | `GameLoop` повертає гравця в меню |

## Узгодженість із UC і Sequence

| Елемент | UC-3 / REQ | Sequence |
|---|---|---|
| Три причини завершення | REQ-01 | SC-1 |
| `ClosingSession`, `AddingExperience` | REQ-01, REQ-02 | SC-1 |
| `UpdatingBestiary` | REQ-04 | SC-2 |
| `Unlocking` | REQ-06 | SC-3, SC-4, SC-5 |
| `Summary`, `QueuedSummary` (UC-4) | REQ-05 | SC-2, SC-6 |
| `RolledBack`, `Queued`, `Retrying`, `RetryExhausted` | REQ-07 | SC-6 |
| `Uploading`, `Synced`, `SyncPending` (UC-7) | REQ-08, REQ-09 | SC-7 |

Розбіжності з Lab3 описані в `audit.md`.

## Поза обсягом

Бій, спавн і ШІ ворогів (внутрішня логіка забігу); позитивний повтор синхронізації при наступному запуску (UC-7); UC-1, UC-2, UC-5, UC-6; числові параметри балансу.
