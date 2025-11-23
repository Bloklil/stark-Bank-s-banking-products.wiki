Architecture.md
🧱 Архитектура

Сервис состоит из двух основных подсистем:

1. Источник данных о пользователях (H2, read-only)

Используется файловая база данных H2, предоставленная в задании.

Хранит:

таблицу USERS

таблицу PRODUCTS

таблицу TRANSACTIONS

Подключается в режиме read-only, чтобы гарантировать неизменность данных.

2. Хранилище бизнес-правил (PostgreSQL)

PostgreSQL содержит таблицу:

recommendation_rule(
    id UUID PRIMARY KEY,
    product_name TEXT,
    product_id UUID,
    product_text TEXT,
    rule_json TEXT
)


Здесь хранятся JSON-правила, описывающие условия рекомендаций.

3. Rule Engine

Rule Engine совмещает 2 механизма:

✔ Java-правила

Реализуются через интерфейс:

public interface RecommendationRuleSet {
    Optional<Recommendation> check(UUID userId);
}


Каждое правило — отдельный компонент.

✔ JSON-правила

Загружаются из PostgreSQL и исполняются на основе RuleCondition.

4. Services
RecommendationsRepository

Работает с H2 и позволяет выполнять запросы:

сумма депозитов

наличие продукта у пользователя

сумма снятий

случайная транзакция

и т.д.

RecommendationRuleRepository

Работает с PostgreSQL, считает и записывает бизнес-правила.

RecommendationService

Объединяет:

Java-правила

JSON-правила

фильтрацию

преобразование в общий формат Recommendation

5. REST API

Контроллер:

GET /recommendations/{userId}


Возвращает массив рекомендаций.

✔ Граф архитектуры
                           +----------------------+
                           |      REST API        |
                           +----------+-----------+
                                      |
                           +----------v-----------+
                           | RecommendationService |
                           +----------+-----------+
                                      |
       ------------------------------------------------------------
       |                                                          |
+------v------+                                        +----------v----------+
| Rule Engine |                                        | RecommendationRules |
|  (Java)     |                                        | (JSON in PostgreSQL)|
+-------------+                                        +---------------------+

       |
+------v------------------+
| RecommendationsRepository |
| (H2, user transactions)  |
+--------------------------+