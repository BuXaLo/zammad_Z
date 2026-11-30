# Прогресс архитектурного аудита

**Репозиторий:** `BuXaLo/zammad_Z`  
**Рабочая ветка:** `helpdesk/stable-foundation`  
**База аудита:** `stable` / `7cee3241bdea4029fa03d6f7f5addcd0873219ac` (Zammad 7.3.0)  
**Область аудита:** только чтение исходников; функциональный код не менялся.

## Правила ведения

- Этот файл — журнал фактически выполненной работы, а не планируемых действий.
- После каждого законченного этапа обновлять статус, дату/commit источника, изученные файлы, выводы и незакрытые вопросы.
- Разделять подтверждённые факты, предварительные выводы и непроверенные гипотезы.
- Не отмечать тест как пройденный, если он не запускался.
- При изменении upstream base или переносе на другой stable commit указывать новую базу аудита.
- Перед любым удалением кода фиксировать конкретные пути, зависимости, тесты и согласованное решение.

## Связь с инструкциями агентов

Перед любой работой в репозитории обязательно читать корневой `/AGENTS.md` — это оригинальные инструкции Zammad. Они содержат технические соглашения и ссылки на `.dev/agent_docs/` (GraphQL, testing, migrations, frontend и code analysis).

Затем читать `docs/helpdesk/AGENTS.md` — правила форка. Наши инструкции дополняют корневые, а не заменяют их.

## Статус этапов

| № | Направление | Статус | Результат |
|---|---|---|---|
| 1 | Общая архитектура и карта слоёв | Частично | Подтверждены Rails layers, REST routes, GraphQL, legacy и Vue paths; полный runtime call graph не построен |
| 2 | Жизненный цикл Ticket | Частично (углублённый статический аудит) | Прослежены REST/GraphQL write paths, Vue create/update/merge clients, TransactionDispatcher/backends, schedulers, Article channel jobs, subscriptions, search access и merge; остаются runtime snapshot, legacy REST consumers и baseline tests |
| 3 | Chat | Частично | Изучены модели Chat/Session/Message, REST routes/controllers, legacy UI entry points и часть specs; Chat → Ticket trace не завершён |
| 4 | AI | Частично | Найдены модели/services/controllers/policies/routes и Ticket coupling; полный frontend/GraphQL/settings/migrations inventory не завершён |
| 5 | Keycloak / OIDC | Частично | Изучены auth routes, OmniAuth initializer/strategy, SessionsController concern и Authorization provider; Keycloak realm/claims/roles configuration не проверена |
| 6 | Контрольные тесты | Частично | Найдены отдельные Chat/Ticket/AI GraphQL specs и правила запуска; тесты не запускались, полный baseline не зафиксирован |
| 7 | Ticket attachments / Store / UploadCache | Частично (статический проход) | Изучены Store providers, SHA-256 deduplication, Article/raw mail, UploadCache, REST/GraphQL access, download policies и split attachment preparation; runtime/import/postmaster/REST consumers/tests остаются открыты |

## Выполнено в первичном проходе

### Общая архитектура
- Проверено дерево репозитория stable: 18 033 entries, tree не усечён.
- Подтверждены `app/models`, `app/services/service`, `app/controllers`, `app/graphql/gql`, `config/routes`, legacy assets и Vue desktop/mobile.
- Проверены корневые инструкции и upstream `.dev/agent_docs/testing.md`, `.dev/agent_docs/graphql_patterns.md`.

### Ticket
- `app/models/ticket.rb`
- `app/services/service/ticket/create.rb`
- `app/services/service/ticket/update.rb`
- `app/controllers/tickets_controller.rb`

### Chat
- `app/models/chat.rb`
- `app/models/chat/session.rb`
- `app/models/chat/message.rb`
- `app/controllers/chats_controller.rb`
- `app/controllers/chat_sessions_controller.rb`
- `config/routes/chat.rb`
- `config/routes/chat_session.rb`
- `spec/models/chat_spec.rb`
- `spec/models/chat/session_spec.rb`
- `spec/system/chat_spec.rb`
- `spec/lib/sessions/event/chat_agent_state_spec.rb`
- Найдены legacy chat UI controllers/views и шаблон `layout_ref/chat_to_ticket.jst.eco`.

### AI
- `app/models/ai/agent.rb`
- `app/models/ai/provider_connection.rb`
- `app/services/service/ai/feature/ai_agent.rb`
- `config/routes/ai_agent.rb`
- Найдены AI routes, models, services, policies, legacy UI, Vue components и ticket AI GraphQL specs.

### OIDC
- `config/routes/auth.rb`
- `config/initializers/omniauth.rb`
- `config/initializers/omniauth_openid_connect.rb`
- `lib/omni_auth/strategies/oidc_database.rb`
- `app/controllers/concerns/handles_oidc_authorization.rb`
- `app/models/authorization.rb`
- `app/models/authorization/provider/openid_connect.rb`
- `app/controllers/sessions_controller.rb`

## Основные предварительные выводы

1. Ticket — критическая центральная модель; создавать и обновлять заявки нужно через штатные services, policies, workflow и transaction.
2. Chat — отдельная подсистема с собственными моделями и realtime через Sessions; обнаружена UI-точка Chat → Ticket, требующая отдельной трассировки.
3. AI глубоко связан с Ticket (ai_agent_running, AI::StoredResult, ticket-related services/UI/GraphQL); удаление всего AI namespace опасно.
4. В stable есть общий OIDC database-backed OmniAuth provider с discovery, authorization code и опциональным PKCE. Готовность конкретной Keycloak-конфигурации пока не доказана.
5. Наличие тестов не равно прохождению тестов: запусков не было.

## Следующие задачи

- [ ] Проследить Chat → Ticket и все точки включения/выключения Chat.
- [ ] Составить AI feature matrix: agents, text tools, summary, OCR, translation, embeddings/vector DB, knowledge base, analytics и provider management.
- [ ] Проверить AI settings, seeds, migrations, generated types и GraphQL resolver/service связи.
- [ ] Проверить OIDC settings UI/schema, deployment configuration, claim mapping, роль/группы и login/logout scenarios.
- [ ] Составить список ключевых Ticket RSpec и system specs.
- [ ] Запустить базовые проверки в воспроизводимом локальном окружении; записать команды и результат.
- [ ] После завершения инвентаризации составить карту безопасного отключения/удаления с точными путями и тестами.

## История обновлений

| Дата | Изменение |
|---|---|
| 2026-11-30 | Создан первичный журнал архитектурного аудита; выполнен read-only проход по шести направлениям |
| 2026-11-30 | Углублён Ticket lifecycle: REST/GraphQL paths, policies, transaction dispatch и callbacks |
| 2026-11-30 | Прослежены transaction backends, scheduler/SLA, Article communication jobs, search, merge и Vue GraphQL clients; документация ARCHITECTURE/PLAN обновлена |
| 2026-11-30 | Углублён Ticket lifecycle: уточнено различие REST/GraphQL write paths, описаны callbacks, policies, transaction dispatch и набор baseline specs |
| 2026-11-30 | Выполнен статический аудит Ticket attachments / Store / UploadCache; обновлены ARCHITECTURE, AUDIT_PROGRESS и IMPLEMENTATION_PLAN; тесты не запускались |


## Этап 2. Углублённый аудит жизненного цикла Ticket — выполнен первичный проход

**Дата:** 2026-11-30  
**Источник:** `stable`, commit `7cee3241bdea4029fa03d6f7f5addcd0873219ac`.  
**Область:** чтение исходников и Git tree; функциональный код не менялся.

