---
title: Selenide
description: "Selenide — лаконичная Java-библиотека для стабильных UI-тестов поверх Selenium WebDriver. Умные ожидания, читаемые проверки, понятные ошибки и полноценная поддержка AI-агентов через Selenide MCP и Selenide CLI."
---

<div class="hero hero-home" id="js_hero_bg">
<div class="container">
<div class="row middle-xs">
<div class="hero-info col-xs-12 col-lg-6">
<a class="hero-version" href="{{< param "current_version_url" >}}">
<span class="yellow-mark">NEW</span>
Вышел Selenide {{< param "current_version" >}} &rarr;</a>
<h1 class="hero-header">
UI-тесты, которые просто&nbsp;работают.
<span class="hero-header-accent">Пишете вы &mdash; или ваш&nbsp;AI&#8209;агент.</span>
</h1>
<p class="hero-lead">
Selenide — лаконичная Java-библиотека поверх Selenium WebDriver.
Она сама ждёт, читается как обычный текст и объясняет каждую ошибку.
А с <strong>Selenide MCP</strong> и <strong>Selenide CLI</strong> ваш AI-агент пишет такие тесты не хуже вас.
</p>
<div class="hero-actions">
<a href="{{< ref "quick-start" >}}" class="button button-mobile-wide">Начать за 5 минут</a>
<a href="{{< ref "ai" >}}" class="button button-ghost button-mobile-wide">Selenide для AI-агентов &rarr;</a>
</div>
</div>
<div class="col-xs-12 col-lg-6">
<div class="code-card">
<div class="code-card-bar"><span></span><span></span><span></span><em>LoginTest.java</em></div>

```java
@Test
void userCanLogin() {
  open("/login");
  $("#username").setValue("johny");
  $("#password").setValue("secret").pressEnter();
  $(".welcome").shouldHave(text("Hello, Johny!"));
}
```

<p class="code-card-caption">Никаких ожиданий. Никакой настройки драйвера. Никаких&nbsp;<code>Thread.sleep()</code>. Только&nbsp;тест.</p>
</div>
</div>
</div>
</div>
</div>

<div class="stats bottom-reveal">
<div class="stat"><strong>8000+</strong><span>компаний скачали его за последние 3&nbsp;месяца</span></div>
<div class="stat"><strong>15</strong><span>лет в продакшене, с 2011 года</span></div>
<div class="stat"><strong>300+</strong><span>релизов, и новые выходят каждый месяц</span></div>
<div class="stat"><strong>MIT</strong><span>бесплатно и с открытым кодом, навсегда</span></div>
</div>

<section class="section text-center bottom-reveal">
<p class="eyebrow">Ему доверяют QA-команды</p>
<div class="logo-wall">
<img src="/img/users/amazon.svg" alt="Amazon">
<img src="/img/users/mastercard.svg" alt="Mastercard">
<img src="/img/users/ibm.jpeg" alt="IBM">
<img src="/img/users/dell.png" alt="Dell Technologies">
<img src="/img/users/ubs.svg" alt="UBS">
<img src="/img/users/cisco.svg" alt="Cisco">
<img src="/img/users/deutsche-post.svg" alt="Deutsche Post">
</div>
<a class="link-arrow" href="{{< ref "users" >}}">Кто использует Selenide &rarr;</a>
</section>

