# Архитектура Zammad для форка IT HelpDesk

**Исследуемая версия:** stable 7.3.0  
**Базовый commit:** `7cee3241bdea4029fa03d6f7f5addcd0873219ac`

Документ задаёт рабочую карту архитектуры и направления дальнейшего аудита. Наличие файла или каталога в карте не означает, что его можно безопасно удалить. Перед изменениями необходимо проследить реальные вызовы и зависимости в исходниках stable.

## 1. Общая схема

Zammad — Rails-приложение с PostgreSQL и несколькими frontend/API-слоями. В репозитории сосуществуют legacy frontend и новый frontend.

```text
Legacy frontend (CoffeeScript / assets) ── REST ──┐
                                                  ├── Rails application ── PostgreSQL
Vue 3 frontend (desktop/mobile) ───────── GraphQL ┘
                         │
                         └── subscriptions / realtime через Redis и ActionCable
```

Фактический маршрут зависит от конкретного экрана и функциональности. Нельзя считать, что весь frontend использует только GraphQL или только REST.

## 2. Основные backend-узлы

| Область | Основные каталоги / файлы | Назначение |
|---|---|---|
| Модели | `app/models/` | Доменные сущности, связи, validations, callbacks |
| Заявки | `app/models/ticket.rb` и связанные concerns | Центральная модель заявки и её поведение |
| Сервисы | `app/services/service/` | Прикладные операции и бизнес-процессы |
| Контроллеры | `app/controllers/` | HTTP endpoints и REST-поведение |
| GraphQL | `app/graphql/gql/` | Schema, types, queries, mutations, subscriptions |
| Авторизация | `app/policies/` | Проверки доступа и permissions |
| Фоновые задачи | jobs и scheduler-компоненты | Асинхронная обработка |
| Конфигурация | `config/` | Routes, initializers, settings и окружение |
| База данных | `db/migrate/`, `db/seeds/`, `db/schema.rb` | Структура и начальные данные |

Перед изменением модели Ticket отдельно изучать concerns, callbacks, associations, activity stream, tags, links, search indexing, notifications, taskbar/object manager attributes и workflow/transaction dispatching.

## 3. Frontend

### Legacy
- `app/assets/javascripts/` — legacy frontend на CoffeeScript, Spine и jQuery.
- Взаимодействует с Rails через REST и существующие frontend-механизмы.
- Не удалять legacy-код только на основании того, что рядом существует Vue-экран.

### Vue 3
- `app/frontend/apps/desktop/` — desktop-приложение.
- `app/frontend/apps/mobile/` — mobile-приложение.
- `app/frontend/shared/` — общие компоненты, composables, stores, формы и GraphQL-клиентские типы.
- Сборка управляется Vite и pnpm.

Новые frontend-возможности по возможности реализовывать в актуальном Vue 3/TypeScript-слое, следуя существующим соглашениям stable.

## 4. API и realtime

- REST используется существующими контроллерами и legacy-клиентом.
- GraphQL предоставляет schema, types, queries, mutations и subscriptions для нового frontend.
- Redis и ActionCable участвуют в realtime/подписках.
- Изменение модели или сервиса может затронуть одновременно REST, GraphQL, уведомления и frontend.

Перед удалением API-узла проверять серверные определения, клиентские операции, generated types, permissions и тесты.

## 5. Доменная модель HelpDesk

Основной пользовательский сценарий строится вокруг заявки Ticket и связанных сущностей:
- User и Organization;
- Group/queue и назначенный агент;
- состояние и приоритет;
- Article/comment и история;
- Attachment;
- уведомления и поиск.

Точный граф ассоциаций и обязательных callbacks следует извлекать из исходников перед каждым изменением. Не создавать альтернативную модель заявок поверх штатной Ticket.

## 6. Chat и live chat — область отдельного аудита

Предварительные точки входа, которые требуется проверить на stable:
- `config/routes/chat.rb`;
- `config/routes/chat_session.rb`;
- соответствующие контроллеры, модели, services и policies;
- GraphQL entry points, types, queries, mutations и subscriptions;
- frontend pages/components/composables/stores;
- permissions, settings, callbacks, events, jobs и notifications.

Критичные зависимости для проверки:
- Ticket/User/Group;
- роли и права доступа;
- REST/GraphQL контракты;
- realtime и subscriptions;
- общие UI-компоненты и клиентские stores.

Этот список — стартовые точки поиска, а не утверждение о полном составе файлов. До построения полного call graph Chat не отключать и не удалять.

## 7. AI — область отдельного аудита

Предварительные точки входа stable:
- `config/routes/ai_*.rb`;
- `app/services/service/ai/`;
- `app/policies/ai/`;
- `app/graphql/gql/` — AI-related entry points/types/operations;
- frontend-компоненты AI и связанные settings.

Проверить:
- backend services и provider infrastructure;
- GraphQL и REST endpoints;
- policies и feature guards;
- настройки и seeds;
- jobs, callbacks и события;
- frontend imports, routes, composables и generated types;
- общие utilities для text processing, article rendering и provider infrastructure.

Наличие AI-каталога не означает, что все его зависимости изолированы. Удаление возможно только после трассировки всех потребителей.

## 8. Keycloak / OpenID Connect

Область проверки:
- `config/routes/auth.rb`;
- `lib/omniauth/`;
- `config/initializers/`;
- `config/settings.yml` и seeds настроек;
- callback/controller flow;
- user identity и role mapping;
- связанные тесты.

Проверить issuer, redirect/callback, state/nonce, claims, logout, обработку ошибок и сопоставление внешней identity с локальным User. Не менять штатный auth flow и User schema до анализа существующей реализации.

## 9. База данных и настройки

- `db/migrate/` — изменения схемы.
- `db/seeds/` — начальные данные и settings.
- `db/schema.rb` — актуальное состояние схемы Rails.

Миграции являются частью истории приложения. Не удалять старые миграции ради упрощения форка. Изменения настроек проверять вместе с их defaults, seeds, guards и generated frontend setting types.

## 10. CMDB / Inventory и Snipe-IT

CMDB, inventory и asset management не входят в первоначальный объём HelpDesk. Не предполагать, что каталог `app/assets/` является CMDB: в Rails это также frontend assets.

Будущую интеграцию Snipe-IT проектировать отдельно, предпочтительно через backend service/adapter и read-only API на первом этапе. Не связывать её с Ticket model без отдельного архитектурного решения.

## 11. Контрольные узлы перед изменениями

Для каждого изменения составлять карту:
1. routes и controller actions;
2. models и concerns;
3. services;
4. policies и permission checks;
5. REST/GraphQL API;
6. jobs, callbacks, events и notifications;
7. settings, feature guards, seeds и migrations;
8. frontend pages/components/composables/stores;
9. generated types;
10. тесты и сценарии регрессии.

## 12. Связанные документы

- `docs/helpdesk/IMPLEMENTATION_PLAN.md` — этапы адаптации и контрольные проверки.
- `docs/helpdesk/AGENTS.md` — правила работы coding agents над форком.
- Корневой `AGENTS.md` — upstream-инструкции Zammad, которые продолжают действовать.


---

# Архитектурный аудит stable 7.3.0 — результаты первичного прохода

**Источник:** исходники ветки `stable`, commit `7cee3241bdea4029fa03d6f7f5addcd0873219ac`.  
**Ограничение:** анализ выполнен по GitHub tree и выбранным исходным файлам. Это первичная инвентаризация, не полный call graph и не доказательство безопасности удаления.

## A. Карта приложения и основные слои

Подтверждённые узлы:
- `app/models/` — доменные модели и их concerns/ассоциации.
- `app/services/service/` — прикладные сценарии; в частности, `Service::Ticket::Create` и `Service::Ticket::Update`.
- `app/controllers/` — REST controllers, включая `TicketsController`, `ChatsController`, `ChatSessionsController`, `SessionsController`.
- `config/routes.rb` динамически подключает отдельные файлы из `config/routes/*.rb`.
- `config/routes/auth.rb`, `chat.rb`, `chat_session.rb`, `ai_*.rb` — отдельные наборы маршрутов.
- `app/graphql/gql/` — GraphQL слой нового frontend; соглашения проекта требуют держать resolver тонким, а бизнес-логику размещать в services.
- Legacy frontend находится в `app/assets/javascripts/`; Vue frontend — в `app/frontend/apps/desktop/` и связанных shared/mobile слоях.
- `.dev/agent_docs/` содержит upstream-инструкции по GraphQL, тестам, миграциям, frontend и анализу кода. Корневой `/AGENTS.md` обязателен к чтению и указывает эти документы.

## B. Жизненный цикл Ticket

### Подтверждено исходниками
- `Ticket` — центральная ActiveRecord-модель, включающая activity stream, history, tags, search indexing, notifications, links, taskbars, object manager attributes, core workflow и transaction dispatcher.
- Модель содержит callbacks до create/update и validations; порядок загрузки `Ticket::SetsLastOwnerUpdateTime`, workflow и transaction dispatcher явно отмечен комментариями в исходнике как значимый.
- Основные связи: `group`, `organization`, `articles`, `ticket_time_accounting`, `mentions`, `shared_draft`, `state`, `priority`, `owner`, `customer`, `created_by`, `updated_by`, article type/sender.
- Ticket имеет polymorphic связь `ai_stored_results` через `related_object`; это прямой признак зависимости AI stored results от доменной модели Ticket.
- `Service::Ticket::Create` выполняет операцию внутри `Transaction.execute`, подготавливает workflow, находит/создаёт customer, авторизует создание через Pundit, сохраняет Ticket, затем создаёт Article, назначает tags и links.
- `Service::Ticket::Update` выполняет workflow и validators, блокирует запись через `with_lock`, сохраняет атрибуты и при необходимости создаёт Article; shared draft обрабатывается отдельно.
- REST `TicketsController` использует TicketPolicy scopes/authorization; создание содержит дополнительные проверки customer/permissions и защиту checklist параметров.

