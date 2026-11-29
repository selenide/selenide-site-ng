---
url: quick-start.html
title: Quick Start
description: "Write and run your first Selenide UI test in Java in five minutes: add one dependency, write four lines, run with Gradle, Maven or your IDE."
menu:
  main:
    weight: 2
---

<div class="hero hero-page">
<div class="container">
<p class="eyebrow eyebrow-light">Quick Start</p>
<h1 class="hero-header">Your first green test<br><span class="hero-header-accent">in five minutes.</span></h1>
<p class="hero-lead">
One dependency. Four lines of code. No driver binaries to download, no browser to start or stop, no waits to tune.
If you can write a unit test, you can write a Selenide test.
</p>
<p class="agent-list">You need Java 17+ and a browser: Chrome, Firefox, Edge or Safari.</p>
<p class="mt-2"><a class="link-arrow link-arrow-light" href="https://vimeo.com/107647158">&#9654;&nbsp;Prefer video? Watch "How to write a UI test in 10 minutes"</a></p>
</div>
</div>

<section class="section qs">

<div class="qs-step">
<div class="qs-num">1</div>
<div class="qs-body">
<h2>Add Selenide to your project</h2>
<p>Selenide works alongside the test framework you already use: JUnit, TestNG, Cucumber or anything else.</p>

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

<p class="qs-note">Starting from scratch? Clone the ready-made <a href="https://github.com/selenide/selenide-gradle-template">Gradle template</a> or use the <a href="https://github.com/selenide/selenide-junit5-archetype">Maven archetype</a>.</p>
</div>
</div>

<div class="qs-step">
<div class="qs-num">2</div>
<div class="qs-body">
<h2>Write a test</h2>
<p>This one logs into a real demo site, so you can run it as is:</p>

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

<p>That's the whole thing. <code>open</code> starts the browser, <code>$</code> finds an element, and <code>shouldHave</code> waits until the text appears.</p>
</div>
</div>

<div class="qs-step">
<div class="qs-num">3</div>
<div class="qs-body">
<h2>Run it</h2>
<p>Run it from your IDE, or from the command line:</p>

```bash
./gradlew test      # or: mvn test
```

<p>Selenide opens Chrome, runs the test and closes the browser. Break the test on purpose, for example by changing the expected text, and look at the error: it shows expected vs actual, plus a screenshot and the page source saved in <code>build/reports/tests</code>.</p>
</div>
</div>

<div class="qs-step">
<div class="qs-num">4</div>
<div class="qs-body">
<h2>Tune it (optional)</h2>
<p>The defaults are sensible. When you need to change them, use code or system properties:</p>

```java
Configuration.browser = "firefox";        // -Dselenide.browser=firefox
Configuration.headless = true;            // -Dselenide.headless=true
Configuration.baseUrl = "https://staging.example.com";
Configuration.timeout = 6000;             // default wait: 4000 ms
```

<p>With <code>baseUrl</code> set, <code>open("/login")</code> is enough. To run on a Selenium Grid or in the cloud, set <code>Configuration.remote</code>.</p>
</div>
</div>

</section>

<section class="ai-band ai-band-compact full-width">
<div class="container">
<div class="row middle-xs">
<div class="col-xs-12 col-md-7">
<p class="eyebrow eyebrow-light">Or skip the typing</p>
<h2 class="section-title text-white mb-1">Let your AI agent write the test.</h2>
<p class="ai-lead">Install Selenide CLI, then ask Claude Code, Codex or Gemini to "write a login test for my app". It drives a real browser and saves the Selenide test for you.</p>
</div>
<div class="col-xs-12 col-md-5">
<div class="terminal">
<pre><span class="t-dim">$</span> npm install -g @selenide/cli
<span class="t-dim">$</span> selenide install --skills</pre>
</div>
<p class="mt-2"><a class="link-arrow link-arrow-light" href="{{< ref "ai" >}}">MCP, Cursor, Copilot and more &rarr;</a></p>
</div>
</div>
</div>
</section>

<section class="section">
<p class="eyebrow">Next steps</p>
<h2 class="section-title">Where to go from here.</h2>
<div class="next-grid">
<a class="next-card" href="{{< ref "documentation" >}}">
<h4>Read the docs</h4>
<p>Selectors, conditions, collections, page objects and configuration.</p>
</a>
<a class="next-card" href="https://github.com/selenide-examples">
<h4>Browse examples</h4>
<p>Real projects: TodoMVC, Cucumber, Kotlin, TestNG, Appium, Testcontainers, BrowserStack and more.</p>
</a>
<a class="next-card" href="{{< ref "why-selenide" >}}">
<h4>See all features</h4>
<p>Mobile, network mocks, downloads, video, soft asserts and clouds.</p>
</a>
<a class="next-card" href="https://github.com/selenide/selenide/discussions">
<h4>Ask the community</h4>
<p>GitHub Discussions, Telegram and Gitter. Friendly people, fast answers.</p>
</a>
</div>

<h3 class="mt-5">See it on real projects</h3>
<ul class="check-list">
<li>Testing <a href="https://github.com/selenide-examples/gmail/tree/master/test/org/selenide/examples/gmail">Gmail</a></li>
<li>Testing <a href="https://github.com/selenide-examples/google/blob/master/test/org/selenide/examples/google/selenide_page_object/GoogleTest.java">Google search</a> with page objects</li>
<li>Testing a real <a href="https://github.com/selenide-examples/selenide-allure-junit/blob/master/src/test/java/org/selenide/examples/InternetBankTest.java">internet bank</a>, with Allure reports</li>
<li><a href="https://github.com/selenide-examples/hangman/blob/main/test/uitest/selenide/HangmanSpec.java">Hangman game</a>: a reference open-source project tested with Selenide</li>
</ul>
</section>
