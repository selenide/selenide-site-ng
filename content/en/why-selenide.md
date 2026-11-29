---
url: why-selenide.html
title: Why Selenide
description: "Why teams choose Selenide over plain Selenium WebDriver: automatic waiting, concise API, self-explaining failures, page objects without ceremony, mobile, proxy, clouds and AI agents."
menu:
  main:
    weight: 1
---

<div class="hero hero-page">
<div class="container">
<p class="eyebrow eyebrow-light">Why Selenide</p>
<h1 class="hero-header">Selenium gives you a browser.<br><span class="hero-header-accent">Selenide gives you tests.</span></h1>
<p class="hero-lead">
Selenium WebDriver is a superb engine for driving browsers, but it was never meant to be a testing tool.
Selenide turns it into one: waiting, assertions, reports and browser setup are built in, so your tests contain nothing but intent.
</p>
<nav class="chip-nav">
<a href="#compare">Selenium vs Selenide</a>
<a href="#writing">Writing tests</a>
<a href="#debugging">Debugging</a>
<a href="#beyond">Beyond the browser</a>
<a href="#questions">Fair questions</a>
</nav>
</div>
</div>

<section id="compare" class="section">
<p class="eyebrow">Selenium vs Selenide</p>
<h2 class="section-title">The same test. A third of the code. None of the flakiness.</h2>
<div class="compare">
<div class="compare-col">
<p class="compare-label">Plain Selenium WebDriver</p>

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
<li>No driver lifecycle: the browser opens on first use and closes by itself.</li>
<li>No explicit waits: <code>shouldHave</code> retries until the text is there.</li>
<li>No silent failures: if it never appears, you get a screenshot and a precise error.</li>
</ul>
</div>
</div>
</section>

<section id="writing" class="section section-alt full-width">
<div class="container">
<p class="eyebrow">Writing tests</p>
<h2 class="section-title">An API small enough to remember and expressive enough to never fight.</h2>

<div class="feature-row">
<div class="feature-text">
<h3>Smart waiting, everywhere</h3>
<p>Every <code>should*</code> check waits until the condition holds, 4 seconds by default and configurable. Actions like <code>click()</code> and <code>setValue()</code> wait for the element too. Dynamic pages, animations and slow backends stop being your problem.</p>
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
<h3>Selectors that match how people see the page</h3>
<p>CSS and XPath when you need them. Text, labels, ancestors and shadow DOM when you'd rather describe what the user sees.</p>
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
<h3>Collections without loops</h3>
<p>Check, filter and search lists of elements in one readable line. Just like single elements, every collection check waits.</p>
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
<h3>Page objects without ceremony</h3>
<p>Plain classes with plain fields. Elements are lazy, so they're looked up only when used. No <code>PageFactory</code>, no annotations, no driver passed around.</p>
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
<p class="eyebrow">Debugging</p>
<h2 class="section-title">When a test fails, you know why before you open the IDE.</h2>

<div class="feature-row">
<div class="feature-text">
<h3>Error messages that tell the whole story</h3>
<p>What was expected, what was actually there, which element it was, and how long Selenide waited, plus links to the screenshot and page source taken at the moment of failure.</p>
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
<div><h4>Screenshots &amp; page source</h4><p>Taken automatically on every failure. In Chromium browsers you can save the whole page as MHTML, with styles and images.</p></div>
<div><h4>Video recording</h4><p>Annotate a test with <code>@Video</code> and get a recording of it. By default it's kept only when the test fails.</p></div>
<div><h4>Soft asserts</h4><p>Collect every failed check in a test and see them all at once, instead of fixing them one run at a time.</p></div>
<div><h4>Readable reports</h4><p>A built-in text report of every step, plus first-class integration with Allure.</p></div>
</div>
</section>

<section id="beyond" class="section section-alt full-width">
<div class="container">
<p class="eyebrow">Beyond the browser</p>
<h2 class="section-title">The same API for mobile, network, files and clouds.</h2>

<div class="code-tiles">
<div class="code-tile">
<h4>Mobile apps</h4>
<p>Android and iOS through <a href="https://github.com/selenide/selenide/tree/main/modules/appium">selenide-appium</a>: the same <code>$</code>, the same waits.</p>

