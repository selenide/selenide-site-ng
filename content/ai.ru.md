---
url: ai.html
title: AI и агенты
description: "Selenide MCP и Selenide CLI дают AI-агентам (Claude Code, GitHub Copilot, Cursor, OpenAI Codex, Gemini CLI) настоящий браузер с умными ожиданиями и превращают их действия в чистые тесты на Selenide."
menu:
  main:
    weight: 4
---

<div class="hero hero-page">
<div class="container">
<p class="eyebrow eyebrow-light">AI и агенты</p>
<h1 class="hero-header">Дайте AI-агенту настоящий браузер.<br><span class="hero-header-accent">Получите настоящие тесты на Selenide.</span></h1>
<p class="hero-lead">
<strong>Selenide MCP</strong> и <strong>Selenide CLI</strong> позволяют вашему агенту открывать страницы, кликать, вводить текст и проверять результат в настоящем браузере, с умными ожиданиями Selenide.
А в итоге вы получаете чистые Java-тесты, которые можно отревьюить и закоммитить.
</p>
<div class="hero-actions">
<a href="#setup" class="button button-mobile-wide">Настроить за минуту</a>
<a href="https://registry.modelcontextprotocol.io/?q=selenide" class="button button-ghost button-mobile-wide">Реестр MCP &rarr;</a>
</div>
<p class="agent-list">Работает с Claude Code &middot; GitHub Copilot &middot; Cursor &middot; OpenAI Codex &middot; Gemini CLI &middot; Claude Desktop &middot; любым агентом с поддержкой MCP</p>
</div>
</div>

<section class="section">
<p class="eyebrow">Почему Selenide для AI</p>
<h2 class="section-title">Лучший язык для UI-тестов, написанных AI, — тот, в котором меньше всего места для ошибок.</h2>
<div class="feature-grid">
<div class="feature-card">
<code class="feature-kicker">4 строки, а не 17</code>
<h3>Меньше токенов, меньше ошибок</h3>
<p>Тест на Selenide вчетверо короче, чем на чистом Selenium. Агент пишет меньше, вы меньше ревьюите, и в коде меньше мест, где что-то может пойти не так.</p>
</div>
<div class="feature-card">
<code class="feature-kicker">без Thread.sleep()</code>
<h3>Ожидания — не забота агента</h3>
<p>Пропущенные или жёстко заданные ожидания — самая частая ошибка в сгенерированных UI-тестах. Selenide сам ждёт в каждой проверке и каждом действии, и весь этот класс ошибок просто исчезает.</p>
</div>
<div class="feature-card">
<code class="feature-kicker">с 2011 года</code>
<h3>Модели его уже знают</h3>
<p>Пятнадцать лет стабильного API, открытый код, документация и посты в блоге: современные модели видели очень много Selenide. Они пишут на нём свободно с первого промпта.</p>
</div>
<div class="feature-card">
<code class="feature-kicker">expected &middot; actual &middot; screenshot</code>
<h3>Ошибки, которые агент может починить</h3>
<p>Сообщения об ошибках Selenide точно говорят, что ожидалось и что нашлось. Агент использует это, чтобы сам починить сломанный тест, не гадая.</p>
</div>
</div>
</section>

<section class="section section-alt full-width">
<div class="container">
<p class="eyebrow">Два способа подключить</p>
<h2 class="section-title">MCP для IDE. CLI для терминала. Внутри один и тот же Selenide.</h2>
<div class="tool-cards">
<div class="tool-card">
<p class="tool-badge">Selenide MCP</p>
<h3>Набор браузерных инструментов для любого MCP-клиента</h3>
<p class="tool-best">Лучше всего для Cursor, Copilot в VS Code, Claude Desktop и Claude Code.</p>
<ul class="check-list">
<li><strong>35 браузерных инструментов:</strong> навигация, клики, заполнение форм, ожидания, вкладки, фреймы, диалоги, загрузка файлов, скриншоты и снимки DOM.</li>
<li><strong>Сеть и консоль:</strong> просмотр запросов через прокси Selenide и чтение консоли браузера.</li>
<li><strong>Генерация кода:</strong> ранжированные локаторы и заготовки Page Object для текущей страницы (с <code>--caps=codegen</code>).</li>
<li>Есть в <a href="https://registry.modelcontextprotocol.io/?q=selenide">официальном реестре MCP</a> под именем <code>org.selenide/mcp</code>.</li>
</ul>

```bash
npx @selenide/mcp
```

