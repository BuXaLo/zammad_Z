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
