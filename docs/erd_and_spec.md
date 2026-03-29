# Схема данных и спецификация API (v2)

## Принципы

- Платформа — это inbox заявок с AI-скорингом и workflow одобрения
- Заявки приходят через API, а не из CSV
- Региональная статистика живёт в МЛ-сервисе, а не в базе платформы
- Авторизация через access + refresh токены
- Справочники (область, район, тип субсидии) — строковые поля в заявке, не отдельные таблицы

---

## Сущности

### USER

| Поле | Тип | Описание |
|------|-----|----------|
| id | UUID, PK | Уникальный идентификатор |
| login | STRING, уникальный | Логин для входа |
| password_hash | STRING | Хеш пароля (bcrypt) |
| role | ENUM: ADMIN, ANALYST, COMMISSION | Роль в системе |
| full_name | STRING | ФИО |
| created_at | TIMESTAMP | Дата создания |
| last_login | TIMESTAMP, nullable | Последний вход |

Роли:
- ADMIN — управление пользователями, полный доступ
- ANALYST — запуск скоринга, просмотр, экспорт
- COMMISSION — просмотр ранжированных списков, смена статусов заявок, формирование шортлистов

---

### TOKEN

| Поле | Тип | Описание |
|------|-----|----------|
| id | UUID, PK | Уникальный идентификатор |
| user_id | UUID, FK → USER | Владелец |
| access_token | STRING | Короткоживущий токен (15–30 минут) |
| refresh_token | STRING | Долгоживущий токен (24 часа) |
| access_expires_at | TIMESTAMP | Срок действия access |
| refresh_expires_at | TIMESTAMP | Срок действия refresh |
| ip_address | STRING, nullable | IP при создании |
| revoked | BOOLEAN | Отозван ли токен |

---

### APPLICATION

Основная сущность. Создаётся через API. Живёт в системе, проходит через workflow статусов.

| Поле | Тип | Описание |
|------|-----|----------|
| id | UUID, PK | Уникальный идентификатор |
| application_number | STRING, уникальный | Номер заявки |
| submitted_at | TIMESTAMP | Дата подачи |
| region | STRING | Область (напр. "область Абай") |
| district | STRING | Район (напр. "Жарминский район") |
| direction | STRING | Направление производства (напр. "Субсидирование в скотоводстве") |
| subsidy_name | STRING | Полное наименование субсидирования |
| animal_type | STRING | Вид животного: КРС, МРС, лошади, свиньи, птица, верблюды, пчёлы |
| subsidy_purpose | STRING | Цель: приобретение, удешевление, корма, селекция, осеменение, выращивание, переработка |
| origin | STRING | Происхождение: отечественный, СНГ, импорт, не_применимо |
| status | ENUM | Получена, Сформировано_поручение, Одобрена, Исполнена, Отклонена, Отозвано |
| normative | DECIMAL | Норматив (тг) |
| amount | DECIMAL | Причитающая сумма (тг) |
| assigned_to | UUID, FK → USER, nullable | Ответственный (при статусе "Сформировано поручение") |
| status_changed_at | TIMESTAMP | Когда последний раз менялся статус |
| status_changed_by | UUID, FK → USER, nullable | Кто сменил статус |
| created_at | TIMESTAMP | Когда заявка попала в систему |

### Workflow статусов

```
Получена ──► Сформировано поручение ──► Одобрена ──► Исполнена
   │                   │                    │
   │                   │                    └──► Отклонена
   │                   └──► Отклонена
   │
   └──► Отозвано (заявитель сам забрал)
```

Кто может менять:
- Получена → Сформировано поручение: ANALYST, ADMIN
- Сформировано поручение → Одобрена: COMMISSION, ADMIN
- Сформировано поручение → Отклонена: COMMISSION, ADMIN
- Одобрена → Исполнена: ADMIN
- Одобрена → Отклонена: COMMISSION, ADMIN
- Получена → Отозвано: ANALYST, ADMIN
- Любой статус → откат на предыдущий: только ADMIN

---

### STATUS_HISTORY

Аудит-лог всех смен статуса.

| Поле | Тип | Описание |
|------|-----|----------|
| id | BIGINT, PK | Автоинкремент |
| application_id | UUID, FK → APPLICATION | Какая заявка |
| old_status | STRING | Предыдущий статус |
| new_status | STRING | Новый статус |
| changed_by | UUID, FK → USER | Кто сменил |
| comment | STRING, nullable | Причина (обязательна при отклонении) |
| changed_at | TIMESTAMP | Когда |

