---
title: Selenide MCP
header: MCP-сервер Selenide
description: "MCP-сервер, который позволяет AI-агентам управлять настоящим браузером через Selenide: с умными ожиданиями, скриншотами, сетевыми логами и генерацией кода на Selenide."
url: documentation/mcp.html
group: ai
weight: 60
---

Selenide MCP — это сервер [Model Context Protocol](https://modelcontextprotocol.io), который позволяет AI-ассистентам управлять настоящим браузером через Selenide.
Ваш агент получает инструменты, чтобы открывать страницы, кликать, вводить текст, ждать, изучать DOM и делать скриншоты, и каждое действие использует умные ожидания Selenide.

* npm-пакет: [@selenide/mcp](https://www.npmjs.com/package/@selenide/mcp)
* Официальный реестр MCP: [org.selenide/mcp](https://registry.modelcontextprotocol.io/?q=selenide)
* Исходники: [modules/mcp](https://github.com/selenide/selenide/tree/main/modules/mcp)

Предпочитаете терминал? [Selenide CLI]({{< ref "cli" >}}) даёт агентам те же возможности в виде shell-команд.

## Требования

* Java 17+
* Браузер: Chrome, Firefox, Edge или Safari
* Node.js (для `npx`)

## Установка

### Claude Code

```bash
claude mcp add selenide-mcp -- npx @selenide/mcp
```

С параметрами:

```bash
claude mcp add selenide-mcp -- npx @selenide/mcp \
  --browser=chrome --base-url=https://app.example.com --remote=http://selenium-hub:4444/wd/hub
```

### Любой другой MCP-клиент

Большинство клиентов (Cursor, Claude Desktop, Gemini CLI, Windsurf…) используют один и тот же формат JSON:

```json
{
  "mcpServers": {
    "selenide-mcp": {
      "command": "npx",
      "args": ["@selenide/mcp", "--browser=chrome"]
    }
  }
}
```

Пошаговые инструкции для Cursor, VS Code / GitHub Copilot, Codex и Gemini CLI — на странице [AI и агенты]({{< ref "ai" >}}#setup).

<div class="setup-tip">
Раньше пакет публиковался в npm под именем <code>selenide-mcp</code>. Это имя по-прежнему работает (как устаревшая обёртка), но в новых конфигах используйте <code>@selenide/mcp</code>.
</div>

## Инструменты

Selenide MCP даёт вашему агенту 35 инструментов для работы с браузером:

| Группа | Инструменты |
|---|---|
| Навигация | `browser_navigate`, `browser_back`, `browser_forward`, `browser_refresh`, `browser_get_url` |
| Изучение страницы | `browser_snapshot`, `browser_find`, `browser_find_all`, `browser_get_text`, `browser_screenshot` |
| Действия | `browser_click`, `browser_hover`, `browser_type`, `browser_set_value`, `browser_append`, `browser_clear`, `browser_press_key`, `browser_select_option`, `browser_fill_form`, `browser_drag_and_drop`, `browser_upload_file` |
| Ожидания | `browser_wait_for`: пока текст появится или исчезнет, или элемент станет видимым или скрытым |
| Вкладки, фреймы, диалоги | `browser_tab_new`, `browser_tab_list`, `browser_tab_select`, `browser_tab_close`, `browser_frame_select`, `browser_frame_reset`, `browser_handle_dialog`, `browser_resize` |
| Отладка | `browser_console_logs`, `browser_network_requests`, `browser_network_request`, `browser_execute_js` |
| Сессия | `browser_close` |

### Генерация кода

Добавьте `--caps=codegen`, чтобы включить ещё два инструмента, которые превращают то, что видит агент, в код на Selenide:

* `browser_generate_locator` предлагает надёжный локатор Selenide для элемента.
* `browser_generate_page_object` генерирует заготовку page object на Selenide для текущей страницы.

```bash
claude mcp add selenide-mcp -- npx @selenide/mcp --caps=codegen
```

## Настройки

Передавайте параметры аргументами после `@selenide/mcp`.

### Браузер

| Параметр | Описание | По умолчанию |
|---|---|---|
| `--browser=<name>` | Какой браузер использовать: `chrome`, `firefox`, `edge`, `safari` | `chrome` |
| `--browser-version=<ver>` | Версия браузера | последняя установленная |
| `--browser-size=<WxH>` | Размер окна, например `1920x1080` | `1366x768` |
| `--browser-binary=<path>` | Путь к исполняемому файлу браузера | из PATH |
| `--browser-position=<XxY>` | Положение окна, например `0x0` | нет |
| `--timezone=<zone>` | Часовой пояс для всех вкладок и окон, например `Europe/Tallinn` | системный |
| `--headless` | Запускать браузер в headless-режиме | `false` |

### Таймауты

| Параметр | Описание | По умолчанию |
|---|---|---|
| `--timeout=<ms>` | Таймаут ожидания элементов по умолчанию | `4000` |
| `--polling-interval=<ms>` | Интервал опроса условий | `200` |
| `--page-load-timeout=<ms>` | Таймаут загрузки страницы | `30000` |
| `--page-load-strategy=<s>` | `normal`, `eager` или `none` | `normal` |

### Навигация и удалённые браузеры

| Параметр | Описание | По умолчанию |
|---|---|---|
| `--base-url=<url>` | Базовый URL, который добавляется к относительным путям | `http://localhost:8080` |
| `--remote=<url>` | URL удалённого WebDriver, например `http://selenium-hub:4444/wd/hub` | нет |
| `--remote-read-timeout=<ms>` | Таймаут чтения для удалённых соединений | `90000` |
| `--remote-connection-timeout=<ms>` | Таймаут подключения для удалённых соединений | `10000` |

### Прокси и файлы

| Параметр | Описание | По умолчанию |
|---|---|---|
| `--proxy-enabled` | Включить встроенный прокси Selenide | `false` |
| `--proxy-host=<host>` | Хост прокси | нет |
| `--proxy-port=<port>` | Порт прокси | `0` |
| `--downloads-folder=<path>` | Папка для скачанных файлов | `build/downloads` |
| `--reports-folder=<path>` | Папка для скриншотов и отчётов | `build/reports/tests` |
| `--file-download=<mode>` | `HTTPGET`, `PROXY`, `FOLDER` или `CDP` | `HTTPGET` |
| `--no-screenshots` | Не делать скриншоты при падении | скриншоты включены |
| `--no-save-page-source` | Не сохранять исходный код страницы при падении | сохранение включено |

### Поведение

| Параметр | Описание | По умолчанию |
|---|---|---|
| `--fast-set-value` | Задавать значения полей напрямую через JS (быстрее) | `false` |
| `--click-via-js` | Кликать через JS | `false` |
| `--webdriver-logs` | Собирать логи WebDriver | `false` |
| `--no-reopen-browser-on-fail` | Не переоткрывать браузер после ошибки | переоткрывает |
| `--text-check=<mode>` | `PARTIAL_TEXT` или `FULL_TEXT` | `PARTIAL_TEXT` |
| `--selector-mode=<mode>` | `CSS` или `Sizzle` | `CSS` |
| `--assertion-mode=<mode>` | `STRICT` или `SOFT` | `STRICT` |
| `--caps=<list>` | Дополнительные группы инструментов, например `codegen` | нет |

### Browser capabilities

`--capability=<name>=<value>` добавляет capability для WebDriver. Параметр можно повторять.
Значение разбирается как JSON, если начинается с `{` или `[`; как boolean или целое число, если похоже на них; иначе — как обычная строка.
С помощью JSON можно задавать вложенные capabilities, например аргументы Chrome, которые добавляются к аргументам Selenide по умолчанию:

```json
{
  "mcpServers": {
    "selenide-mcp": {
      "command": "npx",
      "args": [
        "@selenide/mcp",
        "--capability=goog:chromeOptions={\"args\":[\"--no-sandbox\"]}",
        "--capability=selenoid:options={\"enableVNC\":true}"
      ]
    }
  }
}
```

Если одна и та же capability задана несколько раз, побеждает последнее значение.
