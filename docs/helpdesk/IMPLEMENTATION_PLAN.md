# План адаптации Zammad в корпоративный IT HelpDesk

**Статус:** предварительный план после первичного аудита  
**Целевая база:** `stable` — Zammad 7.3.0  
**Базовый commit:** `7cee3241bdea4029fa03d6f7f5addcd0873219ac`  
**Рабочая ветка форка:** `helpdesk/stable-foundation`

## 1. Цель

Адаптировать Zammad для внутренней IT-поддержки организации, сохранив Zammad основой продукта и минимизируя расхождение с upstream.

Основные требования:
- русскоязычный и упрощённый интерфейс;
- пользователи, организации, заявки, очереди, исполнители и роли;
- статусы, приоритеты, комментарии, история, вложения, уведомления и поиск;
- штатная авторизация через Keycloak по OpenID Connect;
- сохранение штатной бизнес-логики заявок;
- возможность получать исправления upstream и развивать собственный интерфейс.

Snipe-IT рассматривается как будущая интеграция и не входит в первоначальный этап.

## 2. Принципы

1. Не переписывать существующую бизнес-логику без доказанной необходимости.
2. Сначала использовать штатные настройки и механизмы расширения.
3. Перед удалением компонента установить все его backend-, frontend-, API-, job-, setting- и database-зависимости.
4. Не менять API-контракты, авторизацию и миграции без отдельного анализа.
5. Все изменения выполнять небольшими независимыми этапами.
6. Не считать компонент безопасным для удаления только потому, что его UI скрыт.
7. Для каждого этапа фиксировать diff, проверки и способ отката.

## 3. Этапы работ

### Этап 0. Воспроизводимая база
- Зафиксировать исходный commit stable 7.3.0.
- Подтвердить чистую установку и запуск.
- Сохранить перечень системных зависимостей и команд запуска.
- Зафиксировать исходное состояние тестов и известных ограничений.

**Результат:** воспроизводимая базовая установка без функциональных изменений.

### Этап 1. Архитектурная инвентаризация
- Проследить жизненный цикл заявки: модель, concerns, callbacks, services, policies, jobs, события, уведомления и поиск.
- Разобрать Chat/live chat и все его связи с Ticket, User, Group, permissions, GraphQL/REST и frontend.
- Разобрать AI по backend, frontend, GraphQL, routes, settings, migrations, jobs и провайдерам.
- Проверить Keycloak/OIDC: OmniAuth, routes, initializer, settings, callback, logout и mapping пользователя.
- Составить карту точек расширения и контрольных тестов.

**Результат:** карта зависимостей и перечень рисков; код не меняется.

### Этап 2. Решения по Chat и AI
Для каждого компонента разделить:
- функциональность, которую можно отключить настройкой;
- UI, который можно скрыть без удаления backend;
- код, который можно удалить после доказательства отсутствия зависимостей;
- общие механизмы, которые необходимо сохранить.

До завершения карты зависимостей ничего не удалять.

**Результат:** согласованный список файлов/узлов с обоснованием и тестами.

### Этап 3. Упрощение интерфейса
- Определить минимальную навигацию по ролям.
- Скрывать ненужные разделы штатными средствами, если это возможно.
- Для новых интерфейсных функций предпочитать Vue 3 + TypeScript.
- Учитывать существующие legacy-компоненты и не переносить их без необходимости.
- Соблюдать систему локализации Zammad; не редактировать `i18n/*.po` вручную.

**Результат:** минимальный интерфейс без нарушения основных сценариев поддержки.

### Этап 4. Keycloak
- Проверить текущую реализацию OIDC на stable.
- Подтвердить login/callback/logout, issuer, state/nonce, claims и mapping пользователя.
- Проверить создание и сопоставление пользователя, роли и обработку ошибок.
- Проверить конфигурацию на чистой установке.
- Не заменять штатный механизм авторизации без объективной причины.

**Результат:** документированный и протестированный сценарий Keycloak.

### Этап 5. Русификация и терминология
- Согласовать единый словарь терминов.
- Проверить пользовательские и агентские сценарии.
- Использовать штатные механизмы переводов.
- Не менять upstream translation files напрямую.

**Результат:** последовательная русскоязычная терминология.

