# Домен: одиночна 2D survivors-like гра
 
Модель даних: `Lab3/EDR_v3.md`. Вимоги: `Lab3/EARS_v2.md`. Сценарії: `Lab2/Gherkin.md`. Послідовності: `Lab3/SC/SC-1…SC-7`.
Супутні файли: `diagram.md` (діаграма діяльності, Mermaid), `audit.md`, `DEFENSE.md`, `ADR/adr.md`.
 
## Мета
 
Описати одним артефактом процес UC-3 «Завершити забіг»: дії, ролі, розгалуження, паралельну гілку та повідомлення між учасниками.
 
## Процес і форма
 
Процес: UC-3 «Завершити забіг» із Lab2 разом із включеним UC-4 (підсумок) і розширенням UC-7 (Steam) у межах REQ-09.
 
Форма: **діаграма діяльності** (Mermaid `flowchart`). Обґрунтування:
 
| Властивість процесу | Чому підходить діаграма діяльності |
|---|---|
| Це послідовність дій із розгалуженнями (успіх запису, `cloud_sync_enabled`, `ack` Steam, ліміт спроб) | decision-вузли описують умови прямо в потоці керування |
| Після збереження підсумок і хмара йдуть одночасно | fork/join є стандартним елементом діаграми |
| Кілька виконавців в одному потоці | роль вказано префіксом і кольором вузла (легенда нижче) |
| Повідомлення між учасниками | пунктирні дуги з назвою повідомлення, реакція показана наступним вузлом |
 
Машину станів відкинуто: основна цінність процесу в порядку дій і паралельності. Стан черги `PENDING_SAVE` на діаграмі подано циклом `D4` → `Q2` (очікування наступного запуску) → `Q3` → `D3`. BPMN відкинуто: виконавець один, `RunService`, pools не потрібні. Докладно в `ADR/adr.md`.
 
### Легенда
 
| Позначення | Значення |
|---|---|
| Помаранчевий вузол | `GameLoop`, `GameLauncher` |
| Синій вузол | `RunService` |
| Фіолетовий вузол | `SaveQueue`, `RetryService` |
| Зелений вузол | `UI`, гравець |
| Червоний вузол | `Steam` |
| Ромб | рішення (D1…D6) |
| Чорна смуга | fork `F1` після `commit`, join `J1` перед поверненням `RunOutcome` |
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
| SaveQueue | сервіс | пасивне сховище `PENDING_SAVE`: `enqueue`, `listRetryable`, `registerFailure`, `remove` |
| RetryService | сервіс | бере записи з `SaveQueue`, викликає `applyResult`, веде `attempts`, показує `showError` |
| GameLauncher | компонент | запуск гри, викликає `retryPending` у `RetryService` |
| UI | компонент | підсумок і помилки (UC-4) |
| Steam | зовнішня система | приймає прогрес (UC-7) |
| Гравець | актор | отримує підсумок |
 
## Кроки
 
1. `GameLoop`: забіг триває (`KillTracker` рахує вбивства, REQ-03); визначити причину (`PlayerDied`, `ManualExit` або `LastWaveCleared`); повідомлення `finishRun`; результат повертається значенням `RunOutcome`.
2. `RunService`: `DB.begin`, `closeSession`, `addExperience`, розблокування навичок, оновлення `Bestiary`. Розблокування стоїть перед `Bestiary`, бо ознака «вперше вбито» береться з `Bestiary` до її оновлення.
3. Рішення D1: усі записи успішні? Так: `DB.commit`. Ні (`DBWriteError`): `DB.rollback`, `enqueue` у `SaveQueue`.
4. Після `commit` fork `F1`: гілка підсумку (`showSummary`) і хмарна гілка (`cloud_sync_enabled`, знімок прогресу `readProgress` і `listByPlayer` з уже зафіксованих даних, `uploadProgress`, `ack` або таймер 5 с).
5. Join `J1`, `RunOutcome` повертається `GameLoop`, він повертає гравця в меню (`ENDOK`).
6. Черга: після `enqueue` показується підсумок «результат у черзі»; на наступному запуску `GameLauncher` викликає `retryPending` у `RetryService`, той бере записи з `SaveQueue` і викликає `applyResult`. Успіх завершує забіг, помилка збільшує `attempts` і повертає в очікування, третя помилка показує `showError` (`ENDFAIL`).
7. Якщо чергу не записано (D2), показується `showError`, результат втрачено (`ENDLOST`).
## Розгалуження і паралельність
 
