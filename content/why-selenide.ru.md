---
url: why-selenide.html
title: Почему Selenide
description: "Почему команды выбирают Selenide вместо чистого Selenium WebDriver: умные ожидания, лаконичный API, понятные ошибки, Page Objects без церемоний, мобильные приложения, прокси, облака и AI-агенты."
menu:
  main:
    weight: 1
---

<div class="hero hero-page">
<div class="container">
<p class="eyebrow eyebrow-light">Почему Selenide</p>
<h1 class="hero-header">Selenium даёт вам браузер.<br><span class="hero-header-accent">Selenide даёт вам тесты.</span></h1>
<p class="hero-lead">
Selenium WebDriver — отличный движок для управления браузером, но он никогда не задумывался как инструмент для тестирования.
Selenide делает его таким: ожидания, проверки, отчёты и запуск браузера уже встроены, и в ваших тестах остаётся только суть.
</p>
<nav class="chip-nav">
<a href="#compare">Selenium и Selenide</a>
<a href="#writing">Пишем тесты</a>
<a href="#debugging">Отладка</a>
<a href="#beyond">Не только браузер</a>
<a href="#questions">Честные вопросы</a>
</nav>
</div>
</div>

<section id="compare" class="section">
<p class="eyebrow">Selenium и Selenide</p>
<h2 class="section-title">Тот же тест. Втрое меньше кода. И никакой нестабильности.</h2>
<div class="compare">
<div class="compare-col">
<p class="compare-label">Чистый Selenium WebDriver</p>

```java
WebDriver driver = new ChromeDriver();
try {
  driver.get("https://example.com/login");
  driver.findElement(By.id("username")).sendKeys("johny");
  driver.findElement(By.id("password"))
      .sendKeys("secret", Keys.ENTER);

  WebDriverWait wait =
      new WebDriverWait(driver, Duration.ofSeconds(4));
  WebElement welcome = wait.until(
      ExpectedConditions.visibilityOfElementLocated(
          By.cssSelector(".welcome")));
  // Flaky: the text may arrive after the element appears
  assertEquals("Hello, Johny!", welcome.getText());
}
finally {
  driver.quit();
}
```

</div>
<div class="compare-col compare-col-win">
<p class="compare-label">Selenide</p>

```java
open("https://example.com/login");
$("#username").setValue("johny");
$("#password").setValue("secret").pressEnter();
$(".welcome").shouldHave(text("Hello, Johny!"));
```

<ul class="check-list">
<li>Никакого управления драйвером: браузер открывается при первом обращении и закрывается сам.</li>
<li>Никаких явных ожиданий: <code>shouldHave</code> повторяет проверку, пока текст не появится.</li>
<li>Никаких тихих падений: если текст так и не появился, вы получите скриншот и точную ошибку.</li>
</ul>
</div>
</div>
</section>

<section id="writing" class="section section-alt full-width">
<div class="container">
<p class="eyebrow">Пишем тесты</p>
<h2 class="section-title">API достаточно маленький, чтобы его запомнить, и достаточно выразительный, чтобы с ним не бороться.</h2>

<div class="feature-row">
<div class="feature-text">
<h3>Умные ожидания везде</h3>
<p>Каждая проверка <code>should*</code> ждёт, пока условие выполнится: по умолчанию 4 секунды, и это настраивается. Действия вроде <code>click()</code> и <code>setValue()</code> тоже дожидаются элемента. Динамические страницы, анимации и медленный бэкенд перестают быть вашей проблемой.</p>
</div>
<div class="feature-code">

```java
$("#spinner").should(disappear);
$("#topic").shouldBe(visible, enabled);
$("h1").shouldHave(text("Order confirmed"));
$(".error").shouldNotHave(cssClass("active"));
```

</div>
</div>

<div class="feature-row">
<div class="feature-text">
<h3>Селекторы, которые видят страницу как человек</h3>
<p>CSS и XPath, когда они нужны. Текст, подписи полей, родительские элементы и shadow DOM, когда удобнее описать то, что видит пользователь.</p>
</div>
<div class="feature-code">