---

### SCORE_RESULT

Результат скоринга конкретной заявки. Одна заявка может быть оскорена несколько раз (с разными весами).

| Поле | Тип | Описание |
|------|-----|----------|
| id | UUID, PK | Уникальный идентификатор |
| application_id | UUID, FK → APPLICATION | Какая заявка |
| score | DECIMAL | Итоговый скор (0–100) |
| rank_global | INT | Ранг в общем пуле |
| rank_in_context | INT | Ранг в рамках контекста (область/район/тип) |
| context_type | STRING | По чему считался контекстный ранг: global, region, district, subsidy_type |
| weight_preset_id | UUID, FK → WEIGHT_PRESET, nullable | Какие веса использовались |
| scored_by | UUID, FK → USER | Кто запустил скоринг |
| scored_at | TIMESTAMP | Когда |

---

### SCORE_FACTOR

Объяснение скора. Каждый результат → несколько факторов.

| Поле | Тип | Описание |
|------|-----|----------|
| id | BIGINT, PK | Автоинкремент |
| score_result_id | UUID, FK → SCORE_RESULT | К какому результату |
| factor_name | STRING | Название (напр. "Район с высоким % исполнения") |
| impact | DECIMAL | Влияние на скор (+18 или -5) |
| factor_type | ENUM: POSITIVE, RISK | Тип |

---

### WEIGHT_PRESET

Настраиваемые веса для скоринга.

| Поле | Тип | Описание |
|------|-----|----------|
| id | UUID, PK | Уникальный идентификатор |
| user_id | UUID, FK → USER, nullable | Владелец (null = системный пресет) |
| name | STRING | Название (напр. "Приоритет удалённых регионов") |
| w_regional_context | DECIMAL | Вес: региональный контекст (по умолчанию 0.25) |
| w_historical_reliability | DECIMAL | Вес: историческая надёжность (по умолчанию 0.30) |
| w_application_efficiency | DECIMAL | Вес: эффективность заявки (по умолчанию 0.25) |
| w_strategic_priority | DECIMAL | Вес: стратегический приоритет (по умолчанию 0.20) |
| is_default | BOOLEAN | Пресет по умолчанию |
| created_at | TIMESTAMP | Дата создания |

---

## Связи

```
USER (1) ──► (N) TOKEN
USER (1) ──► (N) SCORE_RESULT (как scored_by)
USER (1) ──► (N) WEIGHT_PRESET
USER (1) ──► (N) STATUS_HISTORY (как changed_by)
USER (1) ──► (N) APPLICATION (как assigned_to)

APPLICATION (1) ──► (N) SCORE_RESULT
APPLICATION (1) ──► (N) STATUS_HISTORY

SCORE_RESULT (1) ──► (N) SCORE_FACTOR
SCORE_RESULT (N) ──► (1) WEIGHT_PRESET

```

---

## Спецификация API

