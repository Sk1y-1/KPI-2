# Домен: одиночна 2D survivors-like гра

Модель даних: `Lab3/EDR_v3.md`. Вимоги: `Lab3/EARS_v2.md` (на основі `Lab2/EARS.md`). Взаємодія: `Lab3/SC/SC-1…SC-7`. Процес: `Lab4/spec.md`, `Lab4/diagram.md`.
Супутні файли: `diagram.puml` (джерело), `diagram.png` (рендер), `audit.md`, `DEFENSE.md`, `ADR/adr.md`.

## Мета

Побудувати архітектурну модель системи: компоненти, інтерфейси (provided/required), залежності й межу системи. Модель показує, з яких частин складається реалізація UC-3 «Завершити забіг» і де ці частини стикаються із зовнішнім світом.

## Артефакт

UML Component Diagram, PlantUML (`diagram.puml`), рендер `diagram.png`. Кулька (`--`) це provided-інтерфейс, пунктирна стрілка (`..>`) це required-інтерфейс. Межа системи це прямокутник «Система», Steam лежить поза ним.

![Компонентна діаграма](diagram.png)

## Межа системи

| Усередині | Зовні |
|---|---|
| Один процес Windows (.NET 10, NFR-02, NFR-10), два локальні файли SQLite, всі компоненти нижче | Гравець (актор), Steam Cloud (зовнішня система, REQ-08, REQ-09) |

Типові зовнішні інтеграції, яких у цій системі немає, і чому:

| Інтеграція | Чому відсутня |
|---|---|
| Payment, SMS/Email | У вимогах немає платежів і сповіщень, персональних даних лише `username` (NFR-08) |
| OAuth/Identity | `Player` це локальний профіль без автентифікації (ADR-1, `Lab2/spec.md`) |
| HTTP API / Backend | Система працює повністю офлайн (NFR-07), «бекенд» це прикладні сервіси в тому самому процесі, виклики внутрішні |

## Компоненти

| Компонент | Шар | Відповідальність | Звідки (трасування) |
|---|---|---|---|
| UI | Подання | показує підсумок і помилки | UC-4, REQ-05, M5, M10 |
| GameLoop | Ігрова логіка | ігровий цикл, визначає причину завершення, викликає `finishRun` | REQ-01, SC-1, M1 |
| KillTracker | Ігрова логіка | рахує вбивства за типами лише в пам'яті | REQ-03 |
| GameLauncher | Ігрова логіка | запуск гри, ініціює повтор черги | REQ-07, M8 |
| RunService | Прикладний | оркестрація завершення забігу в одній транзакції | UC-3, REQ-01, 02, 04, 05, 06, 08, NFR-06 |
| RetryService | Прикладний | повтор записів із черги, облік спроб, помилка після 3-ї | REQ-07, SC-6, M8, M9 |
| SaveQueue | Прикладний | локальна черга повторних записів | `PENDING_SAVE`, ADR-3 |
| TransactionManager | Доступ до даних | `begin`, `commit`, `rollback` основної БД | NFR-06, M2 |
| SessionRepository | Доступ до даних | запис `Game_Session` | `GAME_SESSION`, REQ-01 |
| PlayerRepository | Доступ до даних | `Player`, `Player_Skill_Card`, прапорці хмари | `PLAYER`, `PLAYER_SKILL_CARD`, REQ-02, 06, 08, 09 |
| BestiaryRepository | Доступ до даних | `Bestiary` | `BESTIARY`, REQ-04 |
| CatalogRepository | Доступ до даних | довідники `Enemy` і `Skill_Card` (лише читання) | `ENEMY`, `SKILL_CARD`, REQ-06 |
| game.db | Сховище | SQLite, основна БД | NFR-10, NFR-05 |
| pending.db | Сховище | SQLite, окремий файл черги | ADR-3, `PENDING_SAVE` |
| Steam Cloud | Зовнішня | приймає прогрес у хмару | UC-7, REQ-08, REQ-09 |

## Інтерфейси

