# 🔌 API Testing

![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![DBeaver](https://img.shields.io/badge/DBeaver-382923?style=flat-square&logo=dbeaver&logoColor=white)

> [!NOTE]
> Практические работы по тестированию REST API учебного веб-приложения.  
> Все запросы выполнялись вручную в Postman с проверкой контрактов в Swagger UI / ReDoc и сверкой данных в PostgreSQL через DBeaver.

---

## 📊 Краткая сводка

| Тест-кейсы | Проверки в чек-листах | Баг-репорты | Статус раздела |
|---:|---:|---:|---|
| **22** | **87** | **2** | ✅ Завершён |

---

## 📂 Содержание раздела

### 🔐 Авторизация, сессия и роли
- 📝 [Тест-кейсы: API-авторизация, сессия и CSRF-защита](./test-cases-api-authentication-and-session.md) *(8 кейсов)*
- ☑️ [Чек-лист: валидация авторизации и права доступа по ролям](./checklist-api-auth-and-access.md) *(24 проверки)*

### 📄 Черновики текстовых страниц
- 📝 [Тест-кейсы: создание черновика (`POST /api/admin/pages`) и проверка БД](./test-cases-api-admin-pages-create.md) *(7 кейсов)*
- ☑️ [Чек-лист: валидация полей и структуры тела (`POST /api/admin/pages`)](./checklist-api-admin-pages-create.md) *(49 проверок)*
- 📝 [Тест-кейсы: список (`GET /api/admin/pages`) и редактирование черновиков (`PATCH /api/admin/pages/{id}`)](./test-cases-api-admin-pages-list-and-edit.md) *(7 кейсов)*
- ☑️ [Чек-лист: валидация `id`, структуры тела, полей и неподдерживаемые методы (`PATCH /api/admin/pages/{id}`)](./checklist-api-admin-pages-list-and-edit.md) *(14 проверок)*

### 🐞 Найденные дефекты
- 🐞 [Баг-репорты по расхождениям со Swagger UI и статус-кодам](./bug-reports-api-admin-pages.md) *(2 бага)*

### 📮 Коллекция Postman
- 📦 [QA Portfolio.postman_collection.json](./QA%20Portfolio.postman_collection.json) *(3 папки, 16 запросов, 134 примера)*

---

## 🔍 Что проверялось

| Группа эндпоинтов | Основные проверки |
|---|---|
| `GET /api/auth/csrf`<br>`POST /api/auth/login`<br>`POST /api/auth/logout`<br>`GET /api/auth/me`<br>`GET /api/admin/access` | Вход и выход через API, сохранение сессионной cookie, CSRF-защита, валидация `email` и `password`, разграничение доступа по ролям (`USER`, `DEV`, `ADMIN`, гость). |
| `POST /api/admin/pages` | Создание черновика и сверка с таблицей `content_pages`, граничные значения и валидация `title`, `slug`, `body`, обрезка пробелов, переносы строк, уникальность `slug`, права доступа, CSRF и неподдерживаемые методы. |
| `GET /api/admin/pages`<br>`PATCH /api/admin/pages/{id}` | Сортировка списка по `id` и сверка с БД, частичное обновление одного и нескольких полей, отклонение частично невалидных запросов, валидация `id` и полей, конфликт занятого `slug`, права доступа, CSRF и неподдерживаемые методы. |

---

## ✅ Итог

- Проверены основные позитивные и негативные сценарии, валидация данных, авторизация, CSRF-защита и права доступа по ролям.
- После позитивных и негативных запросов проверялось состояние таблицы `content_pages` в PostgreSQL.
- Зафиксированы 2 баг-репорта по расхождениям между фактическими ответами API и документацией Swagger UI (`404` вместо `405` на неподдерживаемые методы и дополнительное поле `field` в ответах `400` / `409`).

---

[Вернуться на главную портфолио](../README.md)
