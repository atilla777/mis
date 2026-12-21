---
type: Development Plan
title: План разработки пакета MIS по сессиям
status: stable
description: Единственный простой список прогресса при создании MIS без RIS и Beads.
---
# Простой план создания MIS

## Назначенная работа — размер связанных задач (2026-12-21)

**Прогресс:** `completed`. В этом коммите три методики планирования согласованы
с требованиями: перед записью проверить объединение связанных предложений,
сохранить все критерии и зависимости, оценить нагрузку полного цикла и ревью.
Возможность параллельного запуска сама по себе разделения не требует.
**Проверки:** 10 тестов обновления и 7 установки прошли; проверены имена 15
скиллов, локальные ссылки и пробелы. Сверены сценарии `tests/planning-granularity.md`,
включая общую панель, отдельную поставку и перегрузку совокупной проверки.
Фактическое поведение агента и расход токенов не измерялись.
**Следующий шаг:** другой работы в исходном проекте не назначено.

## Назначенная работа — лимит активных задач Dispatcher (2026-12-21)

**Прогресс:** `completed`. В этом коммите лимит по умолчанию снижен с 6 до
5 активных задач на проект. Лимит 12 открытых задач и приоритет глобального
и проектного YAML сохранены.
**Проверки:** `go test -race -count=1 ./...` и `go vet ./...` — PASS.
Проверены загрузка значения по умолчанию, переопределения YAML и запуск не
более пяти из девяти готовых задач без повторных запусков.
**Следующий шаг:** новой работы не назначено.

## Назначенная работа — быстрый полный статус Snyrk (2026-12-14)

**Прогресс:** `completed`. `mis-dispatcher --status` строит дерево и блокировки
из одного ответа `bd list --json`, без повторных пакетных запросов `bd dep list`.
В ID-режиме сохранены ограничение поддеревом и точечные чтения; тайм-ауты
CLI сообщаются явно. Коммит реализации: `f236566`.
**Проверки:** `go test -race -count=1 ./...`, `go vet ./...`, тесты установщика
и реальный CLI smoke на `bd` 1.3.1 — PASS. Smoke проверяет связанные worktree,
план на 134 записях, отсутствующий внешний блокер и неизменность Git и Beads
при чтении. В Snyrk полный отчёт завершился с кодом 0 за 5,6 с, показал
`0/13` задач в открытой вехе и направленные блокировки. Старый замер: 4 мин
53 с и код 1. Это наблюдения на конкретном окружении, не гарантия задержки.
**Следующий шаг:** новой работы не назначено.

## Назначенная работа — dispatcher reservation identity (2026-11-24)

**Прогресс:** `completed` в ветке `fix/dispatcher-reservation-identity` (base
`ff68604`). Реализация поручена `standard`; отдельный read-only `advanced`
выявил 2 medium required text fixes. R1/R2 исправлены автором, независимый
re-review полного четырёхфайлового снимка — PASS, обязательных замечаний нет.
Устранена неоднозначность matching `metadata.mis_dispatcher` в
`skills/mis-flow-run/SKILL.md` и `docs/product/dispatcher.md`: identity — равенство
`version`/`project`/`task`/`session`, причём `session` равен текущему native
`OPENCODE_SESSION_ID`; сравниваются поля, не JSON целиком. R1: равенство metadata
не заменяет ground truth — `task` сверяется с фактическим ID точного Bead,
`project` — с canonical root фактического проекта (первый checkout, не Git
common-dir), отдельно проверяется canonical Git common-dir; `version=1` и native
session check сохранены. `phase` — этап отправки, не identity: штатная пара Beads
`submitted` / session `reserved` допустима. R2: `submitted` фиксирует
намерение/этап перед отправкой (запись до Command) и не доказывает ни попытку API,
ни delivery, поскольку crash возможен до вызова. Зафиксирован запрет выравнивать
metadata, снимать reservation, создавать другую сессию или повторять command из-за
этого расхождения. Ownership/requirements/dependencies проверки сохранены. Runtime
не менялся; строгая phase-sensitive проверка reservation непосредственно перед
первоначальным submit не ослаблена.
**Проверки:** новые Go regressions `TestSubmittedBeadsReservedSessionIdentity` и
`TestReservationIdentityMismatchRejected` (version/project/task/session в Beads и
metadata, фактический Session.ID) — PASS; `go test -race -count=1 ./...`,
`go vet ./...`, `gofmt -l`, build, `git diff --check`, 51 Python tests — PASS;
independent review независимо подтвердил full Go race/vet/build и 51 Python PASS.
После R1/R2 менялся только текст: runtime/tests bytes не менялись, полный прогон
не повторялся; затронутый текст и `git diff --check` проверены.
**Ограничения:** изменения только docs/тесты; live metadata, потребители,
установленные skills, Snyrk и чужие worktree не затрагивались. Fresh-model e2e
не выполнялся; runtime покрыт unit-регрессиями, поведение агента текстом не доказано.
**Review:** отдельный advanced `ses_df24b1f5cffelj2qFuzy505Kg8`; R1/R2 resolved.
Полный снимок реализации (sorted path + NUL + bytes + NUL четырёх изменённых
файлов): SHA256 `dcf724f8c506aa779cbe8f2e6b39f85629071ffcfb787c94e506dade0a0d74f9`.
Эта последующая запись меняет только progress в плане.
**Публикация:** коммит реализации `3c2ac41d7ee94e1bc692268e75d6da745ee8ec16`,
обычный non-force push в `origin/main`; отдельный `git ls-remote` подтвердил SHA.
**Следующий шаг:** для применения в Snyrk нужно штатное обновление установленного
MIS по опубликованной ревизии, затем новая сессия с обновлённым skill. Обновление
потребителя не выполнялось. Новая реализационная работа не назначена.

## Назначенная работа — индикаторы MIS Sessions (2026-11-12)

**Прогресс:** `completed`. По запросу пользователя bar показывает `▶ N` акцентным
цветом для работающих задач, `Ⅱ N` для паузы, красный `? N` для native pending
forms/permissions и `! N` для ошибок задач. Метки совместимы, красный приоритетен;
без задач обычный MIS. В popup добавлены подсказка, `? N` на проекте и русские
подписи состояний. Счётчики по всем проектам, дети входят в root-задачу;
stale/глобальная ошибка не выдаются за текущую работу или вопросы.
Helper, scheduler, запросы API и правила окон не менялись.
**Проверки:** 51 Python unit test — PASS, расширенный QML smoke с реальными
Omarchy компонентами (счётчики, цвета, смешанные состояния, stale, ошибка и
восстановление) — PASS; manifest validation и `git diff --check` — PASS.
Установленный plugin связан с этим checkout, выполнен `shell rescanPlugins`.
**Оповещения:** найден отдельный пользовательский `quiet-notifications`, уже на
API V2; 29 его существующих tests — PASS. Причина сообщённого ложного popup не
воспроизведена; код и конфиги уведомлений не менялись. Для диагностики нужен
точный текст/скриншот уведомления и сессия, в которой оно возникает.
**Ограничения:** без модели и живого вопроса; состояния UI проверены fixtures.
Частота обновления прежняя, 15 секунд плюс чтение inventory; не мгновенный push.
**Следующий шаг:** пользовательская проверка индикации; отдельная диагностика
popup после получения примера. Следующая реализационная сессия не запускалась.

## Назначенная работа — Omarchy Sessions (2026-11-12)

**Прогресс:** `completed` (исходники, проверки и подключение по отдельному запросу). По согласованному в разговоре интерфейсу: без Herdr,
проекты автоматически, до четырёх обычных окон OpenCode, раскрывающийся список,
замена выбранного слота, автоматическое скрытие подтверждённо завершённых задач.
Отдельный необязательный Omarchy plugin, без изменений dispatcher и package flows.
Результат: `integrations/omarchy/mis.sessions/` — QML popup, Python stdlib helper,
Lua grid и инструкция отдельного подключения. Native API только GET, Beads только
`--readonly`; root/child и точная reservation проверяются. Ошибки/пропавшая связь
не означают completion: прежние окна сохраняются как stale. Last-focused slot
заменяется внутри того же Kitty окна; helper завершает только свой дочерний TUI,
не process group и не сервер. Владение окнами подтверждается initialClass/class
и точным argv Kitty. Именованные `mis-<hash>` workspaces, штатные биндинги без изменений.
**Проверки:** все 49 Python unit tests — PASS (26 новых, 23 существовавших),
Go 1.25.4 `go test -race ./...`, `go vet ./...`, whitespace, Omarchy manifest validation — PASS.
Четыре живых smoke без LLM — PASS на OpenCode 2.0.32, Hyprland 0.56.2, Kitty 0.48.2:
TUI SIGTERM при продолжающейся server-side shell-команде; четыре dummy окна 2x2,
fullscreen/restore и отсутствие launch focus stealing; реальная загрузка QML с
компонентами Omarchy; четыре настоящих TUI и пятая disposable session с заменой
выбранного слота, фокусом, сохранением всех server sessions и cleanup окон пустого
проекта. Fixtures sessions удалены только после проверок, модели не вызывались.
Readonly discovery также проверено на существующих dispatcher metadata; старая
некорректная test reservation изолируется как предупреждение отдельного проекта.
**Review:** саморевью; независимый агент не использовался.
**Коммит реализации:** `770c0c9` (`feat: add native Omarchy dispatcher session cockpit`).
**Ограничения:** нет пилота при реальной генерации модели и проверки popup в
пользовательском bar layout; QML smoke загрузил реальный компонент отдельно.
Есть native GET→TUI create-if-missing race при concurrent session delete; описан.
Полный session inventory постраничный, без latency SLA. На этапе реализации
пользовательские конфиги, пакеты, бинарники и реальные задачи не менялись;
временные Lua rules снимались reload. Последующее подключение описано ниже.
**Подключение (отдельный запрос пользователя):** `~/.config/omarchy/plugins/mis.sessions`
связан с проверенным checkout; в пользовательский `hyprland.lua` добавлен только
`dofile` layout. Обе исходные настройки сохранены рядом как
`hyprland.lua.bak.mis-sessions-20261112-094120` и
`shell.json.bak.mis-sessions-20261112-094120`. Native `omarchy plugin enable
mis.sessions right` добавил виджет справа без изменения биндингов/прочих widgets.
Reload/configerrors — PASS; plugin обнаружен и enabled, runtime snapshot обновляется,
`shell summon mis.sessions` — ok; ошибок загрузки MIS QML в live shell log нет.
На момент подключения незавершённых dispatcher-задач нет, поэтому окна не открыты.
Остаётся видимое предупреждение о старой некорректной disposable reservation
`/tmp/opencode/mis-dispatcher-contract-geancm0l`; запись не удалялась/не исправлялась.
Никакие prompts, claims, metadata updates или session delete при установке не выполнялись.
**Устранение предупреждения (отдельный запрос пользователя):** у пустой тестовой
`ses_misdispatchertest20261111` подтверждены отсутствие сообщений, активности,
дочерних сессий и расхода токенов. Исходная запись сохранена в
`/tmp/opencode/mis-idle-contract-before-cleanup-8tx0ud44.json`. Native PATCH
`metadata: {}` очистил единственную некорректную привязку `mis_dispatcher`, сама
сессия сохранена. Для PATCH временно восстановлен отсутствовавший каталог fixture,
после проверки он удалён как пустой. Read-only scan: `errors: {}`; рабочие
проекты, задачи, настройки и исходники плагина не менялись.
**Следующий шаг:** пользовательская проверка удобства по мере новых задач dispatcher.
Новая реализационная работа не назначена. Это не установка через MIS flows.

## Назначенная работа — inherited dispatcher metadata (2026-11-12)

**Прогресс:** `completed`. Исправление опубликовано, глобальный бинарник обновлён
на этом компьютере по явному запросу пользователя.
**Причина:** read-only API-проверка трёх предупреждений в snyrk подтвердила native
дочерние сессии с унаследованной reservation родителя. Reverse inventory ошибочно
требовал отдельную Beads-связь для каждого ребёнка. Теперь совпадающая reservation
допускается только при подтверждённой цепочке `parentID` до точного Beads-linked
root; реальные дубли, чужие связи, отсутствующие parents/root и циклы блокируют
новые запуски. Claim, at-most-once submit и подсчёт task slots не менялись.
**Проверки:** регрессия до исправления — FAIL для child/grandchild/completed-child;
после — PASS. Проверены 11 вариантов родства/конфликтов и сохранение active/open
счётчиков. Go 1.25.4 build, `go test -race -count=1 ./...`, `go vet ./...`,
`gofmt -d`, `git diff --check`, 4 Python bootstrap tests — PASS. Выполнено
саморевью diff; independent-agent review не проводилось. Новые AI-сессии и
пользовательские задачи не запускались, metadata проектов не менялись.
**Публикация/установка:** коммит `637832d8a2b10c9826ac22d7cd8fa1fae5876210`,
обычный push в origin/main; `git ls-remote` подтвердил полный SHA. Pinned bootstrap
после fetch установил именно эту ревизию в `~/.local/bin/mis-dispatcher`, повторно
выполнив package tests и build. Первый вызов остановился до замены из-за mise
Go shim без выбранной версии; повтор с `/usr/bin/python3` и явным Go 1.25.4 PATH
успешен. Конфиги не менялись. `command -v` указывает на установленный путь,
`--help` — PASS; SHA256 бинарника:
`3df49fe424bb9df089dac49a044c00e6e6bfce2afa9f01d12104e4b46620764b`.
Scheduler в пользовательском проекте для проверки не запускался.
**Следующий шаг:** новая работа не назначена. Уже работающий dispatcher не
заменяется в памяти: пользователь перезапускает его самостоятельно (Ctrl+C
не останавливает принятые OpenCode сессии). Эта запись — отдельный docs-коммит.

## Назначенная работа — ускорение CLI status (2026-11-12)

**Прогресс:** `completed`. По запросу пользователя исправлена задержка
`mis-dispatcher --status` из-за последовательных per-issue запусков `bd`.
Связи родителей и блокировок читаются native `bd dep list` пакетами до 128 ID;
multi-ID records проверяются по source/target/type, singleton сохраняет обе
поддерживаемые формы. Закрытые записи, диагностика, счётчики, scope и проверки
циклов сохранены. Нет кэша, прямого SQL или изменений scheduler/AI flow.
**Ревью:** выполнено саморевью полного diff; independent-agent review не проводилось.
Проверены границы пакетов, неверные endpoints/type/shape, дубли, частичный отказ,
несколько пакетов блокировок и циклы внешних prerequisites. Добавлены регрессии
числа CLI-вызовов на 1/128/129/500 дочерних записях и 260 открытых задачах.
**Проверки:** Go 1.25.4 build, `go test -race -count=1 ./...`, `go vet ./...`,
`git diff --check` — PASS. Расширенный `tests/status_cli_smoke.py` — PASS на
bd 1.3.1: `/tmp/opencode/mis-status-8tgmrgk8`, включая 134 записи, два пакета
связей, ID scope, linked worktree и неизменность issues/Git HEAD/Dolt status.
На отдельной disposable fixture `/tmp/opencode/mis-status-5f_gjyum` с 134
записями один сравнительный замер установленного старого и нового бинарников:
21.979 → 5.021 s (около 4.4×), stdout полностью совпал. Это не latency SLA и не
замер пользовательского проекта. OpenCode API/модели не запускались.
**Ограничения:** ID-режим по-прежнему отдельно читает детей каждого узла;
CLI-чтения не дают транзакционный снимок. Рабочие проекты и глобальный бинарник
не обновлялись. Обновление бинарника — отдельная установка pinned bootstrap.
**Коммит реализации:** `6e9ece1` (`fix: batch dispatcher status dependency reads`).
Обычный push в origin/main выполнен; `git ls-remote` подтвердил SHA
`6e9ece1be8cb10f73b60a505229043060bc77079`. Эта запись — отдельный docs-коммит.
**Следующий шаг:** новая работа не назначена; глобальный бинарник остаётся старым
до явной установки проверенной ревизии.