### Вывод для форка
Нельзя заменять создание/обновление заявки прямым `Ticket.create!` из нового UI или обходить services, policy, transaction, workflow и Article::Create. Перед любым изменением Ticket требуется проследить validators, callbacks, transaction dispatcher, jobs/events и GraphQL mutations.

## C. Chat

### Подтверждено исходниками
- Chat — отдельная доменная подсистема: `Chat`, `Chat::Session`, `Chat::Message`, связанные agent/session-модели.
- `Chat` содержит `has_many :sessions, dependent: :destroy`, настройки и логику состояния для customer/agent.
- `Chat::Session` включает search index, selector, tags и assets; связывается с `Chat` и необязательным `User`, а сообщения удаляются через `dependent: :delete_all`.
- Маршруты `config/routes/chat.rb` обслуживают CRUD `/chats`; `chat_session.rb` содержит чтение `/chat_sessions/:id`.
- Контроллеры: `ChatsController`, `ChatSessionsController`.
- Legacy frontend содержит `app/assets/javascripts/app/controllers/_channel/chat.coffee`, `app/controllers/chat.coffee`, customer chat controllers/views и модели Chat/ChatSession.
- Realtime завязан на `Sessions` и события `Sessions::Event::ChatAgentState`; тесты явно проверяют broadcast обновления состояния агента.
- Настройка `Setting.get('chat')` выключает функциональность на уровне поведения Chat.
- Есть model specs `spec/models/chat_spec.rb`, `spec/models/chat/session_spec.rb`, system spec `spec/system/chat_spec.rb` и session event specs.
- В legacy UI присутствует шаблон `layout_ref/chat_to_ticket.jst.eco`, указывающий на интеграционный сценарий Chat → Ticket, который надо отдельно проследить.

### Вывод для форка
Chat не выглядит частью базовой модели Ticket: основная модель чата и его сессия отделены. Однако существует UI-сценарий chat-to-ticket, поэтому перед отключением необходимо найти все его вызовы и зависимости. Первое безопасное направление исследования — штатная настройка `chat` и скрытие точек входа; физическое удаление пока не рекомендовано.

## D. AI

### Подтверждено исходниками
- Backend AI размещён в `app/models/ai/`, `app/services/service/ai/`, `app/controllers/ai/`, `app/policies/ai/` и отдельных route files `config/routes/ai_*.rb`.
- В дереве присутствуют AI agents/types, provider connections, feature providers, stored results, text tools, vector DB services, analytics, tools и ticket-related AI assistance.
- `AI::Agent` содержит логику проверки активных фоновых запусков для Ticket и учитывает поле `ai_agent_running`.
- `Service::AI::Feature::AIAgent` связывает контекст запуска с `context_data[:ticket]` и AI agent.
- `Ticket` содержит `ai_agent_running`, polymorphic `ai_stored_results`, а также AI-related ignored transaction/history/activity attributes.
- AI также встроен в Ticket UI: legacy ticket actions/views, ticket summary, knowledge-base answer draft и AI-related frontend components.
- В дереве GraphQL присутствуют ticket AI assistance mutations и AI assistance queries/mutations; frontend содержит Vue AI components (например, AiAgent и CommonAIFeedback), наряду с legacy UI.
- Есть отдельные AI route files для agents, analytics, assistance, providers, text tools и vector index.

### Вывод для форка
AI не является полностью изолированным каталогом: он связан с Ticket model, полями состояния, stored results, ticket UI и knowledge-base workflows. Нельзя удалять весь AI namespace одним изменением. Нужна матрица функций: AI agents, summaries, text tools, translation/OCR, vector search/knowledge base, provider management и analytics; для каждой — проверить shared services и миграции.

## E. Keycloak / OpenID Connect

### Подтверждено исходниками
- `config/routes/auth.rb` объявляет общий callback `/auth/:provider/callback`, failure route и OIDC back-channel logout endpoint `/auth/openid_connect/backchannel_logout`.
- `config/initializers/omniauth.rb` регистрирует `oidc_database` наряду с другими database-backed providers.
- `lib/omni_auth/strategies/oidc_database.rb` строит настройки из `Setting.get('auth_openid_connect_credentials')`, задаёт discovery, authorization-code flow, callback URI, scope `openid email profile` по умолчанию и опциональный PKCE.
- `SessionsController` включает `HandlesOidcAuthorization`, сохраняет OIDC id_token и sid в session при входе и делегирует logout OIDC flow.
- `HandlesOidcAuthorization` обрабатывает RP-initiated logout и OP back-channel logout, включая проверку logout token и поиск сессии по sid.
- `Authorization::Provider::OpenidConnect` сопоставляет пользователя по case-sensitive login/uid, а при разрешённой настройке — по email.
- `Authorization` хранит связь provider + uid с локальным User.

### Вывод для форка
В stable есть общий OIDC механизм, который потенциально подходит для Keycloak через discovery и настройки провайдера. Однако в исследованных исходниках не найдено доказательство уже готовой конфигурации именно Keycloak, корректного claim mapping под конкретный realm или полного сценария синхронизации ролей. Следующий шаг — проверить UI/settings schema, provider-specific options, env/config deployment и тесты Sessions/Authorization. Не писать собственную интеграцию до этой проверки.

## F. Контрольные тесты и пробелы

Подтверждены:
- Chat: `spec/models/chat_spec.rb`, `spec/models/chat/session_spec.rb`, `spec/system/chat_spec.rb`, `spec/lib/sessions/event/chat_agent_state_spec.rb`.
- Ticket/GraphQL: дерево содержит отдельные specs для ticket create/update, bulk update, article, merge, shared drafts и AI assistance mutations.
- Проектный `.dev/agent_docs/testing.md` задаёт RSpec и system specs через Capybara/Playwright; `.dev/agent_docs/graphql_patterns.md` требует покрывать бизнес-логику на service уровне, а GraphQL spec — GraphQL поверхность.

Не выполнено на этом проходе:
- тесты не запускались;
- не составлен полный перечень Ticket specs и их покрытия;
- не проверены все AI migrations/seeds/settings и generated frontend types;
- не проверены все OIDC settings UI/configuration и Keycloak claim/role mapping;
- не построен полный call graph Chat → Ticket;
- не проверены все REST/GraphQL/frontend вызовы каждого AI feature.

## Предварительная классификация
| Подсистема | Предварительная оценка | Решение сейчас |
|---|---|---|
| Ticket core | Критическая общая бизнес-логика | Сохранять |
| Chat | Отдельная подсистема, есть интеграционная точка Chat → Ticket | Не удалять; исследовать отключение настройкой |
| AI | Значимые зависимости с Ticket и Knowledge Base | Не удалять; разделить на независимые функции |
| OIDC | Штатный database-backed OmniAuth provider | Сохранить; проверить Keycloak configuration |
| Vue/legacy UI | Два действующих frontend слоя | Не удалять по принципу «старый/новый» без трассировки |
| Тесты | Есть покрытие отдельных сценариев, но базовый прогон не выполнен | Зафиксировать baseline до изменений |


## 9. Углублённый аудит Ticket — жизненный цикл заявки

**Источник:** stable 7.3.0, commit `7cee3241bdea4029fa03d6f7f5addcd0873219ac`. Ниже описаны подтверждённые точки реализации; это ещё не полный runtime call graph.

### 9.1. Модель и критические связи

Файл `app/models/ticket.rb` — центральная ActiveRecord-модель. В ней подключены, среди прочего:
- activity stream и history: `HasActivityStreamLog`, `HasHistory`;
- tags, search indexing, online notifications, links;
- taskbars, recent views/closes, object manager attributes;
- Ticket-specific concerns: escalation, assets, search, merge history, perform changes, checklists;
- `ChecksCoreWorkflow` и `HasTransactionDispatcher`.

Основные associations:
- `group`, `organization`;
- `state`, `priority`, `owner`, `customer`, `created_by`, `updated_by`;
- `articles` (dependent destroy), `ticket_time_accounting`, `mentions`, `shared_draft`;
- polymorphic `ai_stored_results` через `related_object` (dependent destroy).

`Ticket::Article` — отдельная доменная модель комментария/сообщения. Она связана с Ticket, типом, отправителем, origin user, time accounting и attachments/assets. На Article также есть polymorphic `ai_stored_results`.

### 9.2. Callback и validation порядок

В `Ticket` явно зафиксирован порядок:
1. `after_initialize` задаёт defaults для новой записи.
2. `before_create`: генерация номера, defaults, title, state и priority.
3. `before_update`: defaults, title, сброс pending time, проверка активного owner.
4. `Ticket::SetsLastOwnerUpdateTime` загружается после внутренних callbacks Ticket.
5. `ChecksCoreWorkflow` запускает workflow validation на create/update.
6. `HasTransactionDispatcher` подключается после workflow checks; комментарий модели прямо указывает, что dispatcher должен выполняться после workflow.

У Ticket есть обязательная validation `group_id`. `ChecksCoreWorkflow` проверяет ограниченные и обязательные значения только когда задан `screen` и установлен current user. Ticket объявляет workflow screens `create_middle`, `edit`, `overview_bulk`.

У Article есть проверки языка, mentions, email recipients, subject/body/message id, обязательные ticket/type/sender и `Validations::TicketArticleValidator`. После commit Article обновляет Ticket через `ticket_touch`; при destroy удаляет Store-данные, очищает CTI caller IDs и пересчитывает time accounting.

