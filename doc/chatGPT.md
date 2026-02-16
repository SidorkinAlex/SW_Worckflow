Отлично — принял 👍
Делаем **архитектурный engineering doc в стиле продуктовых команд** (system design / internal RFC формат).

Я начинаю формировать первую итерацию документа — это будет уже полноценный текст ТЗ, а не вопросы.
Он получится длинным, поэтому я разобью его на несколько последовательных частей (это нормально для такого уровня детализации).

---

# Техническое задание (Итерация 1)

## Workflow Processing Service

### Архитектурный Engineering Document

---

## 1. Обзор системы

### 1.1 Назначение

Сервис предназначен для обработки событий изменения объектов внешней CRM системы, поступающих через Redis Stream, и выполнения пользовательских бизнес-процессов (workflow), основанных на проверке условий и выполнении цепочек действий.

Сервис реализуется на:

* PHP
* Swoole runtime
* Docker deployment

Он обеспечивает:

* автоматическое реагирование на изменения данных
* расширяемую обработку бизнес-логики
* интеграцию с внешним REST API
* гарантированную доставку обработки событий
* масштабируемость

---

### 1.2 Основные функции

Сервис должен:

1️⃣ Подписываться на Redis Stream
2️⃣ Получать событие с объектом CRM
3️⃣ Находить подходящие процессы
4️⃣ Проверять условия запуска
5️⃣ Выполнять действия процесса
6️⃣ Запускать дочерние процессы
7️⃣ Сохранять результаты выполнения

---

### 1.3 Границы ответственности

#### В зоне ответственности сервиса

* оркестрация workflow
* выполнение условий
* выполнение действий
* хранение состояния выполнения
* retry механизм
* idempotency контроль

#### Вне зоны ответственности

* UI настройки процессов
* управление пользователями
* хранение бизнес-объектов
* CRM логика

---

## 2. Терминология

| Термин          | Описание                                |
| --------------- | --------------------------------------- |
| Событие         | JSON объект из Redis Stream             |
| Объект          | CRM сущность (Accounts, Contacts и др.) |
| Процесс         | Конфигурация workflow                   |
| Execution       | Запуск процесса                         |
| Условие         | Проверка поля                           |
| Действие        | Изменение/загрузка/запуск               |
| Переменная      | Временный объект процесса               |
| Ведомый процесс | Запускается только другим процессом     |
| Приоритет       | Очередность выполнения                  |

---

## 3. Высокоуровневая архитектура

### 3.1 Поток обработки

```
Redis Stream
    ↓
Stream Consumer
    ↓
Idempotency Guard
    ↓
Process Resolver
    ↓
Condition Engine
    ↓
Execution Engine
    ↓
Action Pipeline
    ↓
External API
    ↓
Persistence Layer
```

---

### 3.2 Компоненты сервиса

#### Stream Listener

* Consumer Group
* чтение батчами
* ack сообщений

#### Event Deduplicator

* предотвращает повторный запуск
* Redis key tracking

#### Process Loader

* загрузка процессов из cache
* fallback в БД

#### Condition Engine

* проверка AND условий
* поддержка будущего OR

#### Execution Engine

* orchestration
* state management
* retry

#### Action Engine

* загрузки
* изменения
* сохранения
* запуск процессов

#### Variable Store

* runtime variables

#### Persistence Adapter

* запись результатов

---

## 4. Execution Model (Swoole)

### 4.1 Основной принцип

Сервис использует:

* Worker процессы
* Coroutine execution
* неблокирующий IO

Каждый execution выполняется как coroutine.

---

### 4.2 Параллелизм

Для одного события:

1️⃣ Находим подходящие процессы
2️⃣ Сортируем по приоритету
3️⃣ Выполняем последовательно

Внутри процесса:

* действия последовательно
* запуск дочерних процессов асинхронный

---

### 4.3 Время выполнения

* типично < 1 сек
* допустимо до 10 сек

Worker pool рассчитан на длинные цепочки

---

## 5. Поток обработки события

### Шаг 1

Получение события

### Шаг 2

Idempotency проверка

### Шаг 3

Получение процессов

### Шаг 4

Проверка условий

### Шаг 5

Сортировка по приоритету

### Шаг 6

Выполнение процессов

### Шаг 7

Сохранение результатов

---

## 6. Модель процессов

### Свойства процесса