### Этап 6. Будущая интеграция Snipe-IT
- Только после стабилизации базового HelpDesk.
- Рассматривать Snipe-IT как источник данных об активах.
- Предпочитать read-only интеграцию через отдельный service/adapter.
- Не смешивать жизненный цикл оборудования с жизненным циклом заявки.
- Не добавлять интеграцию в первоначальный объём работ.

## 4. Контрольные проверки

Минимальные сценарии регрессии:
- вход/выход и права доступа;
- создание, просмотр, обновление и закрытие заявки;
- назначение группы и исполнителя;
- изменение статуса и приоритета;
- комментарии и внутренняя заметка;
- история и аудит;
- вложения;
- уведомления;
- поиск;
- ограничения доступа между пользователями/организациями;
- фоновые задачи и события;
- GraphQL и REST сценарии, используемые соответствующими интерфейсами;
- вход через Keycloak и сопоставление существующего пользователя.

Для каждого изменяемого узла подобрать существующие RSpec/Vitest/system specs. Не заявлять о прохождении проверок, которые фактически не запускались.

## 5. Правила принятия решения об удалении

Перед удалением любого компонента:
1. Найти routes, controllers, models, concerns, services, policies и jobs.
2. Найти REST/GraphQL типы, queries, mutations, subscriptions и клиентские вызовы.
3. Найти настройки, feature guards, seeds и миграции.
4. Проследить callbacks, events, notifications, background jobs и связи с Ticket/User/Group.
5. Найти frontend routes, pages, components, composables, stores и generated types.
6. Определить общие узлы, используемые другими функциями.
7. Подготовить точный список файлов и тестов.
8. Удалять только после отдельного согласования.

## 6. Upstream-совместимость

- Сохранять историю изменений небольшими логическими коммитами.
- Не менять upstream-файлы без необходимости.
- Не делать массовый рефакторинг и переименование.
- Для каждого форк-изменения фиксировать причину и область влияния.
- Периодически сравнивать форк с upstream stable и разрешать конфликты осознанно.

## 7. Текущий статус

- Основа выбрана: stable 7.3.0.
- Рабочая ветка создана от commit `7cee3241bdea4029fa03d6f7f5addcd0873219ac`.
- На данном этапе добавляется только документация.
- Функциональный код, настройки, зависимости и миграции не меняются.
- Следующая контрольная точка: углублённая инвентаризация Chat, AI и Keycloak с точной картой зависимостей.


## 8. Журнал аудита и актуальные статусы

Фактический прогресс архитектурной инвентаризации ведётся отдельно в `docs/helpdesk/AUDIT_PROGRESS.md`. Перед продолжением аудита сверяться с этим журналом, чтобы не повторять работу и не выдавать незавершённые проверки за выполненные.

Технические соглашения upstream остаются в корневом `/AGENTS.md`; перед работой читать его и релевантные документы из `.dev/agent_docs/`. Правила форка находятся в `docs/helpdesk/AGENTS.md`.


## 9. Уточнённая последовательность архитектурного аудита

По результатам углублённого прохода Ticket перед переходом к отключению компонентов необходимо завершить:
- downstream transaction backends и side effects;
- сравнение REST и GraphQL поведения;
- frontend write clients;
- baseline RSpec в воспроизводимом окружении.

Фактические результаты и открытые задачи фиксируются в `docs/helpdesk/AUDIT_PROGRESS.md`. Текущая инвентаризация Ticket частичная: она подтверждает критические write paths и зависимости, но не является разрешением на удаление или изменение Ticket internals.

Перед началом каждой задачи coding agent обязан читать `/AGENTS.md` (symlink на `.dev/ai-agent-instructions.md`), затем релевантные документы `.dev/agent_docs/`, после этого `docs/helpdesk/AGENTS.md` и сверяться с `docs/helpdesk/AUDIT_PROGRESS.md`.


## 10. Дополнение по Ticket audit: side effects и frontend API

Углублённый статический проход подтвердил:
- TransactionDispatcher и sync/async backend architecture;
- scheduler-driven pending/escalation/auto-unassign;
- отдельные Article channel communication jobs;
- search permission constraints;
- merge workflow и desktop Vue GraphQL create/update clients.

Перед любым отключением Ticket-adjacent компонентов остаются обязательными:
1. runtime snapshot Settings/Scheduler из чистой установки;
2. инвентаризация legacy REST consumers и внешних интеграций;
3. аудит split/import/postmaster/attachments;
4. baseline backend и frontend tests.