### 9.3. Два пути записи: REST и GraphQL

Важно: REST и GraphQL в stable используют не один и тот же верхнеуровневый путь.

**REST / legacy API**
- `TicketsController#create` открывает `Transaction.execute`, нормализует параметры, обрабатывает customer, задаёт screen `create_middle`, создаёт `Ticket.new`, вызывает `authorize!`, затем `save!`.
- После сохранения controller отдельно обрабатывает tags, mentions, article и links.
- REST update получает Ticket, проверяет `follow_up?`, чистит/ограничивает поля по permission, открывает transaction и `ticket.with_lock`, затем выполняет `update!` либо macro `perform_changes`; Article создаётся через concern `CreatesTicketArticles`.
- Следовательно, нельзя утверждать, что REST controller всегда делегирует Ticket create/update в `Service::Ticket::Create/Update`: в изученном stable коде этот controller реализует свой путь напрямую.

**GraphQL / Vue API**
- `Gql::Mutations::Ticket::Create` делегирует в `Service::Ticket::Create`.
- `Gql::Mutations::Ticket::Update` делегирует в `Service::Ticket::Update`.
- Create service оборачивает операцию в `Transaction.execute`, обрабатывает shared draft, core workflow, customer, сохраняет Ticket, затем создаёт Article через `Service::Ticket::Article::Create`, tags и links.
- Update service оборачивает операцию в `Transaction.execute`, выполняет validator chain, блокирует Ticket через `with_lock`, обновляет атрибуты и при необходимости создаёт Article через Article service.
- Article service преобразует type/sender/recipients, обрабатывает вложения и time accounting; сохранение Article и time accounting выполняется в одной ActiveRecord transaction.

Это различие обязательно учитывать при разработке нового интерфейса и выборе API. Поведение двух путей нельзя считать полностью идентичным без сравнительного анализа.

### 9.4. Авторизация

- REST controller вызывает `authorize!` на Ticket и связанных сущностях.
- GraphQL mutation объявляет permission `ticket.agent` / `ticket.customer`; загрузка Ticket для update использует policy method `follow_up?`.
- `TicketPolicy` реализует show/create/update/destroy и access checks для agent/customer, group access и shared organization.
- `Ticket::ArticlePolicy` делегирует часть решений в `TicketPolicy` и отдельно проверяет доступ к Article.
- Не переносить frontend permission checks в качестве единственной защиты: серверные policy/authorization обязательны.

### 9.5. Transaction, event dispatch и realtime side effects

- `Transaction.execute` открывает ActiveRecord transaction, инициализирует PushMessages, восстанавливает request/user/interface/audit context и в конце вызывает `TransactionDispatcher.commit`.
- `HasTransactionDispatcher` регистрирует `after_create` / `after_update` callbacks на модели.
- `TransactionDispatcher` собирает изменения в EventBuffer, исключает атрибуты из `transaction_ignore_changes_attributes`, выполняет настроенные synchronous backends и планирует `TransactionJob` для async backends через after_commit.
- PushMessages доставляются после реального commit; при rollback delivery не происходит.
- Ticket имеет after-commit subscriptions для Ticket updates, checklist и links.
- Article имеет after-commit subscriptions для create/update/destroy и enqueue callbacks для email, Facebook, SMS, Telegram и WhatsApp communication.
- Ticket также ставит job обновления user ticket counter; точные downstream transaction backends и их настройки требуют отдельной инвентаризации.

### 9.6. Macros и perform changes

`Ticket::PerformChanges` подключает общий `CanPerformChanges` и регистрирует actions: attribute updates, notifications (email/SMS/webhook), article note, AI agent, checklist template и другие. При изменениях с macro объект может быть сохранён внутри блока perform_changes, а дополнительные действия исполняются в рамках этого механизма. Не заменять macros прямым массовым update полей.

### 9.7. Контрольные тесты, найденные в дереве stable

Найдены следующие важные spec files (наличие не означает успешный запуск):
- `spec/models/ticket_spec.rb`, `spec/models/ticket/article_spec.rb`;
- `spec/services/service/ticket/create_spec.rb`;
- `spec/services/service/ticket/update_spec.rb`;
- `spec/services/service/ticket/article/create_spec.rb`;
- `spec/models/ticket/perform_changes_spec.rb`;
- `spec/models/ticket/triggers_subscriptions_spec.rb`;
- `spec/models/ticket/article/enqueue_communicate_email_job_spec.rb`;
- `spec/lib/transaction_dispatcher_spec.rb`;
- `spec/graphql/gql/mutations/ticket/create_spec.rb`;
- `spec/graphql/gql/mutations/ticket/update_spec.rb`.

В дереве найдено более 200 Ticket-related spec/example paths в GraphQL, models, services и requests. Это оценка количества путей по Git tree, не количество выполненных тестов и не показатель покрытия.

### 9.8. Вывод для форка

1. Сохранять Ticket, Article, services, policies, workflow, transaction dispatcher, events/jobs и subscription механизмы.
2. Для нового Vue интерфейса предпочтителен штатный GraphQL contract с service-backed mutations, если он покрывает нужный сценарий; не создавать параллельный write API без необходимости.
3. Если нужен REST, сохранять существующий контракт и проверять отличия его поведения от GraphQL пути.
4. Не удалять legacy controller/article concern, пока legacy UI или интеграции используют REST.
5. До изменений собрать baseline выбранных Ticket specs и проверить сценарии создания/обновления через оба API.
6. Полный аудит callbacks, transaction backends, mail delivery, triggers, scheduler, import mode, merge/split, attachments и frontend write clients остаётся открытым.


## 10. Углублённый аудит Ticket: transaction backends, side effects и frontend write clients

**Источник:** `stable`, commit `7cee3241bdea4029fa03d6f7f5addcd0873219ac`. Исследованы исходники, seed-файлы и выбранные spec. Это статический аудит; runtime-конфигурация конкретной БД и запуск тестов не выполнялись.

### 10.1. TransactionDispatcher: механизм событий

`HasTransactionDispatcher` подключает ActiveRecord callbacks `after_create` и `after_update` к `TransactionDispatcher`. Для update формируется событие только при наличии значимых `saved_changes`; список игнорируемых полей задаётся моделью. У Ticket явно игнорируются `updated_at`, `article_count`, `create_article_type_id`, `create_article_sender_id`, `ai_agent_running`.

`Transaction.execute`:
1. Устанавливает/сохраняет контекст пользователя, interface handle/context, import mode и audit log.
2. Открывает ActiveRecord transaction и инициализирует PushMessages.
3. При завершении вызывает `TransactionDispatcher.commit`.
4. Сбрасывает буфер PushMessages и планирует их доставку через `after_commit`, чтобы клиент не получил событие до фактической фиксации данных; при rollback доставка не выполняется.

`TransactionDispatcher.perform`:
- забирает события из `EventBuffer` и группирует изменения;
- синхронные backends загружает из Settings area `Transaction::Backend::Sync` и запускает в рамках dispatch;
- асинхронную часть планирует через `TransactionJob.perform_later` только после commit;
- backend разрешается через `ApplicationLib.load_adapter(..., namespace: Transaction)`;
- исключения backend логируются и не пробрасываются наружу из `execute_single_backend`;
- перед выполнением backend очищается UserInfo context, чтобы не протекал пользовательский/asset access context.

### 10.2. Backends, объявленные в stable seed

`db/seeds/settings.rb` регистрирует следующие backend settings (это исходные seed defaults, а не утверждение о фактических значениях в развёрнутой БД):

| Setting | Area | Класс | Назначение |
|---|---|---|---|
| `0100_trigger` | Sync | `Transaction::Trigger` | Событийные triggers |
| `0100_notification` | Async | `Transaction::Notification` | Уведомления исполнителям |
| `1000_signature_detection` | Async | `Transaction::SignatureDetection` | Определение подписи клиента |
| `9000_clearbit_enrichment` | Async | `Transaction::ClearbitEnrichment` | Обогащение данных Clearbit |
| `9100_cti_caller_id_detection` | Async | `Transaction::CtiCallerIdDetection` | Caller ID для CTI |
| `9200_time_based_trigger` | Async | `Transaction::TimeBasedTrigger` | Time-based triggers |

Важное уточнение: реальный список активных backend-ов и их состояние в конкретной установке нужно читать из таблицы Settings. Seed-файл показывает регистрацию исходных настроек, но не гарантирует, что администратор не менял значения.

### 10.3. Triggers и уведомления

- `Transaction::Trigger` обрабатывает только события Ticket, пропускает import mode, загружает Ticket/Article и выбирает активные triggers по activator `action`.
- `Ticket.perform_triggers` проверяет selector conditions, исполняет `perform_changes`, контролирует повторное выполнение trigger IDs и ограничивает глубину циклов настройкой `ticket_trigger_recursive_max_loop`.
- Внутри trigger dispatch backend уведомлений временно отключён, чтобы управлять auto-response и предотвращать дублирование; поведение зависит от article preferences и trigger actions.
- `Transaction::TimeBasedTrigger` допускает только типы `reminder_reached`, `escalation`, `escalation_warning` и использует activator `time`.
- `Transaction::Notification` подбирает получателей по членству в группе, owner, mentions, out-of-office replacements и индивидуальным notification settings. Онлайн-уведомления и email/history имеют раздельную обработку; email delivery failures логируются.
- В `db/seeds/triggers.rb` default trigger auto-reply на новые обращения активен; trigger follow-up и owner-change notification в seed выключены. Runtime-активность может отличаться после настройки администратора.

### 10.4. Scheduler и SLA/escalation