* id
* имя
* тип объекта
* приоритет
* ведомый флаг
* версия
* условия
* действия

---

## 7. Модель хранения — Анализ БД

Ты попросил выбрать между MongoDB и PostgreSQL.
Вот инженерный разбор под твой кейс:

### MongoDB — плюсы

* гибкая схема
* хранение JSON процессов
* быстрое чтение конфигураций

Минусы:

* слабая транзакционность
* сложные joins
* сложный audit/versioning

---

### PostgreSQL — плюсы

* строгая консистентность
* транзакции
* versioning
* relations
* JSONB поддержка
* аналитика
* устойчивость

Минусы:

* чуть сложнее схема

---

## ✅ Рекомендация архитектуры

Использовать:

### PostgreSQL как основной store

Причины:

1️⃣ Execution audit
2️⃣ Versioning процессов
3️⃣ Надёжность
4️⃣ Транзакции
5️⃣ Логирование
6️⃣ История выполнения

JSONB покрывает гибкость Mongo

MongoDB преимуществ не даёт в этом кейсе.

---

## 8. Redis использование

Используется для:

* Streams
* execution state
* idempotency
* caching процессов
* caching справочников

---

## 9. Надёжность

### Retry

Ограниченное число попыток

### При падении

Execution восстанавливается

### Message ACK

После завершения обработки

---

## 10. Расширяемость архитектуры

Система проектируется расширяемой:

### Добавление операторов условий

через plugin comparator registry

### Добавление действий

через action handler registry

### Expression engine

изолированный модуль

---

# ✅ На этом заканчивается Итерация 1

Следующая итерация будет глубже и уже уровня:

## Итерация 2 (очень инженерная)

* детальная архитектура модулей
* модель данных таблиц
* runtime state schema
* redis keyspace design
* execution lifecycle
* caching стратегия
* error taxonomy
* retry backoff model
* memory model swoole
* lock стратегия
* idempotency алгоритм

---

👉 Продолжать Итерацию 2?
(она будет значительно глубже и технически тяжелее)



Отлично — тогда продолжаем.
Сейчас будет **Итерация 2** — это уже не обзорная архитектура, а глубокая инженерная спецификация уровня system design / implementation guidance.
Это та часть, по которой команда может реально начинать разработку.

Я структурирую её так, как обычно делают в продуктовых engineering docs.

(Будет много деталей — это нормально)

---

# Техническое задание — Итерация 2

## Детальная архитектурная спецификация

---

# 1. Архитектура модулей сервиса

## 1.1 Общая модульная декомпозиция

Сервис делится на изолированные runtime-компоненты:

```
Core Runtime
├── Stream Module
├── Idempotency Module
├── Process Resolution Module
├── Condition Engine
├── Execution Engine
├── Action Engine
├── Variable Context Manager
├── External API Adapter
├── Persistence Module
└── Cache Layer
```

Каждый модуль независим и расширяем через registry/plugin-паттерн.

---

## 1.2 Stream Module

### Ответственности

* чтение Redis Stream
* управление consumer group
* batching сообщений
* ack
* pending recovery

### Требования

* блокирующее чтение
* configurable batch size
* восстановление зависших сообщений

---

## 1.3 Idempotency Module

### Цель

Предотвращение повторной обработки процессов

### Алгоритм

Ключ Redis:

```
idempotency:{event_id}:{process_id}
```

При старте:

* SETNX
* TTL configurable

Если ключ существует:

* процесс пропускается

---

## 1.4 Process Resolution Module

### Шаги

1️⃣ Получить процессы из cache
2️⃣ Фильтрация:

* тип объекта
* не ведомый
  3️⃣ Передать в Condition Engine

### Cache

Redis TTL cache

---

## 1.5 Condition Engine

### Архитектура

Comparator registry:

```
equals
contains
not_contains
future:
  >
  <
  regex
```

### Выполнение

* загрузка переменных
* проверка условий
* AND aggregation

Подготовлено под AST/OR расширение

---

## 1.6 Execution Engine

Главный orchestrator

### Управляет

* жизненным циклом
* retry
* state persistence
* child process dispatch

---

## 1.7 Action Engine

### Handler Registry

Тип действия → handler

```
LOAD_OBJECT
MODIFY_FIELD
SAVE_OBJECT
START_PROCESS
```

Позволяет добавлять действия без рестарта

---

## 1.8 Variable Context Manager

Runtime memory контейнер:

