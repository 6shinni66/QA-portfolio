# API Testing: Чек-лист создания текстовой страницы (черновика)

**Тип документа:** Чек-лист  
**Объект тестирования:** POST `/api/admin/pages`  
**Инструмент:** Postman, DBeaver (PostgreSQL)  
**Раздел документации:** Swagger UI → «Страницы»

> Проверка создания текстовой страницы в статусе `draft`, валидации полей `title`, `slug` и `body`, структуры JSON-тела запроса, разграничения прав доступа по ролям, CSRF-защиты и обработки неподдерживаемых HTTP-методов. Для всех авторизованных запросов под ролью `ADMIN` передавался актуальный заголовок `X-CSRF-TOKEN`, полученный из GET `/api/auth/csrf` после входа.

---

<br>

## 1. Валидация поля `title` (1-120 символов после обрезки пробелов)

| ID | Проверка | Ответ API | Статус |
|---|---|---|---|
| CL-API-001 | Позитивная проверка: валидное название (`"О нас"`) сохраняется корректно. | `201 Created`, `title: "О нас"`, `status: "draft"` | Passed |
| CL-API-002 | Ведущий и завершающий пробелы в `title` (`" О нас "`) обрезаются сервером. | `201 Created`, `title: "О нас"` | Passed |
| CL-API-003 | Граничное значение: минимальная длина `title` 1 символ (`"ы"`). | `201 Created`, `title: "ы"` | Passed |
| CL-API-004 | Граничное значение: длина `title` 2 символа (`"ы2"`). | `201 Created`, `title: "ы2"` | Passed |
| CL-API-005 | Граничное значение: длина `title` 119 символов. | `201 Created`, сохранён `title` длиной 119 символов | Passed |
| CL-API-006 | Граничное значение: максимальная длина `title` 120 символов. | `201 Created`, сохранён `title` длиной 120 символов | Passed |
| CL-API-007 | Превышение лимита: длина `title` 121 символ отклоняется. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "title"}` | Passed |
| CL-API-008 | Пустая строка в `title` (`""`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "title"}` | Passed |
| CL-API-009 | Строка только из пробелов в `title` (`"   "`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "title"}` | Passed |
| CL-API-010 | Значение `null` в поле `title` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "title"}` | Passed |
| CL-API-011 | Числовое значение в поле `title` (`123`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "title"}` | Passed |
| CL-API-012 | Булево значение (`true`) в поле `title` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "title"}` | Passed |
| CL-API-013 | Массив в поле `title` (`["О нас"]`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "title"}` | Passed |

## Результат

Выполнено: 13 из 13 проверок.

Статус: ✅ `Passed`

---

<br>

## 2. Валидация поля `slug` (1-80 символов, `^[a-z0-9]+(?:-[a-z0-9]+)*$`, уникальность)

| ID | Проверка | Ответ API | Статус |
|---|---|---|---|
| CL-API-014 | Допустимое значение: только строчные латинские буквы (`"test"`). | `201 Created`, `slug: "test"` | Passed |
| CL-API-015 | Допустимое значение: строчные латинские буквы и цифры (`"test123"`). | `201 Created`, `slug: "test123"` | Passed |
| CL-API-016 | Допустимое значение: начало с цифр (`"123test"`). | `201 Created`, `slug: "123test"` | Passed |
| CL-API-017 | Допустимое значение: буквы, цифры и один дефис (`"test-123"`). | `201 Created`, `slug: "test-123"` | Passed |
| CL-API-018 | Допустимое значение: несколько одиночных дефисов между символами (`"123-test-page"`). | `201 Created`, `slug: "123-test-page"` | Passed |
| CL-API-019 | Граничное значение: минимальная длина `slug` 1 символ (`"1"`). | `201 Created`, `slug: "1"` | Passed |
| CL-API-020 | Граничное значение: максимальная длина `slug` 80 символов. | `201 Created`, сохранён `slug` длиной 80 символов | Passed |
| CL-API-021 | Превышение лимита: длина `slug` 81 символ отклоняется. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-022 | Пустая строка в `slug` (`""`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-023 | Заглавные латинские буквы в `slug` (`"TEST"`) отклоняются. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-024 | Кириллица в `slug` (`"тест"`) отклоняется. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-025 | Спецсимволы в `slug` (`"@"`, `".!№%;"`) отклоняются. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-026 | Дефис в начале `slug` (`"-test"`, `"--test"`) отклоняется. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-027 | Дефис в конце `slug` (`"test-"`) отклоняется. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-028 | Два дефиса подряд в середине `slug` (`"test--pages"`) отклоняются. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-029 | Значение `null` в поле `slug` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-030 | Числовое значение в поле `slug` (`3424`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-031 | Булево значение (`false`) в поле `slug` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-032 | Массив (`["test"]`) в поле `slug` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "slug"}` | Passed |
| CL-API-033 | Попытка создать страницу с уже занятым `slug` (`"about-us"`) возвращает конфликт. | `409 Conflict`, `{"code": "slug_in_use", "field": "slug"}` | Passed |

## Результат

Выполнено: 20 из 20 проверок.

Статус: ✅ `Passed`

---

<br>

## 3. Валидация поля `body` (0-20 000 символов, сохранение переносов строк)