## Назначенная работа — CLI status (2026-11-11)

**Прогресс:** `completed`. По запросу пользователя: `mis-dispatcher --status [ID]`
печатает разовый read-only план без LLM, scheduler, OpenCode API, конфигурации или
блокировки dispatcher. Без аргументов старый scheduler сохраняется. Дерево в
формате существующего status-скилла; скилл остаётся, рекомендация следующего
действия в CLI не переносится. Никакой установки бинарника в рабочий HOME или
запуска моделей в пользовательских проектах.

**Результат:** CLI flag/help, отдельное чтение unlimited all-status Beads или
точного поддерева, native parent/blocks, закрытые ancestors и счётчики прямых
детей, внешние prerequisites, неизвестные поля и диагностика ошибок/циклов.
При неполноте/несогласованности exit 1 и доступная часть отчёта; ложного пустого
плана нет. Root detection отделён от требований execution; status не берёт lock.
Transport теперь уважает явный `TMPDIR`; обычный temp default сохранён.
README/product contract актуализированы; package skills/commands не менялись.
**Проверки:** Go 1.25.4 build, `go test -race -count=1 ./...`, `go vet ./...`,
whitespace — PASS. Status unit tests покрывают scope, counters, closed context,
unknown fields, explicit/native edges, invalid JSON/null/duplicates, missing ID/
parents/blockers, parent/blocks cycles, redirects и held scheduler lock.
`tests/status_cli_smoke.py` — PASS на реальном bd 1.3.1/embedded Dolt:
`/home/aleksei/.cache/mis-status-checks/mis-status-46zdscf4`; проверены дерево,
ID scope, external blockers, invalid scheduler YAML/arguments, linked worktree,
неизменность issue inventory/Git HEAD/Dolt status. OpenCode/model не вызывались.
**Ограничения проверки:** системный `/tmp` возвращает disk quota exceeded;
Go/новый smoke проверены с явным TMPDIR в пользовательском cache, без очистки
чужих данных. 23 старых Python unit tests установки не смогли подготовить fixtures
из-за жёсткого `/tmp/opencode` (игнорируют TMPDIR); их PASS не заявляется.
Нет independent-agent review или гарантии транзакционного снимка concurrent DB.
Глобально установленный бинарник и пользовательские проекты не обновлялись.
**Коммит реализации:** [`098af75`](https://github.com/atilla777/mis/commit/098af75f3ea07fcf431e244f62cd1919a83114b0)
— код, тесты и пользовательская документация. Обычный push в origin/main выполнен;
отдельный `git ls-remote` подтвердил полный SHA
`098af75f3ea07fcf431e244f62cd1919a83114b0`. Эта отметка — отдельный docs-коммит.
**Следующий шаг:** новая работа не назначена; обновление глобального бинарника —
отдельная явная установка по существующей процедуре pinned bootstrap.

## Назначенная работа — MIS Dispatcher (2026-11-11)

**Прогресс:** `completed`. Границы — Go CLI для текущего проекта, без реальных
AI-запусков в пользовательских проектах и без установки бинарника в систему.
**Минимальный дизайн:** Go `cmd/mis-dispatcher` + internal package; native
`opencode api` как transport с штатными discovery/auth, `bd` CLI как единственное
хранилище. Канонический первый Git checkout, проверка `bd where`, flock по hash
канонического пути. Defaults → global → project YAML перечитываются каждый цикл.
Beads metadata `mis_dispatcher` хранит version/project/task/client-generated
session ID/phase до API create; OpenCode получает ту же связь при create.
Резервирование guarded open/unassigned, native atomic claim выполняет только
существующий `/mis-run`; минимальная кооперативная проверка reservation в run.
Неизвестные create → GET заранее записанного ID, без повторного create; durable
submitted до command, неизвестная отправка никогда не повторяется автоматически.
Crash в промежутке оставляет резервирование для ручной проверки существующей
сессии; никакого собственного task DB/журнала. Closed Beads — проверяемый сигнал
завершения задачи, idle — PAUSED. Pending forms/permissions — WAITING_USER,
native active — RUNNING, structured outcome failed — FAILED; учитываются дети.
Конфликт inventory останавливает новые запуски, не существующие сессии.
**Проверенные контракты:** installed OpenCode 2.0.32 `/openapi.json`, API docs V2,
session.create с supplied ID/location/metadata и GET реально проверены на idle
fixture `/tmp/opencode/mis-dispatcher-contract-geancm0l`; prompt не отправлялся.
bd ready/list/show/where/update help и реальный guarded `--set-metadata` read-back:
значение сохраняется строкой JSON, остальная metadata не заменяется. Claim и
worktree остаются прежним MIS; install/update package engine не собирает бинарник.
**Реализация:** `cmd/mis-dispatcher`, internal package, YAML overlay, CLI/API
adapters, safe reservation/at-most-once submit, периодический цикл, native pending
forms/permissions и children, cancel/SIGINT/SIGTERM без session interrupt.
Bootstrap отдельный, pinned Git blobs + tests/build + atomic user binary replace;
project install/update контракт сохранён. Документация и ссылка AGENTS добавлены.
**Проверки:** Go build / `go test -race -count=1 ./...` / `go vet ./...` — PASS;
23 Python tests (включая 4 isolated-HOME bootstrap tests с fake Go) — PASS.
Регрессии S2/S3/S4/S9 — PASS: fixtures `/tmp/opencode/mis-s2-2br60yqi`,
`/tmp/opencode/mis-s3-rug48dpj`, `/tmp/opencode/mis-s4-contract-mns1s17h`,
`/tmp/opencode/mis-s9-ephfx9qq`. Discovery — 15 skills с точными bytes/paths.
Реальный собранный binary в S3 disposable consumer с hard zero limits: native
preflight/list/ready/snapshot, Ready1/Active0/Open0/Started0, SIGINT → exit0;
ни одного prompt/claim/новой сессии от dispatcher. Это не model e2e.
**Review:** independent read-only advanced `ses_e35ef2336ffeBwU2ifW1tM5MLP`:
initial changes required, M1 (waiting background child скрывал working parent)
и M2 (лишняя dispatcher-сессия той же Task не обнаруживалась). Исправлены:
native active parent считается консервативно, пока нет его собственного pending;
reverse inventory проверяет точную session/reservation. Regression cases добавлены.
Дополнительно real zero-limit run выявил truncated JSON в OpenCode CLI 2.0.32
stdout pipe; transport теперь получает stdout через временный regular file
(0600, cleanup), повторный zero-limit run PASS. Beads routing/preflight перенесены
в каждый цикл: временный отказ в том числе на старте не завершает scheduler.
**Границы:** нет реального модельного `/mis-run` запуска диспетчером и установки
в пользовательский HOME. Кооперативная reservation не защищает от произвольного
external `bd --claim`/старого уже загруженного flow. Crash до/после submit marker
может потребовать ручной отправки в той же сессии; at-most-once не exactly-once.
Без native признака drain-wait активный parent с waiting child может консервативно
занимать слот; это не разрешает превысить active limit. Canonical root relocation
требует ручного reconciliation. Старые remote/ручной merge authority не менялись.
**Финальное review:** тот же независимый advanced-контекст — **PASS**, M1/M2
resolved, remaining required findings нет. Полный 20-file кандидат относительно
`e70a242`, fingerprint `sorted path + NUL + bytes + NUL`:
`b1e83f1d3ad44b688f13a6dc7154ee365fffdd17295bdbab011e2e03feac2428`.
Reviewer самостоятельно повторил race tests/vet/build/23 Python tests/whitespace;
эти progress-only отметки исключены из runtime review fingerprint.
Реальный bootstrap дополнительно дважды прошёл tests/build/atomic install в
**disposable HOME** `/tmp/opencode/mis-dispatcher-bootstrap-real-t7qze5mg/home`:
ELF bytes, mode, отсутствие staged leftovers и сохранность YAML подтверждены.
Первый запуск через mise Python shim сбросил PATH и не нашёл настроенную Go
версию; повтор через реальный Python interpreter + явный установленный Go прошёл.
Никакой установки/настройки Go в системе не делалось.
**Коммит:** [`08c6049`](https://github.com/atilla777/mis/commit/08c60494ee28e8c7f5dc90e7b5a600b4fbaa4b46)
— реализация/тесты/docs; обычный non-force push в `origin/main` выполнен,
отдельный `git ls-remote` подтвердил полный SHA
`08c60494ee28e8c7f5dc90e7b5a600b4fbaa4b46`, рабочая копия была чистой.
Эта финальная отметка публикуется отдельным progress-only docs-коммитом.
**Блокер:** нет. Новая реализационная сессия не назначена; реальные AI-пилоты и
установка в рабочий HOME не выполнялись и требуют отдельного разрешения.

Это **план разработки самого пакета MIS**, а не рабочий процесс MIS для проектов-потребителей. Для этого репозитория **не применять MIS, RIS, Beads, формулы, эпики, roadmap/skills-фреймворк**. Только Git, проверки и этот Markdown.

## Правила коротких сессий

- Каждая новая OpenCode-сессия читает `AGENTS.md`, этот файл и source-map, затем выбирает **первую незавершённую сессию**.
- Одна сессия заканчивается самостоятельным проверяемым результатом и одним/несколькими логическими Git-коммитами.
- Не создавать второй трекер, дневники или handoff-документы. В этом файле фиксировать только `status`, итог, проверки, commit SHA/ссылку, конкретный blocker и следующую сессию.
- Не стремиться к идеальному переносу всего RIS. Копировать нужное, исправлять необходимые связи, делать минимальный end-to-end тест.
- Если сессия прервана, следующая восстанавливает `git status/log`, перечитывает выполненные пункты и завершает ту же сессию; не повторяет проверенные эффекты.
- Разрешённые по текущему поручению изменения, проверки и обычные Git-коммиты не требуют формального промежуточного согласования. Соблюдать реальные ограничения среды.

## S1 — Основа пакета и портативные методики

**Цель:** корректно обнаруживаемый набор скиллов, большая часть базовых методик перенесена.

- [x] Создать каталоги `skills/` и `commands/opencode/` (не использовать Beads).
- [x] Зафиксировать конкретный RIS Git SHA в `source-map.md`; проверить лицензии и необходимые ресурсы.
- [x] Скопировать `ris-port-op-interview`, `ris-port-op-implement-change`, `ris-port-op-review-change` с `references/` в `mis-*`, меняя только имена и технические ссылки; проверить diff с источником.
- [x] Создать минимальный `mis-proj-lib-common` (политики диалога, автономности, достоверности, отчёта и recovery без RIS config).
- [x] Написать две OpenCode command Markdown-заготовки и два flow-скелета с корректным frontmatter/описанием, **без фиктивной рабочей реализации**.
- [x] Проверить обнаружение скиллов в тестовой установке OpenCode, отсутствие обязательных `ris-*` зависимостей, выполнить простые portable dry-runs.

**Критерий завершения:** новые имена обнаруживаются, портативные операции читаются, источники/отличия зафиксированы, нет ложного заявления о готовом `mis-plan`/`mis-run`.

**Прогресс:** `completed` (результат S1 проверен и опубликован)  
**Результат и проверки:** Созданы шесть скиллов и два command-фасада; workflow явно не реализованы. RIS `a2a68cbe0a7c0bd5950cd448fa65f7bcc4424690`, MIT notice сохранён. Сравнение всех шести portable-файлов: только три переименования frontmatter `name`, references и лицензия побайтово совпадают. Проверены локальные Markdown-ссылки, имена папок, наличие всех условных ресурсов; оставшиеся RIS-упоминания только отрицают зависимость, исполняемых ссылок нет. OpenCode **2.0.32**, временная установка `/tmp/opencode/mis-s1-njq5_6ic/.opencode/{skills,commands}`: `/api/skill` подтвердил шесть ID, реальные локальные пути и точные тела; `/api/command` подтвердил обе команды и descriptions; `$ARGUMENTS` и ссылки на flow проверены статически. Использован явный query `?location%5Bdirectory%5D=...` (CLI `--param` в этой проверке не выбирал нужную location). SHA256 пакета `skills/` + `commands/`: `a58378fb0117d937eded41ce209be4c0dd2d1ca8bf69d9ea817cd6a99b7cad6d` (лексикографически отсортированные относительные пути, для каждого `path + NUL + bytes + NUL`).

Portable dry-runs выполнены вручную в текущем контексте, без RIS/Beads/Git и без отдельного модельного прогона: (1) limited interview на синтетическом контракте «integer increment +1, без побочных эффектов», достаточность — известны вход/выход/границы и три примера; все ответы заданы test caller, неизвестных существенных ветвей нет, остановка без вопросов и без сохранения требований; (2) реализация в `portable/` временной копии, режим TDD: `python -B -m unittest -v test_change` дал ожидаемый RED (три assertion failures для `0`, `-1`, `4`), затем GREEN (один тест, три subtests) после единственной правки `return value + 1`; (3) read-only self-review этих двух файлов по заданному контракту: required fixes и optional recommendations пусты, независимый gate **не подтверждён**, отдельного reviewer не запускали. SHA256 fixture: `change.py` — `833556db828032d49efc4c58a380411c53465c917da89bf613a607a10cee2ba6`, `test_change.py` — `615c5323f1f99aff058c776da77e78eed6d91dcd83b57331a178305f61cb53a4`. Это ограниченная проверка переносимости, не доказательство поведения будущих flow или e2e. Приёмка S1 покрывает изоляцию/ресурсы/сохранность методик; функциональные критерии MVP для S2–S5 пока не подтверждены.  
**Коммит:** [`b98046a`](https://github.com/atilla777/mis/commit/b98046ac6f52f63131d56461f84c928e98cda760) — основа пакета S1 и исходные требования. По явному поручению пользователя инициализирован Git, создан публичный `atilla777/mis`, выполнен non-force push в `origin/main`; `git ls-remote` подтвердил полный SHA `b98046ac6f52f63131d56461f84c928e98cda760`, GitHub API подтвердил `visibility: public` и default branch `main`. В `AGENTS.md` закреплено постоянное разрешение на commit/push завершённой работы без повторного подтверждения. Перед публикацией проверены все 33 файла, типовые шаблоны секретов и имена credential-файлов; кэш исключён через `.gitignore`. Git whitespace-check проходит с разрешёнными Markdown hard breaks (`git -c core.whitespace=-blank-at-eol diff --cached --check`).  
**Блокер:** Нет. Следующая реализационная сессия — S2, без повторного переноса S1.

## S2 — Планирование и native Beads

**Цель:** работающий `/mis-plan` от `docs/product/` до Beads Epic/Task/blocks.

- [x] Создать минимальную фиксированную `mis-proj-op-beads` из проверенных операций RIS (`bd`, native graph, update, publish, read-back).
- [x] Создать portable `mis-port-op-plan-milestones` и `mis-port-op-plan-tasks`, используя методики RIS лишь как источник, **без обязательного design**.
- [x] Реализовать flow `mis-flow-plan`: чтение требований и реального состояния; при необходимости портативное интервью; предотвращение дублей; создание/обновление Epic/Task и нативных блокирующих связей.
- [x] Реализовать отчет о плане и следующем `mis-run` с подтверждёнными Beads ID.
- [x] Проверить сценарии: техническая веха; продуктовая веха; standalone Task; повторное планирование без дублей; внешняя blocker-связь; отсутствие необходимости интервью при достаточных данных.

**Критерий завершения:** `/mis-plan` действительно пишет и читает записи в тестовом Beads и не создаёт worktree/spec при планировании.

**Прогресс:** `completed` (реализация S2 опубликована; границы проверки ниже)  
**Результат и проверки:** Три новых скилла, рабочая инструкция `mis-flow-plan`, обновлённый command-фасад и отдельный условный publication resource. Источники/адаптации S1 SHA внесены в source-map; три portable-операции S1 и все их ресурсы по-прежнему совпадают с upstream, кроме `name`. Новые portable-методики не требуют spec/design/трекера и не пишут файлы. OpenCode **2.0.32**, тестовая установка `/tmp/opencode/mis-s2-mt5ce3zx/consumer/.opencode/`: `/api/skill` подтвердил **9** MIS ID, точные локальные пути и полные тела; `/api/command` подтвердил обе команды и новую description `mis-plan`. При первом запросе непосредственно после копирования skill list временно был пуст; повторное чтение вернуло полный набор, финальные assertions прошли без смены конфигурации.

`python -B tests/s2_beads_smoke.py` — **PASS**, реальные **bd 1.3.1 / embedded Dolt / dolt 2.4.1**, fresh fixture `/tmp/opencode/mis-s2-mt5ce3zx`, отдельные локальные Git/Dolt remotes. Подготовка fixture (init/remotes/исторический close) не входит в runtime MIS. Синтетические требования полны: технический unittest entry point, integer increment с `0→1`, `-1→0`, `4→5`, отказом non-integer и запретом network/storage/UI, отдельная документационная Task. Содержание предложено в текущем авторском контексте и записано реальным CLI: technical Epic `s2-27z` / Task `s2-27z.1`, product Epic `s2-hdt` / Task `s2-hdt.1`, standalone `s2-5zp`; внешний prerequisite `s2-33s`, закрытая историческая Task `s2-827`. Проверены own description/acceptance, native parent-child и complete child selection, `s2-hdt.1 → s2-33s` через `blocks`, исключение зависимой Task из ready, отказ обратного цикла без побочных edges, bounded acceptance update с сохранением остальных полей, stale status guard exit **13** без записи. All-status reconciliation фиксированного набора повторно нашёл те же **7** ID по содержанию без новых записей и сохранил closed. Git HEAD/worktree list и все исходные файлы вне `.beads/` не изменились; `docs/spec/` остался пуст. Поля и blockers затем отдельно перечитаны в текущем контексте: у `s2-27z.1` blockers нет; продуктовая Task ожидает открытый внешний prerequisite. По достаточности заданных требований интервью не требовалось; это ручная оценка содержания, не наблюдение новой модельной сессии. Рекомендация для fixture — `/mis-run s2-27z.1`, с явным предупреждением, что сам runtime run пока scaffold.

Sandbox не отправил issue writes автоматически. Отдельный non-force Dolt push и свежий fetch/merge-base подтвердили required **S = R = `6umpkpf1r53fl4o2nsa1qe0f7fgd6tps`** в `file:///tmp/opencode/mis-s2-mt5ce3zx/dolt-remote`, branch `main`; независимый test-only clone подтвердил тот же head. Повторный confirmation-only fetch установил reachability без повторной записи/push. Проверены имена, локальные Markdown-ссылки, зависимости на установленные скиллы, Python syntax, staged scope/типовые secret patterns и whitespace с разрешёнными Markdown hard breaks. Package SHA256 (`path + NUL + bytes + NUL`, как S1): `a3d7b17cb56ba97d78401cd30dd913572c4c0bfc0ab9876bfdfe5b6e251d2c8d`.

**Границы проверки:** CLI smoke исполняет фиксированные proposals и проверяет native контракт, но не является автоматическим planner или полным модельным e2e вызова slash-команды в свежем контексте. Текст flow проверен в текущем авторском контексте; независимый review, реальное адаптивное интервью, concurrent writers, server-mode Dolt, сетевой tracker remote и divergence/rejection recovery не подтверждены этой проверкой. Критерии acceptance 1–4 и 11–12 покрыты ограниченно (содержание/CLI/discovery), не заявлены за полную MVP-приёмку; fresh-session пилоты и сквозной модельный цикл остаются S4–S5. `mis-run` и остальные операции S3–S4 не реализовывались.  
**Коммит:** [`3c13d87`](https://github.com/atilla777/mis/commit/3c13d873df09397c960b050712e7615da0b79806) — S2 implementation, проверен и опубликован в `origin/main`; отдельный `git ls-remote` подтвердил полный SHA `3c13d873df09397c960b050712e7615da0b79806`, после push рабочая копия была чистой. Эта отметка прогресса публикуется отдельным docs-коммитом.  
**Блокер:** Нет для завершённой ограниченной реализации S2. Следующая сессия — **S3**, без повторного переноса/реализации S2; полное модельное e2e не считать уже выполненным.

## S3 — Исполнение и спецификации

**Цель:** `mis-run` доводит одну Task до проверенного кандидата изменений в рабочей копии.

- [x] Реализовать начало `mis-flow-run`: конкретный ID или проверенная выборка, claim, native dependencies, возобновление.
- [x] Добавить нативный OpenCode `worktree_list/create` + `session_move` и проверку реального Git-пути; **без Worktrunk и worktree-adapter**.
- [x] Подключить скопированный `mis-port-op-implement-change` в standard/TDD по правилам тестового проекта.
- [x] Создать `mis-proj-op-sync-spec`: создать/обновить документ в `docs/spec/` для устойчивого реализованного поведения или вернуть обоснованный no-op; сохранить ссылку на Beads ID.
- [x] Подключить независимый `mis-port-op-review-change` с исправлением замечаний и повторной проверкой.
- [x] На отдельном маленьком проекте проверить: небольшая продуктовая Task с spec, техническая Task без spec, возобновление без потери изменений.

**Критерий завершения:** проверенный Git-кандидат в собственной Task-worktree, согласованные тесты и документация; публикацию/закрытие пока не выдавать за сделанные.

**Прогресс:** `completed` (ограниченный результат S3 проверен и опубликован)  
**Результат и проверки:** Реализован S3 `mis-flow-run`, новый `mis-proj-op-sync-spec`, условный Beads execution resource и command description. Один Task/Bug до локального кандидата; ID/ready selection, atomic claim, directed blockers, ownership/session checks, native worktree create/reuse, сохранение связи в notes, move boundary, standard/TDD из правил потребителя, spec/no-op и независимый review/repair loop. Публикация/close в runtime явно отсутствуют, S4 не реализовывалась. Portable S1 и все references/лицензия по-прежнему совпадают с pinned RIS, кроме `name`.

`python -B tests/s3_execution_smoke.py` — **PASS**, OpenCode **2.0.32**, **bd 1.3.1**, embedded Dolt. Fixture `/tmp/opencode/mis-s3-gu8025s5`: native `/api/worktree` list/create и `/api/session/.../move` создали две linked Git worktree с проверенными root/common-dir/base и отдельными idle sessions; отдельный вызов native `session_move` tool и последующий API read-back также подтвердили technical location. Native default create возвращает detached HEAD; для подтверждённо новой чистой копии создана обычная Task-ветка Git, протокол отражён в flow. Product `s3-dtu`, branch `mis/s3-dtu`, worktree `/home/aleksei/.local/share/opencode/worktree/4e78a6/s3-dtu`: RED (ожидаемые assertion failures, без import errors), GREEN (3 unittest tests, включая baseline и subtests 0/-1/4, bool/float/string/None/list rejection), `docs/spec/integer-increment.md` и обновлённая навигация, Beads spec linkage. Technical `s3-33a`, branch `mis/s3-33a`, соседняя worktree: README check command, GREEN (1 baseline test), обоснованный spec no-op. Повторная проверка существующей связи и idempotent own claim не изменила notes, WIP fingerprint и число worktree; foreign untracked sentinel сохранён. Чужой claim отклонён; blocked `s3-zvh` с внешним prerequisite `s3-yhc` исключён из ready и остался без claim. Оба кандидата остаются `in_progress`, Git base/remote неизменен `6c4cb74a00124a62a2841a583fcc2d6271517287`; Dolt local `cb7rpck9o2sqc2fv1um9ugqj5kja5u63`, свежий fetch/merge-base подтвердил неизменённый remote `r0e0vjd1oee2e81vnmj9stad2o078jv8` (не опубликовано).

Discovery проверил **10** MIS skills, точные локальные paths/тела и command description. Учтено наблюдавшееся асинхронное первичное обнаружение 2.0.32 (до пяти чтений, финальное строгое сравнение). Регрессия `python -B tests/s2_beads_smoke.py` — **PASS**, отдельный fixture `/tmp/opencode/mis-s2-poh_ya4p`, его тестовая S2 Dolt-публикация `dcm1blm70bhj464j2kpi8ulcuc2o86n5` не относится к S3 кандидатам.

Независимый read-only reviewer (отдельный контекст `ses_e8353390bffeBd5H1ozlKx0yHa`, не автор/исправитель) вернул **pass** для пакета и обоих потребительских кандидатов; high/medium отсутствуют, исправление/re-review кода не потребовались. Reviewer самостоятельно повторил product/technical unittest (3/1 tests OK), проверил Git/native sessions/Beads read-back и совпадение candidate fingerprints: product `2f901cd794fe6563bba744638bff4a4fb10b59b838fef716175f5e9f1f6920ea`, technical `b092b59355187cb12da27c6493916aad97f3cd2f471790cafa95ab1848806dbc` (алгоритм paths/modes/bytes/deletion markers в smoke, исключён только чужой `foreign.txt`). Review пакета относительно `60300879771c10807d53552f12606a8057c26138` покрыл семь delivery-файлов, без последующих progress docs/README. Low A-L01 устранён краткой актуализацией README (не установщик S5); A-L02 учтён уточнением границ: sentinel создан **после** resume-проверки, его немедленное read-back доказывает лишь сохранность, не resume с уже существующей чужой работой. Package SHA256 `41f30c1bb9507f536817a80a02e8a068b6bccd5244772e00c353c599d3e9b8cf` (алгоритм S1); Python AST, имена/зависимости/ресурсы, Markdown file links, секреты/кэши/область публикации и whitespace проверены.

**Границы проверки:** Smoke исполняет фиксированные test proposals/code/spec через реальные API/CLI, но не является fresh-model `/mis-run` e2e. Выбор и правила flow читаются как инструкции; adaptive no-ID execution, реальные конкурентные writers, recovery неизвестного create/move, сетевой remote и fresh-session пилоты не доказаны. Возобновление smoke — повторное чтение сохранённых фактов в том же процессе, не отдельная модельная сессия. Acceptance 5–7/10 покрываются ограниченно (native contract, два локальных кандидата, review отдельно); 8–9/полный цикл остаются S4–S5. Временные неуспешные fixtures не удалены и не включены в пакет.  
После review в обеих Task guarded append/read-back сохранены проверенные fingerprints/checks и ссылка на reviewer-контекст, без close/push. Dolt local после notes — `s6tmaqcuvn7mgk8up9avb8qc53ks4b7i`; отдельный fetch/merge-base вновь подтвердил прежний remote. Reviewer отдельно проверил финальные README/progress overlays: **pass**, A-L01 resolved, A-L02 addressed; исходный runtime-кандидат не менялся.  
**Коммит:** [`b6b5a63`](https://github.com/atilla777/mis/commit/b6b5a6376eaf13e0682ec743f8d4b68f306daf72) — S3 implementation и проверки, опубликован обычным push в публичный `origin/main`. Отдельный `git ls-remote` подтвердил полный SHA `b6b5a6376eaf13e0682ec743f8d4b68f306daf72`, после push рабочая копия чистая. Эта отметка публикуется отдельным docs-коммитом.  
**Блокер:** Нет для ограниченной реализации S3. Следующая реализационная сессия — **S4**; в рамках S3 не начиналась. Полный модельный e2e и MVP-приёмку не считать выполненными.

## S4 — Публикация, завершение, восстановление

**Цель:** полный цикл `/mis-run`, включая независимое подтверждение Git и Beads результата.

- [x] Реализовать `mis-proj-op-publish-change` на базе RIS: проверить полную публикационную область, upstream, merge/recheck, non-force push, remote read-back; исключить Feature-gates.
- [x] Добавить сохранение результата, закрытие точного Task/Bug, отдельную Beads/Dolt-публикацию и существенную проверку родительского Epic.
- [x] Восстановление после частичного успеха: Git опубликован, Beads ещё открыт; Beads закрыт, публикация не подтверждена; повторный запуск не создаёт дублей/новую worktree.
- [x] Отчёт ✅ 🧪 📚 🔗 ⚠️ ➡️ с рекомендуемым следующим `/mis-run` либо `/mis-plan`, без самостоятельного запуска новой Task.
- [x] Полный e2e: `mis-plan` → `mis-run` → ревью → spec при необходимости → Git-push → Beads close/push → отчёт (модельный цикл в текущем авторском контексте, не fresh-session slash pilot; подробности ниже).

**Критерий завершения:** настоящие инструменты подтверждают оба независимых канала публикации и корректную повторную попытку; конфликт не маскируется как успех.

**Прогресс:** `completed` (реализация S4 проверена независимым review и опубликована; границы проверки ниже)  
**Результат и проверки:** Новый Git publisher, completion resource и полный run flow: whole-tree independent review, all outgoing history, merge/recheck, non-force explicit refspec, fresh remote confirmation; result-before-close exact Task/Bug, отсутствие native close CAS учтено, substantive Epic и отдельный Dolt S/R, confirmation-first recovery и один отчёт без auto-next. Источники/обоснованные отличия pinned RIS внесены в source-map; portable S1 не изменялись.

`python -B tests/s4_publication_smoke.py` — **PASS**, fixture `/tmp/opencode/mis-s4-contract-9bctzvrr`: реальные Git/bd 1.3.1/embedded Dolt; synthetic Task `s4-g2k.1`, Git S `dfa15a7cf5179438cd6b0e384a20ff4463e990e1`, Dolt required `jdiue2o1s12h3dnsksqis1s1asr3ioq7`. Проверены Git-published/Task-open → close; Task-closed/Dolt-absent → failed push на отсутствующий remote (без изменения destination) → разрешённый push; confirmation-only retry без новых notes/records/commits; сохранность foreign untracked; non-force rejection и реальный merge conflict сохраняются, remote не переписан. Epic `s4-g2k` оставлен открыт при закрытом единственном child: собственный критерий external approval не подтверждён. Соседний Bug не claim/close. Это **tool-contract smoke**, не модельное исполнение скиллов и не независимый review payload.

Отдельный **сквозной модельный цикл в текущем авторском контексте**, fixture `/tmp/opencode/mis-s4-e2e-ykk8_3z1/consumer`: прочитаны MIS flow/portable методы и реальные product/rules; содержание плана, тесты, реализация/spec и recovery выбраны моделью через отдельные вызовы инструментов, не фиксированным smoke executor. Test-only preparation создала только baseline/remotes/пустой Beads/копию пакета. Из полных требований без интервью созданы Epic `e4-vnf` и единственная Task `e4-vnf.1`; native parent и blockers прочитаны, план отдельно опубликован в Dolt S=R `qpuroi6s1plttfuftcf2f5923hl1rdip`. Затем atomic claim и **реальные native tools** `worktree_list/create`, `session_move` с отдельным read-back session/location/root/common-dir/branch/Beads routing. Копия `/home/aleksei/.local/share/opencode/worktree/b29619/e4-vnf.1`, branch `mis/e4-vnf.1`, base `6753664607d84fc3d589a4fd79a562c416c70b5a`. Два настоящих TDD-среза: integer multiplication RED assertion failures → GREEN; rejection bool/float/string/None/list/dict/int-subclass RED → GREEN, без runner/import errors. Финально **3 unittest tests OK**, `docs/spec/integer-doubling.md` + navigation, без изменения product/rules. Полный index/committed tree `4ec9d1bb73a59bba29dcc457523d23503a1be108` (все 13 versioned files, exclusions отсутствуют), отдельный reviewer `ses_e834663a7ffevwBhYxkhk8TllJ` — **pass**, high/medium/low пусты, самостоятельно повторил тесты. Commit/merge дали тот же tree (latest primary уже ancestor, новый review не требовался); Git explicit non-force S=R **`5e09f45915bc49c032bf1f1b54c70601e8a0b7f6`** в локальном bare origin `refs/heads/main`, fresh ls-remote/fetch/ancestry подтверждены. На границе Git yes/Task open восстановлены прежняя копия и receipt без повторного commit/push; result записан guarded append/read-back, exact Task close, Epic закрыт только после отдельного сопоставления его собственных criteria с code/tests/spec/review/Git и complete child read-back. На границе local closed/Dolt absent отправлена только недостающая общая история, required S=fresh R **`bu1blsel614l7en9tgioc13m4g5aalnb`** в `file:///tmp/opencode/mis-s4-e2e-ykk8_3z1/dolt-remote`, main. Повторный closed-ID confirmation не изменил notes/records/HEAD/worktree list/Dolt local head; ready пуст, рекомендация `/mis-plan следующая цель`, следующая Task не запускалась.

Регрессии `python -B tests/s2_beads_smoke.py` и `python -B tests/s3_execution_smoke.py` — **PASS**, fixtures `/tmp/opencode/mis-s2-qibzb_7l` и `/tmp/opencode/mis-s3-yzgo35e6`; discovery OpenCode **2.0.32** подтвердил **11** MIS skills с точными локальными paths/телами и оба command-фасада. Устаревшая S3 assertion description команды актуализирована, локальная S3 stop-boundary fixture сохранена. После добавления проверки ресурсов за move S3 regression повторно **PASS**, final fixture `/tmp/opencode/mis-s3-4_itv33y`.

**Границы проверки:** Это полный путь с настоящими инструментами, но **не** запуск slash-команд в свежем модельном контексте: методы прочитаны и выполнены текущим автором; review отдельно. Между partial boundaries не было новой модельной сессии/падения процесса. Только file/local Git и Dolt remotes, embedded engine; concurrent writers, network timeout, успешный изменяющий tree merge/re-review и server-mode не доказаны. Native move в ignored-copy установке скрывает package skills из registry новой worktree; уже прочитанные методы/ресурсы исходной установки остаются доступны по проверенному пути, переносимость обнаружения после move не считать доказанной. Acceptance 8–11 проверены инструментами на указанных случаях; full MVP/fresh-session два пилота и минимальная установка остаются **S5** и здесь не выполнялись.  
Наблюдение move учтено в run flow: **до** перехода сохранить verified installed root, при исчезновении ID читать методы/условные ресурсы той же установки по точному абсолютному пути; без автоматического install/config/copy. В S3 regression добавлена проверка доступности и байтов семи нужных файлов исходной установки после native move. Это исправление runtime recovery ресурса S4, не реализация установщика/пилота S5.

Независимый reviewer consumer отдельно после публикации подтвердил Git SHA/tree и применимость прежнего review, own Epic criteria, оба local close и fresh Dolt fetch/ancestry required revision — **pass**, без новых findings и без записей. Исходная заметка Task «Beads remote not yet confirmed» сохраняет исторический partial boundary; итоговое remote подтверждение дано отдельно, её переписывание/новый Dolt commit ради косметики не выполнялись.

Независимое read-only review пакета `ses_e8345847bffewwUd3sjref40UQ` и focused reassessment move-изменения — **pass**, high/medium нет. Полный prospective snapshot: 44 пути, baseline `57c8fbc75767f25444f0f66b87e5ab38269d4a28`, fingerprint **`828821bc47e9e0d55dc0a7ff3e512667ec589837d416a7d362da35f958e0d79b`** (`sorted path + NUL + Git mode + NUL + bytes + NUL`, у plan predeclared baseline bytes, progress-only edits исключены из runtime approval). Reviewer сам повторил S4 smoke **PASS** в `/tmp/opencode/mis-s4-contract-tsbit7vz`; Python AST, 11 names/resources/Markdown links и whitespace — PASS. Low **S4-R01** о старой фразе «изменена только assertion» устранён: выше отражены обе правки и финальный rerun S3 PASS. Отдельная test-only свежая Git-копия `/tmp/opencode/mis-s4-git-readback-fx5vdftd/consumer` подтвердила remote candidate SHA/tree и **3 tests OK**. Portable S1/resources и MIT notice повторно побайтово сверены с pinned RIS; scope/secret patterns/cache checks и whitespace — PASS. Итоговый package SHA256 алгоритмом S1 — **`e84307b7480770d6a2365c9ce696ff3cb6b3cab7d36090caec64773b22db3160`**. Публичность `atilla777/mis`, established origin/main и отсутствие посторонних outgoing commits проверены перед публикацией.

**Коммит:** [`4c14bd3`](https://github.com/atilla777/mis/commit/4c14bd3d7c9646f3f61556b662018d4ec504be79) — S4 implementation/проверки, опубликован обычным non-force push в публичный `origin/main`. Отдельный `git ls-remote` подтвердил полный SHA `4c14bd3d7c9646f3f61556b662018d4ec504be79`, после push рабочая копия была чистой. Эта финальная отметка публикуется отдельным docs-коммитом.  
**Блокер:** Нет для завершённого ограниченного результата S4. Следующая самостоятельная сессия — **S5**, не начиналась; fresh-session пилоты/MVP-приёмку не считать выполненными.

## S5 — Минимальная поставка и два пилота

**Цель:** пригодный к установке MIS без лишней инфраструктуры.

- [x] Подготовить минимальную инструкцию/скрипт установки пакета в OpenCode (только файлы MIS, `mis-plan.md`/`mis-run.md`, без RIS). Проверить реальные пути OpenCode 2.x.
- [x] Проверить запуск из новой OpenCode-сессии в *чистом* подготовленном проекте.
- [x] Пилот 1: техническая задача/веха (например, инструменты тестирования).
- [x] Пилот 2: небольшая продуктовая механика с `docs/spec/` и настоящим code review.
- [x] Проверить отсутствие лишних runtime-соглашений, старых RIS refs, Formulas, специальных config-файлов и обязательных промежуточных документов.
- [x] Сопоставить результат с [критериями MVP](acceptance.md); исправить только реальные несоответствия, зафиксировать ограничения.

**Критерий завершения:** пакет устанавливается, обе команды доступны, два пилота подтверждают функциональный и технический маршрут.

**Прогресс:** `completed` (минимальная поставка опубликована, оба fresh-session пилота проверены; границы приёмки ниже)  
**Результат и проверки:** Минимальный `scripts/install.py` и инструкция README: только 11 MIS skills/ресурсы/MIT notice и два фасада в `.opencode/{skills,commands}`, без config/init/dependencies. Идентичный повтор — no-op; конфликт и destination symlink/non-directory — отказ до копирования. `python -B -m unittest discover -s tests -p test_install.py -v` — **4 tests OK**. Подготовка `tests/s5_prepare_pilots.py` создаёт только test fixtures, не реализует planner/executor. В рекомендуемой установке package versioned, чтобы новые native worktree и новые сессии обнаруживали методы без runtime install. Документация OpenCode V2 skills/commands/API перечитана; реестр **2.0.32** на обеих новых копиях подтвердил точные paths/тела 11 skills и обе команды. Runtime skills/commands не изменены относительно S4; package SHA256 прежний **`e84307b7480770d6a2365c9ce696ff3cb6b3cab7d36090caec64773b22db3160`**. Python AST, frontmatter names, local Markdown links, whitespace — PASS; исполняемых RIS refs, config/Formulas/Worktrunk dependencies не найдено.

Регрессии S2/S3/S4 — **PASS**, fixtures `/tmp/opencode/mis-s2-lx090zpx`, `/tmp/opencode/mis-s3-dokjrap2`, `/tmp/opencode/mis-s4-contract-gxgdofdi`; как прежде, это CLI/API contract smokes, не модельные workflow и не новый independent review S3-кандидатов. S4 повторно подтвердил partial recovery, confirmation-only, сохранность foreign data, non-force rejection/merge conflict и открытый Epic с неподтверждённым собственным acceptance.

Новые модельные пилоты подготовлены в `/tmp/opencode/mis-s5-kpylc2jy/{technical,product}/consumer`: два разных Git/bd workspace, file/local remotes, package versioned и clean Git, пустой tracker до запуска. Корневые свежие сессии (не fork, не авторский контекст) вызвали настоящие slash-фасады через `session.command`: technical plan `ses_e833e3de7ffeFE4rPbk5qR3DA4` создал standalone `s5t-6om`, product plan `ses_e833e3c66ffezJY1BmZN6JgPdd` — standalone `s5p-kzq`; это допустимая минимизация одной небольшой работы, а не доказательство Epic-маршрута. Plan не менял Git/spec и не исполнял Task; оба отдельно подтвердили Dolt remote. Fresh product replan `ses_e833d2d36ffePG5sF7z8yNH8kU` по явному запросу создал native Epic `s5p-eaa` с own acceptance и переиспользовал прежнюю `s5p-kzq` как единственного child без дублей/blocks, Dolt S=R `e0ar3d2sa6i4vt84udk4vmb1dlnh99bs`. Модель выбрана средой автоматически (**openai/gpt-6.1-terra**), без package model override.

**Технический пилот:** fresh run `ses_e833d2de2ffeHH5fN7clNXcC5G` → atomic claim/native `worktree_list/create/session_move`, worktree `/home/aleksei/.local/share/opencode/worktree/005d29/s5t-6om`, branch `mis/s5t-6om`, base `a93000aeab71a9d72ee6a13b159a92e67a7603df`. В standard mode добавлен только README с Python 3 prerequisite и точной root-командой; **1 unittest test OK**, spec обоснованно не изменён. Независимый reviewer `ses_e833c3df7ffe7YczlKo78p4qm7` сначала честно вернул **unverified** (не прочитаны все inherited package files); автор не обошёл gate, запросил завершение инспекции того же кандидата, итог **pass**, без findings, собственный повтор теста. Снимок: полное baseline tree + README mode `100644`, blob `835c80707da3ee72b045d592fbeb421fd5c56582`, exclusions отсутствуют. Commit/merge не изменил проверенный tree; Git S=R **`85908888e949e4205cf46e062f0d32cc0dc73526`**, tree **`642c6e521cb27f76d92303e7699b561ba2bbbc8a`**, точный `origin/main` в local bare remote. Result сохранён до exact Task close; отдельный Dolt S=R **`d39g8homr0s0bpgf83n842njfik89t89`**, Task closed, Epic отсутствует. Отчёт дал обе публикации/проверки/spec no-op и одну рекомендацию, новую Task не запускал.

**Дополнительный read-back технического пилота:** из moved worktree API вернул точные локальные paths/тела всех **11** skills и обе команды; все references и MIT notice совпали побайтово с пакетом. Реальная run-сессия успешно загружала implement/sync-spec/review/publish через `skill` уже после move; отдельный `pwd/root/common-dir/branch/bd context` подтвердил новую location и прежний prepared workspace. Внешний повтор unittest — **1 test OK**, remote Git SHA/tree и closed Task подтверждены отдельно.

**Fresh-session recovery:** `ses_e833a5513ffe8N9Y4LXGzX05c9`, новая корневая сессия прямо в moved worktree, успешно нашла `mis-run`/методы без наследования installed root. Closed-ID вызов подтвердил Git и Dolt, вернул no-op. Сравнение до/после: точная Beads row (включая notes/revision), Git HEAD/remote, полный worktree inventory, Dolt head и bytes заранее созданного foreign sentinel **не изменились**. Fresh Dolt fetch/merge-base отдельно подтвердил required revision. Transcript не содержит patch, review delegation, create/claim/update/close/commit/push; это настоящее fresh-session confirmation recovery, но не новый fresh-session partial-publication fault test.

**Продуктовый пилот:** fresh run `ses_e833ac35fffeeSoIRV58x9xhAp` выполнил прежнюю Task `s5p-kzq` в native worktree `/home/aleksei/.local/share/opencode/worktree/a8616a/s5p-kzq`, branch `mis/s5p-kzq`, base `769460389c7170817695f74add07d7b8135de906`. Два наблюдённых TDD-среза: exact integer multiplication RED (3 assertion failures для negative/positive/large) → GREEN; TypeError rejection RED (6 assertion failures для bool/int-subclass/float/string/list) → GREEN. Runner/import errors отсутствовали; финально **3 unittest tests OK**, включая baseline, zero и `10**100`, rejection также None/object. Добавлены `docs/spec/integer-tripling.md` с Task linkage и spec navigation. Независимый read-only reviewer `ses_e83398547ffeKDLeRFX6hl61lT` — **pass**, findings отсутствуют; сам повторил 3 теста. Review полного staged tree **`f3dc057c9646c1977d678031b1ae037d6ddd8f8a`**, включая unchanged package/файлы/режимы, без exclusions. Latest primary был ancestor; commit/merge сохранил тот же tree, новый review не требовался. Git explicit non-force S=R **`ab2c3b47915f786168a0c5b1c8ce558147022370`** в local bare `origin/main`. Result сохранён до Task close; Epic `s5p-eaa` закрыт после отдельного чтения own acceptance, полного единственного child и сопоставления с tests/TDD/code/spec/review/Git. Отдельный Dolt S=R **`q8vp2lf211vmri7fv8j433s6df35gq3k`**. Следующая Task не запускалась.

Внешний read-back product: точные closed Task/Epic/sole-child перечитаны, fresh Dolt fetch/merge-base подтвердил required revision; Git delta ровно четыре implementation/test/spec файла, product/rules/package не менялись. Из **нового clone удалённой main** `/tmp/opencode/mis-s5-kpylc2jy/product/git-readback` подтверждены SHA/tree и **3 tests OK**, а не только исходная worktree. Реестр после move вернул 11 точных локальных skill paths/тел и обе команды; все ресурсы/лицензия побайтово совпали с пакетом. Исходные API transcripts и disposable fixtures сохранены локально, не включены в поставку.

**Коммит:** [`d63487f`](https://github.com/atilla777/mis/commit/d63487ff748b62afdc5ce4785ca5f52311657dbe) — установщик, документация и проверки S5; опубликован обычным non-force push в публичный `origin/main`. Отдельный `git ls-remote` подтвердил полный SHA **`d63487ff748b62afdc5ce4785ca5f52311657dbe`**, после push рабочая копия была чистой. Эта итоговая отметка приёмки публикуется отдельным docs-коммитом.  
**Блокер:** Нет для S5 и MVP в проверенной среде. Все S1–S5 завершены; последующее расширение по запросу пользователя — S6 ниже.

**Сопоставление с acceptance.md** (доказательства S2–S4 не заменяются заявлениями о fresh-session покрытии):

| Критерии | Наблюдаемое покрытие |
| --- | --- |
| 1–3: требования, техническая веха, standalone | S2 native Epic/Task/reconciliation и технические критерии; S5 fresh plan для двух standalone, explicit product Epic/replan с reuse без дублей |
| 4: native blocks | S2 цикл/external prerequisite и S3 blocked ready exclusion, повторные regression PASS; не отдельный fresh-model blocked pilot |
| 5–7: реализация, spec, независимость | S5 оба fresh run/native move, standard/TDD, spec/no-op, независимые full-tree review и повторные тесты; unverified gate не обходился |
| 8–9: обе публикации, собственные критерии Epic | S5 две пары Git/Dolt S/R, product own Epic acceptance + complete child; S4 regression partial recovery/conflict/Epic-not-achieved |
| 10: recovery | S3 сохранение копии/notes, S4 partial и confirmation-only; S5 fresh-session closed-ID no-op с сохранностью foreign sentinel и неизменностью row/HEAD/Dolt/worktrees |
| 11: отчёт и одно действие | S5 plan/run/recovery вернули реальные ID, раздельные результаты и одну рекомендацию; следующая Task не claim/execute |
| 12 и нефункциональные ограничения | 11 skills/2 commands, package/resources/license неизменны, нет RIS/config/обязательного design/нового runtime; язык/стратегия из правил fixture, installer Python — только способ поставки |

**Итог приёмки:** MVP принят в указанном проверенном контуре на основе S2–S4 contract/model evidence и двух S5 fresh-session slash pilots. Несоответствий, требующих переписывать runtime/portable-методы, S5 не выявила; реальный пробел поставки/обнаружения после move устранён установщиком и рекомендацией versioned package, без нового runtime-соглашения/config.

**Ограничения:** OpenCode **2.0.32**, bd **1.3.1**, embedded Dolt **2.4.1**, только file/local remotes в пилотах. Сетевой tracker remote, server-mode Dolt, concurrent writers, реальные network timeouts и успешный меняющий tree merge/re-review не доказаны. Fresh-session partial-publication fault recovery, adaptive interview и fresh-model blocked-task маршрут здесь не проверялись; их не подменять другими smoke cases. Ignored/untracked package по-прежнему не гарантирует discovery в новой независимой сессии после move; рекомендуемая versioned установка проверена на обоих пилотах. Установщик не проверяет готовность проекта/capabilities вместо flow, не обновляет конфликтующие файлы и не является transactional/concurrent installer. Independent reviews относятся к двум потребительским кандидатам, не к новому установщику: сам установщик проверен unit-тестами и авторским review. Test-only CLI ошибки (`dolt log -1` вместо `-n 1`, API limit 1000 вместо поддержанного 100) исправлены повторным read-back без ложного успеха или force. Неуспешная первая подготовка fixture (bd init сам создал Git-коммиты) сохранена локально; test script учитывает auto-commit. Секреты/кэши/случайные файлы не публиковались.

## S6 — Компактный статус и обновление snyrk

**Цель:** согласованный `/mis-status [ID]`: дерево незавершённых вех и Task/Bug,
только чтение; публикация MIS и установка обновления в соседний snyrk.

- [x] Добавить `mis-proj-op-show-plan` и command-фасад, обновить требования и установщик.
- [x] Проверить установку, реестр OpenCode и native read-only граф/поддерево/блокеры.
- [x] Опубликовать MIS, обновить установку snyrk без потери локальных изменений.

**Прогресс:** `completed` (MIS и обновление snyrk опубликованы, remote SHA проверены).
**Результат и проверки:** Новый read-only skill/command, установщик теперь поставляет
12 skills и 3 команды. Unit installer — **4 tests OK**; регрессии S2/S3 — **PASS**,
fixtures `/tmp/opencode/mis-s2-8qqodbbj` и `/tmp/opencode/mis-s3-owv5hln1`.
S3 API подтвердил точные paths/тела всех 12 skills в отдельной тестовой установке.
Отдельные readonly reads S2 fixture проверили 7 all-status rows, complete children,
exact-ID subtree, внешний directed blocker, standalone, закрытую историю и ошибку
missing ID; rows/Git HEAD+status/Dolt HEAD до и после совпали. Имена, ресурсы,
Python syntax, whitespace и portable S1 upstream parity — PASS.
Приёмка 13 проверена инструкциями и CLI-контрактом, не fresh-model slash e2e;
визуальное исполнение новой команды отдельной моделью не заявляется.
**Коммит MIS:** [`f94296f`](https://github.com/atilla777/mis/commit/f94296fb397707c8820ce197995ea0f422ea012f), обычный push в `origin/main`; отдельный `git ls-remote` подтвердил полный SHA, затем рабочая копия чистая.
**Обновление потребителя:** Все 20 файлов прежнего установленного пакета snyrk
побайтово совпали с pinned MIS `4852166`; конфликтов/локальных правок нет.
Native OpenCode создал отдельную worktree
`/home/aleksei/.local/share/opencode/worktree/c156d6/mis-status-update`, собственная
ветка `chore/mis-status-update`. Installer проверил все 22 файла обновления;
добавлены skill/command и проектная маршрутизация статуса, revision обновлена.
Реальный `skill` tool загрузил новый скилл из этой worktree, `/api/command`
подтвердил три MIS команды. Полный `/api/skill` CLI-ответ с Phaser-каталогом
обрезался: за полный consumer registry read-back не выдан; точная full-MIS
проверка registry выполнена отдельно в S3 fixture выше.
В snyrk `text:verify` и полный `npm run check` под Node **24.22.1** — **PASS**:
370 unit tests, browser dev/build/sample/localization **4/5/4/5**, playtests и
bundle check. Initial failures: отсутствовала pinned Python toolchain для шрифтов;
локальная ignored `.venv-fonts` подготовлена по hash-pinned requirements и проверки
повторены успешно, versioned fonts/game source не менялись. Зависимости npm для
проверки установлены offline, без изменения package/lock.
Consumer independent reviewer `ses_e82e6480effe7QJgT3fbj1PnxS` — **pass** для полного
tree `e5dee0eae4a2e2722af516877b3e1780386adf1b`, base
`e3097d951955d971a1eff72df7c5b5ccfa1d8a35`, без exclusions и high/medium.
Сам проверил 22/20 package parity, actual skill loading и live readonly Beads
inventory/subtree/edges. Переданные ему внутренние shell-log пути оказались
недоступны; точный full-check receipt повторён после commit с отдельным логом
`/tmp/opencode/snyrk-mis-status-publication-check.log`, без выдачи baseline-лога
за проверку нового снимка. Low wording/evidence замечания рассмотрены: английская
description нового upstream command оставлена, runtime-contract Bug не теряет;
evidence gap закрыт повторным прогоном: `text:verify` и полный `check` — **exit 0**,
в логе указаны точные commit/tree, versioned working copy после checks чистая. Consumer commit
`3e4925fa5cde461270dc08bccb00e5035d0e7df1` сохраняет ровно reviewed tree.
**Публикация потребителя:** [`3e4925f`](https://github.com/atilla777/snyrk/commit/3e4925fa5cde461270dc08bccb00e5035d0e7df1)
отправлен non-force explicit push в `origin/main`; отдельный `git ls-remote`
подтвердил полный SHA. Основной `/home/aleksei/plums/snyrk` fast-forward обновлён
после проверки чистоты, без перезаписи чужой работы; обе копии чистые. В основном
каталоге installer повторно подтвердил 22/22 идентичных файла (no-op), реальный
`/api/command` подтвердил `/mis-status` и обе прежние команды. Beads история
потребителя не менялась. Эта итоговая отметка публикуется отдельным docs-коммитом MIS.
**Блокер:** Нет. Следующей согласованной реализации нет; новая сессия потребителя
может вызвать `/mis-status` (либо `/mis-status <ID>`).

## S7 — Безопасное обновление MIS и поставка в snyrk

**Цель:** `/mis-update` с защитой локальных изменений, публикация MIS и обновление snyrk.

- [x] Добавить скилл, полный script resource и command-фасад; обновить установщик и контракт.
- [x] Проверить Git-snapshot preflight/apply/no-op, конфликты, удаления, unsafe paths и сторонние файлы.
- [x] Проверить реестр, опубликовать MIS и обновить snyrk в отдельной native worktree.

**Прогресс:** `completed` (MIS и обновление snyrk опубликованы, remote SHA проверены).
**Результат и проверки:** 13 skills/4 commands; unit suite — **14 tests OK**.
S3 regression PASS `/tmp/opencode/mis-s3-m7de690p`: реальные native API/CLI,
реестр 13 точных skills. S4 regression PASS `/tmp/opencode/mis-s4-contract-yp3pyezm`:
partial recovery, confirmation-only и сохранённый конфликт. Это contract smokes,
не fresh-model slash pilot нового update. Независимый reviewer
`ses_e82d5027effenwiA042IhoZFcV` нашёл UPD-R01 medium: hard-linked destination
мог изменять сторонний inode. До публикации исправлено полным preflight-отказом
для hard links payload/record; регрессионные тесты наблюдались failing → passing.
UPD-R02 low закрыт явным ограничением upstream mode `100644` и тестом отказа
executable payload; Python resources запускаются через interpreter.
Package re-review того же независимого контекста — **pass**, findings закрыты;
полный 53-path snapshot без exclusions, SHA256
`0b92d69a00d904516beabf6dd42bb523e834d0f0181ad3f275f4bba63fc74868`
(sorted path + NUL + Git mode + NUL + bytes + NUL) совпал с index перед commit.
Дополнительная S2 regression PASS `/tmp/opencode/mis-s2-f7ff2zxj`.
После hard-link fix S3 regression повторно PASS `/tmp/opencode/mis-s3-tjylqo_d`,
включая discovery финальных skill bodies; consumer-candidate reviews этого smoke
не запускались и не подменяют отдельное review обновления snyrk.
Python AST, Markdown links, matching frontmatter IDs, secrets/scope/whitespace
и неизменность portable S1/resources/license относительно предыдущей поставки — PASS.
**Коммит MIS:** [`0427956`](https://github.com/atilla777/mis/commit/0427956ab77fdc1dc272f35269a6dd5272ab5459),
обычный non-force push в публичный `origin/main`; отдельный `git ls-remote`
подтвердил полный SHA `0427956ab77fdc1dc272f35269a6dd5272ab5459`, после push
рабочая копия чистая. Публичность и default branch проверены через GitHub API.
**Обновление snyrk:** Native OpenCode list/create/session_move создали own worktree
`/home/aleksei/.local/share/opencode/worktree/c156d6/mis-safe-update`, branch
`chore/mis-safe-update`, base `913b62f8eee941f533db15a17f701d611a62ff16`
(свежая remote main; основной каталог чистый, отставал на два уже опубликованных коммита).
Preflight реального old package `f94296f` и apply изменили ровно четыре пути:
новый skill, его полный script resource, command и installation record; 25 package
files совпали с target Git objects, повтор — no-op. AGENTS/config/game/Phaser/grilling
и Beads не менялись. Реальный `skill` tool загрузил новый ID из consumer worktree.
Полный authenticated HTTP registry той же managed service подтвердил 13 точных
MIS paths/bodies и 4 command IDs/descriptions. CLI skill output обрезался на большом
Phaser-каталоге и не засчитан за успех; HTTP прочитан без обрезки с существующим
service auth, credentials не выводились. Command API не отдаёт templates:
они проверены побайтово в package parity, не выданы за API read-back.
`npm run text:verify` и полный `npm run check` под Node **24.22.1** — **PASS**:
416 unit tests, browser dev/build/sample/localization **4/5/4/5**, playtest dev/build
и bundle. Receipt `/tmp/opencode/snyrk-mis-update-check.log` фиксирует base и
candidate tree `ea23a6c0600c7a7f108d08a803605159c6e67501`. Dependencies установлены
offline из прежнего lock; pinned Python font environment переиспользовано для
проверок локально, затем скопировано в ignored directory, без versioned изменений.
Обычный build-playtest warning: production debug game не выставлена в window;
deep debug checks пропущены, не выданы за проверенные.
Consumer independent reviewer `ses_e82cf9bd9ffeTCSJ8pSjityF9r` — **pass** для
полного tree `ea23a6c0600c7a7f108d08a803605159c6e67501`, 273 paths, без exclusions
и unresolved high/medium. Сам повторил 416 tests/text:verify/format/i18n/typecheck,
проверил полный package blob/mode parity, реестр, механизм обновления/обратного
удаления и отказ unsafe fixtures. Low-only рекомендации: косметические сообщения
missing file/unknown SHA отложены; неизвестные отдельные mis-* directories сохраняются
как чужие, unknown resources **внутри управляемых** папок запрещены — контракт не расширяется;
пустые каталоги/локальные modes не нормализуются; consumer routing AGENTS сознательно
не меняется в package maintenance. Эти замечания не меняют checked bytes и не блокируют.
**Коммит потребителя:** [`71fc2dd`](https://github.com/atilla777/snyrk/commit/71fc2dd3ebac92e3a7104cd8cd51a32a88a10b29)
сохранил точный reviewed tree. Единственный outgoing commit; remote primary уже
ancestor, новой интеграции/tree change не было. Обычный explicit non-force push
в `origin/main` выполнил pre-push hook без bypass: `text:verify` и полный `check`
повторно **exit 0** под Node 24.22.1. Отдельный `git ls-remote` подтвердил полный SHA
`71fc2dd3ebac92e3a7104cd8cd51a32a88a10b29`, fresh fetch/ancestry — PASS;
own worktree чистая. Основной `/home/aleksei/plums/snyrk` после проверки чистоты
обновлён `merge --ff-only origin/main`, HEAD/tree совпали с опубликованным результатом,
повторный установленный updater вернул **Verified; no changes**, основная копия чистая.
FF также подтянул два ранее опубликованных игровых коммита; это не новые изменения S7.
Beads история потребителя не менялась, никаких tracker close/push не требовалось.
**Границы:** Acceptance 14 подтверждён source tests + настоящим обновлением snyrk,
независимым review и registry/publication read-back; отдельный fresh-model slash
`/mis-update` pilot не запускался. Source authenticity/freshness проверяет caller;
concurrent writers/transactional I/O rollback не поддерживаются. Новые зависимости
приложению не навязаны, только Python 3/Git для maintenance script. Этот итог —
отдельный progress-only docs-коммит после проверенных implementation публикаций.
**Блокер:** Нет. S7 завершена; следующей согласованной реализационной сессии нет.

## S8 — Вертикальные срезы и видимый результат

**Цель:** продуктовые Task по умолчанию — вертикальные срезы; после каждой работы
понятны пользовательский/технический эффект, способ его увидеть и следующий шаг.
Публикация MIS и обновление соседнего snyrk по явному запросу пользователя.

- [x] Уточнить требования, portable planning, plan/run/common и приёмку.
- [x] Проверить пакет и опубликовать MIS.
- [x] Обновить snyrk в native worktree, проверить, получить independent review и опубликовать.

**Прогресс:** `completed`. Продуктовая Task по умолчанию — сквозной вертикальный
срез; эффект и сценарий «как увидеть» сохраняются в native полях/результате и
отчёте. Технические Task допустимы без выдуманной функции; инструкция отделяет
наблюдённое от непроверенного, push от deploy. Новых документов/полей/runtime нет.
**Проверки MIS:** 14 unit tests OK; S2/S3/S4 contract smokes PASS, fixtures
`/tmp/opencode/mis-s2-ej1ilqm6`, `/tmp/opencode/mis-s3-r_gyuo9e`,
`/tmp/opencode/mis-s4-contract-co7iyx90`. S3 registry — 13 точных skills;
43 Markdown local links, Python AST, skill names, whitespace и неизменность
portable S1/resources/license относительно baseline — PASS. Independent review
`ses_e8296d933ffeMRQ7wkrQoX7ERz` — pass для полного 53-path tree
`d0eb7bc245ada2350bae33a4371384a7d87623a1`, без required fixes. Low S8-L01/L02
(формулировка момента записи результата и порядок пиктограмм) рассмотрены,
отложены как необязательная косметика; L03 учтён явной границей evidence ниже.
**Коммит MIS:** [`8632d0b`](https://github.com/atilla777/mis/commit/8632d0b8083a393e005c6475586baffa0637321b), non-force push в публичный origin/main;
отдельный ls-remote подтвердил полный SHA, рабочая копия чистая.
**Обновление snyrk:** native list/create/session_move, own worktree
`/home/aleksei/.local/share/opencode/worktree/c156d6/mis-visible-results`, branch
`chore/mis-visible-results`, base `71fc2dd3ebac92e3a7104cd8cd51a32a88a10b29`.
Updater preflight/apply/no-op: ровно четыре skill Markdown и installation record,
25 payload files/templates совпали с target Git blobs/modes. Authenticated registry
подтвердил 13 точных ID/paths/bodies и четыре command ID/descriptions (templates
не отдаются API, проверены через Git parity); реальный skill tool загрузил новый
plan-tasks после move. Игровой код, правила, конфиг и Beads не менялись, spec no-op.
Под Node 24.22.1 `text:verify` и полный `check` — PASS: 416 unit tests, browser
dev/build/sample/localization 4/5/4/5, playtest dev14/build8, bundle. Первый e2e
получил ERR_CONNECTION_REFUSED localhost:5173, причина не доказана; отдельный
повтор и полный CI=1 rerun прошли без изменения bytes. Итоговый лог
`/tmp/opencode/snyrk-mis-visible-results-check-final.log`.
Independent consumer review `ses_e829280ecffe2E7kfOXZfl7urk` — pass, required fixes
нет; полный 273-path tree `0c39d0310157e20285a027e9544b163fcf3a69b1`, без exclusions.
**Публикация snyrk:** [`9c5b66c`](https://github.com/atilla777/snyrk/commit/9c5b66c1a54218b320c52a375b1866d6a283853a), exact reviewed tree, non-force push в origin/main;
pre-push без bypass повторил text:verify/full check (PASS), лог
`/tmp/opencode/snyrk-mis-visible-results-push.log`. Отдельный ls-remote подтвердил
полный SHA. Основной snyrk после проверки чистоты обновлён ff-only; updater no-op,
registry всех 13 skills подтверждён отдельно, основная и own копии чистые.
**Границы:** Acceptance 11/15 проверены как контракт инструкций, package parity,
discovery и review; нового модельного/fresh-session пилота вертикального
планирования и отчёта не было. Contract smokes и тесты не доказывают такое
поведение модели. Production playtest deep debug checks штатно skipped (game
не exposed on window), за проверенные не выданы. Отдельный deploy не выполнялся.
Эта итоговая отметка публикуется отдельным progress-only docs-коммитом.
**Блокер:** Нет. S8 завершена; следующей согласованной реализации нет.

## S9 — Явная установка и embedded Beads

**Цель:** `/mis-install` и общий с update package engine, явная подготовка или
восстановление Beads в Git remote самого проекта; инструкции для ИИ в README.

- [x] Добавить install skill/command, общий snapshot engine и контракт установки.
- [x] Проверить first install/retry/конфликты, реальный embedded init и remote restore.
- [x] Опубликовать MIS, обновить snyrk в own worktree с проверками/review и публикацией.

**Прогресс:** `completed`. 14 skills/5 commands; install/update разделены по
полномочиям, package snapshot engine общий. Install явно подготавливает embedded
Beads в `.beads/`, восстанавливает remote history вместо fresh init, использует
`refs/dolt/data` того же Git remote проекта. README содержит готовые запросы для
ИИ по установке/обновлению; внешний install.py — тонкий preflight/apply фасад с
точным SHA/record, не второй установщик и не скрытый runtime bootstrap.
**Проверки MIS:** 16 unit tests OK; final S3 regression PASS
`/tmp/opencode/mis-s3-7pb1ebfu`, discovery 14 exact skills. S9 tool-contract PASS
`/tmp/opencode/mis-s9-siusf8j0`: exact package install/no-op, embedded init,
сохранность AGENTS/hooks, git+file remote того же bare origin, отдельные
refs/dolt/data и refs/heads/main, fresh clone/bootstrap восстановил `s9-7ex`,
required Dolt `oin29rmdp13aumk7t7c9vfuq8uomsf0f`, repeat сохранил row.
S5 fixture preparation regression PASS `/tmp/opencode/mis-s5-qiv_pq8_`
(не новый модельный пилот). AST/links/names/whitespace и неизменность portable
S1/resources/license — PASS.
**Review MIS:** `ses_e827c51dfffeabWxWrW0vmuQnh`, после исправлений R1 (явно
consumer origin, не MIS origin, для data ref/bootstrap) и R2 (финальные registry
bytes/new command) — pass для полного 56-path tree
`88ad0efe8a0ef44c84932a44f42cf3d67fcab162`. Reviewer сам повторил 16 tests и
authenticated GET: 14 exact IDs/paths/bodies, 5 command IDs/descriptions;
27 payload/template blobs совпали с source. Low L1/L2 docs устранены; L3 про
косметические install-mode сообщения engine рассмотрен/отложен, не gate.
**Публикация MIS:** [`6f34ac6`](https://github.com/atilla777/mis/commit/6f34ac6537addcde457389a3d22bdd5e9ffff5b7) + safety fix [`5c6591c`](https://github.com/atilla777/mis/commit/5c6591cf71ec89efd519dbfbc8e563c1dce651e8), non-force push;
отдельный ls-remote подтвердил полный final SHA, рабочая копия чистая.
**Обновление snyrk:** native list/create/session_move, own worktree
`/home/aleksei/.local/share/opencode/worktree/c156d6/mis-install-update`, branch
`chore/mis-install-update`. Exact preflight/apply/no-op обновил только пять путей:
install skill/command, update skill/script и record. Beads/зависимости/настройки
не менялись, spec no-op. Source опубликован до consumer push: C1 review закрыт
проверкой reachable SHA/no-op. Пока шло ревью, remote main продвинулся с
`9c5b66c` до `4787096` с чужим игровым срезом. C2 устранён обычным merge без
конфликтов и полным recheck/re-review; чужие изменения сохранены, delta к свежей
main — только пять package paths, не игровая реализация этой сессии.
Final consumer reviewer `ses_e827ac266ffevZ90jtGnLX40hN` — pass для полного
289-path tree `b60657455cdc41e148623912d7e76a8523168c2e`, без exclusions.
Под Node 24.22.1 / npm 11.19.1 / CI=1: text:verify и полный check PASS,
438 tests, browser 5/6/4/5, playtest dev16/game30 (heap)/build8, bundle;
точные commit/tree/env записаны в `/tmp/opencode/snyrk-mis-install-integrated-check.log`.
**Публикация snyrk:** [`148c117`](https://github.com/atilla777/snyrk/commit/148c1177ae61a33efdd8e0eb86e395dec3b07a22), exact reviewed tree, non-force push;
pre-push повторил полный набор без bypass, final log
`/tmp/opencode/snyrk-mis-install-push-final.log`. Первый push был остановлен hook
из-за чужого Vite на 5173; пользователь разрешил завершить только этот сервер,
но процесс уже вышел сам, сигнал не отправлялся. Fresh main/свободный порт
проверены перед повтором. Отдельный ls-remote подтвердил полный consumer SHA;
основной каталог после проверки чистоты обновлён ff-only, updater no-op,
14 skill paths/bodies и 5 command descriptions подтверждены отдельно в main.
Основная и own копии чистые. Эта отметка — отдельный progress-only docs-коммит.
**Границы:** Acceptance16 подтверждён code/unit/tool-contract, реестром и review,
не fresh-model `/mis-install` пилотом; источниковые smokes используют local Git
remotes. Production deep-debug playtest штатно skipped, не выдан за проверенный.
Новых tracker records/публикации Beads snyrk не требовалось; существующая БД
потребителя не переинициализировалась. Следующей согласованной реализации нет.
**Блокер:** Нет. S9 завершена.

## S10 — Профили моделей и делегирование

**Цель:** standard для ограниченной реализации; advanced для требований,
сложных решений и независимого review. Публикация MIS и обновление только его
пакета в соседнем snyrk по явному запросу пользователя.

- [x] Добавить общую политику, точки plan/run и review install/update, контракт и приёмку без изменения portable S1 и моделей потребителя.
- [x] Проверить инструкции/пакет/профили, опубликовать MIS с remote read-back.
- [x] Обновить snyrk в native worktree, проверить пакет/реестр/проект, получить independent advanced-review и опубликовать.

**Прогресс:** `completed`. Согласовано в диалоге; полноценное авторство
`docs/product/` не входит в изменение. Один writer и один пользовательский диалог.
**Проверки:** 16 unit tests OK; S2/S3/S4 contract smokes PASS:
`/tmp/opencode/mis-s2-wvg8huel`, `/tmp/opencode/mis-s3-ewknw54k`,
`/tmp/opencode/mis-s4-contract-gli2lx82`. S3 discovery — 14 точных skills;
новый ресурс установлен и сверён reviewer. Portable S1/resources/license неизменны.
Отдельный standard-контекст `ses_e82596701ffeaJBmuG8OOWgIws` правильно разобрал
8 синтетических случаев маршрутизации/недоступности/TDD/интервью; это проверка
понимания инструкций, не fresh-flow e2e и не реальный fault обязательного профиля.
Независимый advanced-review `ses_e8258ddf8ffe23UiVGTip7iaEX` нашёл S10-R01 medium:
standalone install/update не подключали профиль review. Исправлено явной загрузкой
политики и запретом fallback, без нового обязательного review там, где его не
требует проект. Re-review — **pass**, required fixes/optional low отсутствуют;
полный 57-path staged tree **`d02608cc23ad63573e6cbd82163d44aec6ea004f`**,
без exclusions. Reviewer повторил 16 tests, links/names/AST/modes/bytes/secrets/
whitespace и portable parity. Runtime snapshot сохранён при commit.
**Исходное ограничение:** В начале обновления snyrk оба профиля указывали на одну модель
`opencode-go/deepseek-v4.1-flash` (native agent API read-back); настройки по запросу
сохранены. На этой исходной ревизии разница мощности не заявлялась;
последующее owner-изменение модели из remote сохранено, см. ниже.
**Публикация MIS:** [`287df51`](https://github.com/atilla777/mis/commit/287df51e6ccee361339fe75c9119ef9141c3f441),
обычный non-force push единственного outgoing commit в публичный origin/main.
Отдельный ls-remote подтвердил полный SHA, после push рабочая копия была чистой.
**Обновление snyrk:** native list/create/session_move, own worktree
`/home/aleksei/.local/share/opencode/worktree/c156d6/mis-agent-routing`, ветка
`chore/mis-agent-routing`, base `148c1177ae61a33efdd8e0eb86e395dec3b07a22`.
Preflight/apply/no-op: ровно шесть package files + installation record,
28 payload/template blobs совпали с точными Git-объектами MIS. Полный authenticated
HTTP registry подтвердил 14 точных skill IDs/paths/bodies и пять command IDs;
templates API не отдаёт, сверены через package parity. Внешние credentials не
выводились. Первая проверка registry использовала неверный ключ `location`, затем
не отделила frontmatter от body; обе assertions исправлены по реальному API/S3,
финальные строгие сравнения PASS, неуспешные попытки за успех не выданы.
Consumer `text:verify` и полный `check` под Node 24.22.1 / CI=1 — **PASS**:
438 unit tests, browser dev/build/sample/localization **5/6/4/5**, playtests
dev/game(heap)/build **16/30/8**, bundle check. Лог
`/tmp/opencode/snyrk-mis-agent-routing-check-final.log` привязан к полному tree
`705df205d8b6a16521f54c83ac7627c23dbde11d`. Первый прогон остановился из-за
занятого 5173; перед повтором порт был свободен, чужие процессы не завершались,
tracked bytes не менялись. Production deep-debug checks штатно skipped
(game не exposed on window); они не заявлены проверенными.
Consumer advanced-review `ses_e8253f323ffeymvoTcmcvy3bZG` — **pass** для tree
`705df205d8b6a16521f54c83ac7627c23dbde11d`, 290 paths без exclusions;
reviewer сам повторил 438 unit tests, 28 payload/mode parity и no-op.
Low L1/L2/L3 рассмотрены и отложены: L1 затрагивает сохранённый portable S1,
L2/L3 — необязательная косметика формулировок/ссылок. Наши изменения не затрагивают
AGENTS/config/agents, игровой код, зависимости/lock и Beads; spec no-op.
Commit `97be8ee` сохранил reviewed tree. За время review remote main продвинулась
к `9fc695c0840fa99dfc4793ea28e468674f25cd85` с чужими правилами/CI/проверками.
Обычный merge без конфликтов сохранил чужую работу: commit
`b2da8eef8c829dee7789514de866d63e8b9b650a`, tree
`58c451c6e6d34e73eb52b39d1069939434859ac0`. Delta к свежей main — только
семь MIS paths. Интегрированные `text:verify` и полный `check` — **PASS**:
443 unit tests, browser **5/6/4/5**, playtests **16/30/8**, bundle check,
лог `/tmp/opencode/snyrk-mis-agent-routing-integrated-check.log` содержит
точные commit/tree. Ограничение production deep-debug осталось прежним.
Re-review подтвердил content pass, но R1 high остановил публикацию устаревшего
tree: remote снова продвинулась к `598b58e6e6068c8bb91bcb3cd678b568f1fd270f`,
owner-коммит переключил advanced на `opencode-go/glm-5.3`. Этот уже опубликованный
выбор сохранён обычным merge, без изменения standard (`deepseek-v4.1-flash`):
новый commit `b35989e9b812c452bbb69b5bc3c89ff155d2552a`, полный tree
`829eb87c270f6fcd3fc81b8dd82581d7e8f817be`. Delta к свежей main снова только
семь MIS paths. Финальный `text:verify` + полный `check` — **PASS**, лог
`/tmp/opencode/snyrk-mis-agent-routing-final-merged-check.log` содержит точный
commit/tree и явный `CI=true`. Финальное re-review того же независимого контекста —
**pass** для полного tree `829eb87c270f6fcd3fc81b8dd82581d7e8f817be`, 292 paths,
без exclusions; R1 resolved, required high/medium отсутствуют. Унаследованы
неизменённые evidence, две новые model/AGENTS строки побайтово равны upstream.
Перед push отдельный ls-remote подтвердил `598b58e`, reviewed tree и clean own
worktree. Обычный explicit non-force push с hooks и CI=true — **exit 0**;
pre-push повторил `text:verify` + полный `check` (443 unit, browser 5/6/4/5,
playtests 16/30/8, bundle), без bypass. Лог
`/tmp/opencode/snyrk-mis-agent-routing-push.log`.
**Публикация snyrk:** [`b35989e`](https://github.com/atilla777/snyrk/commit/b35989e9b812c452bbb69b5bc3c89ff155d2552a),
отдельный ls-remote подтвердил полный SHA, own worktree чистая. Основной
`/home/aleksei/plums/snyrk` после проверки чистоты обновлён ff-only; ровно семь
MIS paths, без перезаписи чужого. В основной копии отдельно подтверждены
опубликованный SHA/clean status, updater no-op, 28 exact payload/template blobs,
14 exact skill paths/bodies и пять command IDs. Native agent API подтвердил
`standard=opencode-go/deepseek-v4.1-flash`, `advanced=opencode-go/glm-5.3`.
Low L4 о CI env штатного hook рассмотрен и отложен как upstream/out-of-scope;
для нашего gate и предстоящего push явно задаётся `CI=true`.
**Границы приёмки:** Acceptance 17 подтверждён текстом политики, синтетическим
standard-прогоном, независимыми advanced-review, реальным update/discovery и
публикацией потребителя. Полного fresh-model plan/run пилота с автоматическим
выбором профилей/реальным отсутствием mandatory профиля не было; это политика
инструкций, не новый runtime enforcement. Прежние S2/S3/S4 smokes не выданы за
такой пилот. Нет новых MIS-конфигов, агентов, моделей, portable S1 изменений
или tracker effects; upstream model/правила сохранены, а не созданы этим update.
**Блокер:** Нет. S10 завершена; следующей согласованной реализации нет.
Эта итоговая отметка публикуется отдельным progress-only docs-коммитом MIS.

## S11 — Посильные вертикальные Task

**Цель:** планирование учитывает ограниченный контекст агента, не теряя
вертикальные срезы, заметный прирост и покрытие вехи. Только MIS, без изменений
соседних проектов или их Beads.

- [x] Заменить one-task-first проверкой посильности полного цикла, уточнить split и сохранение границ.
- [x] Согласовать требования, flow, milestone, приёмку и source-map; добавить содержательные случаи игры/малой работы/неизвестного/replan.
- [x] Проверить пакет; публикация и remote read-back фиксируются ниже.

**Прогресс:** `completed`; реализация проверена и опубликована.
**Результат:** минимизируется набор посильных работ, не число записей; весь цикл
с запасом на review-fixes, признаки перегруза, узкие сквозные сценарии вместо
слоёв/мегазадач, основание размера в native полях. Нового runtime/ресурсов нет.
**Проверки:** `python -B -m unittest discover -s tests -p 'test_*.py' -v` —
16 tests OK; три новые локальные Markdown-ссылки и 14 frontmatter names — PASS;
portable S1/resources побайтово неизменны относительно HEAD; whitespace — PASS.
Авторская содержательная сверка четырёх случаев в `tests/planning-granularity.md`:
игра разбивается по поведению с ранней интеграцией, маленькая функция остаётся
одной Task, неизвестные cloud-контракты не объявлены executable, replan сохраняет
ID/начатое/покрытие. Это проверка инструкций и примеров, **не fresh-model pilot**;
16 unit tests проверяют поставку, а не качество модельной декомпозиции.
**Блокер:** Нет. Соседние проекты/Beads не менялись. Следующая реализационная
сессия не назначена; рекомендуемая проверка у потребителя после явного обновления:
«Перепланируй ближайшую веху: проверь посильность полного цикла каждой Task,
сохрани вертикальные срезы, ID, начатую работу и покрытие требований».
**Коммит:** [`636d332`](https://github.com/atilla777/mis/commit/636d332398d989fad86f51dec5866e286542fb12)
— `fix: bound planning tasks by agent context capacity`; обычный non-force push
в `origin/main`, отдельный `git ls-remote` подтвердил полный SHA, копия чистая.
До публикации прочитан новый upstream `4f65cd7` (только AGENTS/session-guide и
progress); собственный коммит перенесён поверх него без конфликтов и с сохранением
upstream. Итоговая отметка — отдельный progress-only docs-коммит.

## Рекомендуемое следующее действие

### Поставка S11 в snyrk и yambrix (2026-10-28)

По отдельному запросу пользователя обновить только установленные MIS-пакеты
обоих проектов до опубликованного `173f9da9c0054786854524696f11cbb11f4e1038`.
Исходные копии чистые: snyrk `aa59740`, MIS baseline `287df51`; yambrix `593a33f`,
MIS baseline `4f65cd7`. Exact preflight/apply/no-op изменили в каждом ровно три
planning SKILL.md и installation record; код, настройки и Beads не менялись.
Snyrk — own native worktree `.sdlc/worktrees/mis-planning-capacity`, ветка
`chore/mis-planning-capacity`; session_move и Git root/common-dir подтверждены.
В Yambrix обновлена основная локальная копия (её правила это допускают).
Реестр OpenCode в обеих locations подтвердил 14 точных MIS ID/paths/full bodies
и пять command names; templates проверяются пакетом, не заявлены API-полями.
Yambrix: npm ci/check/build PASS, 0 vulnerabilities; обычные warnings esbuild
install-script и bundle >500 kB. Snyrk: Node24.22.1 npm ci offline, format/lint/
typecheck/check:i18n PASS; text:verify PASS; 488 unit passed, 11 skipped.
Первый unit run получил missing Brotli; повтор с существующей pinned Python venv
(`fontTools4.67.0`, `brotli1.2.1`) PASS без изменения versioned файлов.
Первый Snyrk full publication gate остановился на занятом чужим сервером 4173
(он не останавливался).
Реальный `CI=true npm run check` подтвердил 488 unit/11 skipped, пять dev browser
tests и build, затем test:e2e:build отказал из-за порта; оставшиеся шаги не запускались.
Receipt — `/tmp/opencode/snyrk-capacity-full-check.log`.

Пользователь затем явно поручил review/публикацию обоих проектов. Первое независимое
review `ses_e7da9b999ffe97IuSk6nGFgYMz` подтвердило local package pass без required
fixes; продолжение упёрлось в Go usage limit native Snyrk advanced (`glm-5.3`).
По отдельному явному разрешению пользователя использован native advanced Yambrix
(`openai/gpt-6.1-sol`) для независимого review обоих проектов, без model override
и изменений конфигурации. Контекст `ses_e7d9a521affeOxhT22auglDV3v` подтвердил
полные staged trees: snyrk `054e32909c0864e07f333422b726b2a1e03296b3`, yambrix
`4c7bc878ba526a16e726ef59768a36d22eef078e`, без exclusions и required fixes.

Snyrk gate повторён с неизменными npm scripts/CI=true в изолированном Linux
network namespace (`unshare`, loopback), без остановки/переиспользования чужого
сервера. Worktree-local `.venv-fonts` создана по hash-pinned requirements;
receipt `/tmp/opencode/snyrk-capacity-isolated-full-check.log` содержит Node24.22.1,
Python toolchain и точный tree. `text:verify` + полный `check` — PASS:
499 unit tests, browser dev/build/sample/localization 5/6/4/5, все playtest-наборы
и bundle. Штатный production deep-debug skipped с warning, не выдан за проверенный.
Тот же независимый reviewer после завершения gate дал publication **pass** обоим.

**Yambrix опубликован:** [`4525e01`](https://github.com/atilla777/yambrix/commit/4525e0135e1e3841a1aca16c308c54f44a951c07),
точный reviewed tree; non-force push в `origin/main`, отдельный ls-remote/fetch/
ancestry подтвердили SHA, основная копия чистая, updater verified no-op.
Реальный skill tool загрузил обновлённый plan-tasks из основной копии.
**Snyrk опубликован:** [`161d70c`](https://github.com/atilla777/snyrk/commit/161d70c16c87c75870fb0862f889ee43968b786e),
точный reviewed tree, non-force push в `origin/main`. Неизменённый pre-push hook
повторил text:verify + полный check в isolated namespace; receipt
`/tmp/opencode/snyrk-capacity-push-final.log` — PASS. SSH transport шёл через
собственный ранее подключённый ControlMaster socket, без сетевого доступа из
namespace. Первый transport отказал на owner-check системного ssh_config внутри
user namespace ещё до push; повтор с `ssh -F /dev/null` к тому же готовому socket
успешен, hooks/SSH host verification при установлении master не обходились.
Отдельные ls-remote/fetch/ancestry подтвердили полный SHA; собственная копия чистая.
Основная чистая snyrk fast-forward обновлена, SHA/tree совпали с опубликованными,
updater verified no-op. Собственный SSH master штатно закрыт; чужой preview сохранён.
Финальный полный authenticated HTTP registry в **обеих основных копиях** подтвердил
14 точных MIS ID/paths/full bodies и пять команд; обе Git-копии чистые. Initial
CLI registry main snyrk был обрезан и не засчитан; credentials не выводились.
**Прогресс:** `completed`, блокеров нет. Обновлён только пакет, без новых изменений
game/AGENTS/config/dependencies/Beads и без deploy/смены приватности.
Нового model-plan пилота нет; планирование/исполнение Task не запускались.
Следующая реализация не назначена. Рекомендация: новая сессия потребителя и явный
`mis-plan` ближайшей вехи с проверкой размера Task; не перепланировать автоматически.

### Точка входа AGENTS.md (2026-10-27)

По явному запросу пользователя `AGENTS.md` сокращён до навигации и обязательных
ограничений. Пересказ переноса RIS заменён ссылками на source-map и архитектуру;
уникальные инструкции проверки Git и завершения сохранены в session-guide.
Разрешение на обычный commit/non-force push и запрет чужих непроверенных изменений
сохранены. Проверки: 16 unit tests OK, локальные ссылки и `git diff --check` — PASS.
Код пакета, скиллы, команды и README не менялись. Коммит — с сообщением
`docs: make MIS agent instructions a concise entrypoint`; публикация подтверждается
отдельным remote read-back. Новая реализация не назначена; блокеров содержания нет.

### Уточнение установки: каталог worktree (2026-10-27)

По явному запросу пользователя README дополнен настройкой OpenCode
`worktree.directory = .sdlc/worktrees` в готовом запросе первой установки:
сохранение остальных полей, согласование конфликта, Git ignore и отсутствие
переноса существующих копий. Это поручение агенту, не новая обязанность скрипта
или изменение скиллов. Проверки: сверка с OpenCode V2 config#worktrees,
`git diff --check`; код пакета не менялся. Коммит — с сообщением
`docs: configure project-local worktrees during MIS setup`.
Следующая реализация не назначена; блокеров содержания нет.

### Маршрутизация plan/run (2026-10-28)

По ограниченному запросу пользователя уточнены канонические flow plan/run,
read-only рекомендация status и Beads execution resource: определённая Task без
реальных blockers допускает run с исследованием/limited interview; до claim
нужны достаточные требования, принятые ответы сохраняются в той же записи.
Plan нужен для выделения/изменения объёма, декомпозиции и графа, не для каждого
ответа. Prerequisites, владение, конфликты и среда не обходятся интервью.
Продуктовые требования и пять содержательных сценариев согласованы; command-фасады
проверены и остаются без бизнес-логики. Portable S1 не менялись.
**Прогресс:** `completed`; исправление проверено и опубликовано.
**Проверки:** 16 unit tests OK; S2/S3/S4 contract smokes PASS, fixtures
`/tmp/opencode/mis-s2-mj1d8klq`, `/tmp/opencode/mis-s3-dxd12koo`,
`/tmp/opencode/mis-s4-contract-7nocz4p2`. S3 registry подтвердил 14 skills и
неисполнение blocked Task; S4 — recovery и сохранение конфликтов. AST, whitespace
и побайтовая неизменность portable S1/resources/license относительно HEAD — PASS.
**Независимое review:** отдельный read-only `advanced`
`ses_e7d861fd0ffeuCfUxFh43ZbNcf` — **pass**, required high/medium и optional low
пусты. Проверены пять сценариев и полный 58-path prospective tree без exclusions,
baseline `14f5c6ac2b48255cb5e6d033c8a47a1300a9e353`, fingerprint SHA256
`5b569be5725466a7e282b9caf3a4fe5bc40b290a6210f0b5012f6a1bedd8a574`
(`sorted path + NUL + Git mode + NUL + WIP bytes + NUL`). Координатор повторно
подтвердил fingerprint до этой progress-only правки. Reviewer независимо сверил
28 package-файлов с S3 fixture; payload-кандидаты smoke не входят в review и не
публикуются. Текущая отметка плана не меняет проверенный runtime-кандидат.
**Границы:** пять сценариев проверены содержательно автором и reviewer;
текстовые проверки и tool-contract smokes не доказывают поведение агента при новом
интервью. Новый fresh-model plan/run pilot не запускался. Потребительские проекты
и их трекеры не менялись. Блокеров нет; новая реализация не назначена.
**Коммит:** [`e23557c`](https://github.com/atilla777/mis/commit/e23557c274bb9697f0a48b899d26330499106dd9)
— `fix: route bounded task clarification through mis-run`; обычный non-force push
в публичный `origin/main`, отдельный `git ls-remote` подтвердил полный SHA,
после push рабочая копия чистая. Эта отметка — отдельный progress-only docs-коммит.
Следующее правило выбора: определённая Task без реальных blockers → `/mis-run <ID>`
(при необходимости с интервью); выделение/изменение объёма, декомпозиции или графа
→ `/mis-plan`. При реальном blocker — сначала prerequisite/его устранение.

### Общие правила понятного диалога (2026-10-28)

По явному запросу пользователя восстановлены правила RIS, потерянные при
сокращении common: один вопрос за раз (без номера), понятный контекст вопроса
и проблемы, простой язык, объяснение терминов, без внутреннего жаргона и
необщепринятых сокращений. Нумеруются варианты; одна обоснованная рекомендация
первая, доступен свой ответ; открытый вопрос не требует искусственного меню.
Маркеры ❓/💡/✅ разделяют вопрос, рекомендацию и принятый ответ.

Common подключает новый `references/dialogue.md` до соответствующего общения,
не только через interview. Install/update применяют правила до review, first
install читает ресурс из проверенной внешней копии. Для прямого общения в Beads
и sync-spec добавлен тот же условный вход, внутренние вызовы не начинают второй
диалог. Продукт, архитектура, приёмка и source-map согласованы; portable S1,
их ресурсы и MIT notice побайтово неизменны. Новых скиллов/конфигов/агентов нет.

**Проверки:** 16 unit tests OK; 14 локальных Markdown-ссылок, 14 skill names,
связь всех проектных операций с common, portable S1/license parity и
`git diff --check` — PASS. Авторская содержательная сверка шести случаев в
`tests/dialogue.md`: уточнение без interview, продолжение, открытый вопрос,
понятное объяснение сбоя, ранний install/update и форма/восстановление контекста.
Это проверка текстовых инструкций, не fresh-model pilot или независимое review.
**Поставка:** disposable first-install и update с предыдущей ревизии точного
`7780ecabc38c4ec312bd67d4709f5003cef11861` — preflight/apply/no-op PASS в обоих
режимах; новый ресурс побайтово совпал с источником, оба итоговых пакета совпали,
14 скиллов сохранены, пользовательский AGENTS.md не изменён, Beads не создавался.
Это проверка package engine, не загрузки ресурса моделью или реестра OpenCode.
**Публикация:** [`7780eca`](https://github.com/atilla777/mis/commit/7780ecabc38c4ec312bd67d4709f5003cef11861)
— `fix: restore clear single-question dialogue across MIS`; обычный non-force push
в публичный origin/main, отдельный `git ls-remote` подтвердил полный SHA.
**Прогресс:** `completed`; эта итоговая отметка — отдельный progress-only docs-коммит.
**Границы:** только исходный MIS; соседние проекты и Beads не меняются.
Следующая реализация не назначена.

### Сбор и исследование запроса `/mis-bug` (2026-10-28)

По явному запросу пользователя добавлен один простой project op
`mis-proj-op-report-bug` и тонкая команда `/mis-bug`. Из соседнего RIS прочитаны
register-bug и оба investigate-bug на pinned SHA `a2a68cbe0a7c0bd5950cd448fa65f7bcc4424690`;
адаптация и исключения внесены в source-map. Нет трёх отдельных стадий, адаптера,
registry, investigation claim/close или особого fix workflow.

Native `bug` может быть дефектом, неудобством либо запросом нового поведения;
природа явно записывается, подтверждение дефекта не gate для нового поведения.
Скилл собирает контекст, ограниченно исследует, уточняет существенные ожидания
по одному вопросу и сохраняет полное содержание/критерии в Beads. All-status
дубли, exact-ID update, сохранение чужого, fresh read-back и отдельная Dolt
публикация используют существующую Beads operation. Нет правок приложения,
claim/close или автоматического run. Посильная определённая работа рекомендуется
в обычный `/mis-run <ID>`, большой scope — в plan; неполное сообщение сохраняется
с явными пробелами без ложной готовности. Run различает defect и behavior change,
включая handoff в существующий implement/TDD. Portable S1/resources/license
побайтово не менялись. Требования, архитектура, README и приёмка согласованы:
**15 skills / 6 commands**, без нового runtime-кода или изменения package engine.

**Проверки:** 18 unit tests OK, включая реальные новые skill/command bytes при
fresh install и update, preflight/conflicting addition refusal до записи,
apply/read-back/no-op. `python -B tests/s2_beads_smoke.py` — PASS, fixture
`/tmp/opencode/mis-s2-poh_txmh`: bd 1.3.1 embedded, Bug дефекта `s2-dr9` и запроса
поведения `s2-m9e`, точные поля, bounded update с сохранением прежнего контекста/
status/assignee, standalone без parent, native ready eligibility, all-status
reconciliation без новых записей. Отдельная публикация Dolt подтверждена fresh
fetch/ancestry и независимым remote clone, revision `thgra8l9q2dmoq1oe9n0m58l1nb23g7b`.
Git HEAD/worktree/авторские файлы fixture не изменились. Frontmatter 15 names,
6 command→skill связей/$ARGUMENTS, 51 локальная Markdown-ссылка, portable parity
и whitespace — PASS. Девять случаев `tests/bug-intake.md` сверены автором с
инструкциями: дефект/новое поведение/unknown/повтор/закрытая регрессия/exact ID/
конфликт требований/крупный scope/непроверенная публикация.

**Границы доказательств:** unit/CLI contract и содержательная авторская сверка,
не fresh-model `/mis-bug`→`/mis-run` pilot, не независимое review и не проверка
реестра OpenCode. Реальные потребители и их Beads не менялись. Поставка в соседние
проекты не входит в запрос и не запускается автоматически.
**Прогресс:** `completed`; реализация опубликована обычным non-force push в
публичный origin/main: [`aea592f`](https://github.com/atilla777/mis/commit/aea592f78d1f76b7f0ba04d0b2bac9911abb27bc)
— `feat: add investigated bug and behavior request intake`. Отдельный ls-remote
подтвердил полный SHA, рабочая копия чистая. Блокеров нет. Эта итоговая отметка
публикуется отдельным progress-only docs-коммитом.
**Следующее действие:** после явного обновления пакета в потребителе —
`/mis-bug <описание дефекта или желаемого поведения>`; следующая реализация MIS
не назначена.

### Изоляция ресурсов параллельных запусков (2026-10-28)

По явному запросу пользователя общий языконезависимый контракт добавлен в
common/run, execution/reliability и приёмку: worktree не изолирует сервисы,
собственное владение, фактический адрес всем клиентам, безопасное выделение
ресурса/обработка гонки, изоляция данных/артефактов и очистка только своего.
Нет Vite/JavaScript requirement, глобального реестра или нового runtime MIS.

В PAIT уточняется техническая подготовка/проверки браузерных игр. В Snyrk
создана native own worktree `.sdlc/worktrees/isolated-servers`, ветка
`chore/isolated-servers`, base `046f52b`; session_move и root/common-dir проверены.
Vite 8 выделяет порт 0 при bind, npm Playwright launcher передаёт фактический
URL своего сервера; playtest использует тот же lifecycle. В Yambrix Vite 7.3.7
dev не поддерживает порт 0 корректно: фактический CLI-прогон выявил fallback на
5173, поэтому используется штатный bind/retry Vite с `strictPort: false` и
чтением фактического URL. Зависимости/игровое поведение/установленные MIS и
Beads обоих проектов не меняются. В одной копии операции с общими артефактами
сериализуются; отдельные порты не обещают полной изоляции файлов.

**Проверки:** MIS 18 unit tests OK, локальные ссылки/whitespace PASS.
Yambrix check/build PASS (штатный warning bundle >500 kB); реальные одновременные
dev/preview при занятых 5173/4173/5174/5175 получили разные URL, ответили своей
страницей, свои группы процессов остановлены, владельцы стандартных портов сохранены.
Snyrk Node24.22.1: три новые regression tests PASS — четыре одновременных
dev/preview с различными roots/URL, сохранность foreign servers, закрытие launcher
при success/failure/SIGINT/SIGTERM и закрытие поздно стартовавшего сервера после
startup timeout. Первый full gate обнаружил throw при static import configs в
unit tests; проверка наличия URL перенесена в Playwright globalSetup.
Первое independent review `ses_e7d2fdb11ffe6QxV8zCEooSwCr` потребовало исправить
static import, Vite7 compatibility и потерю --timeout; исправления внесены,
late-start cleanup покрыт тестом. Финальный `text:verify && CI=true npm run check`
под Node24.22.1 — PASS: 533 unit tests, 11 skipped, три новые isolation tests,
браузерные dev/build/sample/localization и все playtest-наборы, финальный bundle.
Receipt `/tmp/opencode/snyrk-isolated-servers-check-final.log`; production deep
debug checks штатно skipped с warning, не выданы за выполненные. Independent
re-review того же отдельного `advanced` — **pass**, R1/R3/R4 закрыты, optional
R2 покрыт lifecycle-тестами. Все четыре полных снимка одобрены без exclusions.
После поиска оставшихся инструкций исправлены три устаревших URL/команды в
Snyrk `docs/rules/text-pipeline.md`; отдельное bounded review — **pass**, runtime
bytes неизменны. Архив `docs/specs/` не переписывался.

Дополнительно опубликованный immutable пакет MIS `3b3b066` установлен в
`/tmp/opencode/mis-isolation-install-i8ehr1p0`: preflight/apply/no-op PASS,
common/run побайтово совпали с Git snapshot, Beads не создавался. Попытка полного
registry read-back через CLI дала сначала пустой список, затем обрезанный UTF-8
вывод; за подтверждение discovery не засчитана. Это не fresh-model pilot.

**Публикация:** пользователь затем явно поручил завершить и опубликовать все
четыре результата. Обычные non-force push и отдельные `ls-remote` подтвердили:

- MIS: `3b3b066644e1fa1e88e39e4c2537bd507eff3a17`, tree
  `613c534708ce8a8aeae057527bf42a7b428efec7`;
- PAIT: `18e8232c214972d706d7591a15ca6b5f44a35177`, tree
  `95bcfd7977e5fa8ab00a77a4f3ffe1b81f207553`;
- Yambrix: `82a722e36c17bdd88c5fcd1e873eeb63184afa3a`, tree
  `e87e3d8e8625fc72e34473f24516262b1636c300`; GitHub Actions — success;
- Snyrk implementation `24ed7312aef1d725a608e0b6ebdd6d8499dda678`, tree
  `43ea9fbc79e2a8c8bdf85c7a3b22ae79d563147a`, затем docs
  `49bccb5670e7bc065c5ebdc4eb84c49d24041581`, финальный tree
  `da8c2a3b54af614726d0d2ca97cb074a174c74d6`.

Оба Snyrk push без обхода hook повторили `text:verify && check` — PASS, receipts
`/tmp/opencode/snyrk-isolated-servers-push.log` и
`/tmp/opencode/snyrk-isolated-servers-docs-push.log`. Свежий fetch подтвердил
Snyrk remote, основная чистая копия обновлена ff-only до финального SHA/tree;
чужие существующие worktree не менялись. Им потребуется обычное включение этих
изменений перед использованием новых команд, без перезаписи текущей работы.

**Прогресс:** `completed`; блокеров нет. Эта итоговая отметка — отдельный
progress-only docs-коммит MIS. Установленные MIS-пакеты игр и их Beads не менялись;
новая игровая задача, deploy и смена приватности не выполнялись. Следующая
реализация MIS не назначена.

### Соразмерные проверки и CI (2026-11-03)

**Область:** только исходник MIS; один ограниченный контрактный change без
изменений потребителей/их hooks/CI/Beads. Исследованы актуальные implement,
review, run, common, publish, install/update и package engine. Прямого требования
full regression на каждый push нет: implement уже выбирает affected checks,
review/publish сохраняют применимость evidence. Выявлены пробелы: три уровня
проверок не определены явно, не защищён existing gate при неясной политике,
нет явного запрета ослабления тестов и связи checked build с выдаваемым артефактом.

**Изменения:** common verification resource и его подключение в run/publish/
install/update; минимальные portable implement/review дополнения без common
dependency, согласованные execution/project-contract/acceptance/source-map.
Новых скиллов, команд, runtime или генератора инструкций нет. Package engine
читает Git blobs и не генерирует AGENTS/проектную тестовую политику. Добавлены
содержательные случаи выбора и actual-package install/update unit case.

**Проверки:** `python -B -m unittest discover -s tests -p 'test_*.py' -v` —
**19 tests OK**, включая реальные source bytes нового ресурса при install/update,
exact package parity/no-op и сохранность строгой политики в AGENTS потребителя.
Авторская содержательная сверка 11 случаев `tests/verification-selection.md`:
docs/model/UI/build-dependencies/unknown, строгая и неясная политика, evidence
reuse, merge/environment changes, rebuild и неполные/flaky claims. Проверены
15 frontmatter IDs, Python AST, неизменность portable references, publication
scope/common secret patterns и whitespace. Установщик не генерирует инструкции
проекта; fresh install не создаёт AGENTS, update сохраняет существующий.

**Независимое read-only review:** `ses_e5ff3a8d7ffefSBAnkylCi5uN8` — **pass**,
required high/medium и optional low отсутствуют. Полный prospective snapshot:
67 файлов без exclusions, baseline `1c5ace7fb2128309afd45f8faed32f3a0820a178`,
tree **`a2ee15365e6539dd27c3941302f15e3d524f139e`**; index перед commit дал тот
же tree. Reviewer независимо повторил 19 tests и whitespace, проверил 14 локальных
Markdown-ссылок изменений, сценарии и отсутствие генератора AGENTS. Текущая
итоговая запись — progress-only overlay, не новое runtime approval.

**Ограничения:** это source/instruction и package-delivery evidence, не fresh-model
pilot, замер скорости, доказательство устранения flaky или новая полная приёмка
workflow. Полный набор старых Beads/worktree smokes не назначен без затронутого
CLI/API контракта. Числа Snyrk не перенесены в нормативы MIS; существующим
потребителям политика не навязывается и пакет автоматически не обновляется.

**Прогресс:** `completed`; опубликован коммит
[`039f0e2`](https://github.com/atilla777/mis/commit/039f0e2772d1d01fe7b82769138e2330fac2d45d)
— `fix: distinguish verification gates and reuse snapshot evidence`.
Единственный outgoing implementation commit, обычный non-force push в публичный
origin/main без обхода hooks; отдельный `git ls-remote` подтвердил полный SHA,
после push копия чистая. Эта итоговая отметка — отдельный progress-only docs commit.
Блокеров нет. Следующей самостоятельной реализации нет; обновление потребителей
или пересмотр их gates требуют отдельного поручения.

**S1–S11 завершены.** Не начинать другую реализацию автоматически.
В новой сессии потребителя: «Покажи `/mis-status`». Для нового проекта — готовый
запрос первой установки из README, не `mis-run` до подготовки проекта.