<section class="section bottom-reveal">
<p class="eyebrow">Почему Selenide</p>
<h2 class="section-title">Меньше кода. Меньше нестабильных тестов. Быстрее&nbsp;отладка.</h2>
<div class="feature-grid">
<div class="feature-card">
<code class="feature-kicker">$("#submit").click();</code>
<h3>Читается как user story</h3>
<p>Одна строка на одно действие пользователя. Без обвязки WebDriver, без PageFactory, без аннотаций. Тесты, которые может прочитать и отревьюить вся команда.</p>
</div>
<div class="feature-card">
<code class="feature-kicker">.shouldBe(visible)</code>
<h3>Ждёт вместо вас</h3>
<p>Каждая проверка повторяется, пока условие не выполнится или не истечёт таймаут. Забудьте про <code>Thread.sleep()</code> и явные ожидания, а вместе с ними и про большую часть нестабильных тестов.</p>
</div>
<div class="feature-card">
<code class="feature-kicker">screenshot &middot; page &middot; video</code>
<h3>Ошибки, которые объясняют сами себя</h3>
<p>К упавшему тесту прилагаются скриншот, полный код страницы, видео по желанию и сообщение, в котором точно сказано, что ожидалось и что нашлось.</p>
</div>
<div class="feature-card">
<code class="feature-kicker">open("https://...");</code>
<h3>Ноль настройки</h3>
<p>Selenide сам запускает браузер при первом обращении и закрывает его, когда вы закончили. Chrome, Firefox, Edge или Safari, локально, в Docker или в облаке.</p>
</div>
</div>
<p class="text-center"><a href="{{< ref "why-selenide" >}}" class="button button-secondary button-mobile-wide">Все возможности</a></p>
</section>

<section class="ai-band full-width bottom-reveal">
<div class="container">
<div class="row middle-xs">
<div class="col-xs-12 col-lg-6">
<p class="eyebrow eyebrow-light">AI и агенты</p>
<h2 class="section-title text-white">Ваш AI-агент уже говорит на&nbsp;Selenide.</h2>
<p class="ai-lead">
API Selenide короткий, предсказуемый и стабилен уже 15 лет. Именно такой код у LLM получается лучше всего.
Теперь мы даём вашему агенту настоящий браузер:
</p>
<ul class="ai-tools">
<li>
<strong>Selenide MCP</strong>
Агент открывает страницы, кликает, вводит текст и проверяет результат вживую, через Model Context Protocol. Есть в <a href="https://registry.modelcontextprotocol.io/?q=selenide">официальном реестре MCP</a>.
</li>
<li>
<strong>Selenide CLI</strong>
Те же возможности в виде обычных команд терминала. Экономнее по токенам, а на выходе — готовый к коммиту Java-код.
</li>
</ul>
<p class="agent-list">Работает с Claude Code, GitHub Copilot, Cursor, OpenAI Codex, Gemini CLI и любым другим агентом с поддержкой MCP.</p>
<a href="{{< ref "ai" >}}" class="button button-mobile-wide">Дать агенту браузер</a>
</div>
<div class="col-xs-12 col-lg-6">
<div class="terminal">
<div class="code-card-bar"><span></span><span></span><span></span><em>terminal</em></div>
<pre><span class="t-dim">$</span> npm install -g @selenide/cli
<span class="t-dim">$</span> selenide install --skills
<span class="t-dim">$</span> claude
<span class="t-prompt">&gt; Напиши тест логина для the-internet.herokuapp.com/login</span>
<span></span>
<span class="t-dim">&#9679;</span> selenide open https://the-internet.herokuapp.com/login
<span class="t-dim">&#9679;</span> selenide setValue "#username" tomsmith
<span class="t-dim">&#9679;</span> selenide setValue "#password" "SuperSecretPassword!"
<span class="t-dim">&#9679;</span> selenide click "button[type=submit]"
<span class="t-dim">&#9679;</span> selenide should "#flash" text "You logged into a secure area!"
<span class="t-dim">&#9679;</span> selenide save src/test/java/LoginTest.java
<span class="t-ok">&#10003; Тест написан и проверен в настоящем браузере.</span></pre>
</div>
</div>
</div>
</div>
</section>

