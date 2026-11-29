---
url: quick-start.html
title: Быстрый старт
description: "Напишите и запустите свой первый UI-тест на Selenide за пять минут: одна зависимость, четыре строки кода, запуск из Gradle, Maven или IDE."
menu:
  main:
    weight: 2
---

<div class="hero hero-page">
<div class="container">
<p class="eyebrow eyebrow-light">Быстрый старт</p>
<h1 class="hero-header">Ваш первый зелёный тест<br><span class="hero-header-accent">за пять минут.</span></h1>
<p class="hero-lead">
Одна зависимость. Четыре строки кода. Не нужно скачивать драйверы, запускать и останавливать браузер, подбирать ожидания.
Если вы умеете писать юнит-тесты, вы умеете писать тесты на Selenide.
</p>
<p class="agent-list">Понадобятся Java 17+ и браузер: Chrome, Firefox, Edge или Safari.</p>
<p class="mt-2"><a class="link-arrow link-arrow-light" href="https://vimeo.com/106867878">&#9654;&nbsp;Больше любите видео? Смотрите «UI-тест за 10 минут»</a></p>
</div>
</div>

<section class="section qs">

<div class="qs-step">
<div class="qs-num">1</div>
<div class="qs-body">
<h2>Добавьте Selenide в проект</h2>
<p>Selenide работает вместе с тестовым фреймворком, который у вас уже есть: JUnit, TestNG, Cucumber или любым другим.</p>

<div class="tabs setup-tabs">
<div class="tabs-header">
<a href="#tab-gradle-kts" class="js_tabs_link tabs-link is-active">Gradle (Kotlin)</a>
<a href="#tab-gradle" class="js_tabs_link tabs-link">Gradle (Groovy)</a>
<a href="#tab-maven" class="js_tabs_link tabs-link">Maven</a>
</div>
<div id="tab-gradle-kts" class="js_tabs_content tabs-content is-active">

```kotlin
dependencies {
  testImplementation("com.codeborne:selenide:{{< param "current_version" >}}")
}
```

</div>
<div id="tab-gradle" class="js_tabs_content tabs-content">

```groovy
dependencies {
  testImplementation 'com.codeborne:selenide:{{< param "current_version" >}}'
}
```

</div>
<div id="tab-maven" class="js_tabs_content tabs-content">

```xml
<dependency>
  <groupId>com.codeborne</groupId>
  <artifactId>selenide</artifactId>
  <version>{{< param "current_version" >}}</version>
  <scope>test</scope>
</dependency>
```

</div>
</div>

<p class="qs-note">Начинаете с нуля? Склонируйте готовый <a href="https://github.com/selenide/selenide-gradle-template">шаблон для Gradle</a> или используйте <a href="https://github.com/selenide/selenide-junit5-archetype">архетип для Maven</a>.</p>
</div>
</div>

<div class="qs-step">
<div class="qs-num">2</div>
<div class="qs-body">
<h2>Напишите тест</h2>
<p>Этот тест логинится на настоящем демо-сайте, так что его можно запустить как есть:</p>

```java
import org.junit.jupiter.api.Test;

import static com.codeborne.selenide.Condition.text;
import static com.codeborne.selenide.Selenide.$;
import static com.codeborne.selenide.Selenide.open;

class LoginTest {
  @Test
  void userCanLogin() {
    open("https://the-internet.herokuapp.com/login");
    $("#username").setValue("tomsmith");
    $("#password").setValue("SuperSecretPassword!").pressEnter();
    $("#flash").shouldHave(text("You logged into a secure area!"));
  }
}
```

<p>Вот и всё. <code>open</code> запускает браузер, <code>$</code> находит элемент, а <code>shouldHave</code> ждёт, пока появится текст.</p>
</div>
</div>

<div class="qs-step">
<div class="qs-num">3</div>
<div class="qs-body">
<h2>Запустите</h2>
<p>Запустите тест из IDE или из командной строки:</p>

```bash
./gradlew test      # or: mvn test
```

