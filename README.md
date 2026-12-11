# Лабораторная работа №7

SQLite и CRUD-операции. Вариант 13 — «Рецепты».

## Данные

- Группа: 932403
- Студент: Насрутдинов Руслан Фаилевич
- Вариант: 13

## Реализовано

- SQLite-таблица `recipes(id, name, difficulty, cooking_time_min)`.
- Полный CRUD через REST-подобный API.
- Фильтрация `GET /api/recipes?difficulty=hard`.
- Сортировка по времени приготовления по возрастанию.
- Проверка уровней `easy`, `medium`, `hard` и положительного целого времени.
- Ответы `400` для некорректных данных и `404` для отсутствующего рецепта.
- Адаптивный интерфейс с фильтром и модальным окном добавления/редактирования.
- Автоматические API-тесты.

## API

| Метод | Маршрут | Назначение |
| --- | --- | --- |
| `GET` | `/api/recipes` | Список рецептов |
| `GET` | `/api/recipes?difficulty=hard` | Фильтр по сложности |
| `GET` | `/api/recipes/:id` | Один рецепт |
| `POST` | `/api/recipes` | Создать рецепт |
| `PUT` | `/api/recipes/:id` | Обновить рецепт |
| `DELETE` | `/api/recipes/:id` | Удалить рецепт |

Тело для `POST`/`PUT`:

```json
{
  "name": "Паста с томатами",
  "difficulty": "easy",
  "cooking_time_min": 25
}
```

## Запуск

Требуется Node.js 22.5 или новее (используется встроенный модуль `node:sqlite`).

```bash
npm install
npm start
```

Откройте `http://localhost:3000`. База создаётся автоматически в `data/recipes.db`.

## Публичная ссылка

**Открыть сайт:** [https://universities-shop-solve-presenting.trycloudflare.com](https://universities-shop-solve-presenting.trycloudflare.com)

Ссылка обновлена 11 декабря 2026 года. Проверены загрузка страницы в браузере и ответы API. Используется [Cloudflare Quick Tunnel](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) с протоколом QUIC.

Для доступа должны работать компьютер, сервер приложения и процесс `cloudflared`. Это временный туннель: после его остановки ссылка перестанет работать, а при новом запуске будет выдан другой адрес. После перезапуска обновите ссылку в этом README.

## Запуск Cloudflare Tunnel

Требуются Node.js, npm и [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/). Установите зависимости в папке проекта:

```bash
npm install
```

В первом терминале запустите приложение на порту `3007`.

PowerShell:

```powershell
$env:PORT = "3007"
npm start
```

Bash (Linux, macOS или Git Bash):

```bash
PORT=3007 npm start
```

Во втором терминале откройте туннель (одинаковая команда для PowerShell и Bash):

```bash
cloudflared tunnel --url http://127.0.0.1:3007 --protocol quic --edge-ip-version 4 --no-autoupdate
```

Дождитесь сообщения `Registered tunnel connection` и откройте HTTPS-адрес из вывода `cloudflared`. Само появление адреса ещё не означает, что туннель подключился. Оставьте оба процесса запущенными; для остановки нажмите `Ctrl+C` в каждом терминале. Лабораторные №7 и №8 используют разные порты (`3007` и `3008`), поэтому их можно запускать одновременно.

## Тесты

```bash
npm test
```