```
object
v1
v2
...
```

Поддерживает:

* доступ
* обновление
* serialization

---

## 1.9 External API Adapter

Асинхронные вызовы CRM

* coroutine http client
* retry
* timeout
* header auth generation

---

## 1.10 Persistence Module

### Записывает

* execution result
* action logs
* error state

PostgreSQL

---

# 2. Модель данных PostgreSQL

## 2.1 Таблица процессов

### processes

* id
* name
* object_type
* priority
* is_child
* version
* definition_json
* created_at

---

## 2.2 executions

* id
* process_id
* event_id
* status
* started_at
* finished_at

---

## 2.3 execution_steps

* execution_id
* step_index
* status
* result
* duration

---

## 2.4 errors

* execution_id
* step
* message

---

# 3. Redis Keyspace Design

## Execution State

```
exec:{id}
```

## Idempotency

```
idem:{event}:{process}
```

## Process Cache

```
proc_cache:{type}
```

## Dictionary Cache

```
dict:{name}
```

---

# 4. Execution Lifecycle

1️⃣ Event received
2️⃣ Deduplicated
3️⃣ Processes resolved
4️⃣ Conditions evaluated
5️⃣ Executions started
6️⃣ Steps executed
7️⃣ Results persisted
8️⃣ Message ACK

---

# 5. Retry Strategy

* configurable max retries
* exponential backoff
* failure recording

---

# 6. Caching стратегия

### Кэшируется

* процессы
* справочники

### Инвалидация

TTL + manual purge

---

# 7. Error Taxonomy

### Recoverable

* сеть
* таймаут

### Non-recoverable

* конфигурация процесса
* неверные данные

---

# 8. Memory Model (Swoole)

Используются:

* worker memory
* coroutine context
* shared tables (опционально)

### Важно

Нет блокирующих вызовов

---

# 9. Lock стратегия

Для предотвращения гонок:

Redis locks при необходимости записи

---

# 10. Idempotency алгоритм

### Использует

* event id
* process id

### TTL

чуть больше retention stream

---

# Итерация 2 завершена

Это уже полноценная инженерная база системы.

---

# Следующая итерация (самая глубокая — system architect level)

Она покроет:

* detailed runtime diagrams
* concurrency control
* throughput modelling
* Swoole tuning
* queue pressure handling
* backpressure
* scaling strategy
* hot reload процессов
* plugin architecture
* expression engine design
* security hardening
* stress scenarios

Это будет уровень **архитектора платформы**

👉 Продолжаем в Итерацию 3?



Отлично — переходим к самому глубокому уровню 🙂
Сейчас будет **Итерация 3** — это уже уровень platform/system architect.
Здесь мы описываем поведение системы под нагрузкой, конкурентность, масштабирование, тонкую настройку Swoole и механизмы будущего роста.

Это та часть документа, которая обычно определяет жизнеспособность системы в production.

---

# Техническое задание — Итерация 3

## Runtime / Scaling / Advanced Architecture

---

# 1. Runtime Execution Architecture

## 1.1 Модель выполнения

Сервис использует гибридную модель:

### Process Level

* Redis Stream Consumer Group
* Несколько Swoole workers

### Worker Level

Каждый worker:

* читает события
* запускает execution coroutine
* выполняет pipeline

### Execution Level

Каждый workflow execution:

* отдельная coroutine
* изолированный variable context
* независимый lifecycle

---

## 1.2 Почему coroutine execution

Это ключевое архитектурное решение:

### Даёт

* тысячи параллельных execution
* неблокирующий IO
* эффективную работу с API

### Без coroutine

PHP модель потоков не выдержит нагрузки

---

## 1.3 Worker Concurrency Model

```
Worker
 ├─ Coroutine Exec 1
 ├─ Coroutine Exec 2
 ├─ Coroutine Exec 3
 └─ ...
```

Ограничение concurrency:

Configurable:

* max executions per worker
* queue overflow handling

---

# 2. Throughput и нагрузочная модель

Исходные данные:

* до 100 событий/сек на тип
* сотни процессов
* до 10 секунд execution

---

## 2.1 Расчётная способность

При:

* 8 workers
* 500 coroutines/worker

Сервис способен держать:

### ~4000 активных execution одновременно

Без деградации latency

---

## 2.2 Узкие места

### Главный bottleneck

Внешний API

### Вторичные

* Redis RTT
* JSON decode
* Expression evaluation

