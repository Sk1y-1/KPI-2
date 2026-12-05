# Аудит компонентної моделі

Перевірено `diagram.puml` проти `Lab3/EDR_v3.md`, `Lab3/EARS_v2.md`, `Lab2/EARS.md` (NFR), `Lab3/SC/SC-1…SC-7`, `Lab4/spec.md` і `Lab4/diagram.md`.

## Трасування компонентів і інтерфейсів

| Елемент | Попередня модель | Результат |
|---|---|---|
| `SessionRepository`, `PlayerRepository`, `BestiaryRepository`, `CatalogRepository` | сутності `GAME_SESSION`, `PLAYER`, `PLAYER_SKILL_CARD`, `BESTIARY`, `ENEMY`, `SKILL_CARD` | усі 6 сутностей, що беруть участь у UC-3, мають власника; `PENDING_SAVE` належить `SaveQueue` |
| `KillTracker` | REQ-03, учасник Lab3 без сутності | збігається: лише пам'ять |
| `RunService`, `GameLoop`, `GameLauncher`, `UI`, `SaveQueue`, `TransactionManager` | учасники Lab3 і ролі Lab4 | збігаються (`DB` з Lab3 став `TransactionManager` і `game.db`) |
| `RetryService` | у Lab3, Lab4 немає | новий компонент, розбіжність 1 |
| `Steam Cloud` | актор UC-7 | зовнішня система поза межею |
| повідомлення M1…M11 (Lab4) | таблиця повідомлень | 11 з 11 мають інтерфейс; M11 став значенням, що повертає `finishRun` |
| REQ-01…REQ-09 | EARS | кожна вимога покрита операцією інтерфейсу (колонка «Трасування» в `spec.md`) |
| NFR-06, NFR-07, NFR-08, NFR-10 | Lab2 | транзакція `ITransaction`, Steam поза критичним шляхом, `ISqlMain` і `ISqlQueue` параметризовані, SQLite |

## Межа системи

| Перевірка | Результат |
|---|---|
| Усі компоненти й обидва сховища всередині прямокутника «Система» | так |
| Зовні лише `Steam Cloud` і Гравець | так |
| Зв'язок через межу іде тільки через `ICloudSync` (вихід) і UI та GameLoop (вхід гравця) | так |
| Типові інтеграції (Payment, SMS/Email, OAuth) | відсутні свідомо, причини в `spec.md` |

## Інтерфейси

| Перевірка | Результат |
|---|---|
| Компонентів і сховищ / provided / required | 15 / 14 / 20 |
| Інтерфейс без постачальника | немає |
| Інтерфейс без споживача | немає |
| Ізольовані компоненти | немає |
| Цикли в графі залежностей | немає (після виправлення розбіжності 1) |
| Компоненти, що лише надають інтерфейси | `KillTracker`, `UI`, `Steam Cloud`, `game.db`, `pending.db` |

Перевірку виконано скриптом по `diagram.puml`: розбір provided (`--`) і required (`..>`), пошук циклу обходом у глибину.

## Топ-3 розбіжності

| № | Розбіжність | Виправлення | Файли |
|---|---|---|---|
| 1 | Lab4 дає два цикли залежностей. `GameLoop` викликає `RunService.finishRun` (M1), а `RunService` викликає `GameLoop.runFinished` (M11). `SaveQueue` приймає `enqueue` від `RunService` (M4), а сама викликає `RunService.applyResult` (M9). Для компонентів це взаємна залежність: жоден не можна зібрати й перевірити окремо | `runFinished` стає значенням, що повертає `finishRun` (M1 у Lab4 і так мав відповідь). Повтор виконує новий `RetryService`: бере записи з `IPendingSaves`, викликає `IResultApplier`, веде `attempts`, показує `showError`. `SaveQueue` лишається пасивним сховищем. Цикл зник | `Lab4/diagram.md` (`R9`, `Q3`, `RA`), `Lab4/spec.md` (M8, M9, M11), `Lab3/SC/SC-6 error.md` |
| 2 | У `EDR_v3.md` є `GAME_SESSION ||--o| PENDING_SAVE` із `session_id` FK, але `PENDING_SAVE` лежить в окремому файлі БД (ADR-3, `adr.md` Lab3). SQLite не перевіряє зовнішні ключі між файлами, тож FK існує лише на папері | У моделі `session_id` це логічне посилання без FK-обмеження. `applyResult` першим кроком перевіряє, що сесія існує й має `status = in_progress`, інакше `failed`. У `EDR_v3.md` зв'язок позначається як логічний | `Lab3/EDR_v3.md`, `Lab3/ADR/adr.md` (пункт про `PENDING_SAVE`) |
| 3 | `uploadProgress` (M7) у Lab4 не має джерела даних. REQ-08 визначає прогрес як `total_experience`, записи `Bestiary` і розблоковані картки, але в повідомленнях RunService не читає їх після `commit` | Додано `IPlayerStore.readProgress` (досвід і `Player_Skill_Card`) та `IBestiaryStore.listByPlayer`. `RunService` після `commit` збирає знімок і передає його в `ICloudSync.uploadProgress(progress)`. Читання йде вже зафіксованих даних | `Lab4/spec.md` (M7, M3), `Lab4/diagram.md` (`C1`) |

## Відомі обмеження

| Обмеження | Статус |
|---|---|
| `RunService` залежить від 8 інтерфейсів, найбільше у моделі | прийнято: це оркестратор транзакції (ADR-5); при зростанні виносити `RewardService` для REQ-06 |
| Формат `payload` у `PENDING_SAVE` (рядок із `killCounts`) не специфіковано, а від нього залежать `IPendingSaves` і `IResultApplier` | наступна ітерація |
| UC-5 і UC-6 компонентів не мають | поза обсягом (`Lab2/spec.md`) |
| Розгортання (файли `game.db` і `pending.db` на диску, Steamworks DLL) | діаграма розгортання поза обсягом |