<p><a class="link-arrow" href="{{< ref "mcp" >}}">Документация Selenide MCP &rarr;</a></p>
</div>
<div class="tool-card">
<p class="tool-badge">Selenide CLI</p>
<h3>Selenide в виде команд терминала</h3>
<p class="tool-best">Лучше всего для Claude Code, OpenAI Codex, Gemini CLI — и для вас.</p>
<ul class="check-list">
<li><strong>Экономно по токенам:</strong> один короткий вызов на шаг, никаких схем инструментов в контексте.</li>
<li><strong>Записывает по ходу дела:</strong> каждая команда превращается в строку кода на Selenide. <code>selenide code</code> выводит его, <code>selenide save</code> сохраняет тест в файл.</li>
<li><strong>Свой скилл для агента в комплекте:</strong> <code>selenide install --skills</code> обучает агента всему набору команд.</li>
<li><strong>Параллельные сессии:</strong> <code>-s &lt;name&gt;</code> запускает изолированные браузеры бок о бок.</li>
</ul>

```bash
npm install -g @selenide/cli
```

<p><a class="link-arrow" href="{{< ref "cli" >}}">Документация Selenide CLI &rarr;</a></p>
</div>
</div>
</div>
</section>

<section class="section">
<p class="eyebrow">Как это работает</p>
<h2 class="section-title">От одной фразы до теста в репозитории.</h2>
<div class="steps">
<div class="step"><span>1</span><h4>Вы просите</h4><p>«Напиши тест для страницы логина». Обычными словами, в чате или терминале агента.</p></div>
<div class="step"><span>2</span><h4>Агент действует</h4><p>Он открывает настоящий браузер через Selenide и шаг за шагом кликает, вводит текст и проверяет.</p></div>
<div class="step"><span>3</span><h4>Selenide проверяет</h4><p>Каждый шаг по-настоящему ждёт и проверяет. Ничего не принимается на веру, поэтому прошедшие шаги — это шаги, которые работают.</p></div>
<div class="step"><span>4</span><h4>Вы коммитите</h4><p>Шаги превращаются в читаемый Java-тест на Selenide, который запускается в вашей сборке, как любой другой.</p></div>
</div>

<div class="compare compare-even">
<div class="compare-col">
<p class="compare-label">Агент выполняет</p>
<div class="terminal">
<pre><span class="t-dim">$</span> selenide open https://the-internet.herokuapp.com/login
<span class="t-dim">$</span> selenide setValue "#username" tomsmith
<span class="t-dim">$</span> selenide setValue "#password" "SuperSecretPassword!"
<span class="t-dim">$</span> selenide click "button[type=submit]"
<span class="t-dim">$</span> selenide should "#flash" text "You logged into"
<span class="t-dim">$</span> selenide save src/test/java/LoginTest.java</pre>
</div>
</div>
<div class="compare-col">
<p class="compare-label">Вы получаете</p>

```java
open("https://the-internet.herokuapp.com/login");
$("#username").setValue("tomsmith");
$("#password").setValue("SuperSecretPassword!");
$("button[type=submit]").click();
$("#flash").shouldHave(text("You logged into"));
```

</div>
</div>
</section>

<section class="section section-alt full-width">
<div class="container">
<p class="eyebrow">Идеи для старта</p>
<h2 class="section-title">О чём люди просят своих агентов с Selenide.</h2>
<div class="prompt-grid">
<blockquote>Напиши тесты на Selenide для оформления заказа на staging.example.com, включая ошибочные сценарии.</blockquote>
<blockquote>Этот тест падает на CI. Открой страницу, выясни почему и почини локатор.</blockquote>
<blockquote>Сгенерируй Page Object для страницы настроек аккаунта.</blockquote>
<blockquote>Найди элементы без стабильных локаторов и предложи для них атрибуты data-test.</blockquote>
<blockquote>Проверь, что каждое поле формы регистрации показывает ошибку, если оставить его пустым.</blockquote>
<blockquote>Прокликай новый дизайн на localhost:3000 и скажи, что выглядит сломанным.</blockquote>
</div>
</div>
</section>

<section id="setup" class="section">
<p class="eyebrow">Настройка</p>
<h2 class="section-title">Одна минута, любой агент.</h2>
<p class="section-sub">Понадобятся <strong>Java 17+</strong>, <strong>Node.js</strong> (для <code>npx</code>/<code>npm</code>) и браузер. Selenium Manager сам скачает нужный драйвер.</p>

<div class="tabs setup-tabs">
<div class="tabs-header">
<a href="#tab-claude" class="js_tabs_link tabs-link is-active">Claude Code</a>
<a href="#tab-cursor" class="js_tabs_link tabs-link">Cursor</a>
<a href="#tab-copilot" class="js_tabs_link tabs-link">VS Code / Copilot</a>
<a href="#tab-codex" class="js_tabs_link tabs-link">OpenAI Codex</a>
<a href="#tab-gemini" class="js_tabs_link tabs-link">Gemini CLI</a>
</div>

<div id="tab-claude" class="js_tabs_content tabs-content is-active">
<p>Добавьте MCP-сервер:</p>