### Изученные основные файлы

- `app/models/ticket.rb`
- `app/models/ticket/article.rb`
- `app/models/concerns/has_transaction_dispatcher.rb`
- `app/models/concerns/checks_core_workflow.rb`
- `app/models/transaction.rb`
- `lib/transaction_dispatcher.rb`
- `app/models/ticket/sets_last_owner_update_time.rb`
- `app/models/ticket/triggers_subscriptions.rb`
- `app/models/ticket/enqueues_user_ticket_counter_job.rb`
- `app/models/ticket/article/triggers_subscriptions.rb`
- `app/models/ticket/article/enqueue_communicate_email_job.rb`
- `app/models/ticket/article/preserve_context_after_transaction.rb`
- `app/models/ticket/perform_changes.rb`
- `app/models/ticket/checklists.rb`
- `app/services/service/ticket/create.rb`
- `app/services/service/ticket/update.rb`
- `app/services/service/ticket/update/validator.rb`
- `app/services/service/ticket/update/validator/base.rb`
- `app/services/service/ticket/article/create.rb`
- `app/controllers/tickets_controller.rb`
- `app/controllers/concerns/creates_ticket_articles.rb`
- `app/policies/ticket_policy.rb`
- `app/policies/ticket/article_policy.rb`
- `app/graphql/gql/mutations/ticket/create.rb`
- `app/graphql/gql/mutations/ticket/update.rb`

### Подтверждённые выводы

1. Ticket model — центральный узел с множеством concerns, associations, validations и callbacks. Порядок callback modules значим и частично явно документирован комментариями в модели.
2. Ticket и Article имеют отдельные polymorphic associations с `AI::StoredResult`; удаление Ticket/Article уничтожает связанные stored results через dependent destroy.
3. REST и GraphQL write paths отличаются: REST `TicketsController` напрямую сохраняет Ticket и использует `CreatesTicketArticles`; GraphQL mutations вызывают `Service::Ticket::Create/Update` и Article service.
4. Create service выполняет Ticket + Article + tags + links в общем Transaction context; update service запускает validator chain и `with_lock`.
5. GraphQL update validators динамически собираются из descendants `Service::Ticket::Update::Validator::Base`; исключения validator namespace преобразуются в GraphQL error response.
6. `Transaction.execute` оборачивает ActiveRecord transaction, вызывает transaction dispatcher и откладывает PushMessages до фактического commit.
7. `HasTransactionDispatcher` пишет события create/update в EventBuffer через callbacks; dispatcher выполняет sync backends и планирует async `TransactionJob`.
8. Ticket subscriptions публикуют Ticket/checklist/link updates; Article subscriptions публикуют create/update/destroy. Article callbacks также инициируют коммуникационные jobs.
9. `TicketPolicy` и `Ticket::ArticlePolicy` — обязательные серверные точки авторизации; клиентские проверки не заменяют их.
10. В stable обнаружено более 200 Ticket-related spec/example paths по дереву `spec/`; выбраны базовые кандидаты ниже.

### Ключевые тесты для будущего baseline (не запускались)

- `spec/models/ticket_spec.rb`
- `spec/models/ticket/article_spec.rb`
- `spec/services/service/ticket/create_spec.rb`
- `spec/services/service/ticket/update_spec.rb`
- `spec/services/service/ticket/article/create_spec.rb`
- `spec/models/ticket/perform_changes_spec.rb`
- `spec/models/ticket/triggers_subscriptions_spec.rb`
- `spec/models/ticket/article/enqueue_communicate_email_job_spec.rb`
- `spec/lib/transaction_dispatcher_spec.rb`
- `spec/graphql/gql/mutations/ticket/create_spec.rb`
- `spec/graphql/gql/mutations/ticket/update_spec.rb`

### Уточнение предыдущей записи

Ранее в журнале было упрощённо сказано, что создание/обновление заявки проходит через `Service::Ticket::Create/Update`. Это верно для GraphQL mutations и service layer, но **не для REST `TicketsController`**: его create/update реализованы напрямую в controller и concern. Архитектурная документация теперь фиксирует оба пути отдельно.

### Что осталось

- [ ] Пройти все Ticket concerns и callbacks, включая triggers, escalations, merge/split, search indexing и history.
- [ ] Проследить конфигурацию Transaction backends и фактические downstream side effects.
- [ ] Сопоставить REST и GraphQL поведение по permissions, article types, attachments, time accounting, notifications и errors.
- [ ] Проверить frontend write clients для legacy REST и Vue GraphQL.
- [ ] Запустить baseline specs в локальном воспроизводимом окружении (сейчас тесты не запускались).
- [ ] Дополнить карту migrations/settings/jobs и destructive/dependent associations.

### Статус этапа

Ticket lifecycle: **частично исследован; основные write paths, authorization, transaction dispatch и ключевые tests inventory подтверждены.** Не считать аудит Ticket завершённым до закрытия открытых задач выше.


## Этап 3. Transaction side effects, search/merge и Vue write clients — статический проход выполнен

**Дата:** 2026-11-30  
**Источник:** `stable`, commit `7cee3241bdea4029fa03d6f7f5addcd0873219ac`.  
**Изменения:** только документация; функциональный код, настройки и миграции не менялись.

### Изученные исходники

- `lib/transaction_dispatcher.rb`
- `app/models/transaction.rb`
- `app/models/transaction/trigger.rb`
- `app/models/transaction/time_based_trigger.rb`
- `app/models/transaction/notification.rb`
- `app/models/transaction/signature_detection.rb`
- `app/models/transaction/clearbit_enrichment.rb`
- `app/models/transaction/cti_caller_id_detection.rb`
- `app/jobs/transaction_job.rb`
- `app/models/concerns/has_transaction_dispatcher.rb`
- `app/models/ticket/triggers_subscriptions.rb`
- `app/models/ticket/article/triggers_subscriptions.rb`
- `app/models/ticket/article/enqueue_communicate_email_job.rb`
- `app/models/ticket/article/enqueue_communicate_facebook_job.rb`
- `app/models/ticket/article/enqueue_communicate_sms_job.rb`
- `app/models/ticket/article/enqueue_communicate_telegram_job.rb`
- `app/models/ticket/article/enqueue_communicate_whatsapp_job.rb`
- `app/jobs/ticket_article_communicate_email_job.rb`
- `app/models/ticket/search.rb`
- `app/models/ticket/search_index.rb`
- `app/models/ticket/escalation.rb`
- `app/models/ticket/merge_history.rb`
- `app/services/service/ticket/merge.rb`
- `app/models/ticket.rb` (pending, escalation, auto-unassign, merge, trigger execution)
- `db/seeds/settings.rb`
- `db/seeds/schedulers.rb`
- `db/seeds/triggers.rb`
- `app/frontend/shared/entities/ticket/composables/useTicketCreate.ts`
- `app/frontend/shared/entities/ticket/composables/useTicketEdit.ts`
- `app/frontend/shared/entities/ticket/graphql/mutations/create.api.ts`
- `app/frontend/shared/entities/ticket/graphql/mutations/update.api.ts`
- `app/frontend/shared/entities/ticket/graphql/mutations/merge.api.ts`
- `app/frontend/apps/desktop/pages/ticket/components/TicketCreate/TicketCreateContent.vue`
- `app/graphql/gql/mutations/ticket/create.rb`
- `app/graphql/gql/mutations/ticket/update.rb`
- `app/graphql/gql/mutations/ticket/merge.rb`
- `app/frontend/apps/desktop/pages/ticket/graphql/queries/ticketHistory.graphql`

