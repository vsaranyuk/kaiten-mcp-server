# Установка Kaiten MCP Server

Пошаговое руководство по установке и настройке MCP-сервера для интеграции с Kaiten API.

---

## Шаг 1 — Клонирование репозитория

```bash
git clone https://github.com/yourusername/mcp-kaiten.git
cd mcp-kaiten
```

---

## Шаг 2 — Установка зависимостей

```bash
npm install
```

Требуется **Node.js 20+**.

---

## Шаг 3 — Сборка проекта

```bash
npm run build
```

После сборки в директории `dist/` появится `dist/index.js` — это точка входа сервера.

---

## Шаг 4 — Получение API-токена Kaiten

1. Войдите в свой аккаунт Kaiten
2. Перейдите в **Настройки профиля**
3. Создайте новый API-токен
4. Скопируйте полученный токен

---

## Шаг 5 — Настройка переменных окружения

Скопируйте пример конфига:

```bash
cp .env.example .env
```

Откройте `.env` и заполните обязательные поля:

```env
# Обязательно
KAITEN_API_URL=https://ваш-домен.kaiten.ru/api/latest
KAITEN_API_TOKEN=ваш_токен_здесь

# Рекомендуется (упрощает команды)
KAITEN_DEFAULT_SPACE_ID=12345
```

### Проверка Connection String

Убедитесь, что `KAITEN_API_URL` **заканчивается на `/api/latest`** — без этого API не работает.

---

## Шаг 6 — Подключение к Claude Desktop

Откройте конфигурационный файл Claude Desktop:

| ОС | Путь |
|---|---|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

Добавьте секцию `mcpServers`:

```json
{
  "mcpServers": {
    "kaiten": {
      "command": "node",
      "args": ["/полный/путь/к/mcp-kaiten/dist/index.js"],
      "cwd": "/полный/путь/к/mcp-kaiten"
    }
  }
}
```

### Альтернатива — токен прямо в конфиге

Если не хотите использовать `.env`, токен можно передать через `env`:

```json
{
  "mcpServers": {
    "kaiten": {
      "command": "node",
      "args": ["/полный/путь/к/mcp-kaiten/dist/index.js"],
      "env": {
        "KAITEN_API_URL": "https://ваш-домен.kaiten.ru/api/latest",
        "KAITEN_API_TOKEN": "ваш_токен_здесь",
        "KAITEN_DEFAULT_SPACE_ID": "12345"
      }
    }
  }
}
```

---

## Шаг 7 — Перезапуск Claude Desktop

**Полностью закройте** приложение (⌘+Q на macOS / Alt+F4 на Windows) и откройте заново.

---

## Шаг 8 — Проверка работоспособности

Напишите Claude что-нибудь вроде:

```
Покажи список пространств Kaiten
```

или

```
Покажи статус сервера
```

Если ответ пришёл — всё работает. Если ошибка — см. раздел [Диагностика](#диагностика).

---

## Команды разработки

```bash
npm run build # Сборка (TypeScript → dist/)
npm run dev      # Запуск в режиме разработки (tsx)
npm run watch    # Пересборка при изменениях
npm run inspector # Тестирование через MCP Inspector
```

---

## Диагностика

### Сервер не подключается

1. Проверьте, что `npm run build` выполнен успешно
2. Убедитесь, что путь в `claude_desktop_config.json` указывает на правильный `dist/index.js`
3. Проверьте `.env` — токен и URL должны быть корректны
4. Перезапустите Claude Desktop полностью

### Ошибка "Tool result is too large"

Используйте фильтры при запросах:

```
# Вместо: показать все карточки пространства
# Напишите: показать карточки на доске X
```

Или используйте `verbosity: "minimal"` для компактного вывода.

### Ошибки API (401, 403)

- Токен истёк или невалиден — создайте новый в настройках Kaiten
- URL должен заканчиваться на `/api/latest`
- Проверьте права доступа токена

### Логирование для отладки

Добавьте в `.env`:

```env
KAITEN_LOG_LEVEL=debug
KAITEN_LOG_FILE_ENABLED=true
KAITEN_LOG_FILE_PATH=./logs/kaiten-mcp.log
```

Логи пишутся в `logs/kaiten-mcp.log`.

---

## Обновление

```bash
git pull
npm install
npm run build
```

Затем перезапустите Claude Desktop.