До выполнения этих пунктов нельзя считать Ticket audit закрытым или утверждать, что какой-либо backend/job безопасно удалить. Текущие подтверждённые результаты и точные пути исходников ведутся в `docs/helpdesk/ARCHITECTURE.md` и `docs/helpdesk/AUDIT_PROGRESS.md`.


## 11. Уточнение плана после аудита вложений

Ticket audit продолжается до закрытия следующих технических границ:

1. **Store и attachments:** сохранить общую storage infrastructure (DB/File/S3), SHA-256 deduplication, reference-aware deletion, streaming downloads, preview и permission checks. Не удалять Store/provider/UploadCache как часть упрощения Ticket UI.
2. **UploadCache и API:** учитывать параллельные REST и GraphQL upload paths, ownership by current user/form id, authorization policies и frontend consumers.
3. **Article semantics:** сохранить inline cid: resolution, inline_attachments REST field, raw email attachments и search indexing constraints.
4. **Split/merge/import:** закончить call graph и тестовые сценарии переноса файлов, inline references, deduplication и cleanup; отдельно исследовать import mode и postmaster follow-up.
5. **Проверки:** выполнить backend, GraphQL, REST и frontend/system specs на воспроизводимой установке. Статический список spec paths не считается успешным прогоном.

Следующий подэтап — завершение split/import/postmaster и legacy REST consumers. До этого не переходить к физическому отключению Ticket-adjacent компонентов.


## 12. Уточнение плана: Split, Postmaster, Import и REST consumers

Перед завершением Ticket audit отдельно закрыть следующие потоки:

1. **Split:** рассматривать текущую реализацию как подготовку нового Ticket create form из Article, с авторизацией Global ID, копированием attachments через UploadCache и link_ticket_id. Не проектировать собственный split endpoint, пока не доказана необходимость.
2. **Incoming email:** сохранить последовательность Postmaster prefilters → Transaction (Ticket/Article/raw RFC822/attachments) → postfilters. Не отключать filters и не менять transaction boundary без тестов error-before-commit/error-after-commit.
3. **Attachment reference filter:** отличать удаление локальных img URL из HTML от удаления реальных MIME attachments. Проверить runtime registration и миграционное поведение настройки.
4. **Import mode:** считать global import_mode режимом системного импорта с отдельными правами и последствиями для Article update и preview generation. Разделять CSV Article import и сторонние migration connectors.
5. **UploadCache cleanup:** проверить schedule и Taskbar exclusions; не удалять cleanup job, пока не подтверждены жизненный цикл форм и временных файлов.
6. **REST compatibility:** составить полный inventory legacy frontend и внешних потребителей Article/attachment/upload endpoints до любых API removals.
7. **Verification:** запускать split shared examples, email parser/filter specs, import specs, UploadCache cleanup specs, REST request/policy specs и frontend tests. До выполнения не отмечать аудит завершённым.

Функциональный код по-прежнему не меняется на этапе аудита.


## 13. Уточнение плана: email threading, merge и REST compatibility

1. **Email follow-up:** при сохранении почтового канала учитывать Ticket number, Message-ID/MD5, References, In-Reply-To, subject matching, optional body/attachment lookup, auto-response и ticket_hook_position. Сохранить FollowUpPossibleCheck, FollowUpAssignment, FollowUpMerged и BounceFollowUpCheck, пока не доказано обратное.
2. **Merge:** считать штатной семантикой перенос существующих Article rows на target Ticket с сохранением Article IDs и Store ownership. Не копировать attachments при merge без отдельной причины; обязательно сохранять Mentions, Links, ExternalSync, history, realtime и разрешённые merged-ticket download paths.
3. **Split:** не путать с Merge: Split создаёт новую Article/Ticket context и копирует вложения через UploadCache; Merge переиспользует существующие Article rows.
4. **Legacy REST:** сохранить совместимость Article model и UploadCache endpoints до завершения полного inventory Backbone/CoffeeScript, mobile legacy и external API consumers. GraphQL для нового desktop UI не доказывает отсутствие REST dependencies.
5. **Cleanup job:** найти scheduler trigger для UploadCacheCleanupJob и проверить Taskbar exclusion на runtime. Не менять retention period без подтверждения продуктовых требований.
6. **Verification:** добавить отдельные тестовые сценарии follow-up threading, merged source downloads, Article/store references after merge, raw email attachments, legacy upload/delete and cleanup. Не отмечать эти проверки завершёнными до фактического запуска.


