---
title: Selenide CLI
header: Selenide CLI
description: "Управляйте настоящим браузером из командной строки, по одной команде за раз, и получайте готовый к запуску код на Selenide. Сделано для AI-агентов, удобно и людям."
url: documentation/cli.html
group: ai
weight: 70
---

Selenide CLI управляет настоящим браузером с помощью простых shell-команд и записывает всё, что вы делаете, в виде **Java-кода на Selenide**.
Им может пользоваться любой AI-агент, который умеет запускать shell-команды, и токенов он тратит меньше, чем MCP-сервер.

`selenide open <url>` запускает (или переиспользует) фоновый демон с живым браузером.
Каждая следующая команда (`selenide click "#submit"`, `selenide setValue "#email" x`, `selenide code`) — это короткоживущий процесс, который обращается к демону, выполняет одну команду, печатает результат и завершается.
Каждая успешная команда записывается, так что `selenide code` в любой момент напечатает готовый к запуску тест на Selenide.

* npm-пакет: [@selenide/cli](https://www.npmjs.com/package/@selenide/cli)
* Исходники: [modules/cli](https://github.com/selenide/selenide/tree/main/modules/cli)

## Установка

```bash
npm install -g @selenide/cli
selenide --version
```

Требования: **JDK 17+** в `PATH` и браузер (Chrome, Firefox или Edge). Подходящий драйвер Selenium Manager скачает при первом запуске.

Если что-то не работает:
* `Java 17+ is required` / `ENOENT`: установите JDK 17+ или укажите путь к нему в `JAVA_HOME`.
* `command not found: selenide`: добавьте глобальную папку bin от npm в `PATH`: `export PATH="$(npm prefix -g)/bin:$PATH"`.

## Использование с AI-агентами

Агенты могут пользоваться CLI без всякой настройки: `selenide --help` описывает все команды.
Чтобы сразу дать агенту больше контекста, установите встроенный скилл (полная грамматика команд, селекторы и правила генерации кода):

```bash
selenide install --skills           # -> .claude/skills/selenide-cli/  (Claude Code)
selenide install --skills=agents    # -> .agents/skills/selenide-cli/  (Codex and other agents)
selenide install --skills --global  # into your home folder instead of the current project
```

Если после обновления CLI установленный скилл устареет, CLI выведет предупреждение и попросит заново запустить `install`.

Для агентов, которые читают `AGENTS.md`, добавьте примерно такой раздел:

```markdown
## Browser automation & Selenide codegen

Use `selenide-cli` (`npm install -g @selenide/cli`; requires JDK 17+ on PATH) to drive a real
browser and record a Selenide Java test as you go:

    selenide open <url>
    selenide click "<selector>"
    selenide setValue "<selector>" "<text>"
    selenide should "<selector>" visible
    selenide code      # print the generated Selenide Java
    selenide close

Selectors: CSS by default; `text=<text>` for byText; `xpath=<expr>` (or a leading `//`) for byXpath.
Run `selenide --help` or `selenide <command> --help` for the full reference.
```

А дальше просто попросите агента: _«Напиши тест на Selenide для страницы логина моего приложения»_.

## Быстрый старт

```bash
selenide open --headless https://the-internet.herokuapp.com/login
selenide setValue "#username" tomsmith
selenide setValue "#password" "SuperSecretPassword!"
selenide click "button[type=submit]"
selenide should "#flash" text "You logged into a secure area!"
selenide code                            # print the generated Selenide Java
selenide save src/test/java/LoginTest.java
selenide close                           # stop the browser and the daemon
```

`selenide code` напечатает:

```java
import static com.codeborne.selenide.Condition.text;
import static com.codeborne.selenide.Selenide.$;
import static com.codeborne.selenide.Selenide.open;

open("https://the-internet.herokuapp.com/login");
$("#username").setValue("tomsmith");
$("#password").setValue("SuperSecretPassword!");
$("button[type=submit]").click();
$("#flash").shouldHave(text("You logged into a secure area!"));
```

## Команды

### Жизненный цикл

| Команда | Что делает |
|---|---|
| `open [options] <url>` | Запускает или переиспользует демон и браузер сессии и открывает `<url>` |
| `close` | Закрывает браузер и останавливает демон |
| `list` | Показывает список сессий (`running` / `stale`) |
| `close-all` | Закрывает все сессии |
| `install --skills[=agents] [--global]` | Устанавливает встроенный скилл для агентов |

### Записываемые действия

Каждое из них попадает в сгенерированный код:

```
click <sel>                    setValue <sel> <text>   (alias: type)
append <sel> <text>            clear <sel>
selectOption <sel> <text>      selectRadio <sel> <value>
check <sel> | uncheck <sel>    setSelected <sel> <bool>
hover <sel>                    doubleClick <sel>        contextClick <sel>
scrollTo <sel>                 pressEnter|pressTab|pressEscape <sel>
should <sel> <cond> [value]    back | forward | refresh
frame <sel>                    defaultContent
screenshot [name]
```

### Генерация кода

Эти команды не записываются:

| Команда | Что делает |
|---|---|
| `code` | Печатает сгенерированный Java-код на Selenide |
| `save <file>` | Сохраняет его в файл |
| `undo` | Удаляет последний записанный шаг |
| `reset` | Начинает запись заново |

## Селекторы и условия

По умолчанию селекторы — CSS. Если в селекторе есть пробелы, возьмите его в кавычки, чтобы shell передал его одним аргументом.
`text=<text>` превращается в `byText`, а `xpath=<expr>` (или всё, что начинается с `//`) — в `byXpath`:

```bash
selenide click "#submit"
selenide click "button[type=submit]"
selenide click "text=Sign In"
selenide click "xpath=//button[@id='go']"
```

Условия для `should`: `visible`, `hidden`, `exist`, `disappear`, `enabled`, `disabled`, `selected`, `checked`, `editable`, `readonly`, `empty`, `focused`, `text`, `exactText`, `value`, `exactValue`, `cssClass`, `matchText`, `attribute <name> [value]`.

## Сессии

Можно запустить несколько изолированных браузеров одновременно с помощью `-s <name>` (сессия по умолчанию называется `default`):

```bash
selenide -s auth   open https://app.example.com/login
selenide -s public open https://example.com
selenide -s auth   click "#login"
selenide list
selenide close-all
```

Состояние демона хранится в `~/.selenide-cli/` (`<session>.port`, `<session>.log`).

## Параметры `open`

`--browser=<name>`, `--headless`, `--browser-size=<WxH>`, `--base-url=<url>`, `--timeout=<ms>`, `--remote=<url>`, `--reports-folder=<dir>`, `--capability=<name>=<value>` и другие. Они применяются при первом запуске демона.
А также `--version` / `-v` и `--help` / `-h`.

Подробнее — в [полном справочнике команд](https://github.com/selenide/selenide/blob/main/modules/cli/skills/selenide-cli/references/commands.md) и [справочнике по настройкам](https://github.com/selenide/selenide/blob/main/modules/cli/skills/selenide-cli/references/configuration.md).