`db/seeds/schedulers.rb` содержит активные расписания:
- `Ticket.process_pending` — каждые 15 минут;
- `Ticket.process_escalation` — каждые 5 минут;
- `Ticket.process_auto_unassign` — каждые 10 минут.

`Ticket.process_pending` переводит заявки из pending action в следующий state, а для pending reminder запускает `TransactionJob.perform_now` с типом `reminder_reached`. `Ticket.process_escalation` запускает `escalation` либо `escalation_warning`. `Ticket::Escalation` пересчитывает SLA/escalation attributes после commit. Auto-unassign сбрасывает owner в системного пользователя после таймаута группы.

Таким образом, отключение Scheduler, TransactionJob или time-based backend затрагивает не только уведомления, но и переходы состояний, SLA и автоматическое снятие исполнителя.

### 10.5. Article communication jobs

`Ticket::Article` подключает отдельные after-create-commit enqueue concerns:
- email → `TicketArticleCommunicateEmailJob`;
- Facebook → `CommunicateFacebookJob`;
- SMS → `CommunicateSmsJob`;
- Telegram → `CommunicateTelegramJob`;
- WhatsApp → `CommunicateWhatsappJob`.

Email concern пропускает import mode, postmaster-created articles, customer sender и non-email article type. Email job доставляет через channel, записывает delivery status и при превышении retry threshold создаёт system note и переводит Ticket в default follow-up state. Поэтому Article creation и channel communication — разные, связанные, но не тождественные операции.

### 10.6. Merge и история

`Service::Ticket::Merge` проверяет права на source/target через Pundit, затем вызывает `Ticket#merge_to`. Внутри `Transaction.execute(context: 'merge')`:
- переносит Article на target ticket;
- обновляет счётчик статей и историю обеих заявок;
- создаёт merge article;
- переносит mentions и links с удалением дубликатов;
- переносит ExternalSync references;
- переводит source ticket в state type `merged` и снимает owner;
- добавляет transaction events для обоих Ticket;
- публикует Article subscription после завершения всех транзакций.

Это не эквивалент простого изменения `ticket_id` у Article. Merge затрагивает историю, связи, external sync и realtime events.

### 10.7. Search и доступ

`Ticket::Search` использует `CanSearch` и `TicketPolicy::ReadScope`. Для customer search явно ограничены поля Ticket и Article; внутренние articles исключаются, а условия по скрытым атрибутам могут переводить запрос в agent-group access scope. Для agents учитываются доступные группы.

`Ticket::SearchIndex` собирает поля Ticket, tags, mentions, checklist, Article и attachments. Статьи индексируются с лимитом выборки до 1000, а payload ограничивается `SearchIndexBackend.payload_too_big?`. В `Ticket::Search` предусмотрен SQL fallback/join путь, поэтому search нельзя сводить к наличию Elasticsearch.

### 10.8. Frontend Vue write clients: подтверждённый путь

Для desktop Vue подтверждены конкретные клиенты:
- create: `app/frontend/shared/entities/ticket/composables/useTicketCreate.ts` → `graphql/mutations/create.api.ts` → `ticketCreate`;
- update: `app/frontend/shared/entities/ticket/composables/useTicketEdit.ts` → `graphql/mutations/update.api.ts` → `ticketUpdate`;
- merge: `graphql/mutations/merge.api.ts` → `ticketMerge`.

Create composable преобразует form values, object manager attributes, customer, article, attachments, links и shared draft в GraphQL input. Update composable аналогично собирает Ticket/Article input, attachments, object attributes и metadata. На backend GraphQL mutations делегируют в service layer, где выполняются Pundit, Core Workflow, validators, Transaction и Article service.

История Ticket запрашивается через GraphQL query `ticketHistory`. Ticket и Article realtime обновления публикуются серверными subscriptions в after-commit callbacks.

Это подтверждает GraphQL как основной write contract изученного desktop Vue интерфейса. Отдельно остаётся проверить legacy frontend и внешних API consumers, использующих REST `TicketsController`.

### 10.9. Проверенные spec и baseline-кандидаты

Исходники spec просмотрены статически; тесты не запускались:
- `spec/lib/transaction_dispatcher_spec.rb` — отсутствующие/неверные backend classes, очистка UserInfo, ошибки backend;
- `spec/models/concerns/has_transaction_dispatcher_spec.rb`;
- `spec/models/ticket/triggers_subscriptions_spec.rb`;
- `spec/models/ticket/article/enqueue_communicate_email_job_spec.rb`;
- `spec/models/ticket/escalation_examples.rb`;
- `spec/models/ticket/search_spec.rb`;
- `spec/graphql/gql/mutations/ticket/merge_spec.rb`;
- ранее найденные Ticket/Article model, create/update service и GraphQL mutation specs.

### 10.10. Вывод для форка

1. Сохранить Transaction/TransactionDispatcher, EventBuffer, backend settings и after-commit semantics.
2. Не отключать Scheduler/TransactionJob без отдельного анализа SLA, pending states, triggers и auto-unassign.
3. Не удалять Article communication jobs как часть «упрощения Ticket»: они обеспечивают доставку исходящих сообщений каналам.
4. Сохранить search access constraints и SQL fallback даже при изменении search UI/backend.
5. Сохранить merge service целиком; не заменять merge массовым update Article.
6. Для нового Vue интерфейса использовать штатные GraphQL create/update/merge contracts и services.
7. REST путь сохранять до инвентаризации legacy frontend и внешних интеграций.

### 10.11. Оставшиеся пробелы

- Runtime snapshot Settings и Scheduler из реальной БД ещё не получен.
- Не построена полная карта всех backend adapters, job retries и очередей.
- Не проверены все REST consumers и legacy frontend write flows.
- Не исследованы полностью split ticket, import mode, mail/postmaster follow-up и attachment storage lifecycle.
- Baseline RSpec/GraphQL/frontend tests не запускались.


## 13. Ticket attachments и файловое хранилище — статический аудит

**Источник:** stable 7.3.0, рабочая ветка helpdesk/stable-foundation. Проверены backend, REST, GraphQL, policies и связанные frontend/test paths по Git tree. Runtime-поведение и тесты не запускались.

### 13.1. Модель хранения

- Store — запись прикреплённого файла и связь с владельцем через store_object_id + o_id. Имя класса владельца хранится в Store::Object; для Ticket Article используются отдельные object names Ticket::Article и Ticket::Article::Mail (raw email).
- Store::File — отдельная сущность физического содержимого. Файл адресуется SHA-256 checksum; одинаковое содержимое дедуплицируется на уровне Store::File и может иметь несколько Store metadata records.
- Store::File.add выбирает backend по Setting.get('storage_provider') (DB по умолчанию в коде), записывает и при включённой проверке перечитывает данные для проверки checksum.
- Подтверждены три provider реализации: DB (PostgreSQL), File (локальная файловая система storage/fs, права 0600) и S3.
- Удаление Store metadata удаляет физическое содержимое только когда не осталось других Store records, ссылающихся на тот же Store::File.
- Store::File.move/verify и задачи zammad:store:move_files / zammad:store:verify_files относятся к обслуживанию/миграции хранилища и не должны теряться при чистке.

### 13.2. Жизненный цикл Article attachments

- ApplicationModel::HasAttachments буферизует attachments= до after_save, после чего создаёт Store records с владельцем, filename, preferences и binary data.
- Ticket::Article удаляет две группы Store records в callback store_delete: обычные Ticket::Article и raw mail Ticket::Article::Mail.
- Удаление Article затрагивает вложения и raw email. Удалять только Article rows или менять callback без анализа storage references опасно.
- Ticket::Article.insert_urls сопоставляет cid: ссылки HTML-тела с Content-ID в preferences, переписывает ссылки на REST download endpoint и отделяет inline attachments от обычных. REST attributes сохраняют inline_attachments отдельным ключом для совместимости клиентов.
- Вложения участвуют в search indexing через HasAttachments#attachments_for_search_index_attribute_lookup с ограничениями размера/расширений/общего payload.

### 13.3. Временная загрузка и перенос в Article

- UploadCache (lib/upload_cache.rb) — wrapper над Store с владельцем UploadCache и form id. По умолчанию список и удаление scoped по UserInfo.current_user_id; userless context может удалять весь cache для form id.
- Service::UploadCache::Add проверяет Pundit-доступ к копируемому attachment, а затем добавляет content в cache в ActiveRecord transaction.
- GraphQL mutation Form::UploadCache::Add принимает files как binary content или attachment id и делегирует service; есть отдельная remove mutation. REST endpoints остаются в AttachmentsController и UploadCachesController.
- CanCloneAttachments#attach_upload_cache переносит non-inline cache files в Article; ClonesTicketArticleAttachments копирует выбранные вложения в новый form cache.
- В split flow AppliesSplitTicketArticle#apply_attachments клонирует attachments исходной Article в upload cache, отдельно переносит inline refs в тело через HasRichText.insert_urls.
- При переносе копируется binary content в новый Store entry; это не простое перемещение ссылки. Inline attachments и Content-ID обрабатываются отдельно, новый Article может назначать собственный Content-ID.

### 13.4. Авторизация и скачивание

- StorePolicy определяет policy владельца Store object; для UploadCache используется UploadCachePolicy. Неизвестный/отсутствующий owner приводит к отказу по умолчанию.
- UploadCachePolicy проверяет, что cache не содержит чужих attachments; endpoint-level authorization реализована также в controller policies.
- REST Article attachment endpoint проверяет доступ к Ticket, принадлежность Article указанному Ticket (с учётом merged ticket), доступ к Article и то, что Store id действительно присутствует в attachments Article.
- Download path использует HasDownload::DownloadFile, HasDownload и потоковый StoreFileBody. Он проверяет наличие bytesize, выбирает preview/inline rendition, задаёт Content-Disposition, CSP default-src none и X-Content-Type-Options: nosniff; streaming снижает необходимость буферизовать файл целиком.
- GraphQL Ticket::Attachments сначала получает Article через Service::Ticket::Article::List с текущим пользователем, затем исключает inline/original-format attachments и дедуплицирует по Store::File id. Это не эквивалент простому Store.list без policy.