| Інтерфейс | Provided | Required | Операції | Трасування |
|---|---|---|---|---|
| `IRunFinisher` | RunService | GameLoop | `finishRun(result)` повертає `RunOutcome` | M1, M11, REQ-01 |
| `IResultApplier` | RunService | RetryService | `applyResult(payload)` повертає `applied` або `failed` | M9, REQ-07 |
| `IKillStats` | KillTracker | GameLoop | `recordKill(enemyId)`, `getKillCounts()` | REQ-03 |
| `IPresentation` | UI | RunService, RetryService | `showSummary(summary)`, `showError(code)` | M5, M10, REQ-05 |
| `IPendingSaves` | SaveQueue | RunService, RetryService | `enqueue(result)`, `listRetryable()`, `registerFailure(id)`, `remove(id)` | M4, REQ-07 |
| `IRetryTrigger` | RetryService | GameLauncher | `retryPending()` | M8 |
| `ITransaction` | TransactionManager | RunService | `begin()`, `commit()`, `rollback()` | M2, NFR-06 |
| `ISessionStore` | SessionRepository | RunService | `closeSession(...)` | M3, REQ-01 |
| `IPlayerStore` | PlayerRepository | RunService | `addExperience`, `insertSkillIfAbsent`, `isCloudSyncEnabled`, `setCloudSyncPending`, `readProgress` | M3, M6, REQ-02, 06, 08, 09 |
| `IBestiaryStore` | BestiaryRepository | RunService | `findByPlayerAndEnemy`, `create`, `incrementCounter`, `listByPlayer` | M3, REQ-04 |
| `ICatalogStore` | CatalogRepository | RunService | `getEnemyType`, `findByUnlockEnemy` | M3, REQ-06 |
| `ICloudSync` | Steam Cloud | RunService | `uploadProgress(progress)` повертає `ack` за 5 с | M7, REQ-08, 09 |
| `ISqlMain` | game.db | 4 репозиторії та TransactionManager | параметризовані SQL-запити | NFR-08, NFR-10 |
| `ISqlQueue` | pending.db | SaveQueue | параметризовані SQL-запити | ADR-3 |

## Залежності

| Від | До | Інтерфейс | Тип |
|---|---|---|---|
| GameLoop | RunService | `IRunFinisher` | виклик |
| GameLoop | KillTracker | `IKillStats` | виклик |
| GameLauncher | RetryService | `IRetryTrigger` | виклик при запуску |
| RunService | TransactionManager, 4 репозиторії | `ITransaction`, `ISessionStore`, `IPlayerStore`, `IBestiaryStore`, `ICatalogStore` | виклик у транзакції |
| RunService | SaveQueue | `IPendingSaves` | `enqueue` при `DBWriteError` |
| RunService | UI | `IPresentation` | без відповіді |
| RunService | Steam Cloud | `ICloudSync` | після `commit`, таймаут 5 с |
| RetryService | SaveQueue, RunService, UI | `IPendingSaves`, `IResultApplier`, `IPresentation` | повтор із черги |
| Репозиторії, TransactionManager | game.db | `ISqlMain` | SQL |
| SaveQueue | pending.db | `ISqlQueue` | SQL |

Граф залежностей ациклічний (перевірено обходом, див. `audit.md`). Залежності йдуть зверху вниз: подання й ігрова логіка, прикладні сервіси, доступ до даних, сховища.

## Правила моделі

1. Кожен required-інтерфейс має рівно одного постачальника, кожен provided-інтерфейс хоча б одного споживача.
2. Компоненти спілкуються лише через інтерфейси; репозиторії не знають про сервіси.
3. Транзакція `begin`…`commit` охоплює лише `game.db`; `pending.db` пишеться окремо після `rollback` (NFR-06, ADR-3).
4. `Steam Cloud` викликається тільки після `commit` (рішення ADR-4); недоступність Steam не блокує нічого, крім синхронізації (NFR-07).

## Поза обсягом

UC-1, UC-2, UC-5, UC-6 і відповідні компоненти (перегляд бестіарію, редактор каталогів); розгортання й мережеві вузли (діаграма розгортання); внутрішня структура GameLoop (бій, спавн, ШІ); числові параметри балансу.