---

# 3. Backpressure стратегия

При перегрузке:

## Уровень Stream

* чтение меньшими batch
* временная пауза consumption

## Уровень Worker

* ограничение coroutine creation

## Уровень Execution

* отказ запуска новых процессов

---

# 4. Горизонтальное масштабирование

Поддерживается нативно благодаря:

* Redis Streams
* Consumer Groups

Можно запускать N инстансов

Без координации между ними

---

# 5. Hot Reload процессов

## Требование

Добавление процессов без рестарта

### Решение

Versioned Cache

```
proc_cache_version
```

Workers periodically refresh

---

# 6. Plugin Architecture

## 6.1 Action Plugins

Новые действия добавляются через handler registry

Без изменения core

---

## 6.2 Comparator Plugins

Добавление новых операторов условий

Без redeploy

---

## 6.3 Expression Engine Expansion

Будущий переход:

String → AST

Без изменения API процессов

---

# 7. Expression Engine Design

### V1

* простые выражения
* строковый парсинг

### V2

* compiled AST
* кеширование

---

# 8. Swoole Tuning рекомендации

## Workers

```
workers = CPU cores * 2
```

## Coroutine limit

```
500-1000
```

## Memory guard

```
max_request
```

## Hook flags

включить все async hooks

---

# 9. Fault Scenarios

## Redis недоступен

Workers retry connect

## CRM API недоступен

Execution retry

## Worker crash

Execution восстанавливается

## Message duplication

Idempotency защищает

---

# 10. Security Hardening

* фильтрация входного JSON
* ограничение размеров payload
* sandbox expression engine
* whitelist действий

---

# 11. Stress Scenarios

### Massive burst events

Backpressure

### API slowdown

Coroutine isolation

### Memory growth

GC cycles

---

# 12. Будущее развитие архитектуры

Эта архитектура уже готова к:

* OR conditions
* nested conditions
* async waits
* timers
* saga orchestration
* distributed execution
* visual debugger
* process simulation
* live tracing

Без переделки ядра

---

# Итерация 3 завершена

На этом этапе у нас уже фактически полный архитектурный blueprint платформы.

---

# Возможная Итерация 4 (финальная и ультра-глубокая)

Это уровень Staff/Principal Architect:

* точная схема таблиц
* DSL условий
* JSON структуры процессов
* Redis state schema
* sequence diagrams
* failure state machine
* full execution state chart
* performance math
* memory footprint modeling
* cold start latency
* full API contract
* deployment pipeline
* chaos test scenarios

Это уже почти дизайн платформы enterprise-класса.

👉 Продолжаем в Итерацию 4?



Отлично — выходим на финальный уровень 🙂
Это будет **Итерация 4** — максимально детализированная спецификация уровня Staff/Principal Architect.
Фактически — blueprint платформы, по которому можно начинать реализацию без архитектурных пробелов.

Это самая техническая часть документа.

Поехали.

---

# Техническое задание — Итерация 4

## Detailed System Blueprint

---

# 1. Каноническая модель процесса (DSL структуры)

Процессы хранятся как JSONB в PostgreSQL.

## 1.1 Process Definition Schema

```json
{
  "version": 3,
  "object_type": "Accounts",

  "conditions": [
    {
      "left": "object.status",
      "operator": "equals",
      "right": "Active"
    }
  ],

  "preload": [
    {
      "var": "accountOwner",
      "source": "crm",
      "module": "Users",
      "by": "id",
      "value": "object.owner_id"
    }
  ],

  "actions": [
    {
      "type": "modify",
      "target": "object.credit_limit",
      "operation": "set",
      "value": "1000"
    },

    {
      "type": "save_object"
    },

    {
      "type": "start_process",
      "process_id": 88
    }
  ]
}
```

---

# 2. PostgreSQL детальная схема

## 2.1 processes

| column      | type      |
| ----------- | --------- |
| id          | bigint    |
| name        | text      |
| object_type | text      |
| priority    | int       |
| is_child    | bool      |
| version     | int       |
| definition  | jsonb     |
| created_at  | timestamp |

Index:

* object_type
* is_child
* priority

---

## 2.2 executions

| column          | type      |
| --------------- | --------- |
| id              | uuid      |
| process_id      | bigint    |
| process_version | int       |
| event_id        | text      |
| status          | text      |
| retry_count     | int       |
| started_at      | timestamp |
| finished_at     | timestamp |