### 13.5. Merge, split и import

- Merge реализован через Service::Ticket::Merge с авторизацией update access обеих заявок и делегированием в source_ticket.merge_to. Storage-reference behavior при merge ещё следует проверить отдельными тестовыми сценариями.
- Split UI в legacy использует app/assets/javascripts/app/controllers/ticket_zoom/article_action/split.coffee; в новом frontend присутствуют split-related tests и FormUpdater::Concerns::AppliesSplitTicketArticle. Последний переносит поля исходного Ticket, link_ticket_id и attachments через form cache.
- Сам backend mutation/entry point split необходимо ещё точно привязать по GraphQL registry и завершить call graph.
- Import mode меняет поведение Article: Ticket::Article разрешает специальные update paths; Store#generate_previews пропускает генерацию preview при Setting.get('import_mode'). Importer/attachment factories и postmaster inline references требуют отдельной трассировки.

### 13.6. Подтверждённые исходники и тестовые кандидаты

Backend: app/models/store.rb, app/models/store/file.rb, app/models/store/provider/{db,file,s3}.rb, app/models/application_model/has_attachments.rb, app/models/ticket/article.rb, app/models/concerns/can_clone_attachments.rb, lib/upload_cache.rb, app/services/service/upload_cache/add.rb.

API/security: app/controllers/attachments_controller.rb, app/controllers/upload_caches_controller.rb, app/controllers/ticket_articles_controller.rb, app/controllers/application_controller/has_download.rb, app/controllers/application_controller/has_download/download_file.rb, app/controllers/application_controller/has_download/store_file_body.rb, app/policies/store_policy.rb, app/policies/upload_cache_policy.rb, app/policies/controllers/attachments_controller_policy.rb, app/graphql/gql/queries/ticket/attachments.rb, app/graphql/gql/mutations/form/upload_cache/add.rb.

Split/merge: app/models/form_updater/concerns/applies_split_ticket_article.rb, app/controllers/concerns/clones_ticket_article_attachments.rb, app/services/service/ticket/merge.rb.

Spec candidates (найдены по tree, не запускались): spec/models/store_spec.rb, spec/models/store/file_spec.rb, spec/models/store/provider/db_spec.rb, spec/models/store/provider/file_spec.rb, spec/models/store/provider/s3_spec.rb, spec/models/ticket/article_spec.rb, spec/models/ticket/article/assets_spec.rb, spec/models/concerns/can_clone_attachments_spec.rb, spec/lib/upload_cache_spec.rb, spec/services/service/upload_cache/add_spec.rb, spec/requests/attachments_controller_spec.rb, spec/requests/ticket/article_attachments_spec.rb, spec/requests/upload_cache_spec.rb, spec/graphql/gql/queries/ticket/attachments_spec.rb, spec/graphql/gql/mutations/form/upload_cache/add_spec.rb, spec/system/scenarios/ticket_attachments_spec.rb, spec/system/ticket/zoom/attachments_spec.rb, spec/system/apps/desktop/ticket/split_spec.rb.

### 13.7. Вывод и ограничения

Файловое хранилище — общая инфраструктура, а не изолированная часть Ticket UI. Оно обслуживает Article attachments, raw mail, upload cache, inline images, downloads/previews, search indexing, split/merge, knowledge base и AI attachment readers. Физическое удаление или отключение Store/provider/UploadCache без отдельного dependency audit недопустимо.

Не подтверждены runtime provider setting, фактическое состояние storage, S3 credentials/bucket, поведение на чистой установке, все внешние REST consumers и полный import/postmaster path. Тесты не запускались.


### 13.8. Уточнение Split call graph и frontend entry point

- Desktop action plugin `app/frontend/shared/entities/ticket-article/action/plugins/split.ts` добавляет действие Split только в agent read context и ведёт на `/tickets/create?splitTicketArticleId=<article id>`. Это frontend navigation, а не самостоятельная mutation создания split-ticket.
- Ticket create FormUpdater включает `FormUpdater::Concerns::AppliesSplitTicketArticle`. На initial resolve для agent он извлекает Global ID из additional_data, разрешает его через `Gql::ZammadSchema.authorized_object_from_id(... type: Ticket::Article, query: :agent_read_access?)`, проверяет права на form UploadCache и под current user клонирует attachments.
- FormUpdater выставляет non-inline attachments, link_ticket_id на исходный Ticket, переносит атрибуты Ticket и Article body. Title берётся из Article subject при наличии; owner_id намеренно удаляется. Inline references восстанавливаются через HasRichText.insert_urls и UploadCache.
- Shared examples `spec/models/form_updater/concerns/applies_split_ticket_article_examples.rb` покрывают link_ticket_id, ticket attributes, title/body, owner exclusion, differing article author, normal attachments, inline Content-ID, чужой form cache, insufficient agent permissions, invalid GID и non-initial update. Это статический анализ примеров; тесты не выполнялись.
- Следовательно, Split здесь — подготовка формы создания нового Ticket на основе выбранной Article с link-back, а не отдельная операция, которая непосредственно делит существующий Ticket.

### 13.9. Incoming email, Postmaster и attachment reference filter

- `Channel::EmailParser#_process` запускает Postmaster::PreFilter до основной Transaction. Затем в Transaction разрешает sender/session user, находит Ticket для follow-up по ticket id/number (если переданы) либо создаёт новый Ticket, применяет follow-up X-Headers, создаёт Ticket::Article, сохраняет raw email через `save_as_raw` и создаёт Store records для каждого разобранного attachment.
- После commit выполняются Postmaster::PostFilter backends. Ошибка до commit ведёт к созданию error ticket; ошибка после commit не должна создавать второй Ticket. Это существенная граница обработки входящей почты.
- Email ContentParser/AttachmentParser разбирают MIME parts, Content-ID, MIME headers и filenames. Видимые text/html/plain body parts не должны повторно попадать как обычные вложения; отдельная raw HTML copy может сохраняться как original-format attachment.
- `Channel::Filter::AttachmentReferenceRemove` — PreFilter для HTML body: удаляет только img nodes, ссылающиеся на локальные `/api/v1/attachments/` или `/api/v1/ticket_attachment/` URLs (включая URL-encoded/нормализованные варианты). Он не удаляет MIME attachments и не является общим sanitizer всех изображений.
- Миграция `20260729000001_setting_postmaster_filter_attachment_reference_remove.rb` регистрирует этот prefilter на существующих установках через Setting.create_if_not_exists, если system_init_done уже существует. Это не доказывает фактическое состояние setting на конкретной установке.
- Frontend composable `useCheckBodyAttachmentReference` отдельно предупреждает агента, если текст содержит attachment-related matchwords, но к форме не добавлены файлы. Это UX-проверка перед отправкой, не backend upload validation.

### 13.10. Import mode и временный UploadCache cleanup

- `Service::System::Import::Run` сначала включает глобальный `import_mode=true`, затем запускает импортный backend (ImportJob или AsyncOtrsImportJob). Режим не является локальным флагом одной Article.
- `TicketArticlesController#import_start` запрещает CSV import без import_mode. В режиме import update Article допускает полный набор параметров, тогда как вне режима update ограничен internal/highlight. Store#generate_previews пропускает генерацию previews при import_mode.
- Этот механизм относится к административным/import workflows и не означает, что пользовательские обращения должны создавать Article через import endpoint.
- `UploadCacheCleanupJob` удаляет Store records UploadCache старше одного месяца, исключая form IDs, сохранённые в Taskbar. Точная периодичность постановки job и runtime schedule ещё не подтверждены.

### 13.11. REST/API и границы доказанного

- Legacy REST остаётся функциональным: TicketArticlesController предоставляет Article CRUD/list, import, attachment download, raw article download, retry security processing и retry WhatsApp media download; AttachmentsController и UploadCachesController обеспечивают upload/cache lifecycle.
- Ticket article attachment REST endpoint проверяет Ticket visibility, соответствие Article запрошенному Ticket (с учётом merged ticket), Article visibility и membership Store id в attachments Article. Raw article endpoint отдаёт сохранённую RFC822 копию.
- Найдены конкретные desktop GraphQL consumers для sidebar ticket attachments и split action, а также shared editor upload composable. Полный список всех REST consumers по всему legacy frontend и сторонним интеграциям ещё не закрыт.
- Import source connectors (Freshdesk/Kayako/OTRS/Zendesk) и CSV Article import — разные flows; не объединять их в одну абстрактную «импортную» зависимость.


### 13.12. Email follow-up matching и threading

