# API Testing: Чек-лист валидации авторизации и разграничения доступа по ролям

**Тип документа:** Чек-лист  
**Объект тестирования:** POST `/api/auth/login`, GET `/api/admin/access`  
**Инструмент:** Postman  
**Раздел документации:** Swagger UI → «Доступ»

> Проверка валидации тела запроса и типов данных при авторизации, обработки пробелов, а также разграничения прав доступа по ролям через API. Для запросов к POST `/api/auth/login` передавался актуальный заголовок `X-CSRF-TOKEN`.

---

<br>

## 1. Некорректный формат и типы данных при авторизации (`400 Bad Request`)

| ID | Проверка | Ответ API | Статус |
|---|---|---|---|
| CL-API-001 | Запрос с невалидным форматом `email` (например, `user@example.test@test`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-002 | Запрос с пустым полем `email` (`""`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-003 | Запрос с пустым полем `password` (`""`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-004 | Запрос с обоими пустыми полями `email` и `password` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-005 | Запрос, где `email` состоит только из пробелов (`"   "`), отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-006 | Запрос, где `email` состоит только из цифр (`"123456"`), отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-007 | Запрос со значением `null` в поле `email` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-008 | Запрос со значением `null` в поле `password` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-009 | Запрос с булевым значением `true` в поле `email` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-010 | Запрос с булевым значением `false` в поле `password` отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-011 | Запрос с массивом в поле `email` (`["user@example.test"]`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-012 | Запрос с объектом в поле `password` (`{"value": "..."}`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-013 | Запрос без тела (пустой body) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |
| CL-API-014 | Запрос с лишним полем в JSON-теле (например, `"login": "USER"`) отклоняется при валидации. | `400 Bad Request`, `{"code": "invalid_login_input"}` | Passed |

## Результат

Выполнено: 14 из 14 проверок.

Статус: ✅ `Passed`

---

<br>

## 2. Обработка пробелов и строковых значений пароля при авторизации

| ID | Проверка | Ответ API | Статус |
|---|---|---|---|
| CL-API-015 | Запрос, где `password` состоит только из пробелов (`"   "`), отклоняется как неверные учётные данные. | `401 Unauthorized`, `{"code": "invalid_credentials"}` | Passed |
| CL-API-016 | Запрос, где `password` состоит из цифр в виде строки (`"356231241214"`), отклоняется как неверные учётные данные. | `401 Unauthorized`, `{"code": "invalid_credentials"}` | Passed |
| CL-API-017 | Пробелы в начале и в конце `password` не обрезаются, авторизация не выполняется. | `401 Unauthorized`, `{"code": "invalid_credentials"}` | Passed |
| CL-API-018 | Ведущий пробел в поле `email` обрезается, авторизация проходит успешно. | `200 OK`, `{"status": "ok"}` | Passed |
| CL-API-019 | Завершающий пробел в поле `email` обрезается, авторизация проходит успешно. | `200 OK`, `{"status": "ok"}` | Passed |
| CL-API-020 | Пробелы в начале и в конце `email` обрезаются, авторизация проходит успешно. | `200 OK`, `{"status": "ok"}` | Passed |

## Результат

Выполнено: 6 из 6 проверок.

Статус: ✅ `Passed`

---

<br>

## 3. Проверка разграничения доступа по ролям (GET `/api/admin/access`)

| ID | Роль / состояние | Проверка | Ответ API | Статус |
|---|---|---|---|---|
| CL-API-021 | Гость (без авторизации) | Неавторизованный пользователь без активной сессии не получает доступ к GET `/api/admin/access`. | `401 Unauthorized`, `{"code": "authentication_required"}` | Passed |
| CL-API-022 | `USER` (`user@example.test`) | Авторизованный пользователь с ролью `USER` не получает доступ к GET `/api/admin/access`. | `403 Forbidden`, `{"code": "forbidden"}` | Passed |
| CL-API-023 | `DEV` (`dev@example.test`) | Авторизованный пользователь с ролью `DEV` не получает доступ к GET `/api/admin/access`. | `403 Forbidden`, `{"code": "forbidden"}` | Passed |
| CL-API-024 | `ADMIN` (`admin@example.test`) | Авторизованный пользователь с ролью `ADMIN` получает доступ к GET `/api/admin/access`. | `204 No Content`, тело ответа отсутствует | Passed |

## Результат

Выполнено: 4 из 4 проверок.

Статус: ✅ `Passed`

---

<br>

## 4.