```java
$(AppiumBy.accessibilityId("Login")).click();
$(AppiumBy.id("welcome")).shouldHave(text("Hi!"));
```

</div>
<div class="code-tile">
<h4>Network mocks</h4>
<p>The built-in proxy intercepts requests, mocks responses and listens to WebSockets.</p>

```java
getSelenideProxy().responseMocker().mockText("prices",
  urlContains(GET, "/api/prices"), () -> "[]");
```

</div>
<div class="code-tile">
<h4>File downloads</h4>
<p>One call returns the downloaded file. It works headless, in Docker and on remote browsers.</p>

```java
File report = $("#export").download();
assertThat(report).hasExtension("pdf");
```

</div>
<div class="code-tile">
<h4>Clouds &amp; grids</h4>
<p>Selenium Grid, Selenoid, BrowserStack, TestMu&nbsp;AI and others. Switching is one setting.</p>

```java
Configuration.remote = "https://grid.example.com/wd/hub";
// or -Dselenide.remote=https://...
```

</div>
<div class="code-tile">
<h4>Kotlin</h4>
<p>Full Selenide API, idiomatic Kotlin. <code>element()</code> is an alias of <code>$()</code>.</p>

```kotlin
element("#username").setValue("johny")
elements(".todo").shouldHave(size(3))
```

</div>
<div class="code-tile">
<h4>Any test runner</h4>
<p>JUnit, TestNG, Cucumber, Spock. Run it from your IDE, Maven, Gradle or CI. Nothing in your build changes.</p>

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
<p class="eyebrow eyebrow-light">AI &amp; agents</p>
<h2 class="section-title text-white mb-1">And yes, your AI agent can do all of the above.</h2>
<p class="ai-lead">Selenide MCP and Selenide CLI let Claude Code, Copilot, Cursor, Codex or Gemini drive a real browser and write the Selenide tests for you.</p>
</div>
<div class="col-xs-12 col-md-4 text-md-right">
<a href="{{< ref "ai" >}}" class="button button-mobile-wide">See how it works</a>
</div>
</div>
</div>
</section>

<section id="questions" class="section">
<p class="eyebrow">Fair questions</p>
<h2 class="section-title">Before you switch.</h2>
<div class="faq">
<details open>
<summary>Is Selenide a replacement for Selenium?</summary>
<p>No, it's built on top of it. Selenide uses Selenium WebDriver under the hood and stays up to date with every Selenium release. You keep the whole Selenium ecosystem: browsers, grids, clouds and drivers.</p>
</details>
<details>
<summary>Can I still use the raw WebDriver when I need it?</summary>
<p>Any time. <code>getWebDriver()</code> hands you the underlying driver, and you can mix plain Selenium calls with Selenide in the same test.</p>
</details>
<details>
<summary>Do I have to rewrite my existing tests?</summary>
<p>No. Add the dependency and write new tests in Selenide next to the old ones. Many teams migrate gradually, one page object at a time.</p>
</details>
<details>
<summary>What do I need to run it?</summary>
<p>Java 17 or newer and a browser. Selenide works with Chrome, Firefox, Edge and Safari, locally or remotely.</p>
</details>
<details>
<summary>Is it really free?</summary>
<p>Yes. MIT license, no paid tier, no strings attached. Selenide has been developed in the open since 2011 and is supported by its <a href="{{< param "github_sponsors" >}}">sponsors</a>.</p>
</details>
</div>
</section>

<div class="cta-band full-width">
<div class="container">
<div class="row middle-xs">
<div class="col-xs-12 col-md-7">
<h2 class="text-white mb-1">Convinced? Prove it to yourself in five minutes.</h2>
<p class="cta-sub">One dependency, one test, one green bar.</p>
</div>
<div class="col-xs-12 col-md-5 text-md-right">
<a href="{{< ref "quick-start" >}}" class="button button-mobile-wide">Quick Start</a>
<a href="https://github.com/selenide/selenide" class="button button-ghost button-mobile-wide">Star on GitHub</a>
</div>
</div>
</div>
</div>
