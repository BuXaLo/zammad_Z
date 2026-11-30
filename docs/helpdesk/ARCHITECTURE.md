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