```java
$(byText("Sign in")).click();
$(byLabel("Email")).setValue("john@example.com");
$(withText("Total:")).shouldHave(text("$42"));
$("td.price").ancestor("tr").shouldHave(cssClass("paid"));
$(shadowCss("button", "#app-shell")).click();
```

</div>
</div>

<div class="feature-row">
<div class="feature-text">
<h3>Коллекции без циклов</h3>
<p>Проверяйте, фильтруйте и ищите в списках элементов одной читаемой строкой. Как и для одиночных элементов, каждая проверка коллекции ждёт.</p>
</div>
<div class="feature-code">

```java
$$(".todo").shouldHave(size(3));
$$(".todo").shouldHave(texts("Buy milk", "Walk the dog", "Ship it"));
$$("tr.order").filterBy(text("Paid")).shouldHave(size(2));
$$("tr.order").findBy(text("#1042")).find(".cancel").click();
```

</div>
</div>

<div class="feature-row">
<div class="feature-text">
<h3>Page Objects без церемоний</h3>
<p>Обычные классы с обычными полями. Элементы ленивые: их ищут только в момент использования. Без <code>PageFactory</code>, без аннотаций, без передачи драйвера туда-сюда.</p>
</div>
<div class="feature-code">

```java
class LoginPage {
  SelenideElement username = $("#username");
  SelenideElement password = $("#password");

  void loginAs(String user, String pass) {
    username.setValue(user);
    password.setValue(pass).pressEnter();
  }
}
```

</div>
</div>
</div>
</section>

<section id="debugging" class="section">
<p class="eyebrow">Отладка</p>
<h2 class="section-title">Когда тест падает, вы знаете причину ещё до того, как открыли IDE.</h2>

<div class="feature-row">
<div class="feature-text">
<h3>Сообщения об ошибках, которые рассказывают всё</h3>
<p>Что ожидалось, что было на самом деле, какой это был элемент и сколько Selenide ждал. Плюс ссылки на скриншот и код страницы в момент падения.</p>
</div>
<div class="feature-code">
<div class="terminal terminal-light">
<pre><span class="t-err">Element should have text "Hello, Johny!" {.welcome}</span>
Element: '&lt;div class="welcome"&gt;Hello, guest&lt;/div&gt;'
Actual value: text="Hello, guest"
Screenshot: file:/build/reports/tests/1764424212345.0.png
Page source: file:/build/reports/tests/1764424212345.0.html
Timeout: 4 s.</pre>
</div>
</div>
</div>

<div class="mini-grid mini-grid-cards">
<div><h4>Скриншоты и код страницы</h4><p>Сохраняются автоматически при каждом падении. В браузерах на Chromium можно сохранить всю страницу в MHTML, со стилями и картинками.</p></div>
<div><h4>Запись видео</h4><p>Пометьте тест аннотацией <code>@Video</code> и получите его запись. По умолчанию видео сохраняется, только если тест упал.</p></div>
<div><h4>Мягкие проверки</h4><p>Соберите все упавшие проверки теста и посмотрите на них разом, вместо того чтобы чинить по одной за прогон.</p></div>
<div><h4>Понятные отчёты</h4><p>Встроенный текстовый отчёт по каждому шагу и полноценная интеграция с Allure.</p></div>
</div>
</section>

<section id="beyond" class="section section-alt full-width">
<div class="container">
<p class="eyebrow">Не только браузер</p>
<h2 class="section-title">Тот же API для мобильных приложений, сети, файлов и облаков.</h2>

<div class="code-tiles">
<div class="code-tile">
<h4>Мобильные приложения</h4>
<p>Android и iOS через <a href="https://github.com/selenide/selenide/tree/main/modules/appium">selenide-appium</a>: тот же <code>$</code>, те же ожидания.</p>

```java
$(AppiumBy.accessibilityId("Login")).click();
$(AppiumBy.id("welcome")).shouldHave(text("Hi!"));
```

</div>
<div class="code-tile">
<h4>Подмена ответов сервера</h4>
<p>Встроенный прокси перехватывает запросы, подменяет ответы и слушает WebSocket.</p>

```java
getSelenideProxy().responseMocker().mockText("prices",
  urlContains(GET, "/api/prices"), () -> "[]");
```