### Новые подтверждённые выводы

1. TransactionDispatcher получает backend classes из Settings areas Sync/Async. Sync backends выполняются при dispatch; async backends планируются через `TransactionJob` в after_commit.
2. В `db/seeds/settings.rb` найдены шесть исходных backend registrations: Trigger, Notification, SignatureDetection, ClearbitEnrichment, CtiCallerIdDetection, TimeBasedTrigger. Это seed defaults, не фактический runtime snapshot.
3. PushMessages доставляются через after_commit, чтобы не допустить refetch до фиксации транзакции.
4. Ticket Trigger проверяет условия и вызывает `perform_changes`; есть защита от циклов и рекурсивных повторов.
5. Time-based triggers обслуживают reminder/escalation/escalation_warning. Schedulers по seed: pending 15 мин, escalation 5 мин, auto-unassign 10 мин.
6. Article после commit ставит отдельные communication jobs для email, Facebook, SMS, Telegram и WhatsApp. Email job имеет delivery status/retry flow; после превышения retry threshold создаёт системную заметку и меняет state.
7. Merge переносит Article, mentions, links, ExternalSync references, историю и realtime updates; это отдельный доменный workflow, не массовый update foreign key.
8. Ticket search включает permission-aware условия для agent/customer, фильтрацию internal Article и search-index/SQL paths. Search index включает Ticket/Article/tags/mentions/checklist/attachments с payload cap.
9. Desktop Vue create и update используют GraphQL mutation clients через shared composables, а backend mutations делегируют в Service::Ticket::Create/Update.
10. REST `TicketsController` остаётся отдельным legacy/external path. Потребители REST и legacy frontend ещё не инвентаризированы.

### Дополненные spec inventory (не запускались)

- `spec/lib/transaction_dispatcher_spec.rb`
- `spec/models/concerns/has_transaction_dispatcher_spec.rb`
- `spec/models/ticket/triggers_subscriptions_spec.rb`
- `spec/models/ticket/article/enqueue_communicate_email_job_spec.rb`
- `spec/models/ticket/escalation_examples.rb`
- `spec/models/ticket/search_spec.rb`
- `spec/graphql/gql/mutations/ticket/merge_spec.rb`

В этих spec статически просмотрены сценарии: backend class resolution, isolation UserInfo, subscriptions, email enqueue/no-op conditions, SLA calculations, search access and merge permission/domain rules. Выполнение не производилось.

### Обновлённые открытые задачи

- [ ] Получить runtime snapshot Settings и Scheduler из чистой установки stable.
- [ ] Проверить все transaction backend classes, adapter registration, retry policy и очереди.
- [ ] Инвентаризировать REST consumers, legacy frontend и внешние интеграции.
- [ ] Завершить split ticket и import mode.
- [ ] Проверить mail/postmaster follow-up и полный attachment/storage lifecycle.
- [ ] Сопоставить REST/GraphQL errors, permissions, attachment upload, time accounting и notification behavior.
- [ ] Запустить baseline backend RSpec и frontend unit/system tests в воспроизводимой среде.

### Статус

Ticket lifecycle: **основные доменные и side-effect цепочки изучены статически; аудит остаётся частичным до runtime snapshot, legacy REST consumer map и выполнения baseline tests.**


## Этап 4. Ticket attachments / Store / UploadCache — статический проход

**Дата:** 2026-11-30  
**Источник:** helpdesk/stable-foundation / stable 7.3.0. Только чтение исходников и Git tree; функциональный код не менялся, тесты не запускались.

### Изученные файлы

- app/models/store.rb, app/models/store/file.rb, app/models/store/object.rb
- app/models/store/provider/db.rb, app/models/store/provider/file.rb, app/models/store/provider/s3.rb
- app/models/application_model/has_attachments.rb, app/models/ticket/article.rb, app/models/ticket/article/assets.rb
- app/models/concerns/can_clone_attachments.rb, lib/upload_cache.rb, app/services/service/upload_cache/add.rb
- app/controllers/attachments_controller.rb, app/controllers/upload_caches_controller.rb, app/controllers/ticket_articles_controller.rb
- app/controllers/application_controller/has_download.rb, app/controllers/application_controller/has_download/download_file.rb, app/controllers/application_controller/has_download/store_file_body.rb
- app/policies/store_policy.rb, app/policies/upload_cache_policy.rb, app/policies/controllers/attachments_controller_policy.rb
- app/graphql/gql/types/stored_file_type.rb, upload input types, app/graphql/gql/queries/ticket/attachments.rb, app/graphql/gql/mutations/form/upload_cache/add.rb
- app/models/form_updater/concerns/applies_split_ticket_article.rb, app/controllers/concerns/clones_ticket_article_attachments.rb, app/services/service/ticket/merge.rb
- Routes: config/routes/attachments.rb, config/routes/upload_cache.rb

### Подтверждённые выводы

1. Store — метаданные/владелец файла; Store::File — SHA-256-addressed content. Одинаковое содержимое дедуплицируется, физический объект удаляется только после удаления последней Store reference.
2. Подтверждены storage providers DB, File и S3. File provider хранит данные под storage/fs с правами 0600; provider selection управляется storage_provider. Это не runtime snapshot и не подтверждение настроек конкретной инсталляции.
3. Article хранит обычные attachments и raw email в разных Store object namespaces. Article destroy удаляет оба набора через callbacks.
4. HTML cid: inline refs преобразуются в download URLs; REST contract сохраняет отдельный inline_attachments field. Вложения также индексируются с лимитами и фильтрами.
5. UploadCache — временный Store owner по form id, scoped по current user. Add service авторизует копируемые attachments; REST и GraphQL upload paths сосуществуют.
6. Split FormUpdater копирует исходные Article attachments в form cache, формирует rich-text body с cache URLs и применяет link_ticket_id. Это не простое перепривязывание файлов.
7. Download path проверяет owner policy, Article/Ticket ownership и attachment membership; выдача поддерживает streaming, inline/attachment disposition, preview, CSP и nosniff.
8. GraphQL Ticket attachments использует Article list с current user и исключает inline/original-format files, дедуплицируя по Store::File.
9. Merge service проверяет права на обе заявки и делегирует merge_to; storage-reference behavior в merge ещё требуется покрыть явными тестовыми сценариями.

### Открытые вопросы

- [ ] Проверить runtime storage_provider, настройки preview/attachment limits и scheduler cleanup на чистой установке.
- [ ] Проследить все consumers REST upload/download routes в legacy frontend и внешних integrations.
- [ ] Завершить split backend mutation/registry call graph и проверить split attachments, inline Content-ID и cleanup form cache.
- [ ] Проверить import mode: importer attachment factories, raw mail, сохранение/обновление Article и пропуск preview generation.
- [ ] Проследить postmaster follow-up и Channel::Filter::AttachmentReferenceRemove для inline reference cleanup.
- [ ] Проверить merge: Store rows, shared Store::File references, source ticket/article retention и download links после merge.
- [ ] Проследить все consumers Store за пределами Ticket: Knowledge Base, AI read_attachment, user/profile assets и прочие модели с HasAttachments.
- [ ] Запустить перечисленные Store/UploadCache/Article/REST/GraphQL/system specs в локальном воспроизводимом окружении.

### Статус