<p>Selenide откроет Chrome, выполнит тест и закроет браузер. Сломайте тест нарочно, например поменяйте ожидаемый текст, и посмотрите на ошибку: в ней ожидаемое и фактическое значение, а также скриншот и код страницы в папке <code>build/reports/tests</code>.</p>
</div>
</div>

<div class="qs-step">
<div class="qs-num">4</div>
<div class="qs-body">
<h2>Настройте (по желанию)</h2>
<p>Настройки по умолчанию разумные. Если нужно их поменять, используйте код или системные свойства:</p>

```java
Configuration.browser = "firefox";        // -Dselenide.browser=firefox
Configuration.headless = true;            // -Dselenide.headless=true
Configuration.baseUrl = "https://staging.example.com";
Configuration.timeout = 6000;             // default wait: 4000 ms
```

<p>Если задан <code>baseUrl</code>, достаточно написать <code>open("/login")</code>. Чтобы запускать тесты в Selenium Grid или в облаке, задайте <code>Configuration.remote</code>.</p>
</div>
</div>

</section>

<section class="ai-band ai-band-compact full-width">
<div class="container">
<div class="row middle-xs">
<div class="col-xs-12 col-md-7">
<p class="eyebrow eyebrow-light">Или не пишите вообще</p>
<h2 class="section-title text-white mb-1">Пусть тест напишет ваш AI-агент.</h2>
<p class="ai-lead">Установите Selenide CLI и попросите Claude Code, Codex или Gemini «написать тест логина для моего приложения». Агент поработает в настоящем браузере и сохранит тест на Selenide.</p>
</div>
<div class="col-xs-12 col-md-5">
<div class="terminal">
<pre><span class="t-dim">$</span> npm install -g @selenide/cli
<span class="t-dim">$</span> selenide install --skills</pre>
</div>
<p class="mt-2"><a class="link-arrow link-arrow-light" href="{{< ref "ai" >}}">MCP, Cursor, Copilot и другое &rarr;</a></p>
</div>
</div>
</div>
</section>

<section class="section">
<p class="eyebrow">Что дальше</p>
<h2 class="section-title">Куда двигаться дальше.</h2>
<div class="next-grid">
<a class="next-card" href="{{< ref "documentation" >}}">
<h4>Почитайте документацию</h4>
<p>Селекторы, условия, коллекции, Page Objects и настройки.</p>
</a>
<a class="next-card" href="https://github.com/selenide-examples">
<h4>Посмотрите примеры</h4>
<p>Настоящие проекты: TodoMVC, Cucumber, Kotlin, TestNG, Appium, Testcontainers, BrowserStack и другие.</p>
</a>
<a class="next-card" href="{{< ref "why-selenide" >}}">
<h4>Все возможности</h4>
<p>Мобильные приложения, подмена ответов, скачивание файлов, видео, мягкие проверки и облака.</p>
</a>
<a class="next-card" href="https://github.com/selenide/selenide/discussions">
<h4>Спросите сообщество</h4>
<p>GitHub Discussions, Telegram и Gitter. Дружелюбные люди, быстрые ответы.</p>
</a>
</div>

<h3 class="mt-5">Selenide на реальных проектах</h3>
<ul class="check-list">
<li>Тесты для <a href="https://github.com/selenide-examples/gmail/tree/master/test/org/selenide/examples/gmail">Gmail</a></li>
<li>Тесты для <a href="https://github.com/selenide-examples/google/blob/master/test/org/selenide/examples/google/selenide_page_object/GoogleTest.java">поиска Google</a> с Page Objects</li>
<li>Тесты настоящего <a href="https://github.com/selenide-examples/selenide-allure-junit/blob/master/src/test/java/org/selenide/examples/InternetBankTest.java">интернет-банка</a> с отчётами Allure</li>
<li><a href="https://github.com/selenide-examples/hangman/blob/main/test/uitest/selenide/HangmanSpec.java">Игра «Виселица»</a>: эталонный open-source проект, протестированный на Selenide</li>
</ul>
</section>