<section class="section bottom-reveal">
<p class="eyebrow">Не только браузер</p>
<h2 class="section-title">Один API для всего, чего касается ваш&nbsp;UI.</h2>
<div class="mini-grid">
<div><h4>Мобильные приложения</h4><p>Тестируйте приложения для Android и iOS тем же <code>$</code> через <a href="https://github.com/selenide/selenide/tree/main/modules/appium">selenide-appium</a>.</p></div>
<div><h4>Сеть</h4><p>Встроенный прокси перехватывает запросы, подменяет ответы и даже слушает WebSocket.</p></div>
<div><h4>Файлы</h4><p>Надёжное скачивание и загрузка файлов, в том числе в headless- и удалённых браузерах.</p></div>
<div><h4>Облака и гриды</h4><p>Selenium Grid, Selenoid, BrowserStack, TestMu&nbsp;AI. Переключение — одна строка настроек.</p></div>
<div><h4>Улики</h4><p>Скриншоты, полные снимки страниц в MHTML и видео упавших тестов.</p></div>
<div><h4>Java и Kotlin</h4><p>JUnit, TestNG, Cucumber или любой другой ваш тест-раннер. В сборке ничего не меняется.</p></div>
</div>
</section>

<section class="full-width bg-alabaster py-7 bottom-reveal text-center">
<div class="container">
<p class="eyebrow">Что говорят люди</p>
<div class="row">
<div class="col-xs-12 col-md-10 col-md-offset-1">
<div class="testimonials">
<div class="js-slider testimonials-slider">
<div class="testimonials-item px-md-8">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
&laquo;Selenide похож на подарок от близкого чуткого друга: надёжный, полезный и удобный. У нас ОЧЕНЬ много автоматизации, и Selenide помогает держать скорость на каждом этапе — от проектирования до обслуживания.&raquo;
</blockquote>
<p class="testimonials-author text-right text-gray-chateau">Александр Седых<br>Отдел контроля качества, Infotech Group</p>
</div>
<div class="testimonials-item px-md-8">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
&laquo;Я пользуюсь Selenide уже 4 года и не перестаю его хвалить. Он гораздо проще и понятнее, добавляет синтаксический сахар, и мне не нужно изобретать велосипед.&raquo;
</blockquote>
<p class="testimonials-author text-right text-gray-chateau">Lana Petrenko<br>Senior Software Engineer in Test, Aledade</p>
</div>
<div class="testimonials-item px-md-8">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
&laquo;Selenide может серьёзно повлиять на поставку софта и ускорить её благодаря лаконичному API, коротким выражениям и множеству других возможностей.&raquo;
</blockquote>
<p class="testimonials-author text-right text-gray-chateau">Hima Bindu Peteti<br>Senior SDET, Fannie Mae</p>
</div>
</div>
</div>
<p class="mt-2"><a class="link-arrow" href="{{< ref "quotes" >}}">Больше отзывов &rarr;</a></p>
</div>
</div>
</div>
</section>

<section class="section text-center bottom-reveal">
<p class="eyebrow">При поддержке</p>
<div class="logo-wall logo-wall-sponsors">
<a href="https://jb.gg/OpenSource?from=selenide.org"><img src="/img/sponsors/jetbrains.svg" alt="JetBrains"></a>
<a href="https://www.browserstack.com/?utm_source=selenide&utm_medium=partnered"><img src="/img/sponsors/browserstack.png" alt="BrowserStack"></a>
<a href="https://www.selenium.dev/"><img src="/img/sponsors/selenium.png" alt="Selenium"></a>
<a href="https://www.testmu.ai"><img src="/img/sponsors/testmu.svg" alt="TestMu AI"></a>
</div>
<p class="sponsor-note">Selenide бесплатен и всегда будет бесплатным. Если он экономит время вашей команды, <a href="{{< param "github_sponsors" >}}">станьте спонсором</a> и помогите ему таким и остаться.</p>
</section>

<div class="cta-band full-width bottom-reveal">
<div class="container">
<div class="row middle-xs">
<div class="col-xs-12 col-md-7">
<h2 class="text-white mb-1">Ваш первый зелёный тест — через пять минут.</h2>
<p class="cta-sub">Добавьте одну зависимость и напишите одну строку. Вот и вся настройка.</p>
</div>
<div class="col-xs-12 col-md-5 text-md-right">
<a href="{{< ref "quick-start" >}}" class="button button-mobile-wide">Быстрый старт</a>
<a href="https://github.com/selenide/selenide" class="button button-ghost button-mobile-wide">Звезда на GitHub</a>
</div>
</div>
</div>
</div>
