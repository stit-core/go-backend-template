<div align="center">

# go-backend-template

### Go HTTP-бэкенд со стандартами, строгими гейтами и чистой доменной архитектурой

Шаблон Go-бэкенда стандарта `stit-core`: `huma/v2` + `chi` + `pgx/v5` + `sqlc` + `uber/fx` поверх
китов [`golibinfra`](https://github.com/stit-core/golibinfra). Инфраструктурная механика (HTTP и
контракт ошибок RFC 9457, пул Postgres и миграции, структурные логи, JWT и сессии, transactional
outbox и NATS JetStream, аудит, антибрутфорс, OpenTelemetry, пробы и фоновые задачи) вынесена в
киты, а в сервисе живут изолированные бизнес-домены. ИИ-агенты (`Claude Code, Codex, Antigravity`)
ведут разработку через обвязку скиллов и правил, машинные архитектурные тесты `internal/archtest`,
дотошную проверку живого рантайма и чистую архитектуру без хвостов.

[![License](https://img.shields.io/badge/license-Apache--2.0-2563eb)](LICENSE)
[![Часть stit](https://img.shields.io/badge/stit-открытые_шаблоны-6366f1)](https://github.com/stit-core)
[![Go](https://img.shields.io/badge/Go-1.26-00ADD8)](#что-внутри)
[![API](https://img.shields.io/badge/API-huma%2Fv2_%2B_OpenAPI_3.1-0ea5e9)](#что-внутри)
[![DB](https://img.shields.io/badge/DB-pgx%2Fv5_%2B_sqlc-22c55e)](#что-внутри)
[![Observability](https://img.shields.io/badge/observability-OTLP_%2B_logkit-8b5cf6)](#что-внутри)

</div>

> Разработка ведётся в Gitea (`git.stit.tech/stit-core/go-backend-template`), публичное зеркало — [github.com/stit-core/go-backend-template](https://github.com/stit-core/go-backend-template). Сводная карта стандарта — в [профиле stit-core](https://github.com/stit-core).

## Место в проекте и процесс

Проект стандарта `stit-core` живёт в единой папке `~/git/<org>/`, развёрнутой из шаблона корня
[`harness-template`](https://github.com/stit-core/harness-template): все репозитории организации
клонируются внутрь вложенными папками, а работа ведётся из корня одной сессией агента по карте
`CLAUDE.md` (`AGENTS.md`, канон — [project-root.md](https://github.com/stit-core/project-infra-template-compose/blob/main/docs/reference/project-root.md)).
До написания кода продукт, пользовательские сценарии, дизайн-система, макеты, FSD-карта, сервисы и
их домены проектируются в `strategy/` (форк [`business-strategy-template`](https://github.com/stit-core/business-strategy-template)).

```text
business-strategy-template (<org>/strategy)   ← design-time источник истины: сервисы и их DDD-домены
        │  /init-service и /scaffold разворачивают домены в Go по stable-артефактам
        ▼
go-backend-template (<org>/backend)  ← вы здесь   ──► stit-core/golibinfra
        │  /release: образы <host>/<org>/<репо>{,-migrate}:vX.Y.Z + openapi.json + блок INFRA HANDOFF
        ▼
project-infra-template-compose (<org>/infra)  ← хаб: программы сквозных задач и выкатка (make bump)
```

Форк `<org>/backend` (папка `backend/` в корне проекта) читает `stable`-артефакты доменов из
соседней рабочей копии `../strategy`, строит контракт API `openapi.json` (снимок которого забирают
клиенты API), собирает образы `cmd/api` и `cmd/migrate` единым тегом `vX.Y.Z` и передаёт требования
к окружению и соседям блоком `=== INFRA HANDOFF ===` в хаб `<org>/infra`. Выкатка тега выполняется
только через хаб (`make bump`).

Рядом в контуре `stit-core` работают шаблоны поверхностей и сервисов
([`spa-frontend-template`](https://github.com/stit-core/spa-frontend-template),
[`seo-frontend-template`](https://github.com/stit-core/seo-frontend-template),
[`telegram-bot-template`](https://github.com/stit-core/telegram-bot-template),
[`mobile-template`](https://github.com/stit-core/mobile-template)), общие библиотеки китов
([`golibinfra`](https://github.com/stit-core/golibinfra),
[`pylibinfra`](https://github.com/stit-core/pylibinfra)) и живое эталонное приложение четырёх методов
[`stit-core-app`](https://github.com/stit-core-app). Стыки этого шаблона описаны в
[`docs/reference/ecosystem.md`](docs/reference/ecosystem.md), полный канон — в
[`ecosystem.md` хаба](https://github.com/stit-core/project-infra-template-compose/blob/main/docs/reference/ecosystem.md).

## Что внутри

- **HTTP и контракт API** — `huma/v2` поверх `chi`, строго типизированный `openapi.json` (OpenAPI 3.1
  из регистраций кода без запуска сервера), единый формат ошибок RFC 9457 (`httpkit.APIError`) и
  защита изменяющих cookie-операций и входа по `Origin`.
- **Хранилище и миграции** — `pgx/v5` + `sqlc` (типизированные SQL-запросы без ORM) и обратимые
  парные миграции `golang-migrate` с проверкой лесенки `up → down → up` по приложению и китам.
- **Сборка и жизненный цикл на `uber/fx`** — один runtime-бинарь `cmd/api` (HTTP, дренаж outbox,
  подписчики NATS JetStream и фоновые задачи `timerkit` с согласованным бюджетом остановки) и
  отдельный init-образ `cmd/migrate`; начальную учётную запись заводит `cmd/seed-admin`.
- **Изолированные домены** `internal/domain/<d>/` — чёткие слои (`entity`, `policy`, `usecase`,
  `trusted`, `events`, `metrics`, `delivery/{http,nats}`, `infra/*`, `module`), общение между
  доменами только через порты и адаптеры или события outbox.
- **Киты [`golibinfra`](https://github.com/stit-core/golibinfra)** — `httpkit`, `pgkit`, `logkit`,
  `telemetry`, `authnkit` (JWT, Argon2id, управляемые сессии), `bruteforcekit`, `auditkit`,
  `outboxkit`, `natskit`, `timerkit`, `healthkit`, `clockkit`, `idkit`, `archkit`.

**Инженерные гарантии и ресурсная гигиена:**

- **Машинная защита архитектуры и обвязки (`internal/archtest`):** границы слоёв и доменов
  (`archkit`), полнота таблиц ошибок и вызовов `policy`, детерминизм доменов, живые ссылки и якоря
  в документации, frontmatter правил и скиллов, пины базовых образов `@sha256:` и защита гейта от
  обхода проверяются детерминированно на каждом `make check`.
- **Верификация живого рантайма и сила тестов:** 100% покрытие statement'ов `internal/` и `pkg/` в
  совмещённом прогоне юнит- и интеграционных тестов на реальных контейнерах (`testcontainers`),
  мутационный контроль `make mutate` (`scripts/tools/mutants.txt`) и типизированный pytest e2e-харнес
  `test/` поверх собранного Docker-стека.
- **Чистая архитектура и ресурсная дисциплина:** образы собираются на `distroless` под `UID 65532` со
  встроенным `/app healthcheck`; старый код и хвосты конфигов удаляются тем же коммитом; ручные
  хотфиксы мимо Git запрещены; в Compose хаба контейнеру задаётся явный `mem_limit` (на VPS со
  сжатым разделом `zram` `zstd`), а логи проверяются на отсутствие тихих `WARN` и `ERROR`.

**Основные скиллы обвязки (`.claude/skills/` и `.agents/skills/`):**

| Скилл | Назначение |
|---|---|
| `/smartdev` | точка входа сессии: сводка `make status`, подъём контекста и переключение в нужный режим |
| `/init-service` | оркестратор онбординга свежего форка: стек → `/de-template` → свои домены → срез идентичности |
| `/stack-deep-dive` | проектирование 8 платформенных артефактов `docs/stack/*.md` до `status: stable` |
| `/de-template` | разворот `module path`, шапки `README.md`, `.env.example` и проводки платформы по `docs/stack/` |
| `/scaffold` | генерация домена из `../strategy`, ручки, события, миграции, поля, переменной окружения, порта или джоба |
| `/plan` | планирование многошаговых задач и фаз программ хаба в `.claude/plans/<slug>.md` и ведение бэклога |
| `/triage-failure` | раскрутка падений и багов сквозь слои до первопричины с обязательной петлёй `RED → GREEN` |
| `/infra-handoff` | фиксация изменений инфра-поверхности блоком `=== INFRA HANDOFF ===` и запись в накопитель |
| `/release` | выпуск lockstep-образов `api` и `migrate` тегом `vX.Y.Z` в реестр и печать итогового handoff хабу |
| `/upgrade` | обновление версии `golibinfra` по аннотациям тегов и перенос обвязки шаблона через `make template-update` |

## Быстрый старт и форк

**1. Создание форка и защита шаблона от случайного push:**

Создайте `<org>/<service>` (первый бэкенд проекта — `<org>/backend`) через **Use this template** в
Gitea, склонируйте в корень проекта `~/git/<org>/backend`, сразу закройте push в `template`,
настройте SSH-доступ к приватным модулям Gitea и установите закреплённые инструменты:

```bash
git clone git@git.stit.tech:<org>/backend.git ~/git/<org>/backend && cd ~/git/<org>/backend
git remote add --no-tags template git@git.stit.tech:stit-core/go-backend-template.git
git remote set-url --push template no_push
git config --global url.git@git.stit.tech:.insteadOf https://git.stit.tech/
make setup && make check
```

**2. Первичная привязка к продукту (`/init-service`):**

Откройте сессию ИИ-агента (`Claude Code, Codex, Antigravity`) и запустите `/init-service`: скилл
проведёт планом через проектирование стека (`/stack-deep-dive`), разворот платформы (`/de-template`),
генерацию продуктовых доменов из `../strategy` (`/scaffold`) и настройку доменов идентичности
(`identity: own` со всеми доменами, `own` без `verification` и брокера либо `identity: external` с
удалением эталонных доменов). Не правьте фундамент вручную до прохождения онбординга.

**3. Локальный запуск и сквозной смоук:**

```bash
make local-deps-up      # поднять локальные Postgres и зависимости подключённых китов (NATS, Redis, MinIO)
make e2e-smoke          # собрать образы, прогнать миграции и pytest smoke-набор на живом стеке
make local-deps-down    # остановить локальные зависимости
```

**4. Сборка вне инфраструктуры stit (с GitHub):**

Для сборки и проверки проекта вне сети `git.stit.tech` переключите модуль `golibinfra` на публичное
зеркало GitHub актуального тега из `go.mod`:

```bash
go mod edit -replace git.stit.tech/stit-core/golibinfra=github.com/stit-core/golibinfra@v1.9.1
go mod tidy
```

**5. Штатное обновление обвязки и китов (`/upgrade`):**

```bash
make template-update                                 # показать новые теги template/v* и их аннотации
make template-update TO=template/v1.7.0 PATHS=-      # трёхсторонний перенос обвязки (.template/paths)
make gen && make check
```

## Команды и гейты

Единый интерфейс — `make <verb>` (`make help`). Канонический гейт перед коммитом и `push` (его же
выполняет `pre-push` хук в чистом `worktree`) — **`make check`** (полный состав —
[`CLAUDE.md`](CLAUDE.md) § Команды).

| Команда | Назначение |
|---|---|
| `make check` | полный гейт: `fmt-check` + `vet` + `lint` + `migrations-check` + `test-int` + `build` + `gen-check` + `cover-check` (100%) |
| `make test` / `make test-int` | быстрые юнит-тесты (`-race`) без Docker / полный прогон с интеграционными тестами на `testcontainers` |
| `make gen` / `make gen-check` | регенерация `sqlc`, моков `mockery` и контракта `openapi.json` / проверка отсутствия дрейфа |
| `make fmt` / `make lint` | форматирование `gofumpt -extra` + порядок тегов `tagalign` / статический анализ `golangci-lint` |
| `make mutate` | мутационный прогон по `scripts/tools/mutants.txt` (`A=--anchors`, `A=--build`, `A=--strict` перед релизом) |
| `make e2e` / `make e2e-smoke` | полный e2e-набор `test/` (сначала `ruff` и `mypy`, затем Docker-стек и `pytest`) / быстрый `-m smoke` |
| `make status` / `make doctor` | сводка ветки, сборки, дрейфа, `infra-touch`, планов и версии шаблона / preflight окружения и `remote template` |
| `make validate-stack-docs` / `make plan-check` | валидация платформенных артефактов `docs/stack/` и планов `.claude/plans/` |
| `make release VERSION=vX.Y.Z` | preflight, гейт, `e2e-smoke`, `govulncheck`, тег, push образов `api` и `migrate` + блок `=== INFRA HANDOFF ===` |

Зона сервиса заканчивается публикацией образов в реестр (`/release`,
[`docs/reference/release.md`](docs/reference/release.md)): выкатка на среды выполняется исключительно
из хаба `<org>/infra` командой `make bump` с проверкой `make ps` и чистоты логов сервиса.

## Документация и статус

| Документ | Содержание |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) / [`AGENTS.md`](AGENTS.md) | операционное ядро, инварианты, маршрут задачи и границы для ИИ-агентов |
| [`docs/README.md`](docs/README.md) | полная карта документации репозитория |
| [`docs/contributing.md`](docs/contributing.md) | устройство мультиагентной обвязки `.claude/` и `.agents/`, хуки, самозащита гейта и теги `template/v*` |
| [`docs/reference/architecture.md`](docs/reference/architecture.md) | раскладка каталогов и слоёв домена, порты и адаптеры, `fx`, контракт ошибок API, outbox и граница с `golibinfra` |
| [`docs/reference/domain-mapping.md`](docs/reference/domain-mapping.md) | маппинг DDD-артефактов из `../strategy` в Go-код и миграции сервиса |
| [`docs/reference/ecosystem.md`](docs/reference/ecosystem.md) | роль сервиса в корне проекта, чтение из `strategy` и контракт с хабом `infra` |
| [`docs/reference/release.md`](docs/reference/release.md) | выпуск lockstep-образов, `INFRA HANDOFF`, версионирование и порядок отката |
| [`docs/stack/README.md`](docs/stack/README.md) | контракт 8 платформенных артефактов стека для `/stack-deep-dive` и `/de-template` |
| [`test/README.md`](test/README.md) | устройство типизированного pytest e2e-харнеса и Docker-стека |
| [`SECURITY.md`](SECURITY.md) | модель безопасности эталонных доменов идентичности, cookie-сессий и проверки `Origin` |

**Статус шаблона (`template/v1.7.0`):** доменная архитектура, машинные инварианты `internal/archtest`,
совмещённый тестовый контур со 100% покрытием и мутационным раннером, e2e-харнес, мультиагентная
обвязка (`.claude/` и `.agents/`), срезы онбординга (`/init-service`, `/de-template`) и перенос
обновлений `make template-update` стабильны и обкатаны на боевых проектах и эталонном приложении
[`stit-core-app`](https://github.com/stit-core-app). Открытые кандидаты и инженерные вопросы на
следующие выпуски (включая `cookie-host-prefix` и профили сервисов без БД или собственных доменов)
ведутся в [`.claude/plans/backlog.md`](.claude/plans/backlog.md).

Открытый шаблон экосистемы [stit-core](https://github.com/stit-core) (вопросы и обратная связь —
Telegram [@gommgo](https://t.me/gommgo)). Распространяется под лицензией **Apache-2.0**
([`LICENSE`](LICENSE)).