- Основной backend — `Channel::Filter::FollowUpCheck`. Сначала учитывается уже установленный `x-zammad-ticket-id`, затем номер Ticket в subject. Дополнительные источники включаются настройкой `postmaster_follow_up_search_in`: body, attachment, References/In-Reply-To и subject_references.
- Body HTML предварительно преобразуется в text. Attachment search проверяет только text/html и text/plain вложения; это не полнотекстовый поиск по любому бинарному файлу.
- Для References/In-Reply-To Zammad вычисляет MD5 каждого Message-ID и ищет `Ticket::Article.message_id_md5`, затем выбирает последнюю Article по created_at/id. Message-ID не следует трактовать как единственный критерий: subject_references дополнительно сверяет очищенную тему с первой Article найденного Ticket.
- По умолчанию поиск по References не включён в checkbox setting, но используется для auto-response и при `ticket_hook_position == 'none'`. Это условие важно при настройке почтового канала.
- `FollowUpPossibleCheck` применяет group follow-up policy для закрытых/merged/removed состояний: может убрать ticket id и номер, чтобы создать новый Ticket. `FollowUpAssignment` может назначить follow-up owner на system user при закрытом Ticket и соответствующих group settings. `FollowUpMerged` перенаправляет follow-up с merged source на parent/target Ticket. `BounceFollowUpCheck` извлекает RFC822 attachment из bounce и сопоставляет Message-ID.
- EmailParser гарантирует Message-ID: если входящий email не содержит корректного значения, генерирует стабильный ID на основе MD5 raw message и sender domain. После сохранения Article сохраняет raw email и attachments; follow-up lookup опирается на message_id_md5.

### 13.13. Merge — фактическая судьба Article и attachments

- `Service::Ticket::Merge` проверяет agent_update_access для source и target и вызывает `source_ticket.merge_to`.
- В `Ticket#merge_to` в одной Transaction все Ticket::Article source получают touch и их `ticket_id` массово обновляется на target. Article rows не клонируются и не пересоздаются; их IDs сохраняются.
- Следовательно, обычные Store records и raw-mail Store records остаются привязаны к прежним Article IDs. Так как сами Article перемещены по ticket_id, attachments физически не копируются и Store references не перепривязываются к новым Article. Это отличается от Split, где attachment content копируется в UploadCache для создания новой Article.
- Merge также переносит Mentions (после удаления duplicates), Links (с устранением дубликатов и self-link), ExternalSync references, пересчитывает article_count, записывает history в обе заявки, создаёт внутреннюю merge Article на source и переводит source в merged state с system owner.
- После commit запускается realtime Ticket::ArticleUpdates для target; EventBuffer добавляет события received_merge и merged_into. Ticket history cleanup при последующем удалении source меняет ссылки на replacement title.
- Attachment download endpoint допускает исходный ticket id в случае merged Ticket, после чего авторизует фактический Article Ticket и проверяет membership Store id в attachments Article. Это сохраняет старые ссылки после merge при наличии прав.

### 13.14. Legacy frontend/API consumers — подтверждённая часть inventory

- Backbone model `App.TicketArticle` использует REST resource `/api/v1/ticket_articles`; legacy Ticket Zoom читает Article model и строит sidebar attachment list из `article.attachments`, дедуплицируя по Store::File id.
- Legacy Article composer загружает файлы через `POST /api/v1/upload_caches/:form_id`, удаляет через `DELETE /api/v1/upload_caches/:form_id/items/:id`, а при отправке передаёт attachment references в Article create flow. Rich-text upload callbacks получают актуальный attachment list.
- `TicketArticlesController` предоставляет Article index/show/by-ticket/create/update/destroy, clone attachments, attachment download, raw RFC822 download, CSV import, retry security processing и retry WhatsApp media download. Не все перечисленные endpoints относятся к базовому пользовательскому Ticket workflow.
- `AttachmentsController` и `UploadCachesController` обслуживают общий upload/download flow. Наличие REST paths в legacy code подтверждено; полный поиск сторонних integrations и всех dynamic URL builders пока не закрыт.
- GitHub code search не дал надёжных результатов по этой ветке (индекс ищет default branch); inventory собран по Git tree и чтению конкретных файлов stable-foundation. Не считать его исчерпывающим.


### 13.15. Repository documentation, agent workflow и UploadCache scheduler

- Корневой `AGENTS.md` является symlink на `.dev/ai-agent-instructions.md`. Это основной upstream guide; его нельзя заменять инструкциями форка. В нём перечислены релевантные `.dev/agent_docs/*.md`, включая `code_analysis.md`, `testing.md`, `graphql_patterns.md`, `frontend_patterns.md`, `database_migrations.md` и другие документы по областям.
- `docs/helpdesk/AGENTS.md` дополняет корневые правила и прямо задаёт ограничение текущего этапа: разрешены только документационные изменения; функциональный код, настройки, зависимости и миграции не менять до отдельного согласования.
- Уже существующие документы форка: `docs/helpdesk/ARCHITECTURE.md`, `AUDIT_PROGRESS.md`, `IMPLEMENTATION_PLAN.md` и `AGENTS.md`. Отдельных других audit/architecture markdown документов в дереве `docs/`, `doc/` и `.dev/` по именам не обнаружено. Следовательно, продолжать нужно в этих документах, а не создавать параллельный аудит.
- В репозитории отсутствует `.codegraph/`; по правилам root AGENTS CodeGraph использовать не нужно и не следует инициализировать без запроса пользователя.
- `db/seeds/schedulers.rb` содержит регистрацию `UploadCacheCleanupJob.perform_now`: имя «Delete old upload cache entries.», период `1.month`, priority 2, active true. Это штатное seed-значение, не runtime snapshot конкретной установки. Scheduler исполняет зарегистрированные методы через свой механизм; фактическое состояние и last_run требуют runtime проверки.
- В том же scheduler seed отдельно зарегистрированы Ticket pending (15 min), escalations (5 min), auto-unassign (10 min), channel fetch (30 sec) и import jobs (1 hour). Эти значения подтверждают seed defaults, а не активные runtime settings.
- `UploadCacheCleanupJob` получает form IDs из `Taskbar.with_form_id.filter_map(&:persisted_form_id)`, находит Store::Object UploadCache, удаляет Store rows старше месяца пакетами, исключая сохранённые Taskbar form IDs. Если Store object отсутствует, job завершает работу без удаления.
- `spec/jobs/upload_cache_cleanup_job_spec.rb` покрывает отсутствие UploadCache object и сценарий трёх удаляемых Store rows при сохранении Taskbar cache entry. Спецификация прочитана, но не запускалась.
- В корневом AGENTS указано, что fallow автоматически запускается Stop hook после изменений frontend/package.json, перед commit/push и advisory в MR pipeline. Fallow анализирует только Vue/TypeScript `app/frontend`, не Ruby и не CoffeeScript; он не заменяет REST consumer inventory и ручной аудит legacy stack.


### 13.16. Store: общая модель хранения, deduplication и providers

- `ApplicationModel` глобально включает `ApplicationModel::HasAttachments`. Поэтому API `attachments`, `attachments=`, search-index attachment lookup и callback buffer доступны всем наследникам ApplicationModel, но это само по себе не означает, что каждая модель использует attachments.
- Связь Store с владельцем реализована через `store_object_id` (имя класса в Store::Object) и `o_id` (ID записи), а не обычный polymorphic FK. `Store.list(object:, o_id:)` — базовый lookup. Автоматическое удаление не универсально: модели включают cleanup явно через `attachments_cleanup!` либо удаляют Store вручную в callbacks.
- Подтверждённые lifecycle-варианты: Ticket::Article удаляет и обычные attachments, и raw email Store object `Ticket::Article::Mail` в after_destroy; KnowledgeBase::Answer и KnowledgeBase::Answer::Translation::Content включают `attachments_cleanup!`; Taskbar использует отдельный `Taskbar::HasAttachments`, который управляет UploadCache по form_id и очищает его при уничтожении Taskbar.
- `Store::File.add` вычисляет SHA-256 по содержимому и повторно использует существующий Store::File с тем же sha. Несколько Store rows могут ссылаться на один бинарный файл. `Store.remove_item` сначала удаляет конкретную Store row, а Store::File и бинарные данные удаляет только когда больше нет других Store rows на этот file ID. Это content-level deduplication и reference-aware deletion.
- Физическое хранение отделено от Store metadata. Provider выбирается через Setting `storage_provider` (default DB): DB — таблица provider DB и чтение chunks по 4 MiB; File — `storage/fs`, чтение chunks по 64 KiB и права файла 0600; S3 — AWS S3, multipart upload для файлов больше max_chunk_size (default 100 MiB). Store::File предоставляет content, stream, bytesize, checksum verification и move между providers.
- Download response использует `ApplicationController::HasDownload::StoreFileBody` и stream API, чтобы не буферизовать весь файл. Ошибка записи в disconnected client не считается ошибкой storage provider.
- Store metadata preferences содержит MIME, Content-ID, Content-Disposition, preview/inline flags и прочие mail metadata. Store создаёт preview для поддерживаемых image MIME, но пропускает генерацию при import_mode.

### 13.17. Store consumers за пределами Ticket и authorization boundaries

- Knowledge Base: `KnowledgeBase::Answer` хранит обычные attachments на Answer; `KnowledgeBase::Answer::Translation::Content` хранит rich-text body и inline attachments. `HasRichText` извлекает CID images в отдельные Store rows, подменяет cid URLs, переносит UploadCache uploads (кроме inline) и удаляет inline attachments, больше не используемые в body. KB controller имеет create/destroy/clone_to_form; clone использует CanCloneAttachments.
- Taskbar: временные uploads связаны с form_id через UploadCache, а не с Taskbar ID как Store owner. Taskbar::HasAttachments читает form_id (включая nested article state), выдаёт только display metadata и удаляет UploadCache при уничтожении taskbar.
- AI: `Service::AI::Tool::ReadAttachment` не ищет Store file только по ID. Сначала загружает разрешённые Ticket messages, проверяет что Store row относится к Article из доступного Ticket, а затем проверяет, что attachment включён в отображаемый список сообщения. Читает поддерживаемые текстовые форматы с ограничениями размера/пагинации. Это permission boundary, которую нельзя обходить новым API.
- Search: `CanLookupSearchIndexAttributesWithAttachments` индексирует только файлы, прошедшие ignored extension/MIME, per-file size и total payload limits. Для Ticket::Article и KB content это отдельный путь от отображения списка вложений.
- GraphQL `ticketAttachments` строит список через permission-aware Service::Ticket::Article::List, исключает inline и original-format, дедуплицирует по Store::File ID и сортирует по времени. Это не эквивалент простого Store.list по ticket id.