## 14. Результат сверки документации и уточнение аудита scheduler

- Перед дальнейшей работой использовать существующие `docs/helpdesk/AGENTS.md`, `ARCHITECTURE.md`, `AUDIT_PROGRESS.md` и `IMPLEMENTATION_PLAN.md`; новые дублирующие audit/architecture файлы не создавать.
- Корневой `AGENTS.md` — upstream symlink на `.dev/ai-agent-instructions.md`; сохранять symlink и применять ссылки на релевантные `.dev/agent_docs/*.md`.
- Текущий scope по `docs/helpdesk/AGENTS.md` остаётся документационным. Функциональные изменения не выполнять без отдельного согласования.
- UploadCache cleanup зарегистрирован в `db/seeds/schedulers.rb` как `UploadCacheCleanupJob.perform_now`, период — один месяц, active true, priority 2. Считать это seed default, не runtime state.
- Перед принятием решения об отключении cleanup получить runtime scheduler snapshot и запустить соответствующий job spec; проверить Taskbar form retention.
- Учитывать границы fallow: он покрывает Vue/TypeScript frontend, но не Ruby/CoffeeScript и не заменяет аудит REST consumers.


## 15. Уточнение плана: Store и importer attachments

1. Не отключать Store/HasAttachments как единый механизм: он является общим инфраструктурным слоем ApplicationModel и обслуживает Ticket, Knowledge Base, Taskbar drafts и другие возможные модели.
2. Сохранить Store::File SHA-256 dedup и reference-aware deletion. Любые изменения удаления должны учитывать, что несколько Store rows могут ссылаться на один бинарный файл.
3. Сохранить DB/FS/S3 provider abstraction, streaming download, checksum verification и file migration. Выбор storage_provider и S3 config нужно проверять в runtime, не по одному seed.
4. Сохранить KB rich-text CID pipeline, Answer/Content cleanup callbacks и clone_to_form, если Knowledge Base остаётся включённой.
5. Сохранить Taskbar form_id uploads и cleanup exclusion; это часть сохранения черновиков Ticket/Article.
6. Не открывать AI attachment API по произвольному Store ID. Повторить authorization цепочку через доступные Ticket messages и отображаемые attachments.
7. При оценке importer removal учитывать не только экраны Guided Setup, но и backend services, Sequencer units, legacy import routes и attachment download/inline processing. Повторный импорт и частичные ошибки требуют отдельной проверки.
8. Перед изменениями завершить inventory моделей HasAttachments и Store consumers; проверить merged source purge и Store reference integrity.
9. Верификация должна включать Store/Store::File/provider specs, KB attachment requests, Taskbar cleanup, AI ReadAttachment, importer attachments/inline images и Ticket Merge. До фактического запуска тесты остаются открытыми.


## 16. Уточнение плана: attachment ownership и безопасное удаление

1. Не считать глобальное подключение HasAttachments доказательством использования вложений моделью: cleanup по умолчанию выключен и включается через `attachments_cleanup!` либо собственный callback.
2. Сохранить разные lifecycle paths: KB Answer/Translation::Content используют generic cleanup; Ticket::Article удаляет оба Store owner namespaces собственным callback; Taskbar использует UploadCache/form_id.
3. При удалении Ticket учитывать `articles dependent: :destroy` и Article callback; при Merge исходные Article уже переназначены target и не принадлежат source Ticket.
4. До изменения Merge/delete логики добавить или выполнить regression coverage обычных attachments + raw RFC822 Store object через Merge, удаление source и удаление target.
5. Не менять Store provider code без fault-injection проверки последовательностей provider write / DB metadata / source delete. Эти операции не образуют единую транзакцию между PostgreSQL и DB/FS/S3.
6. Завершить полный owner inventory локальным поиском по checkout. GitHub code search без результатов не является подтверждением отсутствия дополнительных consumers.


## 17. Уточнение плана после REST и importer retry audit