```bash
claude mcp add selenide -- npx @selenide/mcp
```

<p>Или используйте CLI со встроенным скиллом:</p>

```bash
npm install -g @selenide/cli
selenide install --skills        # -> .claude/skills/selenide-cli/
```

</div>

<div id="tab-cursor" class="js_tabs_content tabs-content">
<p>Добавьте в <code>.cursor/mcp.json</code> в проекте (или в <code>~/.cursor/mcp.json</code> глобально):</p>

```json
{
  "mcpServers": {
    "selenide": {
      "command": "npx",
      "args": ["@selenide/mcp"]
    }
  }
}
```

</div>

<div id="tab-copilot" class="js_tabs_content tabs-content">
<p>Добавьте в <code>.vscode/mcp.json</code> в проекте и выберите инструменты <em>selenide</em> в режиме агента Copilot:</p>

```json
{
  "servers": {
    "selenide": {
      "command": "npx",
      "args": ["@selenide/mcp"]
    }
  }
}
```

</div>

<div id="tab-codex" class="js_tabs_content tabs-content">
<p>Используйте CLI со скиллом для агентов, которые читают <code>.agents/skills/</code>:</p>

```bash
npm install -g @selenide/cli
selenide install --skills=agents   # -> .agents/skills/selenide-cli/
```

<p>Или добавьте MCP-сервер в <code>~/.codex/config.toml</code>:</p>

```toml
[mcp_servers.selenide]
command = "npx"
args = ["@selenide/mcp"]
```

</div>

<div id="tab-gemini" class="js_tabs_content tabs-content">
<p>Добавьте в <code>~/.gemini/settings.json</code> (или в <code>.gemini/settings.json</code> в проекте):</p>

```json
{
  "mcpServers": {
    "selenide": {
      "command": "npx",
      "args": ["@selenide/mcp"]
    }
  }
}
```

<p>Или используйте CLI: <code>npm install -g @selenide/cli</code>, затем <code>selenide install --skills=agents</code>.</p>
</div>
</div>

<div class="setup-tip">
<strong>Совет:</strong> оба инструмента понимают обычные настройки Selenide, например <code>--browser=firefox</code>, <code>--headless</code>, <code>--base-url=https://staging.example.com</code> или <code>--remote=http://grid:4444/wd/hub</code>. Направьте агента на стейджинг, Selenium Grid или облачный браузер.
</div>
</section>

<section class="section section-alt full-width">
<div class="container">
<p class="eyebrow">Честные вопросы</p>
<h2 class="section-title">Полезно знать.</h2>
<div class="faq">
<details open>
<summary>MCP или CLI: что выбрать?</summary>
<p>MCP — если ваш агент живёт в IDE или чат-приложении. CLI — если в терминале: он экономнее по токенам и пишет код теста по ходу дела. Внутри у обоих один и тот же Selenide, так что можно использовать и то и другое.</p>
</details>
<details>
<summary>Будет ли это работать с моим агентом?</summary>
<p>Selenide MCP работает с любым клиентом, который поддерживает Model Context Protocol. Selenide CLI — с любым агентом, который умеет запускать команды терминала. Мы не привязаны ни к какой модели или вендору.</p>
</details>
<details>
<summary>Где запускается браузер? Мои данные куда-то отправляются?</summary>
<p>Selenide MCP и Selenide CLI работают на вашей машине и запускают браузер локально или в вашем гриде, если указать <code>--remote</code>. Сам Selenide ничего никуда не отправляет. AI-провайдер вашего агента видит то, что читает агент, как и с любым другим инструментом.</p>
</details>
<details>
<summary>Можно запускать в headless-режиме или на CI?</summary>
<p>Да. Укажите <code>--headless</code> или <code>--remote=&lt;grid url&gt;</code>, чтобы использовать Selenium Grid, Selenoid или облачного провайдера.</p>
</details>
<details>
<summary>Сгенерированные тесты зависят от AI?</summary>
<p>Нет. На выходе обычный Java-код на Selenide. Он запускается с JUnit или TestNG в вашей обычной сборке, без агента, MCP-сервера и API-ключей.</p>
</details>
</div>
</div>
</section>

<div class="cta-band full-width">
<div class="container">
<div class="row middle-xs">
<div class="col-xs-12 col-md-7">
<h2 class="text-white mb-1">Пусть следующий тест напишет агент.</h2>
<p class="cta-sub">Одна команда для установки. Дальше просто попросите.</p>
</div>
<div class="col-xs-12 col-md-5 text-md-right">
<a href="#setup" class="button button-mobile-wide">Настроить</a>
<a href="https://github.com/selenide/selenide" class="button button-ghost button-mobile-wide">Звезда на GitHub</a>
</div>
</div>
</div>
</div>
