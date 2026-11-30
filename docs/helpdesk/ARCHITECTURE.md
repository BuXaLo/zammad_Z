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