Attachment/storage: **основная модель хранения, upload cache, REST/GraphQL access и Article/split attachment paths статически изучены; аудит остаётся частичным до runtime snapshot, REST consumer inventory, import/postmaster/merge edge cases и тестов.**


### Дополнение к этапу 4 — Split / Postmaster / Import / cleanup

**Дополнительно изучено:**

- app/frontend/shared/entities/ticket-article/action/plugins/split.ts — Desktop Split action и URL ticket create.
- app/models/form_updater/updater/ticket/create.rb — подключение AppliesSplitTicketArticle к Ticket create form updater.
- app/models/form_updater/concerns/applies_split_ticket_article.rb — Global ID authorization, upload cache authorization, cloning attachments, перенос полей и link_ticket_id.
- spec/models/form_updater/concerns/applies_split_ticket_article_examples.rb — существующие shared examples для split/attachments/security (не запускались).
- app/models/channel/email_parser.rb, app/models/channel/email_parser/content_parser.rb, app/models/channel/email_parser/attachment_parser.rb — pre/post filters, transaction boundary, Ticket/Article/raw mail и MIME attachment creation.
- app/models/channel/filter/attachment_reference_remove.rb и spec/models/channel/filter/attachment_reference_remove_spec.rb — удаление локальных attachment img references из входящего HTML body; MIME files не удаляются.
- db/migrate/20260729000001_setting_postmaster_filter_attachment_reference_remove.rb — регистрация prefilter на уже инициализированных инсталляциях.
- app/services/service/system/import/run.rb, app/graphql/gql/mutations/system/import/start.rb, app/controllers/ticket_articles_controller.rb — global import_mode, background import entry points и CSV Article import guard.
- app/jobs/upload_cache_cleanup_job.rb — удаление UploadCache Store rows старше месяца, кроме Taskbar form IDs.
- app/frontend/shared/composables/form/useCheckBodyAttachmentReference.ts — frontend confirmation при упоминании вложений без добавленных файлов.
- app/frontend/shared/components/Form/fields/FieldEditor/composables/useAttachments.ts и desktop ticketAttachments query/composable — editor uploads и GraphQL sidebar consumer.

**Новые подтверждённые выводы:**

1. Split action ведёт в Ticket create form с splitTicketArticleId; отдельной операции «разделить существующий Ticket» на этом пути не обнаружено. FormUpdater разрешает Article Global ID с agent_read_access, клонирует файлы в UploadCache, переносит ticket/article fields, исключает owner_id и устанавливает link_ticket_id.
2. Существующие shared examples уже покрывают важные split attachment/security cases, включая inline Content-ID и чужой form cache. Их выполнение остаётся обязательной проверкой.
3. Email parser запускает prefilters до Transaction, внутри транзакции создаёт/находит Ticket, Article, raw RFC822 copy и Store attachments, затем выполняет postfilters после commit. Ошибки до и после commit обрабатываются по-разному.
4. AttachmentReferenceRemove удаляет только локальные img URL references из HTML тела входящего письма; он не удаляет MIME attachments. Настройка добавляется миграцией только для уже инициализированных систем; runtime setting не снимался.
5. Import mode глобально включается System::Import::Run. Он разрешает расширенный Article update, нужен CSV Article import и отключает Store preview generation. Интеграционные import connectors и CSV import — разные потоки.
6. UploadCacheCleanupJob удаляет cache Store старше месяца, исключая form IDs из Taskbar. Расписание запуска пока не проверено.
7. Legacy REST Article endpoints содержат не только CRUD, но и import, attachment/raw mail download, attachment clone, retry security processing и retry WhatsApp media. Удалять их как «старый API» без consumer inventory нельзя.

**Оставшиеся задачи:**

- [ ] Найти и перечислить все вызовы REST Article/attachment/upload cache в legacy frontend (включая Backbone/CoffeeScript) и публичные интеграционные контракты.
- [ ] Проверить registry/registration и фактические runtime values Postmaster::PreFilter/PostFilter, включая attachment reference filter.
- [ ] Проверить job schedule UploadCacheCleanupJob на чистой установке и наличие активных Taskbar form IDs.
- [ ] Проверить importer implementations: CSV Article import и Freshdesk/Kayako/OTRS/Zendesk import connectors отдельно; установить, как каждый переносит raw mail/attachments.
- [ ] Проверить follow-up matching и threading (Message-ID, In-Reply-To, References, configured search-in) с вложениями и повторными письмами.
- [ ] Проверить split/merge attachment behavior на реальных RSpec/system runs; shared examples пока только прочитаны.
- [ ] Получить runtime snapshot storage_provider, import_mode, postmaster filters и scheduler.
- [ ] Запустить соответствующие specs в локальном окружении.


### Дополнение к этапу 4 — follow-up, merge storage semantics и legacy REST

**Дополнительно изучено:**

- app/models/channel/filter/follow_up_check.rb, follow_up_possible_check.rb, follow_up_assignment.rb, follow_up_merged.rb, bounce_follow_up_check.rb.
- app/models/channel/email_parser.rb — Message-ID generation, pre/post filters, Article/raw mail/attachments transaction path.
- db/seeds/settings.rb — postmaster_follow_up_search_in и filter registrations.
- app/models/ticket.rb — Ticket#merge_to, Article reassignment, mentions, links, ExternalSync, history и EventBuffer.
- app/services/service/ticket/merge.rb и app/graphql/gql/mutations/ticket/merge.rb — service/API boundary.
- app/controllers/ticket_articles_controller.rb — legacy REST endpoints и policies.
- app/assets/javascripts/app/models/ticket_article.coffee, app/assets/javascripts/app/controllers/ticket_zoom/article_new.coffee, sidebar_article_attachments.coffee — legacy REST model, upload/delete cache calls и sidebar rendering.
- app/jobs/upload_cache_cleanup_job.rb и spec/jobs/upload_cache_cleanup_job_spec.rb — cleanup algorithm и существующие примеры (не запускались).

**Новые подтверждённые выводы:**

1. Follow-up resolution не сводится к Message-ID. Сначала используется Ticket number в subject; дополнительные источники управляются postmaster_follow_up_search_in (body, text/html/text/plain attachments, References/In-Reply-To, subject+references). Для Message-ID используется MD5 lookup по Article.message_id_md5.
2. References lookup имеет особое поведение: для auto-response и ticket_hook_position=none он включается независимо от обычного checkbox; subject_references дополнительно сравнивает нормализованный subject с первой Article найденного Ticket.
3. FollowUpPossibleCheck учитывает group policy закрытой заявки и может превратить follow-up в новый Ticket. FollowUpMerged перенаправляет ответ с merged Ticket на target; BounceFollowUpCheck пытается восстановить исходный Message-ID из приложенного RFC822.
4. Если Message-ID отсутствует, EmailParser генерирует стабильный ID из MD5 raw message и sender domain, чтобы одинаковое письмо можно было сопоставить повторно.
5. Merge не копирует Article и не переносит Store records: source Article rows массово получают target ticket_id, сохраняя Article IDs. Поэтому их обычные и raw mail Store records остаются валидны без физического копирования/перепривязки файлов. Split устроен иначе — копирует content в UploadCache для новой Article.
6. Merge дополнительно переносит Mentions, Links, ExternalSync, обновляет article_count/history/state, публикует realtime и EventBuffer события. Attachment download допускает merged source Ticket ID, затем авторизует реального владельца Article.
7. Legacy frontend реально использует REST: App.TicketArticle resource, UploadCache POST/DELETE и Article attachment sidebar. Это подтверждает, что REST нельзя убирать только на основании GraphQL usage в новом desktop frontend.
8. UploadCache cleanup spec проверяет удаление трёх просроченных Store rows и сохранение cache entry, связанной с Taskbar; тест не запускался. Schedule registration ещё не найден.