</div>
<div class="code-tile">
<h4>Скачивание файлов</h4>
<p>Один вызов возвращает скачанный файл. Работает в headless-режиме, в Docker и с удалёнными браузерами.</p>

```java
File report = $("#export").download();
assertThat(report).hasExtension("pdf");
```

</div>
<div class="code-tile">
<h4>Облака и гриды</h4>
<p>Selenium Grid, Selenoid, BrowserStack, TestMu&nbsp;AI и другие. Переключение — одна настройка.</p>

```java
Configuration.remote = "https://grid.example.com/wd/hub";
// or -Dselenide.remote=https://...
```

</div>
<div class="code-tile">
<h4>Kotlin</h4>
<p>Весь API Selenide в идиоматичном Kotlin. <code>element()</code> — синоним <code>$()</code>.</p>

```kotlin
element("#username").setValue("johny")
elements(".todo").shouldHave(size(3))
```

</div>
<div class="code-tile">
<h4>Любой тест-раннер</h4>
<p>JUnit, TestNG, Cucumber, Spock. Запускайте из IDE, Maven, Gradle или CI. В сборке ничего не меняется.</p>

```xml
<artifactId>selenide</artifactId>
<scope>test</scope>
```

</div>
</div>
</div>
</section>

<section class="ai-band ai-band-compact full-width">
<div class="container">
<div class="row middle-xs">
<div class="col-xs-12 col-md-8">
<p class="eyebrow eyebrow-light">AI и агенты</p>
<h2 class="section-title text-white mb-1">И да, ваш AI-агент умеет всё перечисленное.</h2>
<p class="ai-lead">Selenide MCP и Selenide CLI позволяют Claude Code, Copilot, Cursor, Codex или Gemini управлять настоящим браузером и писать за вас тесты на Selenide.</p>
</div>
<div class="col-xs-12 col-md-4 text-md-right">
<a href="{{< ref "ai" >}}" class="button button-mobile-wide">Как это работает</a>
</div>
</div>
</div>
</section>

<section id="questions" class="section">
<p class="eyebrow">Честные вопросы</p>
<h2 class="section-title">Прежде чем переходить.</h2>
<div class="faq">
<details open>
<summary>Selenide заменяет Selenium?</summary>
<p>Нет, он построен поверх него. Selenide использует Selenium WebDriver внутри и обновляется вслед за каждым релизом Selenium. Вся экосистема Selenium остаётся с вами: браузеры, гриды, облака и драйверы.</p>
</details>
<details>
<summary>Можно ли при необходимости работать с WebDriver напрямую?</summary>
<p>В любой момент. <code>getWebDriver()</code> возвращает исходный драйвер, и вы можете смешивать вызовы чистого Selenium и Selenide в одном тесте.</p>
</details>
<details>
<summary>Придётся переписывать существующие тесты?</summary>
<p>Нет. Добавьте зависимость и пишите новые тесты на Selenide рядом со старыми. Многие команды переходят постепенно, по одному Page Object за раз.</p>
</details>
<details>
<summary>Что нужно для запуска?</summary>
<p>Java 17 или новее и браузер. Selenide работает с Chrome, Firefox, Edge и Safari, локально или удалённо.</p>
</details>
<details>
<summary>Это правда бесплатно?</summary>
<p>Да. Лицензия MIT, никаких платных тарифов и подвохов. Selenide разрабатывается открыто с 2011 года и существует благодаря <a href="{{< param "github_sponsors" >}}">спонсорам</a>.</p>
</details>
</div>
</section>

<div class="cta-band full-width">
<div class="container">
<div class="row middle-xs">
<div class="col-xs-12 col-md-7">
<h2 class="text-white mb-1">Убедились? Проверьте сами за пять минут.</h2>
<p class="cta-sub">Одна зависимость, один тест, одна зелёная полоска.</p>
</div>
<div class="col-xs-12 col-md-5 text-md-right">
<a href="{{< ref "quick-start" >}}" class="button button-mobile-wide">Быстрый старт</a>
<a href="https://github.com/selenide/selenide" class="button button-ghost button-mobile-wide">Звезда на GitHub</a>
</div>
</div>
</div>
</div>
