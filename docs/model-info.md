## МЛ-сервис: все эндпоинты

### POST /predict

Скоринг заявок. Один или несколько — один эндпоинт.

Запрос:
```json
{
  "applications": [
    {
      "id": "uuid",
      "application_number": "01300100258072",
      "submitted_at": "2025-01-21",
      "region": "область Абай",
      "district": "Жарминский район",
      "direction": "Субсидирование в скотоводстве",
      "subsidy_name": "Ведение селекционной работы с племенным маточным поголовьем КРС",
      "animal_type": "КРС",
      "subsidy_purpose": "селекция",
      "origin": "не_применимо",
      "status": "Получена",
      "normative": 15000,
      "amount": 4635000
    }
  ]
}
```

Ответ (200):
```json
{
  "results": [
    {
      "application_id": "uuid",
      "score": 82.4,
      "factors": [
        {"name": "Район с высоким % исполнения (87%)", "impact": 18.2, "type": "POSITIVE"},
        {"name": "Селекционная работа — стабильное направление", "impact": 15.1, "type": "POSITIVE"},
        {"name": "Сумма в пределах нормы для района", "impact": 12.0, "type": "POSITIVE"},
        {"name": "Поголовье КРС в районе растёт (+8%)", "impact": 10.3, "type": "POSITIVE"},
        {"name": "Первая заявка от данного хозяйства", "impact": -5.3, "type": "RISK"},
        {"name": "Январь — высокая конкуренция", "impact": -3.1, "type": "RISK"}
      ]
    }
  ],
  "model_version": "1.0.0",
  "scored_at": "2025-03-29T14:00:00"
}
```

Ответ (422):
```json
{
  "error": "Невалидные данные",
  "details": [
    {"application_id": "uuid", "field": "amount", "message": "Отрицательное значение"}
  ]
}
```

---

### GET /health

Статус сервиса. Spring Boot дёргает перед запросами.

Ответ (200):
```json
{
  "status": "ok",
  "model_version": "1.0.0",
  "uptime_seconds": 3600
}
```

Ответ (503):
```json
{
  "status": "error",
  "message": "Модель не загружена"
}
```

---

### GET /model/info

Информация о модели: какие фичи, какие веса, какие источники. Для документации и отладки.

Ответ (200):
```json
{
  "model_type": "LightGBM + SHAP",
  "version": "1.0.0",
  "score_range": {"min": 0, "max": 100},
  "features": {
    "from_application": [
      "region",
      "district",
      "animal_type",
      "subsidy_purpose",
      "origin",
      "normative",
      "amount",
      "submitted_at",
      "status"
    ],
    "calculated": [
      "district_success_rate",
      "region_success_rate",
      "subsidy_type_success_rate",
      "applicant_history_count",
      "applicant_history_success",
      "applicant_total_received",
      "amount_vs_district_avg",
      "amount_vs_type_avg",
      "submission_month",
      "district_concentration",
      "budget_pressure"
    ],
    "enrichment": [
      "regional_livestock_count",
      "regional_livestock_trend",
      "regional_production_volume"
    ]
  },
  "weight_groups": {
    "regional_context": {
      "weight": 0.25,
      "features": ["regional_livestock_trend", "regional_production_volume"]
    },
    "historical_reliability": {
      "weight": 0.30,
      "features": ["district_success_rate", "region_success_rate", "subsidy_type_success_rate", "applicant_history_success"]
    },
    "application_efficiency": {
      "weight": 0.25,
      "features": ["amount_vs_district_avg", "amount_vs_type_avg", "budget_pressure", "applicant_total_received"]
    },
    "strategic_priority": {
      "weight": 0.20,
      "features": ["animal_type", "origin", "submission_month"]
    }
  },
  "enrichment_sources": [
    {
      "source": "stat.gov.kz",
      "data": "Поголовье скота по областям и районам",
      "updated": "2025-03-01"
    }
  ]
}
```

---

### GET /model/metrics

Метрики качества модели. Для README и презентации.

Ответ (200):
```json
{
  "training_samples": 58000,
  "test_samples": 12000,
  "metrics": {
    "accuracy": 0.84,
    "f1_score": 0.81,
    "auc_roc": 0.89,
    "precision": 0.83,
    "recall": 0.79
  },
  "fairness_metrics": {
    "statistical_parity_by_region": 0.92,
    "equal_opportunity_by_region": 0.88,
    "disparate_impact_by_farm_size": 0.91
  },
  "feature_importance": [
    {"feature": "district_success_rate", "importance": 0.23},
    {"feature": "amount_vs_district_avg", "importance": 0.18},
    {"feature": "subsidy_type_success_rate", "importance": 0.15},
    {"feature": "regional_livestock_trend", "importance": 0.12},
    {"feature": "applicant_history_count", "importance": 0.10},
    {"feature": "animal_type", "importance": 0.08},
    {"feature": "origin", "importance": 0.06},
    {"feature": "submission_month", "importance": 0.05},
    {"feature": "budget_pressure", "importance": 0.03}
  ]
}
```

---

### GET /model/fairness

Проверка предвзятости модели. Распределение скоров по группам.

Ответ (200):
```json
{
  "by_region": {
    "область Абай": {"count": 3200, "avg_score": 62.1, "median_score": 60.5},
    "Жамбылская область": {"count": 4100, "avg_score": 58.3, "median_score": 57.0},
    "Алматинская область": {"count": 5200, "avg_score": 65.7, "median_score": 64.2}
  },
  "by_animal_type": {
    "КРС": {"count": 28000, "avg_score": 64.5},
    "МРС": {"count": 15000, "avg_score": 60.2},
    "лошади": {"count": 5000, "avg_score": 58.8},
    "птица": {"count": 4000, "avg_score": 67.1},
    "свиньи": {"count": 3000, "avg_score": 61.3}
  },
  "by_origin": {
    "отечественный": {"count": 35000, "avg_score": 63.2},
    "СНГ": {"count": 8000, "avg_score": 61.5},
    "импорт": {"count": 5000, "avg_score": 59.8},
    "не_применимо": {"count": 10000, "avg_score": 62.0}
  },
  "alerts": [
    {
      "type": "REGIONAL_BIAS",
      "message": "Алматинская область: средний скор на 5.4 выше среднего по стране",
      "severity": "INFO"
    }
  ]
}
```

---

Итого 5 эндпоинтов:

| Эндпоинт | Метод | Для чего |
|----------|-------|----------|
| /predict | POST | Скоринг заявок (единичный и массовый) |
| /health | GET | Статус сервиса |
| /model/info | GET | Описание модели, фичи, веса, источники |
| /model/metrics | GET | Метрики качества и fairness |
| /model/fairness | GET | Распределение скоров по группам, алерты о перекосах |