**Открытые задачи:**

- [ ] Найти scheduler registration/trigger для UploadCacheCleanupJob; не выводить периодичность из имени job.
- [ ] Дособрать legacy REST consumers: все вызовы Article CRUD, attachment/raw download, upload cache, clone attachment, CSV import и динамически собранные API URLs.
- [ ] Проверить мобильный legacy frontend и публичные интеграционные API consumers отдельно.
- [ ] Проверить Postmaster filter settings на runtime clean install и фактическую последовательность с настройками/адаптерами.
- [ ] Запустить follow_up_check/follow_up_possible/merged/bounce specs, email_parser specs, ticket merge specs, REST controller/policy specs, UploadCache cleanup specs и frontend split/attachment tests.
- [ ] Проверить merge edge cases с raw email, duplicate Store::File references, download links, realtime и external sync в runtime tests.


## Этап 5. Повторная сверка существующей документации и scheduler — 2026-11-30

**Цель:** перед продолжением аудита проверить существующие инструкции/архитектурные материалы проекта и не создавать параллельные документы.

### Прочитанные документы

- `AGENTS.md` — symlink на `.dev/ai-agent-instructions.md`; upstream architecture overview, каталог слоёв, команды, ссылки на agent docs и CodeGraph policy.
- `.dev/agent_docs/code_analysis.md` — fallow scope, автоматические hooks, ограничения анализа и безопасный dead-code workflow.
- `docs/helpdesk/AGENTS.md` — правила форка и ограничение текущего этапа: только документационные изменения.
- `docs/helpdesk/ARCHITECTURE.md`, `AUDIT_PROGRESS.md`, `IMPLEMENTATION_PLAN.md` — существующая архитектурная карта, журнал и план.

### Результат инвентаризации документации

- Существующие материалы форка уже содержат нужные три рабочих документа и отдельные правила агента. Других markdown-файлов аудита/архитектуры по именам в `docs/`, `doc/` и `.dev/` не обнаружено.
- Новые параллельные ARCHITECTURE/AUDIT документы не создавались.
- Корневой AGENTS symlink сохранён; upstream instructions не изменялись.
- Ветка не содержит `.codegraph/`; CodeGraph не запускался и не инициализировался.
- В журнале исправлены одну случайную буквальную последовательность `\\n` в markdown-таблицах, возникших при предыдущей записи документации.

### Scheduler / UploadCache

Изучены `db/seeds/schedulers.rb`, `app/models/scheduler.rb`, `app/jobs/upload_cache_cleanup_job.rb`, `spec/jobs/upload_cache_cleanup_job_spec.rb`.

Подтверждено по исходникам:

1. Scheduler seed регистрирует `UploadCacheCleanupJob.perform_now` как «Delete old upload cache entries.» с периодом один месяц, priority 2 и active true.
2. Это seed default, а не снимок реально работающей установки. Runtime Scheduler row, last_run, status и возможные администраторские изменения не проверялись.
3. Job удаляет UploadCache Store rows старше месяца, кроме form IDs, сохранённых в Taskbar; работает пакетами и безопасно завершает работу при отсутствии Store::Object UploadCache.
4. Spec содержит проверки очистки трёх устаревших записей, сохранения Taskbar cache entry и отсутствующего UploadCache object. Тесты не запускались.
5. В scheduler seed также подтверждены интервалы Ticket pending 15 min, escalation 5 min, auto-unassign 10 min, Channel.fetch_async 30 sec и ImportJob.start_registered 1 hour; это defaults, не runtime values.

### Важные ограничения и дальнейшие задачи

- [ ] Получить runtime snapshot Scheduler/Settings на чистой установке, если доступно воспроизводимое окружение; seed values не считать доказательством runtime state.
- [ ] Продолжить полный inventory REST consumers, включая mobile legacy и external API consumers.
- [ ] Завершить Store consumers вне Ticket (модели, использующие HasAttachments/Store, AI/Knowledge Base и другие домены) через исходники и call graph.
- [ ] Проверить importer implementations и их attachment/raw mail behavior.
- [ ] Запустить UploadCache cleanup, Postmaster, follow-up, merge, REST и frontend tests в локальном окружении; запусков в этом этапе не было.

**Статус:** документационный inventory завершён для имеющихся инструкций; scheduler registration UploadCacheCleanupJob найден статически. Runtime и тестовые проверки остаются открытыми.


## Этап 6. Store consumers, storage providers и importer attachments — 2026-11-30

**Объём:** статически прослежены общая модель Store, бинарное хранение, lifecycle вложений, Knowledge Base, Taskbar, AI read tool, search indexing, GraphQL ticket attachments и механизмы вложений в OTRS/Freshdesk/Kayako/Zendesk importers.

### Прочитанные исходники

- `app/models/application_model.rb`, `app/models/application_model/has_attachments.rb` — глобальный concern HasAttachments.
- `app/models/store.rb`, `app/models/store/file.rb`, `app/models/store/object.rb` — metadata, content dedup, lifecycle.
- `app/models/store/provider/db.rb`, `file.rb`, `s3.rb`, `s3/config.rb`, `s3/upload.rb` — физические providers и streaming.
- `app/controllers/application_controller/has_download/store_file_body.rb`, `attachments_controller.rb`, `knowledge_base/answer/attachments_controller.rb`, `upload_caches_controller.rb` — download/upload paths.
- `lib/upload_cache.rb`, `app/jobs/upload_cache_cleanup_job.rb`, `app/services/service/upload_cache/add.rb`, GraphQL UploadCache mutations — temporary upload flow.
- `app/models/knowledge_base/answer.rb`, `knowledge_base/answer/translation/content.rb`, `concerns/has_rich_text.rb` — KB normal/rich-text/inline attachments.
- `app/models/taskbar.rb`, `taskbar/has_attachments.rb` — persisted draft uploads.
- `app/services/service/ai/tool/read_attachment.rb`, reader classes, `app/graphql/gql/queries/ticket/attachments.rb` — AI and GraphQL attachment access.
- `app/models/ticket/article.rb`, `concerns/can_clone_attachments.rb`, `concerns/can_lookup_search_index_attributes_with_attachments.rb` — Ticket attachment lifecycle, cloning and indexing.
- OTRS `lib/import/otrs/article/attachment_factory.rb`; Freshdesk/Kayako attachment and inline-image units; Zendesk comment attachment sequencer units.

### Подтверждённые результаты

