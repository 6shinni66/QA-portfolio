
# API Testing: Чек-лист валидации и неподдерживаемых методов (`PATCH /api/admin/pages/{id}`)

**Тип документа:** Чек-лист  
**Объект тестирования:** PATCH `/api/admin/pages/{id}`  
**Инструмент:** Postman, DBeaver (PostgreSQL)  
**Раздел документации:** Swagger UI (раздел "Страницы")

> Проверка валидации `id`, структуры тела и значений полей (`title`, `slug`, `body`), а также обработки неподдерживаемых HTTP-методов для `/api/admin/pages/{id}`. Для всех запросов под ролью `ADMIN` передавался актуальный заголовок `X-CSRF-TOKEN`, полученный из GET `/api/auth/csrf`.

---

<br>

## 1. Валидация `id` и структуры тела запроса

| ID | Проверка | Ответ API | Статус |
|---|---|---|---|
| CL-API-001 | Пустой JSON-объект (`{}`) без полей отклоняется, запись в БД не меняется. | `400 Bad Request`, `{"code": "invalid_page_input"}` | Passed |
| CL-API-002 | Запрос с лишним полем (`{"title": "О компании", "extra": "test"}`) отклоняется, запись в БД не меняется. | `400 Bad Request`, `{"code": "invalid_page_input"}` | Passed |
| CL-API-003 | Отрицательный `id` в адресе (`PATCH /api/admin/pages/-1`) отклоняется. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "id"}` | Passed |
| CL-API-004 | Буквы вместо `id` в адресе (`PATCH /api/admin/pages/abc`) отклоняются. | `400 Bad Request`, `{"code": "invalid_page_input"}` | Passed |
| CL-API-005 | Несуществующий `id` (`PATCH /api/admin/pages/99999`) возвращает `404`. | `404 Not Found`, `{"code": "page_not_found"}` | Passed |

## Результат

Выполнено: 5 из 5 проверок.

Статус: ✅ `Passed`

---

<br>

## 2. Валидация полей `title`, `slug` и `body`

| ID | Проверка | Ответ API | Статус |
|---|---|---|---|
| CL-API-006 | Строка только из пробелов в `title` (`{"title": "   "}`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "title"}` | Passed |
| CL-API-007 | Кириллица в `slug` (`{"slug": "тестирование"}`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-008 | Заглавные буквы и спецсимволы в `slug` (`{"slug": "Bad_slug!"}`) отклоняются при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-009 | Числовое значение в поле `body` (`{"body": 123}`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "body"}` | Passed |
| CL-API-010 | Значение `null` в поле `body` (`{"body": null}`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "body"}` | Passed |

## Результат

Выполнено: 5 из 5 проверок.

Статус: ✅ `Passed`

---

<br>

## 3. Неподдерживаемые HTTP-методы на `/api/admin/pages/{id}`

| ID | Метод | Проверка | Ответ API | Статус |
|---|---|---|---|---|
| CL-API-011 | `GET` | Неподдерживаемый метод `GET /api/admin/pages/2` не выполняется, данные в БД не меняются. | `404 Not Found`, `{"status": "not_found"}` | Passed |
| CL-API-012 | `POST` | Неподдерживаемый метод `POST /api/admin/pages/2` не создает и не меняет данные в БД. | `404 Not Found`, `{"status": "not_found"}` | Passed |
| CL-API-013 | `PUT` | Неподдерживаемый метод `PUT /api/admin/pages/2` не меняет данные в БД. | `404 Not Found`, `{"status": "not_found"}` | Passed |
| CL-API-014 | `DELETE` | Неподдерживаемый метод `DELETE /api/admin/pages/2` не удаляет и не меняет данные в БД. | `404 Not Found`, `{"status": "not_found"}` | Passed |

## Результат

Выполнено: 4 из 4 проверок.

Статус: ✅ `Passed`

---

<br>

## 4. Итог тестирования

| Раздел | Выполнено | Результат |
|---|---:|---|
| Валидация `id` и структуры тела запроса | 5/5 | Passed |
| Валидация полей `title`, `slug` и `body` | 5/5 | Passed |
| Неподдерживаемые HTTP-методы на `/api/admin/pages/{id}` | 4/4 | Passed |
| **Всего** | **14/14** | **Passed** |

---