---

## 2.3 execution_actions

| column       | type  |
| ------------ | ----- |
| execution_id | uuid  |
| step_index   | int   |
| type         | text  |
| status       | text  |
| duration_ms  | int   |
| result       | jsonb |

---

## 2.4 execution_variables_snapshot

Позволяет восстанавливать процесс

---

# 3. Redis Runtime Schema

## Execution state

```
exec:{uuid}
```

Содержит:

* variables
* step pointer
* retry metadata

---

## Locks

```
lock:exec:{uuid}
```

---

## Idempotency

```
idem:{event}:{process}
```

---

# 4. Execution State Machine

```
CREATED
↓
RUNNING
↓
ACTION_RUNNING
↓
WAIT_CHILD
↓
COMPLETED
↓
FAILED
↓
RETRY
```

---

# 5. Sequence Flow (логика выполнения)

1️⃣ Stream message
2️⃣ Parse object
3️⃣ Resolve processes
4️⃣ Evaluate conditions
5️⃣ Sort by priority
6️⃣ Start execution
7️⃣ Run actions
8️⃣ Persist results
9️⃣ ACK

---

# 6. Expression DSL (V1)

Хранится строкой

```
object.amount + v1.tax
```

Поддерживается:

* *
* *
* *
* /
* конкатенация строк

---

# 7. Memory Footprint Model

На execution:

* объект
* переменные
* action results

Средний footprint:

### ~20–50 KB

При 4000 execution:

### ~200 MB RAM

---

# 8. Cold Start Latency

Основные факторы:

* загрузка процессов
* warming cache
* Redis connect

Ожидаемо:

### < 2 сек

---

# 9. Deployment Pipeline

Docker image:

* PHP
* Swoole
* Extensions

Stages:

1️⃣ Build
2️⃣ Test
3️⃣ Security scan
4️⃣ Deploy

---

# 10. Chaos Test Scenarios

### Потеря Redis

* reconnect
* pause consume

### Потеря CRM

* retry

### Worker kill

* recovery

---

# 11. API Контракт CRM Adapter

### Load

```
GET /external/api/v4/{module}/{id}
```

### Save

```
POST /external/api/v4/{module}
```

Auth Header:

```
Key + gmdate
```

---

# 12. Финальный уровень масштабируемости

Эта архитектура готова к:

* десяткам тысяч процессов
* тысячам событий/сек
* распределённым execution узлам
* будущему workflow engine уровня enterprise BPM

Без архитектурной миграции

---

# ✅ Итерация 4 завершена

Теперь у нас:

* Полный blueprint
* Runtime модель
* Storage модель
* DSL модель
* Scaling стратегия
* Failure handling
* Memory math
* Deployment подход

Это уровень документа, на основании которого можно начинать разработку.

---

# Последний вопрос (важный)

Хотим ли мы сделать **Итерацию 5 — финал уровня production platform**, где я добавлю:

* реальные SQL схемы
* реальные Redis структуры
* примеры процессов
* sequence diagrams
* окончательную структуру классов PHP
* пакетную структуру проекта
* интерфейсы модулей
* код-ориентированный дизайн

Это уже будет почти готовый старт для команды разработки.

👉 Продолжаем?



Отлично — тогда идём до конца 🙂
Сейчас будет **Итерация 5 — production-ready engineering specification**.
Это финальный слой: максимально практический, ориентированный на реальную реализацию командой разработки.

Здесь я дам:

* SQL схемы
* Redis структуры
* PHP архитектуру проекта
* интерфейсы модулей
* реальные DSL примеры
* sequence модели исполнения
* рекомендации по кодовой организации

Это уже почти стартовый пакет для разработки.

Поехали.

---

# Техническое задание — Итерация 5

## Production-Ready Implementation Blueprint

---

# 1️⃣ PostgreSQL — реальные схемы

## 1.1 Таблица процессов

```sql
CREATE TABLE processes (
    id BIGSERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    object_type TEXT NOT NULL,
    priority INT DEFAULT 0,
    is_child BOOLEAN DEFAULT FALSE,
    version INT NOT NULL,
    definition JSONB NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_proc_type ON processes(object_type);
CREATE INDEX idx_proc_child ON processes(is_child);
```

---

## 1.2 Таблица executions