1. HasAttachments включён в базовый ApplicationModel. Но cleanup не универсален: удаление включается моделью через `attachments_cleanup!` или отдельным callback. Не делать вывод, что каждый наследник хранит attachments.
2. Ticket::Article вручную удаляет Store object `Ticket::Article` и raw email object `Ticket::Article::Mail` в after_destroy. Merge сохраняет Article IDs, поэтому эти Store references сохраняются. Удаление исходных Article после merge потенциально затрагивает вложения; это требует dedicated tests и проверки, что merged source Articles не уничтожаются преждевременно.
3. KnowledgeBase::Answer и Translation::Content включают attachments_cleanup!. Rich-text inline CID attachments создаются/сопоставляются отдельно, удаляются при исчезновении из body; обычные UploadCache uploads переносятся при save. KB endpoints также позволяют clone_to_form.
4. Taskbar attachments — UploadCache, связанный с form_id. При уничтожении Taskbar cache очищается; cleanup job сохраняет form IDs, которые ещё используются Taskbar.
5. Store::File deduplicates binary content по SHA-256. Store metadata rows могут делить один Store::File. Удаление Store row не должно удалять binary content, пока существуют другие references.
6. Provider abstraction поддерживает DB, filesystem и S3. Store::File предоставляет streaming, bytesize, checksum verification и migration между providers. S3 использует multipart upload для файлов выше max_chunk_size.
7. Download streaming не буферизует весь файл. AI read tool проверяет доступ через Ticket messages и attachment list; GraphQL ticketAttachments использует permission-aware Article list и исключает inline/original-format attachments.
8. Search indexing вложений ограничен ignored types/extensions, per-file size и общим payload limit.
9. Importers пишут вложения напрямую в Store: OTRS декодирует Base64; Freshdesk/Kayako скачивают файлы параллельно; Zendesk использует sequencer attachment units. Inline images проходят отдельный download/sanitize pipeline.
10. Freshdesk/Kayako/Zendesk используют количество attachments как часть fast skip check и удаляют существующие non-inline attachments перед повторной синхронизацией, если counts отличаются. Это требует сценариев partial failure/retry; равное количество не доказывает идентичность содержимого.

### Открытые задачи

- [ ] Проверить полный список моделей, реально использующих HasAttachments/attachments_cleanup!, не ограничиваться подтверждёнными KB/Ticket/Taskbar примерами.
- [ ] Проверить удаление merged source Ticket/Article и сохранность Store references при purge/history cleanup.
- [ ] Проверить concurrency и rollback между Store metadata и DB/FS/S3 provider writes/deletes.
- [ ] Проверить S3/FS/DB provider behavior и Store::File dedup/reference deletion на соответствующих specs; ничего не запускалось.
- [ ] Проверить importer partial failure/retry, inline images и attachment count shortcut отдельными specs.
- [ ] Дособрать REST consumers для mobile legacy и external integrations.
- [ ] Получить runtime storage_provider, S3 configuration status, Scheduler и Settings на чистой установке.
- [ ] Запустить Store, provider, KB attachments, AI ReadAttachment, importer attachment и Ticket merge specs.

**Ограничения:** GitHub code search не дал пригодного индексированного результата для этой ветки; inventory получен чтением tree и исходников. Это подтверждённые пути, но не доказательство исчерпывающего поиска всех Store consumers. Функциональные изменения и тестовые запуски не выполнялись.


## Этап 7. Attachment ownership, Merge retention и provider failure boundaries — 2026-11-30

**Цель:** уточнить, какие модели действительно включают автоматическую очистку, как удаление Ticket влияет на вложения и какие границы транзакционности есть у provider operations.

### Прочитанные исходники и тесты

- `app/models/application_model/has_attachments.rb`, `application_model.rb` — глобальный concern, default cleanup false, opt-in callback и attachments buffer.
- `app/models/ticket.rb`, `ticket/article.rb`, `ticket/merge_history.rb`, `services/service/ticket/merge.rb` — dependent Article destruction, custom Store cleanup, Merge semantics.
- `app/models/knowledge_base/answer.rb`, `knowledge_base/answer/translation.rb`, `knowledge_base/answer/translation/content.rb`, `concerns/has_rich_text.rb` — KB owner records и rich-text cleanup.
- `app/models/taskbar.rb`, `taskbar/has_attachments.rb`, `ai/stored_result.rb` — Taskbar UploadCache и AI stored result.
- `app/models/store.rb`, `store/file.rb`, DB/FS/S3 providers — reference lifecycle и provider sequencing.
- `spec/models/store_spec.rb`, `store/file_spec.rb`, `spec/graphql/gql/mutations/ticket/merge_spec.rb`, `spec/system/ticket/zoom/merge_spec.rb`, `spec/models/concerns/can_clone_attachments_spec.rb` — существующие regression coverage.

### Подтверждённые результаты

1. HasAttachments включён в ApplicationModel глобально, но `attachments_cleanup` default false. Автоматический after_destroy cleanup выполняется только после явного `attachments_cleanup!`.
2. В проверенных KB моделях opt-in есть у Answer и Translation::Content. У Translation content уничтожается через dependent destroy; Content очищает собственные Store rows. Rich-text concern отдельно создаёт CID files, подбирает non-inline UploadCache uploads и удаляет неиспользуемые inline CID attachments после save.
3. Ticket::Article использует собственный after_destroy callback `store_delete`, который удаляет Store owner `Ticket::Article` и raw message owner `Ticket::Article::Mail`. У Ticket связь articles имеет dependent destroy.
4. Уточнена семантика Merge: source Ticket остаётся в БД в merged state. Существующие Article переносятся через update_all на target Ticket; их IDs не меняются. Служебная merge Article создаётся отдельно на source. Поэтому последующее удаление source Ticket не должно затрагивать перенесённые Article, так как они больше не принадлежат ему.
5. Проверенные Merge specs не проверяют явно вложения/raw .eml/Store::File integrity при Merge и последующем source deletion. Это отдельный пробел тестового покрытия, не доказательство существующей ошибки.
6. Store::File.add и Store::File.move выполняют операции с внешним provider и DB metadata последовательностями, не общей распределённой транзакцией. Возможные orphan/partial states требуют fault-injection или повторного запуска specs.
7. Store и Store::File specs уже содержат coverage dedup, reference-aware deletion, move и checksum repair. В этой сессии они не запускались.
8. GitHub code search для точечных строк не вернул результатов (поисковый индекс недоступен/не дал matches); поэтому полный перечень всех моделей с `attachments_cleanup!` пока не объявляется исчерпывающим. Установлены конкретные подтверждённые owners, перечисленные выше.

### Открытые задачи

- [ ] Составить исчерпывающий inventory всех явных `attachments_cleanup!` и прямых Store callbacks через локальный ripgrep/CodeGraph в рабочем checkout; GitHub search не считать доказательством отсутствия usages.
- [ ] Добавить/проверить regression сценарий: Ticket с обычным attachment и raw .eml → Merge → destroy source Ticket → оба Store owners у исходной Article сохранены и доступны на target.
- [ ] Проверить удаление target Ticket и фактическую очистку всех перенесённых Article attachments, учитывая shared Store::File references.
- [ ] Проверить Store::File.add fault points: provider write success + DB create failure; verify read failure; dedup race.
- [ ] Проверить Store::File.move fault points: target write failure, DB provider update failure, source delete failure, retry semantics.
- [ ] Завершить REST consumers/mobile inventory и importer partial failure/retry audit.
- [ ] Запустить релевантные RSpec после получения подходящего локального окружения; пока тесты не запускались.

**Ограничения:** анализ статический по исходникам GitHub. Локальный checkout, ripgrep, runtime DB/provider и выполнение RSpec в этом проходе недоступны/не выполнялись. Функциональный код не менялся.


## Этап 8. REST attachment endpoints и importer retry semantics — 2026-11-30

**Объём:** read-only проверка REST routes/controllers, legacy Ticket attachment sidebar и importer attachment units на базе stable commit `7cee3241bdea4029fa03d6f7f5addcd0873219ac`. Функциональный код не менялся; тесты не запускались.

### Прочитанные исходники