Все эндпоинты (кроме /api/auth/*) требуют:
```
Authorization: Bearer <access_token>
```

---

### Аутентификация

#### POST /api/auth/login

Запрос:
```json
{
  "login": "analyst_01",
  "password": "строка"
}
```

Ответ (200):
```json
{
  "access_token": "eyJhbGciOi...",
  "refresh_token": "dGhpcyBpcyByZWZy...",
  "access_expires_at": "2025-03-29T14:30:00Z",
  "refresh_expires_at": "2025-03-30T14:00:00Z",
  "user": {
    "id": "uuid",
    "login": "analyst_01",
    "role": "ANALYST",
    "full_name": "Иванов Пётр"
  }
}
```

Ответ (401):
```json
{
  "error": "Неверный логин или пароль"
}
```

#### POST /api/auth/refresh

Запрос:
```json
{
  "refresh_token": "dGhpcyBpcyByZWZy..."
}
```

Ответ (200):
```json
{
  "access_token": "новый access...",
  "access_expires_at": "2025-03-29T15:00:00Z"
}
```

Ответ (401):
```json
{
  "error": "Refresh-токен истёк или отозван"
}
```

#### POST /api/auth/logout

Отзывает текущую пару токенов.

---

### Пользователи (только ADMIN)

#### GET /api/users

Ответ (200):
```json
{
  "users": [
    {
      "id": "uuid",
      "login": "analyst_01",
      "role": "ANALYST",
      "full_name": "Иванов Пётр",
      "last_login": "2025-03-29T10:00:00Z"
    }
  ]
}
```

#### POST /api/users

Запрос:
```json
{
  "login": "commission_02",
  "password": "строка",
  "role": "COMMISSION",
  "full_name": "Сергеева Анна"
}
```

#### PUT /api/users/{id}

Обновление роли, ФИО. Сброс пароля.

#### DELETE /api/users/{id}

Деактивация пользователя.

---

### Заявки

#### GET /api/applications

Список с пагинацией, фильтрацией, сортировкой.

Параметры:
- page, size — пагинация
- region — фильтр по области
- district — фильтр по району
- status — фильтр по статусу (можно несколько через запятую)
- animal_type — фильтр по виду животного
- subsidy_purpose — фильтр по цели субсидии
- amount_min, amount_max — диапазон суммы
- sort_by: submitted_at, amount, score (по умолчанию submitted_at)
- sort_dir: asc, desc

Ответ (200):
```json
{
  "content": [
    {
      "id": "uuid",
      "application_number": "01300100258072",
      "submitted_at": "2025-01-21T11:15:40",
      "region": "область Абай",
      "district": "Жарминский район",
      "direction": "Субсидирование в скотоводстве",
      "subsidy_name": "Ведение селекционной работы с племенным маточным поголовьем КРС",
      "animal_type": "КРС",
      "subsidy_purpose": "селекция",
      "origin": "не_применимо",
      "status": "Получена",
      "normative": 15000,
      "amount": 4635000,
      "assigned_to": null,
      "latest_score": null
    }
  ],
  "total_elements": 58000,
  "total_pages": 2900,
  "page": 0,
  "size": 20
}
```

#### POST /api/applications

Создание новой заявки. Статус автоматически ставится "Получена".

Запрос:
```json
{
  "application_number": "01300100258072",
  "submitted_at": "2025-01-21T11:15:40",
  "region": "область Абай",
  "district": "Жарминский район",
  "direction": "Субсидирование в скотоводстве",
  "subsidy_name": "Ведение селекционной работы с племенным маточным поголовьем КРС",
  "animal_type": "КРС",
  "subsidy_purpose": "селекция",
  "origin": "не_применимо",
  "normative": 15000,
  "amount": 4635000
}
```

#### POST /api/applications/batch

Массовое создание заявок (для первоначальной загрузки).

Запрос:
```json
{
  "applications": [
    { "application_number": "...", "region": "...", ... },
    { "application_number": "...", "region": "...", ... }
  ]
}
```

Ответ (200):
```json
{
  "created": 1500,
  "errors": 3,
  "error_details": [
    {"row": 42, "error": "Дублирующий номер заявки"}
  ]
}
```

#### GET /api/applications/{id}

Детали заявки + последний скор + история статусов.

Ответ (200):
```json
{
  "id": "uuid",
  "application_number": "01300100258072",
  "submitted_at": "2025-01-21T11:15:40",
  "region": "область Абай",
  "district": "Жарминский район",
  "direction": "Субсидирование в скотоводстве",
  "subsidy_name": "...",
  "animal_type": "КРС",
  "subsidy_purpose": "селекция",
  "origin": "не_применимо",
  "status": "Сформировано_поручение",
  "normative": 15000,
  "amount": 4635000,
  "assigned_to": {
    "id": "uuid",
    "full_name": "Иванов Пётр"
  },
  "latest_score": {
    "score": 82,
    "rank_global": 3,
    "rank_in_context": 1,
    "context_type": "district",
    "scored_at": "2025-03-29T14:00:00",
    "factors": [
      {"factor_name": "Район с высоким % исполнения (87%)", "impact": 18, "factor_type": "POSITIVE"},
      {"factor_name": "Селекционная работа — стабильное направление", "impact": 15, "factor_type": "POSITIVE"},
      {"factor_name": "Первая заявка от данного хозяйства", "impact": -5, "factor_type": "RISK"}
    ]
  },
  "status_history": [
    {"old_status": "Получена", "new_status": "Сформировано_поручение", "changed_by": "Иванов Пётр", "comment": null, "changed_at": "2025-02-01T09:00:00"}
  ]
}
```

#### PATCH /api/applications/{id}/status

Смена статуса заявки.

Запрос:
```json
{
  "new_status": "Одобрена",
  "comment": "Соответствует критериям, поголовье подтверждено"
}
```

Ответ (200):
```json
{
  "id": "uuid",
  "old_status": "Сформировано_поручение",
  "new_status": "Одобрена",
  "changed_by": "Сергеева Анна",
  "changed_at": "2025-03-29T15:00:00"
}
```

Ответ (403):
```json
{
  "error": "Роль ANALYST не может переводить заявку из Сформировано_поручение в Одобрена"
}
```

Ответ (422):
```json
{
  "error": "Невозможно перевести из Исполнена в Получена"
}
```

#### PATCH /api/applications/{id}/assign

Назначить ответственного (при переходе в "Сформировано поручение").

Запрос:
```json
{
  "assigned_to": "uuid пользователя"
}
```

#### PATCH /api/applications/batch-status

Массовая смена статуса (для шортлиста).

Запрос:
```json
{
  "application_ids": ["uuid1", "uuid2", "uuid3"],
  "new_status": "Одобрена",
  "comment": "Одобрено по результатам скоринга, сессия от 29.03.2025"
}
```

---

### Скоринг

#### POST /api/scoring/run

Запуск скоринга. Отправляет заявки в МЛ-сервис, сохраняет результаты.

Запрос:
```json
{
  "context_type": "region",
  "budget_limit": 50000000,
  "weight_preset_id": "uuid (опционально)",
  "filters": {
    "region": "область Абай",
    "status": "Получена",
    "animal_type": "КРС"
  }
}
```

Ответ (200):
```json
{
  "total_scored": 1250,
  "ranked_list": [
    {
      "application_id": "uuid",
      "application_number": "01300100258072",
      "region": "область Абай",
      "district": "Жарминский район",
      "subsidy_name": "...",
      "amount": 4635000,
      "score": 82,
      "rank_global": 1,
      "rank_in_context": 1,
      "top_factors": [
        {"factor_name": "Район с высоким % исполнения", "impact": 18}
      ],
      "risk_factors": [
        {"factor_name": "Первая заявка", "impact": -5}
      ]
    }
  ],
  "shortlist": {
    "budget_limit": 50000000,
    "allocated": 4635000,
    "remaining": 45365000,
    "recommended_count": 1
  }
}
```

#### GET /api/scoring/results?application_id={id}

Все результаты скоринга конкретной заявки (история оценок).

#### GET /api/scoring/shortlist

Формирование шортлиста из последних результатов скоринга.

Параметры:
- budget — лимит бюджета (обязательный)
- context_type — группировка (region, district, subsidy_type, global)
- region — фильтр по области
- animal_type — фильтр по виду

Ответ (200):
```json
{
  "budget_limit": 50000000,
  "candidates": [
    {
      "application_id": "uuid",
      "application_number": "01300100258072",
      "score": 82,
      "rank": 1,
      "amount": 4635000,
      "cumulative_amount": 4635000,
      "status": "Получена"
    }
  ],
  "total_allocated": 48500000,
  "remaining": 1500000,
  "total_candidates": 12
}
```

---

### Объяснение

#### GET /api/explain/{application_id}

Детальное объяснение скора.

Ответ (200):
```json
{
  "application_id": "uuid",
  "score": 82,
  "ranks": {
    "global": 3,
    "region": 1,
    "district": 1,
    "subsidy_type": 5
  },
  "factors": [
    {"factor_name": "Район с высоким % исполнения (87%)", "impact": 18, "factor_type": "POSITIVE"},
    {"factor_name": "Селекционная работа — стабильное направление", "impact": 15, "factor_type": "POSITIVE"},
    {"factor_name": "Сумма в пределах нормы для района", "impact": 12, "factor_type": "POSITIVE"},
    {"factor_name": "Поголовье КРС в районе растёт (+8%)", "impact": 10, "factor_type": "POSITIVE"},
    {"factor_name": "Первая заявка от данного хозяйства", "impact": -5, "factor_type": "RISK"}
  ],
  "weight_preset": "Баланс",
  "scored_at": "2025-03-29T14:00:00"
}
```

---

### Статистика

#### GET /api/stats

Агрегированная статистика по всем заявкам.

Ответ (200):
```json
{
  "total_applications": 58000,
  "by_status": {
    "Получена": 5000,
    "Сформировано_поручение": 200,
    "Одобрена": 2000,
    "Исполнена": 42000,
    "Отклонена": 8000,
    "Отозвано": 800
  },
  "by_region": {
    "область Абай": 3200,
    "Жамбылская область": 4100
  },
  "by_animal_type": {
    "КРС": 28000,
    "МРС": 15000,
    "лошади": 5000
  },
  "total_amount": 15000000000,
  "avg_amount": 258620
}
```

#### GET /api/stats/fairness

Отчёт о справедливости по последнему скорингу.

Ответ (200):
```json
{
  "region_distribution": {
    "область Абай": {"count": 150, "avg_score": 62, "budget_share_pct": 12},
    "Жамбылская область": {"count": 200, "avg_score": 58, "budget_share_pct": 18}
  },
  "type_distribution": {
    "КРС": {"count": 800, "avg_score": 65},
    "МРС": {"count": 300, "avg_score": 60}
  },
  "alerts": [
    {
      "type": "REGIONAL_BIAS",
      "message": "Жамбылская область получает 18% бюджета при 10% поголовья — возможный перекос",
      "severity": "WARNING"
    }
  ]
}
```

---

### Пресеты весов

#### GET /api/weight-presets

Список пресетов (системные + пользовательские).

#### POST /api/weight-presets

Запрос:
```json
{
  "name": "Приоритет удалённых регионов",
  "w_regional_context": 0.40,
  "w_historical_reliability": 0.25,
  "w_application_efficiency": 0.20,
  "w_strategic_priority": 0.15
}
```

#### PUT /api/weight-presets/{id}

Обновление.

#### DELETE /api/weight-presets/{id}

Удаление (системные нельзя).

---

### Справочники

#### GET /api/reference/regions

Уникальные области из заявок.

#### GET /api/reference/districts?region={область}

Районы внутри области.

#### GET /api/reference/animal-types

Уникальные виды животных.

#### GET /api/reference/subsidy-purposes

Уникальные цели субсидий.

---

## Взаимодействие с МЛ-сервисом

Spring Boot → Python-микросервис по HTTP. МЛ-сервис не имеет публичного адреса.

#### POST http://ml-service:8000/predict

Запрос:
```json
{
  "applications": [
    {
      "id": "uuid",
      "region": "область Абай",
      "district": "Жарминский район",
      "animal_type": "КРС",
      "subsidy_purpose": "селекция",
      "origin": "не_применимо",
      "normative": 15000,
      "amount": 4635000,
      "submitted_at": "2025-01-21",
      "district_success_rate": 0.87,
      "region_success_rate": 0.72,
      "subsidy_type_success_rate": 0.81,
      "applicant_history_count": 0,
      "amount_vs_district_avg": 0.95,
      "regional_livestock_trend": 0.08
    }
  ],
  "weights": {
    "regional_context": 0.25,
    "historical_reliability": 0.30,
    "application_efficiency": 0.25,
    "strategic_priority": 0.20
  }
}
```

Ответ:
```json
{
  "results": [
    {
      "application_id": "uuid",
      "score": 82.4,
      "factors": [
        {"name": "Район с высоким % исполнения (87%)", "impact": 18.2, "type": "POSITIVE"},
        {"name": "Селекционная работа — стабильное направление", "impact": 15.1, "type": "POSITIVE"},
        {"name": "Первая заявка от данного хозяйства", "impact": -5.3, "type": "RISK"}
      ]
    }
  ]
}
```

Spring Boot получает ответ → сохраняет SCORE_RESULT и SCORE_FACTOR → рассчитывает ранги (глобальный и контекстный) → возвращает фронту.

Фичи district_success_rate, region_success_rate и т.д. рассчитываются Spring Boot на лету из базы перед отправкой в МЛ-сервис. Региональная статистика (поголовье, тренды) хранится в МЛ-сервисе как внутренний справочник.

---

## Безопасность

- Access-токен: 15–30 минут, передаётся в заголовке Authorization: Bearer
- Refresh-токен: 24 часа, используется только для обновления access
- При логауте оба токена отзываются
- Пароли хешируются bcrypt
- Управление пользователями: только ADMIN
- Смена статусов: согласно матрице ролей (см. workflow)
- МЛ-сервис: только внутренняя сеть
- Все смены статусов логируются в STATUS_HISTORY с привязкой к пользователю
