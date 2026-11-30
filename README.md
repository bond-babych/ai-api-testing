# ai-api-testing

Postman-колекція (формат v2.1) з CRUD-сценарієм для [Swagger Petstore](https://petstore3.swagger.io/).

HTML-звіт останнього прогону з `main`: https://bond-babych.github.io/ai-api-testing/

## Сценарій

| # | Запит | Метод і шлях | Очікуваний результат |
|---|-------|--------------|----------------------|
| 1 | Create pet | `POST /pet` | 200, статус `available` |
| 2 | Get pet | `GET /pet/{petId}` | 200, дані збігаються зі створеними |
| 3 | Update pet | `PUT /pet` | 200, нове ім'я, статус `sold` |
| 4 | Get updated pet | `GET /pet/{petId}` | 200, нове ім'я, статус `sold` |
| 5 | Delete pet | `DELETE /pet/{petId}` | 200, `Pet deleted` |
| 6 | Verify deletion | `GET /pet/{petId}` | 404, `Pet not found` |

Кожен запит перевіряє статус-код, час відповіді (< 3000 мс) і тіло відповіді.
Запити залежать один від одного, тому їх слід запускати по порядку.

## Автоматичний запуск

Workflow `API Regression (Newman)` запускається:

| Подія | Коли виконується регресія |
|-------|---------------------------|
| Розклад: щопонеділка о 05:00 UTC | Якщо в Jira є тікети |
| Ручний запуск (Run workflow) | Якщо в Jira є тікети або увімкнено `force_run` |
| Pull request у `main` | Завжди |

Job `check-jira` шукає тікети за JQL `labels = api-testing AND status = "Ready for QA"`.
Перед пошуком перевіряється вхід у Jira, а порожній результат підтверджується ще двома запитами.
Кількість і ключі тікетів записуються в job summary. Якщо тікетів немає, регресія
пропускається і опублікований HTML-звіт не змінюється. Якщо Jira недоступна або відхиляє
запит, `check-jira` падає, а регресія виконується лише для pull request і `force_run`.

Звіт публікується лише для запусків на `main`, крім pull request.

```bash
gh workflow run api-regression.yml --ref main -f force_run=true
```

GitHub може запускати розклад із затримкою, а в публічному репозиторії вимикає його
після 60 днів без активності.

Потрібні секрети репозиторію (Settings → Secrets and variables → Actions):

- `JIRA_BASE_URL`
- `JIRA_EMAIL`
- `JIRA_API_TOKEN`

## Змінні колекції

| Змінна | Призначення |
|--------|-------------|
| `baseUrl` | Адреса API, типово `https://petstore3.swagger.io/api/v3` |
| `petId` | Унікальний id, генерується в pre-request скрипті запиту 1 |
| `petName` | Початкове ім'я, генерується там само |
| `updatedPetName` | Нове ім'я для оновлення, генерується там само |

## Запуск

Потрібен Node.js (`brew install node`).

```bash
npx newman run collections/petstore-crud.postman_collection.json
```

З іншою адресою API:

```bash
npx newman run collections/petstore-crud.postman_collection.json \
  --env-var "baseUrl=https://example.com/api/v3"
```

Petstore — публічний демо-сервер, тому поодинокі падіння через його недоступність
або повільні відповіді можливі.