- `config/routes/attachments.rb`, `config/routes/upload_cache.rb`.
- `app/controllers/attachments_controller.rb`, `app/controllers/upload_caches_controller.rb`.
- `app/controllers/concerns/clones_ticket_article_attachments.rb`.
- `app/assets/javascripts/app/controllers/ticket_zoom/sidebar_article_attachments.coffee`.
- `lib/sequencer/unit/import/freshdesk/conversation/attachments.rb`.
- `lib/sequencer/unit/import/kayako/post/attachments.rb`.
- `lib/sequencer/unit/import/zendesk/ticket/comment/attachment/request.rb`, `add.rb`, `attachments.rb`.
- `lib/import/otrs/article/attachment_factory.rb`.
- Git tree stable commit: 14 845 file entries; 632 Ruby model files, 170 controller files, 1 349 legacy JS/CoffeeScript files, 686 mobile frontend files и 58 importer files под `lib/import/`. Это инвентаризация путей, а не содержимого всех файлов.

### Подтверждённые результаты

1. REST attachments и UploadCache имеют отдельные маршруты и controllers. Upload endpoints сохраняют creator/form ownership и проходят соответствующие authorization callbacks/policies.
2. Legacy Ticket sidebar использует `App.TicketArticle` и Article attachment data; это подтверждённый legacy UI consumer. Полный список REST consumers не получен.
3. Clone endpoint concern требует form_id и копирует attached Article files в UploadCache новой формы.
4. Freshdesk/Kayako используют count-based fast skip. При несовпадении counts прежние non-inline Store attachments удаляются до окончания нового download pass. Freshdesk HTTP failure логируется и пропускается; Kayako unit перехватывает и логирует исключение. Явный retry в этих units не найден.
5. Zendesk Request делает до пяти HTTP попыток с 10-секундной паузой, затем помечает attachment skipped; Add unit обрабатывает ошибки через HandleFailure.
6. OTRS factory декодирует Base64 и создаёт Store records; count mismatch ведёт к удалению прежних local attachments перед импортом.
7. Сравнение только количества не доказывает идентичность файлов. Для Freshdesk/Kayako/OTRS частичный download после предварительного удаления требует отдельного retry/idempotency test.
8. GitHub code search не вернул matches по `attachments_cleanup!`, `HasAttachments include` и `store_delete`. Search endpoint работает по default branch, а не гарантированно по историческому stable base, поэтому отсутствие результатов не считается доказательством отсутствия usages.

### Статус после этапа

- REST route/controller surface: подтверждена частично.
- Legacy REST consumers: не завершены; mobile и external API inventory остаются открытыми.
- Importer retry: локальные поведения изученных units подтверждены; orchestration-wide retry/rollback не проверены.
- Полный HasAttachments/Store owner inventory: не завершён; нужен локальный ripgrep/CodeGraph checkout именно stable base.
- Runtime и тесты: не выполнялись.

### Открытые задачи

- [ ] Получить полный локальный search inventory всех `attachments_cleanup!`, `Store.create!`, `Store.add`, `Store.remove_item`, `store_delete`, включая все namespaces и direct callbacks.
- [ ] Дособрать REST consumers во всех 1 349 legacy JS/CoffeeScript файлах, 686 mobile frontend files и внешних integrations; tree counts не заменяют content search.
- [ ] Проследить import sequencer orchestration, transaction boundaries, retry policy и resume behavior для Freshdesk/Kayako/Zendesk/OTRS.
- [ ] Добавить/запустить partial failure tests: удаление старых attachments → частичная загрузка → повторный запуск; count equality при разных файлах; failed download и dry_run.
- [ ] Запустить REST attachment/upload, importer attachment, Store/provider и Ticket merge specs в воспроизводимом локальном окружении.

**Ограничения:** GitHub code search не дал usable matches; локального checkout/ripgrep, runtime и RSpec в этом проходе нет. Никакие тесты не отмечены пройденными.


## Этап 9 (часть 1). UploadCache lifecycle и importer sequence boundaries — 2026-11-30

**Объём:** дополнительное read-only чтение UploadCache, Taskbar cleanup, service transaction и importer sequence ordering на stable base `7cee3241bdea4029fa03d6f7f5addcd0873219ac`. Полный owner/consumer inventory не закрыт.

### Новые подтверждённые детали

1. UploadCache — временная Store ownership convention (`object='UploadCache'`, `o_id=form_id`), не самостоятельный provider.
2. UploadCache read/delete по умолчанию user-scoped при наличии `UserInfo.current_user_id`; userless destroy удаляет все записи данного form_id. `remove_item` проверяет привязку Store row к form_id и UploadCache object; authorization реализована отдельно через Pundit.
3. Taskbar хранит form_id в state и очищает соответствующий UploadCache при destroy.
4. UploadCacheCleanupJob удаляет записи старше одного месяца, кроме form_id, найденных в Taskbar. Очистка выполняется пакетами.
5. Service::UploadCache::Add требует current user, авторизует копируемые исходные attachments и добавляет файлы внутри ActiveRecord transaction. Provider writes остаются внешним ресурсом и не включаются в общую ACID transaction с PostgreSQL.
6. Freshdesk Conversation и Kayako Post sequences сохраняют Article до выполнения обычного attachment unit. Следовательно, ошибка скачивания вложений может оставить сохранённый Article с неполным набором attachments.
7. Zendesk Comment Attachment реализован nested sequence Request → Add; retry находится в Request unit, обработка ошибки Store create — в Add через HandleFailure.
8. Sequencer::Sequence::Base определяет ordered units, но не устанавливает универсальную retry/rollback policy. Нужно проследить runner и ImportJob execution path.
9. Найдены тестовые suites UploadCache (request, policies, GraphQL add/remove, service, cleanup job), Freshdesk Conversation, Kayako Post, Zendesk attachment request, Store и Store::File. Тесты не запускались.

### Важные корректировки предыдущих выводов

- Утверждение «UploadCache destroy всегда удаляет все файлы form_id» неверно без уточнения контекста: при текущем user id удаляются только файлы этого пользователя; без user context — все файлы form_id.
- Наличие ActiveRecord transaction в Service::UploadCache::Add не гарантирует откат provider blobs при rollback PostgreSQL.
- Для Freshdesk/Kayako обычный attachment download выполняется после сохранения Article; это делает частичное состояние импорта явным сценарием, который следует тестировать отдельно.

### Что остаётся незакрытым

- [ ] Полный inventory всех моделей с HasAttachments / attachments_cleanup! и всех прямых Store writers/deleters.
- [ ] Полный поиск REST/mobile consumers и внешних integrations.
- [ ] Проследить Sequencer runner, ImportJob orchestration, retry/resume и failure propagation.
- [ ] Проверить поведение UploadCache при rollback после provider write и очистку orphaned blobs.
- [ ] Добавить/запустить targeted partial-failure tests для Freshdesk/Kayako/Zendesk и UploadCache.
- [ ] Полный локальный grep по точному stable checkout всё ещё необходим; GitHub tree listing и default-branch code search не являются доказательством полноты.

**Статус этапа 9:** частично выполнен. Это продолжение аудита, не завершение Ticket audit. Функциональный код не менялся, RSpec не запускался.


## Этап 9 (часть 2). ImportJob и Sequencer execution/restart — 2026-11-30

**Объём:** read-only анализ `ImportJob`, AsyncImportJob, Import::Base/IntegrationBase, Import::Mixin::Sequence, Sequencer/State, model failure mixins, statistics units и ImportJob specs на stable base `7cee3241bdea4029fa03d6f7f5addcd0873219ac`. Код не менялся, тесты не запускались.