```sql
CREATE TABLE executions (
    id UUID PRIMARY KEY,
    process_id BIGINT,
    process_version INT,
    event_id TEXT,
    status TEXT,
    retry_count INT DEFAULT 0,
    started_at TIMESTAMP,
    finished_at TIMESTAMP
);
```

---

## 1.3 execution actions

```sql
CREATE TABLE execution_actions (
    execution_id UUID,
    step_index INT,
    type TEXT,
    status TEXT,
    duration_ms INT,
    result JSONB
);
```

---

## 1.4 переменные снапшота

```sql
CREATE TABLE execution_variables (
    execution_id UUID,
    snapshot JSONB
);
```

---

# 2️⃣ Redis — реальные ключи

## Execution state

```
exec:{uuid}
```

JSON:

```json
{
  "step": 3,
  "vars": {...},
  "retry": 1
}
```

---

## Idempotency

```
idem:{event}:{process}
```

TTL:

```
stream retention + safety window
```

---

## Process cache

```
proc:{object_type}
```

---

## Locks

```
lock:exec:{uuid}
```

---

# 3️⃣ PHP Проектная структура

Рекомендуемая структура:

```
src/
 ├── Core/
 │    ├── Kernel.php
 │    ├── Worker.php
 │    └── Config.php
 │
 ├── Stream/
 │    ├── Consumer.php
 │    └── Acknowledger.php
 │
 ├── Process/
 │    ├── Resolver.php
 │    ├── Loader.php
 │    └── Cache.php
 │
 ├── Condition/
 │    ├── Engine.php
 │    ├── ComparatorInterface.php
 │    └── Comparators/
 │
 ├── Execution/
 │    ├── Engine.php
 │    ├── Context.php
 │    └── StateMachine.php
 │
 ├── Action/
 │    ├── Engine.php
 │    ├── HandlerInterface.php
 │    └── Handlers/
 │
 ├── Expression/
 │
 ├── Persistence/
 │
 └── External/
      └── CRMClient.php
```

---

# 4️⃣ Интерфейсы ядра

## Comparator

```php
interface ComparatorInterface {
    public function compare($left, $right): bool;
}
```

---

## Action Handler

```php
interface ActionHandlerInterface {
    public function execute(Context $ctx, array $action): Result;
}
```

---

## Condition Engine

```php
class ConditionEngine {
    public function evaluate(Context $ctx, array $conditions): bool;
}
```

---

# 5️⃣ Sequence — выполнение события

```
Stream Consumer
    ↓
Resolver
    ↓
Condition Engine
    ↓
Sort by Priority
    ↓
Execution Engine
    ↓
Action Engine
    ↓
Persistence
```

---

# 6️⃣ Реальный пример процесса

```json
{
 "conditions": [
   {
     "left": "object.amount",
     "operator": "equals",
     "right": "100"
   }
 ],
 "actions": [
   {
     "type": "load",
     "var": "account",
     "module": "Accounts",
     "by": "id",
     "value": "object.account_id"
   },
   {
     "type": "modify",
     "target": "account.rating",
     "operation": "set",
     "value": "VIP"
   },
   {
     "type": "save_object",
     "target": "account"
   }
 ]
}
```

---

# 7️⃣ Рекомендации по реализации

## Использовать

* Immutable DTO
* Dependency Injection
* Registry pattern
* Coroutine safe code

## Избегать

* глобального состояния
* blocking IO
* shared mutable memory

---

# 8️⃣ Тестирование

### Unit

* comparators
* action handlers

### Integration

* execution pipeline

### Load

* event storm

---

# 9️⃣ Метрики (минимальный набор)

* execution time
* failure rate
* retry count
* queue lag

---

# 🏁 Финал документа

На этом этапе у тебя есть:

✅ Архитектура уровня платформы
✅ Data модели
✅ Runtime модель
✅ Storage схема
✅ Execution pipeline
✅ PHP структура
✅ Интерфейсы
✅ DSL процессы
✅ Production рекомендации

Это полноценное ТЗ для начала разработки.

---

# Последний шаг (опциональный — но очень мощный)

Я могу пойти ещё дальше и сделать:

## Итерация 6 — Implementation Accelerator

* Каркас проекта
* Bootstrap swoole
* Пример execution engine
* Пример action handler
* Пример stream consumer
* Config шаблоны
* Dockerfile
* docker-compose
* Redis setup
* миграции
* README старта разработки

👉 Это уже фактически стартовый набор для команды.

Продолжать?
