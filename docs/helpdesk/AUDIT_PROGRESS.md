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
| 2 | Жизненный цикл Ticket | Частично | Изучены Ticket model, Ticket create/update services и TicketsController; полный callbacks/jobs/events trace не завершён |
| 3 | Chat | Частично | Изучены модели Chat/Session/Message, REST routes/controllers, legacy UI entry points и часть specs; Chat → Ticket trace не завершён |
| 4 | AI | Частично | Найдены модели/services/controllers/policies/routes и Ticket coupling; полный frontend/GraphQL/settings/migrations inventory не завершён |
| 5 | Keycloak / OIDC | Частично | Изучены auth routes, OmniAuth initializer/strategy, SessionsController concern и Authorization provider; Keycloak realm/claims/roles configuration не проверена |
| 6 | Контрольные тесты | Частично | Найдены отдельные Chat/Ticket/AI GraphQL specs и правила запуска; тесты не запускались, полный baseline не зафиксирован |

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