1. Сохранить оба REST upload surfaces (`attachments` и `upload_caches`) до завершения inventory legacy/mobile/external consumers. Не считать наличие GraphQL upload mutations заменой REST.
2. Сохранить form ownership, creator attribution, policy checks и `form_id` при upload/clone flows.
3. Не менять importer attachment behavior до проверки retry/resume semantics всего sequencer, а не только отдельного unit.
4. Для Freshdesk/Kayako/OTRS отдельно проверить сценарий удаления старых attachments при count mismatch с последующей частичной ошибкой download и повторным запуском.
5. Для Zendesk проверить исчерпание пяти HTTP попыток, skipped action, HandleFailure и возобновление import sequence.
6. Count equality не использовать как гарантию целостности файлов; если потребуется менять fast skip, сначала определить стоимость сравнения remote metadata/checksum и совместимость importer.
7. Полный owner/consumer inventory выполнять локальным search по checkout на точном stable base; GitHub search по default branch и tree path listing не подтверждают отсутствие дополнительных usages.
8. Не менять функциональный код в рамках архитектурного аудита. После получения локального окружения сначала добавить/выполнить targeted regression tests, затем отдельно согласовать любые исправления.


## 18. Дополнительные требования после UploadCache/importer sequence audit

1. При любых изменениях UploadCache сохранять user-scoped поведение `attachments` и `destroy`, а также userless cleanup semantics.
2. Не обходить Pundit authorization в REST/GraphQL/controller/service paths; `remove_item` проверяет принадлежность Store row к form_id, но не заменяет authorization.
3. Сохранять Taskbar form_id lifecycle и месячную cleanup policy с исключением активных Taskbar form IDs.
4. Для `Service::UploadCache::Add` отдельно тестировать rollback после Store/provider writes: PostgreSQL transaction не гарантирует транзакционность внешнего provider.
5. Для Freshdesk/Kayako проверять восстановление после ошибки attachment unit, который выполняется после сохранения Article.
6. Для Zendesk отдельно проверять retry exhaustion, skipped action, HandleFailure и повторное выполнение nested Request → Add.
7. Не вводить общую retry policy, не изучив runner и ImportJob orchestration: sequence base только задаёт порядок units.
8. До локального полного inventory не удалять legacy REST endpoints, UploadCache code paths, importer units или HasAttachments concern.


## 19. Требования после ImportJob/Sequencer execution audit

1. Не считать `ImportJob.result` durable checkpoint: sequence mixin очищает result перед запуском, а statistics store сохраняет его периодически.
2. Не обещать resume с последнего ресурса/unit без подтверждения backend-specific cursor и persistence.
3. Сохранять различие `Import::IntegrationBase` и `Import::Base`: их reschedule defaults различаются.
4. Сохранять локальную семантику `HandleFailure` и `Skip::Action`; не заменять её общей retry policy без изучения всех unit chains.
5. Для importer изменений проверять оба исхода: пойманная ошибка с `action: :failed` и непойманное исключение, доходящее до ImportJob.
6. Для statistics проверять accumulator diff reset и периодическую запись result; не использовать её как подтверждение атомарности импорта.
7. OTRS рассматривать отдельно от Sequencer-based importers: threaded offsets и factory transactions требуют собственного аудита.
8. До локального runtime не отмечать ImportJob/Sequencer specs пройденными; чтение spec подтверждает только наличие сценариев.

## 20. Требования после OTRS/Freshdesk/Kayako/Zendesk importer audit

1. OTRS сохранять как отдельный importer path; не пытаться унифицировать его с Sequencer без отдельного обоснования.
2. При изменениях OTRS сохранять семантику threads, limit, offset, межпоточное распределение chunks и закрытие ActiveRecord connections.
3. Не считать OTRS offset durable checkpoint: это ручной параметр старта, если не доказано дополнительное persistence.
4. OTRS attachment reimport требует теста на сбой после удаления старого набора и до завершения записи нового набора.
5. Не считать равное количество attachments доказательством идентичности содержимого. При будущей переработке отдельно согласовать checksum/remote ID reconciliation, не менять поведение без анализа совместимости.
6. Для Kayako не скрывать attachment download errors: текущий sync rescue логирует исключение; любое изменение error propagation должно иметь regression tests и оценку влияния на full import.
7. Для Freshdesk сохранять page cycle/updated_since/skipped resource boundary semantics и проверять restart на границах циклов.
8. Для Zendesk отдельно тестировать общий incremental export retry и вложенный attachment Request retry; это разные уровни.
9. Для importer regression tests проверять remote/local attachment identity, не только count, и partial-failure recovery.
10. До полного inventory не удалять OTRS importer, legacy import endpoints или attachment factory paths.