### 13.18. Attachment handling в legacy importers

- OTRS использует `Import::OTRS::Article::AttachmentFactory`: Base64 decode filename/content и прямое создание Store row для Ticket::Article с Mime-Type, Content-ID и content-alternative metadata.
- Freshdesk и Kayako скачивают внешние attachment URLs параллельными threads и создают Store rows для импортируемой модели; dry_run пропускает запись. Inline images обрабатываются отдельно общим `Common::Ticket::Article::InlineImages`, скачиваются по HTTP(S), имеют bounded in-memory cache 64 MiB и подменяются через HtmlSanitizer.
- Zendesk использует sequencer attachment sub-sequence, загружает каждый файл и создаёт Store row; inline images проходят отдельную обработку. При повторном импорте Freshdesk/Kayako/Zendesk сравнение текущего и remote attachment counts используется как быстрый skip; при несовпадении текущие non-inline attachments удаляются перед повторной синхронизацией. Это поведение требует тестов на частичную загрузку и одинаковое количество разных файлов.
- Импорт напрямую пишет в Store, а не через UploadCache, потому что attachment уже относится к существующей импортируемой Article. Ошибки/повторные запуски importer sequences и import_mode влияют на preview generation.


### 13.19. Attachment lifecycle: model opt-in, Ticket::Article и Knowledge Base

- `ApplicationModel::HasAttachments` включён в базовый `ApplicationModel`, поэтому методы `attachments`, buffer assignment и search-index serialization доступны наследникам. Concern устанавливает `class_attribute :attachments_cleanup, default: false`; сам факт наследования не включает очистку при destroy.
- В generic concern callback `after_destroy :attachments_remove_all` выполняется только при `attachments_cleanup?`. `attachments_cleanup!` — явная opt-in регистрация модели. При записи attachments через buffer после save создаются Store rows с `object: self.class.to_s` и `o_id: id`.
- В проверенных моделях Knowledge Base явная opt-in регистрация присутствует у `KnowledgeBase::Answer` и `KnowledgeBase::Answer::Translation::Content`. Translation имеет `content dependent: :destroy`, поэтому удаление Translation уничтожает Content, после чего generic cleanup Content удаляет принадлежащие ему Store rows. Удаление Answer отдельно очищает Answer-owned attachments.
- `Ticket::Article` не полагается на generic `attachments_cleanup!`: у него собственный `after_destroy :store_delete`, который вызывает `Store.remove` для двух owner namespaces: `Ticket::Article` (обычные/inline attachments) и `Ticket::Article::Mail` (raw RFC822 message). При удалении Ticket association `has_many :articles, dependent: :destroy` уничтожает принадлежащие ему Article и запускает этот callback.
- Ticket Merge не уничтожает исходный Ticket. `Ticket#merge_to` внутри Transaction переводит существующие Article на target через `update_all(ticket_id: target.id)`, переносит mentions/links/ExternalSync, создаёт отдельную служебную merge Article на source и переводит source в merged state. Следовательно, исходные Article и их Store references остаются существующими под теми же Article IDs, но уже принадлежат target Ticket. Удаление/архивация merged source Ticket само по себе не должно удалять перенесённые Article, поскольку их `ticket_id` уже изменён.
- В просмотренных Merge specs подтверждается переназначение Article и UI-поведение, но не обнаружены assertions на сохранность Store rows, raw .eml и deduplicated Store::File при Merge + последующем удалении source Ticket. Нужен отдельный regression spec для attachment integrity.
- `Taskbar::HasAttachments` — отдельный механизм: хранит только form_id в state, читает/удаляет UploadCache и не является обычным Store owner на Taskbar ID. AI::StoredResult имеет polymorphic related_object, но в прочитанной модели не хранит attachment rows.

### 13.20. Store lifecycle и границы надёжности provider operations

- `Store.remove_item` удаляет одну Store metadata row; если это последняя ссылка на соответствующий `store_file_id`, затем удаляет Store::File. `Store::File` имеет `has_many :stores, dependent: :destroy` и `after_destroy :destroy_in_provider`, поэтому удаление Store::File вызывает физическое удаление в provider.
- `Store::File.add` вычисляет SHA-256, переиспользует существующий Store::File по checksum либо сначала пишет данные в выбранный provider, затем создаёт DB metadata row и при включённой проверке перечитывает данные для checksum verification. Между внешней записью provider и созданием DB row нет общей ACID-транзакции; поведение при сбое между этими шагами требует отдельной проверки на orphaned provider objects.
- `Store::File.move` переносит батчами: пишет в target provider, обновляет provider в DB, затем удаляет source object. Это упорядоченная компенсационная последовательность, а не распределённая транзакция. При сбое метод логирует ошибку, возвращает false после обработки остальных записей; требуется проверить восстановление/повторный запуск на каждом промежуточном failure point.
- Store specs уже покрывают dedup на одинаковом содержимом, сохранение второй Store row, reference-aware deletion, provider move и checksum repair. Наличие spec не означает, что он запускался в этом аудите.


## 13.21. Дополнительный проход: REST upload endpoints и importer retry semantics

### REST upload/download surface

По stable base commit подтверждены следующие маршруты и controller paths:

- `config/routes/attachments.rb` регистрирует REST `attachments` show/destroy/create и `destroy_form/:form_id`.
- `AttachmentsController#create` записывает multipart file в `UploadCache.new(form_id)`, сохраняя creator, filename и Content-Type.
- `AttachmentsController#destroy` удаляет конкретный Store row; `destroy_form` очищает cache по form_id.
- `config/routes/upload_cache.rb` отдельно регистрирует POST/DELETE `upload_caches/:id` и DELETE `upload_caches/:id/items/:store_id`; `UploadCachesController` использует policy-protected UploadCache lifecycle.
- `ClonesTicketArticleAttachments#article_attachments_clone` требует form_id и клонирует только реально attached attachments из Article в UploadCache новой формы.
- Legacy CoffeeScript Ticket sidebar `sidebar_article_attachments.coffee` читает Article attachments через `App.TicketArticle` и формирует список вложений из уже загруженных Article. Этот файл подтверждает legacy UI consumer, но не является исчерпывающим inventory всех REST consumers.

REST и GraphQL upload flows существуют параллельно. Наличие Vue/GraphQL не является основанием удалять REST routes: до такого решения требуется локальный поиск всех `App.TicketArticle`, `App.UploadCache`, `/attachments`, `/upload_caches` и динамически собранных API URLs, включая mobile legacy и внешние интеграции.

### Importer attachment retry behavior

Проверенные исходники показывают неодинаковые retry guarantees:

- Freshdesk conversation attachments: download запускается в отдельных threads; неуспешный HTTP response логируется и пропускается без явного retry в этом unit. Перед повторной синхронизацией non-inline local attachments удаляются, если remote/local counts различаются.
- Kayako post attachments: аналогичный count-based skip и предварительное удаление non-inline local attachments; ошибки download перехватываются и логируются внутри thread. Явного retry в данном unit не видно.
- Zendesk attachment Request: до пяти HTTP попыток с паузой 10 секунд; после исчерпания попыток attachment переводится в skipped state. Add unit записывает Store row и передаёт исключения в HandleFailure.
- Zendesk attachments sequence: при несовпадении counts удаляет текущие non-inline attachments и повторно запускает sequence.
- OTRS AttachmentFactory: Base64 decode и Store create; при несовпадении counts существующие local attachments удаляются, после чего импорт выполняется заново. Retry сетевого запроса в этом factory нет.

Count equality — только fast skip heuristic: равное количество не доказывает совпадение ID, имени, размера или checksum. Удаление прежних non-inline attachments до успешного завершения всех downloads создаёт важный partial-failure scenario для проверки повторного импорта.

**Граница доказанности:** эти выводы относятся к изученным units/factory. Они не доказывают поведение всего importer orchestration, transaction/rollback, или внешнего API. Нужна проверка sequencer failure handling и соответствующих specs.


## 13.22. UploadCache lifecycle и importer sequence boundaries

### UploadCache — временный Store owner

Исходник `lib/upload_cache.rb` подтверждает, что UploadCache — wrapper над Store, а не отдельное файловое хранилище:

- Store records создаются с `object: 'UploadCache'` и `o_id: form_id`.
- `attachments` по умолчанию ограничивает выборку `UserInfo.current_user_id`.
- `destroy` при наличии current user удаляет только его Store records; в userless context удаляет все записи данного form_id.
- `remove_item` проверяет, что Store row относится к данному UploadCache object/form_id, а authorization оставлена Pundit policies/controllers.
- Это важно для фоновых и userless сценариев: контекст пользователя меняет область удаления.

`Taskbar::HasAttachments` связывает временные файлы с form_id в Taskbar state и очищает UploadCache при уничтожении Taskbar. `UploadCacheCleanupJob` удаляет записи старше месяца, кроме form_id, которые ещё присутствуют в Taskbar. Job работает пакетами и вызывает `Store.remove_item`.

### UploadCache transactional path

`Service::UploadCache::Add` требует current user, авторизует исходные attachments при копировании и добавляет набор файлов внутри `ActiveRecord::Base.transaction`. При этом provider storage остаётся внешним ресурсом относительно PostgreSQL transaction: транзакция БД не превращает provider writes в общую ACID-транзакцию. Это следует учитывать при анализе rollback и orphaned provider blobs.

### Importer sequence ordering