| Елемент | Де | Умови |
|---|---|---|
| D1 | після запису | усі записи успішні або `DBWriteError` |
| D2 | після `enqueue` | чергу записано або ні |
| D3 | повтор із черги | запис успішний або ні |
| D4 | повтор із черги | `attempts` менше 3 або третя помилка |
| D5 | очікування Steam | `ack` за 5 с або таймер |
| D6 | хмарна гілка | `cloud_sync_enabled` = true або false |
| fork/join | `F1` → `J1` | гілка UI ‖ хмарна гілка |
 
## Повідомлення
 
| № | Повідомлення | Відправник | Одержувач | Реакція | Без відповіді |
|---|---|---|---|---|---|
| M1 | `finishRun` | GameLoop | RunService | `RunOutcome` (значення, що повертається) | виклик в одному процесі, відповідь повертається завжди, помилки подаються як `DBWriteError` |
| M2 | `begin`, `commit`, `rollback` | RunService | DB | підтвердження або `DBWriteError` | `DBWriteError` веде до `DB.rollback` |
| M3 | `closeSession`, `addExperience`, `insertIfAbsent`, `create`, `incrementCounter` | RunService | сутності | підтвердження запису | `DBWriteError`, далі `DB.rollback` |
| M4 | `enqueue` | RunService | SaveQueue | запис у чергу | помилка черги: `showError`, результат втрачено |
| M5 | `showSummary` | RunService | UI | відповіді немає | процес іде далі без очікування (гілка fork) |
| M6 | перевірка `cloud_sync_enabled` | RunService | Player | `true` або `false` | значення лежить у локальній БД, відповідь завжди є |
| M6b | `readProgress`, `listByPlayer` | RunService | Player, Bestiary | знімок прогресу | дані локальні й зафіксовані, відповідь завжди є |
| M7 | `uploadProgress` | RunService | Steam | `ack` за 5 с або швидше | таймер 5 с, `cancel`, `cloud_sync_pending` = true, решта дій гравця не блокується (NFR-07) |
| M8 | `retryPending` | GameLauncher | RetryService | `applyResult` | немає записів із `attempts` менше 3, нічого не відбувається |
| M9 | `applyResult` | RetryService | RunService | успіх або помилка запису | трактується як помилка (D3) |
| M10 | `showError` | RunService, RetryService | UI | відповіді немає | процес завершується, результат лишається в черзі |
| M11 | `registerFailure`, `remove` | RetryService | SaveQueue | запис оновлено | помилка черги: запис лишається, спроба не рахується |
 
## Узгодженість із UC і Sequence
 
| Елемент | UC-3 / REQ | Sequence |
|---|---|---|
| Три причини завершення | REQ-01 | SC-1 |
| `closeSession`, `addExperience` | REQ-01, REQ-02 | SC-1 |
| оновлення `Bestiary` | REQ-04 | SC-2 |
| розблокування навичок | REQ-06 | SC-3, SC-4, SC-5 |
| `showSummary` (UC-4) | REQ-05 | SC-2, SC-6 |
| `DB.rollback`, `enqueue`, `retryPending`, `applyResult`, `registerFailure` | REQ-07 | SC-6 |
| `readProgress`, `uploadProgress`, `ack`, таймер 5 с (UC-7) | REQ-08, REQ-09 | SC-7 |
 
Розбіжності з Lab3 описані в `audit.md`.
 
## Поза обсягом
 
Бій, спавн і ШІ ворогів (внутрішня логіка забігу); позитивний повтор синхронізації при наступному запуску (UC-7); UC-1, UC-2, UC-5, UC-6; числові параметри балансу.