### Подтверждённые механизмы

1. `AsyncImportJob#perform` вызывает `ImportJob#start`; max run time — 7 дней. `after_create_commit` ставит background job только при `start_after_creation`.
2. `ImportJob#start` сохраняет started_at, вызывает backend, перехватывает исключения в `result[:error]` и всегда устанавливает finished_at в ensure.
3. `ImportJob#reschedule?` делегирует решение backend. `Import::IntegrationBase` возвращает true после restart notice; `Import::Base` по умолчанию возвращает false.
4. `Import::Mixin::Sequence#process` очищает предыдущий result и запускает sequence заново. В изученном общем пути нет сохранения текущего unit/resource cursor; result нельзя трактовать как checkpoint.
5. `ImportJob.cleanup_import_jobs` помечает незавершённые jobs interruption error, исключая записи, обновлённые после начала cleanup.
6. `Sequencer#process` выполняет units по порядку в общем State. По умолчанию исключение из unit прерывает sequence и доходит до ImportJob.
7. Model Create/Update/Save используют HandleFailure и преобразуют пойманное исключение в `exception` + `action: :failed`. Skip::Action может пропускать дальнейшие units для failed/skipped action. Это не retry.
8. Statistics::Update аккумулирует diff в ImportJob.result и очищает diff; Statistics::Store сохраняет result не чаще чем раз в 10 секунд. Это прогресс/статистика, а не гарантированный per-resource checkpoint.
9. Backend paths различаются: LDAP использует IntegrationBase + sequence mixin; Freshdesk/Kayako/Zendesk в просмотренных файлах наследуются от Import::Base; OTRS имеет отдельный threaded/factory importer.
10. `spec/models/import_job_spec.rb` проверяет lifecycle timestamps, exception result, reschedule delegation, cleanup, queueing и dry-run. Тесты не запускались.

### Существенное уточнение

Ранее формулировка о том, что ImportJob backend «решает, как продолжить» после restart, нуждается в уточнении: это зависит от backend. Для IntegrationBase reschedule означает повторный запуск; sequence mixin сбрасывает result и начинает sequence с начала, а не продолжает с сохранённого шага. Для Import::Base default reschedule — false. OTRS отдельный.

### Открытые задачи

- [ ] Проследить backend registration/UI invocation для Freshdesk/Kayako/Zendesk и подтвердить, какие классы запускаются через ImportJob в production flow.
- [ ] Проверить Freshdesk/Kayako/Zendesk full sequences: где именно статистика и resource iteration сохраняются, есть ли remote pagination cursor и что происходит при повторном запуске.
- [ ] Проследить OTRS threaded importer: offset semantics, повторная обработка чанков, transaction boundaries и ошибки отдельных потоков.
- [ ] Проверить background delayed job cleanup/reschedule integration и порядок вызова ImportJob.cleanup_import_jobs.
- [ ] Полный Store owner inventory и REST/mobile consumer inventory остаются открытыми.
- [ ] Запустить targeted RSpec и fault-injection tests в локальном окружении.

**Статус этапа 9:** частично выполнен. Общий ImportJob/Sequencer control flow изучен статически; backend-specific recovery и полная инвентаризация ещё не закрыты. Никакие тесты не запускались.

## Этап 9 (часть 3). OTRS threaded importer и importer-specific attachment behavior — 2026-11-30

**Объём:** read-only анализ OTRS entry points, threaded chunk algorithm, Requester retry, BaseFactory, OTRS attachment factory и unit/integration specs; дополнительно проверены Freshdesk ticket pagination, Kayako attachment threads и Zendesk incremental export/attachment reconciliation. Stable base: 7cee3241bdea4029fa03d6f7f5addcd0873219ac. Код не менялся, тесты не запускались.

### Подтверждённые результаты

1. OTRS использует отдельный importer path, не Sequencer. Background: AsyncOtrsImportJob → Import::OTRS.start_bg → Import::OTRS.start.
2. OTRS threaded import по умолчанию: 8 потоков, chunk limit 20. Потоки берут interleaved chunks с шагом threads * limit; offset может быть передан вручную. Автоматический durable per-thread checkpoint не обнаружен.
3. Реальный аргумент реализации — threads:, limit:, offset:. Комментарий примера в start указывает thread:, но код не использует такой selector.
4. Thread.abort_on_exception = true; ошибка worker не обрабатывается как локальный failed record. Каждая thread закрывает ActiveRecord connection после своего цикла.
5. OTRS Requester повторяет ошибочный API request максимум три раза с возрастающей задержкой. Это retry загрузки chunk, не retry локального import каждой записи.
6. BaseFactory обрабатывает записи по одной; общей transaction на chunk в просмотренном коде нет.
7. OTRS AttachmentFactory сравнивает только count. При равном count пропускает импорт; при различии удаляет все текущие attachments и создаёт новые по одному под Mutex. Ошибка посреди замены потенциально оставляет частичный набор; проверка checksum/идентичности remote files этим условием не обеспечивается.
8. Freshdesk Tickets использует page 1..300, updated_at ascending, updated_since на последнюю запись предыдущего цикла и skipped resource id для граничной записи. Это cursor/windowing в рамках unit execution; durable restart checkpoint пока не подтверждён.
9. Kayako Post::Attachments удаляет local non-inline attachments при count mismatch, загружает файлы в threads, но rescue внутри sync только логирует ошибку. Внешний Sequencer может не увидеть attachment failure как failed action.
10. Zendesk resource iteration имеет retry для NetworkError/SSL до 10 раз с паузой 10 секунд, с отдельной обработкой ожидаемых 403. Ticket export использует incremental export mixin; attachment reconciliation — отдельный путь.
11. OTRS attachment unit spec проверяет import, reimport и equal-count skip, но не fault injection в середине загрузки. OTRS integration spec требует внешний Migrator. Freshdesk/Kayako/Zendesk integration specs проверяют ожидаемую итоговую статистику с VCR. Ничего не запускалось.

### Архитектурные риски/сценарии тестирования

- OTRS: ошибка после удаления старых attachments и до завершения Store.create! всех remote attachments.
- OTRS: исключение в одном worker при одновременной обработке других chunks; последствия для уже сохранённых записей и возможности повторного старта с offset.
- Kayako: remote download error после удаления локального набора; проверить, отражается ли неполнота в ImportJob result и повторном запуске.
- Freshdesk: сбой на границе page cycle 300/1, повторная запись последнего updated_at/id и корректность skipped_resource_id.
- Zendesk: исчерпание retry в resource iteration отдельно от retry nested attachment Request.
- Для всех importer: проверять повторный запуск после частичного импорта и идентичность attachments, а не только их количество.

### Открытые задачи

- [ ] Проверить persistence/uniqueness semantics remote IDs для Freshdesk/Kayako/Zendesk при повторном full import.
- [ ] Проследить Kayako cases/posts sequence и полный порядок attachments относительно Article save на конкретных units.
- [ ] Разобрать Zendesk incremental export cursor persistence и resume boundaries.
- [ ] Полный Store owner inventory (HasAttachments, cleanup callbacks, прямые Store writers/deleters).
- [ ] Полный REST/mobile consumer inventory.
- [ ] Выполнить локальный grep по checkout и targeted fault-injection RSpec.

**Статус этапа 9:** importer execution изучен значительно глубже, но Ticket audit не закрыт. Функциональный код не менялся; RSpec не запускался.