| ID | Проверка | Ответ API | Статус |
|---|---|---|---|
| CL-API-034 | Пустая строка в `body` (`""`) допустима для черновика. | `201 Created`, `body: ""`, `status: "draft"` | Passed |
| CL-API-035 | Переносы строк (`\n`, `\n\n`) в `body` сохраняются в ответе API и в БД. | `201 Created`, переносы строк сохранены | Passed |
| CL-API-036 | Граничное значение: максимальная длина `body` 20 000 символов. | `201 Created`, сохранён `body` длиной 20 000 символов | Passed |
| CL-API-037 | Превышение лимита: длина `body` 20 001 символ отклоняется. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "body"}` | Passed |
| CL-API-038 | Значение `null` в поле `body` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "body"}` | Passed |
| CL-API-039 | Числовое значение в поле `body` (`123`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "body"}` | Passed |
| CL-API-040 | Булево значение (`false`) в поле `body` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "body"}` | Passed |
| CL-API-041 | Массив в поле `body` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input", "field": "body"}` | Passed |

## Результат

Выполнено: 8 из 8 проверок.

Статус: ✅ `Passed`

---

<br>

## 4. Структура тела запроса

| ID | Проверка | Ответ API | Статус |
|---|---|---|---|
| CL-API-042 | Запрос без тела (пустой body) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input"}` | Passed |
| CL-API-043 | Запрос с пустым JSON-объектом (`{}`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input"}` | Passed |
| CL-API-044 | Запрос без обязательного поля `title` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input"}` | Passed |
| CL-API-045 | Запрос без обязательного поля `slug` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input"}` | Passed |
| CL-API-046 | Запрос без обязательного поля `body` (валидный JSON) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_page_input"}` | Passed |
| CL-API-047 | Попытка передать поле `status: "draft"` при создании отклоняется. | `400 Bad Request`, `{"code": "invalid_page_input"}` | Passed |
| CL-API-048 | Попытка передать поле `status: "published"` при создании отклоняется. | `400 Bad Request`, `{"code": "invalid_page_input"}` | Passed |
| CL-API-049 | Запрос с произвольным лишним полем (`"extra": "test"`) отклоняется. | `400 Bad Request`, `{"code": "invalid_page_input"}` | Passed |

## Результат

Выполнено: 8 из 8 проверок.

Статус: ✅ `Passed`

---

<br>

## 5. Разграничение доступа по ролям, CSRF и неподдерживаемые методы

| ID | Роль / состояние | Проверка | Ответ API | Статус |
|---|---|---|---|---|
| CL-API-050 | Гость (без авторизации, актуальный гостевой CSRF) | Неавторизованный пользователь не может создать страницу через POST `/api/admin/pages`, записи в БД не появляются. | `401 Unauthorized`, `{"code": "authentication_required"}` | Passed |
| CL-API-051 | `USER` (`user@example.test`) | Авторизованный пользователь с ролью `USER` не может создать страницу через POST `/api/admin/pages`, записи в БД не появляются. | `403 Forbidden`, `{"code": "forbidden"}` | Passed |
| CL-API-052 | `DEV` (`dev@example.test`) | Авторизованный пользователь с ролью `DEV` без роли `ADMIN` не может создать страницу через POST `/api/admin/pages`, записи в БД не появляются. | `403 Forbidden`, `{"code": "forbidden"}` | Passed |
| CL-API-053 | `ADMIN` без CSRF / с неверным CSRF | Запрос POST `/api/admin/pages` от `ADMIN` без заголовка `X-CSRF-TOKEN` или с невалидным токеном отклоняется. | `403 Forbidden`, `{"code": "forbidden"}` | Passed |
| CL-API-054 | `ADMIN`, метод `PUT` | Неподдерживаемый метод `PUT /api/admin/pages` не создаёт и не изменяет данные в БД. | `404 Not Found`, `{"status": "not_found"}` *(см. примечание)* | Passed |
| CL-API-055 | `ADMIN`, метод `PATCH` | Неподдерживаемый метод `PATCH /api/admin/pages` не создаёт и не изменяет данные в БД. | `404 Not Found`, `{"status": "not_found"}` *(см. примечание)* | Passed |
| CL-API-056 | `ADMIN`, метод `DELETE` | Неподдерживаемый метод `DELETE /api/admin/pages` не удаляет и не изменяет данные в БД. | `404 Not Found`, `{"status": "not_found"}` *(см. примечание)* | Passed |

## Результат

Выполнено: 7 из 7 проверок.

Статус: ✅ `Passed`

---

<br>

## 6. Итог тестирования

| Раздел | Выполнено | Результат |
|---|---:|---|
| Валидация поля `title` | 13/13 | Passed |
| Валидация поля `slug` | 20/20 | Passed |
| Валидация поля `body` | 8/8 | Passed |
| Структура тела запроса | 8/8 | Passed |
| Разграничение доступа, CSRF и неподдерживаемые методы | 7/7 | Passed |
| **Всего** | **56/56** | **Passed** |

---

> **Примечание:** При проверке доступа без авторизации предварительно запрашивался гостевой CSRF-токен через GET `/api/auth/csrf`, чтобы проверить именно `401 authentication_required`, а не отказ CSRF-защиты (`403 forbidden`).