Проверенные sequences уточняют границы отказа:

- Freshdesk Conversation: Article mapping/find/update/create/save и MapId идут до `Conversation::Attachments`; inline image processing расположена раньше сохранения Article, с явным комментарием о необходимости удалить старые изображения при update до добавления новых.
- Kayako Post: mapping/inline images/find/update/create/save/MapId выполняются до `Post::Attachments`.
- Zendesk Comment Attachment — отдельная nested sequence Request → Add. Request делает retry, Add сохраняет Store и передаёт ошибку в HandleFailure.
- `Sequencer::Sequence::Base` только предоставляет список ordered units; само наличие sequence base не задаёт глобальную retry/rollback policy. Для этого нужны конкретные runner/orchestrator и ImportJob execution paths.

Следствие: ошибки обычных attachment downloads Freshdesk/Kayako могут происходить уже после сохранения Article. Это отдельный partial-import state, не эквивалентный откату Article. Повторный запуск должен быть проверен на уровне полного import orchestration.

### Test coverage observed (not executed)

- Freshdesk conversation sequence spec проверяет создание и обновление Article, количество/содержимое attachments и inline image behavior.
- Kayako post sequence spec содержит интеграционный сценарий с remote attachments; полное покрытие failure/retry требует отдельного чтения оставшейся части spec.
- Zendesk attachment request spec существует.
- Store and Store::File specs покрывают CRUD/provider behavior, checksum verification/repair и move; наличие этих specs не доказывает fault-injection покрытия каждого промежуточного failure point.
- UploadCache имеет отдельные request, policy, GraphQL mutation, cleanup job и service specs.


## 13.23. ImportJob и Sequencer: execution, failure и restart semantics

### ImportJob lifecycle

`ImportJob#start` устанавливает `started_at`, сохраняет запись, создаёт backend по `name.constantize` и вызывает `start`. Любое исключение перехватывается на уровне ImportJob: сообщение записывается в `result[:error]`, а `finished_at` устанавливается в ensure. Поэтому ошибка backend не оставляет job незавершённым при штатном выходе из метода.

Обычный background entry point — `AsyncImportJob#perform`, который вызывает `import_job.start`; максимальное время job задано как 7 дней. Создание ImportJob с `start_after_creation` ставит AsyncImportJob через `after_create_commit`.

Scopes различают:
- `unfinished`: начатые jobs без finished_at, dry runs включены;
- `running`: unfinished sync jobs, dry runs исключены;
- `sync_pending?`: queued/running non-dry-run jobs без finished_at.

### Restart после перезапуска background worker

`ImportJob#reschedule?` делегирует backend, если тот реализует метод. `Import::IntegrationBase#reschedule?` сообщает о restart и возвращает true; `Import::Base#reschedule?` по умолчанию возвращает false. Это backend-specific решение, а не общее свойство всех импортов.

`Import::IntegrationBase` при reschedule сообщает пользователю о рестарте. Но используемый `Import::Mixin::Sequence#process` перед каждым новым запуском очищает `ImportJob.result` и запускает sequence с начала. Сохранённый result не является checkpoint/offset cursor. По изученному generic sequence path возобновление с конкретного unit не реализовано.

`ImportJob.cleanup_import_jobs` помечает оставшиеся unfinished jobs как завершённые с interruption error, если они не обновлялись с момента начала cleanup. Это cleanup/диагностика, не автоматический checkpoint restore.

### Sequencer error propagation

`Sequencer#process` выполняет units последовательно через общий `Sequencer::State`. Исключения по умолчанию не перехватываются Sequencer и прерывают текущую sequence; cleanup состояния выполняется после успешного выхода из блока unit, а не через гарантированный ensure.

Часть model units явно перехватывает исключения через `HandleFailure`: записывает exception и action `:failed`. Units с `Skip::Action` могут пропустить дальнейшую обработку при action `:failed` или `:skipped`. Это локальная бизнес-обработка ошибок, не универсальная retry-механика. Ошибки, не пойманные unit, поднимаются до ImportJob и становятся `result[:error]`.

### Statistics persistence

`Statistics::Update` суммирует diff с предыдущим `ImportJob.result` и очищает diff, чтобы не прибавлять его повторно. `Statistics::Store` обновляет result в базе не чаще одного раза в 10 секунд, при этом вызывающий unit может сохранить финальную статистику после завершения sub-sequence. Это progress reporting/statistics, не гарантия атомарного checkpoint для каждого импортированного ресурса.

### Backend distinctions and audit boundary

- `Import::IntegrationBase` содержит reschedule behavior и проверки активного integration/configuration.
- `Import::Base` имеет default `reschedule? => false`.
- Freshdesk, Kayako и Zendesk в проверенных файлах наследуются от `Import::Base` и используют `Import::Mixin::Sequence`; нельзя автоматически переносить на них поведение IntegrationBase.
- LDAP наследуется от IntegrationBase и использует sequence mixin.
- OTRS использует отдельный threaded/factory importer path, не общий Sequencer flow.

Отдельно требуется проследить, как конкретные backend classes зарегистрированы/вызываются в UI и settings, а также как выполняется recovery каждого backend. Не следует считать все importer paths единым механизмом.

## 13.24. OTRS threaded importer и attachment recovery; pagination других importers

### OTRS execution model — отдельный путь

OTRS не использует общий Sequencer. Entry point Import::OTRS.start выполняет проверки, prerequisites, базовые справочники, пользователей и затем threaded_import('Ticket'). Background entry point — AsyncOtrsImportJob → Import::OTRS.start_bg; состояние выполнения публикуется через Rails.cache.

threaded_import по умолчанию использует 8 потоков и limit 20. Потоки получают непересекающиеся интервалы по формуле:

offset = loop_count * (thread_count * limit) + (thread_no - 1) * limit + start_offset_base

Таким образом, при 8 потоках и limit 20 обрабатываются блоки по 20 записей с шагом 160. Import::OTRS.start(args) принимает threads, limit, offset; offset позволяет вручную начать с заданной позиции, но универсального автоматически сохраняемого per-thread checkpoint в просмотренном коде нет. Комментарий примера в start упоминает thread:, однако реализация использует threads: и не читает отдельный thread selector.

Каждый поток сбрасывает column information для Ticket, затем выполняет собственный цикл загрузки. Thread.abort_on_exception = true; исключение в worker потоке прерывает выполнение процесса/родительского потока, а не превращается в локальный failed action на запись. По завершении каждого потока закрывается его ActiveRecord connection; основной поток join-ит workers.

### OTRS Requester и Factory

Requester.load отправляет Limit/Offset/Diff в Migrator API. При ошибке запроса выполняется до трёх попыток с задержкой tries * (retry_sleep || 15). Это retry HTTP-запроса чанка, а не checkpoint обработки локальных записей.

Import::BaseFactory#import_action обходит records по одному и вызывает factory backend. В общей реализации нет транзакции на весь chunk. Поэтому нельзя предполагать атомарный rollback чанка при ошибке одной записи.

### OTRS attachment semantics

Import::OTRS::Article::AttachmentFactory:
- Base64-декодирует Filename и Content;
- создаёт Store row с object Ticket::Article и o_id local_article.id;
- сериализует Store.create! через class-level Mutex;
- при равном количестве remote/local attachments пропускает импорт;
- при несовпадении количества сначала удаляет все локальные attachments, затем создаёт remote attachments по одному.

Сравнение только количества не доказывает идентичность файлов. Ошибка после удаления старых файлов или после частичной записи может оставить неполный набор. Автоматического rollback всей замены набора в этом factory нет. Unit spec проверяет import, delete-and-reimport и skip при одинаковом count; fault-injection при сбое между delete и последним Store.create! в прочитанном spec отсутствует.

### Freshdesk pagination and recovery boundary

Import::Freshdesk::Tickets использует page 1..300 циклически (iteration modulo 300), сортирует по updated_at ascending и при переходе к следующему циклу обновляет updated_since по последней записи предыдущего цикла, а также передаёт skipped resource id для исключения граничной записи. Это API pagination/windowing, а не автоматически подтверждённый durable checkpoint: значения вычисляются в ходе текущей итерации unit; persistence/restart behavior требует отдельной проверки всего resource runner.

### Kayako attachment failure behavior

Import::Kayako::Post::Attachments удаляет локальные не-inline attachments при несовпадении количества, затем запускает download threads. Ошибки внутри sync rescue-ятся и только логируются; исключение не передаётся Sequencer/ImportJob через этот метод. Следовательно, importer может продолжить работу с неполным набором вложений без failed action на Article. Это отличается от OTRS worker failure и Zendesk request retry.

### Zendesk retry and attachment reconciliation

Zendesk resource iteration оборачивает NetworkError/SSL errors retry loop до 10 повторов с паузой 10 секунд (с отдельным исключением для ожидаемых 403 UserField/OrganizationField). Ticket export использует incremental export API и обновляет total по текущей странице/запросу. Attachment reconciliation удаляет локальные non-inline attachments при несовпадении remote/local count и затем запускает nested subobject processing. Request/Add для каждого attachment — отдельный механизм и его retry/error semantics нужно оценивать отдельно от общего resource iteration.

### Test evidence (not executed)

- OTRS attachment factory spec подтверждает equal-count skip и delete/reimport при count mismatch; не проверяет отказ посреди повторной загрузки.
- OTRS integration spec проверяет full import против заранее заданного migrator и количество Store rows/attachments; требует внешние env credentials и не запускался.
- Freshdesk/Kayako/Zendesk integration specs запускают full ImportJob с VCR и сверяют итоговые statistics; они не являются fault-injection tests.
- Все перечисленные specs только прочитаны, запуск не выполнялся.
