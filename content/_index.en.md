---
title: Selenide
description: "Selenide is a concise Java library for stable UI tests on top of Selenium WebDriver. Automatic waiting, readable assertions, self-explaining failures, and first-class support for AI agents via Selenide MCP and Selenide CLI."
---

<div class="hero hero-home" id="js_hero_bg">
<div class="container">
<div class="row middle-xs">
<div class="hero-info col-xs-12 col-lg-6">
<a class="hero-version" href="{{< param "current_version_url" >}}">
<span class="yellow-mark">NEW</span>
Selenide {{< param "current_version" >}} is out &rarr;</a>
<h1 class="hero-header">
UI tests that just&nbsp;work.
<span class="hero-header-accent">Written by you &mdash; or&nbsp;your&nbsp;AI&nbsp;agent.</span>
</h1>
<p class="hero-lead">
Selenide is a concise Java library on top of Selenium WebDriver.
It waits automatically, reads like plain English and explains every failure.
With <strong>Selenide MCP</strong> and <strong>Selenide CLI</strong>, your AI agent writes these tests just as well as you do.
</p>
<div class="hero-actions">
<a href="{{< ref "quick-start" >}}" class="button button-mobile-wide">Start in 5 minutes</a>
<a href="{{< ref "ai" >}}" class="button button-ghost button-mobile-wide">Selenide for AI agents &rarr;</a>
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

<p class="code-card-caption">No waits. No driver setup. No&nbsp;<code>Thread.sleep()</code>. Just&nbsp;the&nbsp;test.</p>
</div>
</div>
</div>
</div>
</div>

<div class="stats bottom-reveal">
<div class="stat"><strong>8,000+</strong><span>companies downloaded it in the last 3&nbsp;months</span></div>
<div class="stat"><strong>15</strong><span>years in production, since 2011</span></div>
<div class="stat"><strong>300+</strong><span>releases, and still shipping every month</span></div>
<div class="stat"><strong>MIT</strong><span>free and open source, forever</span></div>
</div>

<section class="section text-center bottom-reveal">
<p class="eyebrow">Trusted by QA teams at</p>
<div class="logo-wall">
<img src="/img/users/amazon.svg" alt="Amazon">
<img src="/img/users/mastercard.svg" alt="Mastercard">
<img src="/img/users/ibm.jpeg" alt="IBM">
<img src="/img/users/dell.png" alt="Dell Technologies">
<img src="/img/users/ubs.svg" alt="UBS">
<img src="/img/users/cisco.svg" alt="Cisco">
<img src="/img/users/deutsche-post.svg" alt="Deutsche Post">
</div>
<a class="link-arrow" href="{{< ref "users" >}}">See who uses Selenide &rarr;</a>
</section>

<section class="section bottom-reveal">
<p class="eyebrow">Why Selenide</p>
<h2 class="section-title">Less code. Fewer flaky tests. Faster&nbsp;debugging.</h2>
<div class="feature-grid">
<div class="feature-card">
<code class="feature-kicker">$("#submit").click();</code>
<h3>Reads like a user story</h3>
<p>One line per user action. No WebDriver boilerplate, no PageFactory, no annotations. Tests the whole team can read and review.</p>
</div>
<div class="feature-card">
<code class="feature-kicker">.shouldBe(visible)</code>
<h3>Waits, so you don't have to</h3>
<p>Every check retries until the condition holds or the timeout runs out. Forget <code>Thread.sleep()</code> and explicit waits, and most of your flaky tests go with them.</p>
</div>
<div class="feature-card">
<code class="feature-kicker">screenshot &middot; page &middot; video</code>
<h3>Failures that explain themselves</h3>
<p>A red test comes with a screenshot, the full page source, an optional video and an error message that says exactly what was expected and what was found.</p>
</div>
<div class="feature-card">
<code class="feature-kicker">open("https://...");</code>
<h3>Zero setup</h3>
<p>Selenide starts the browser on first use and closes it when you're done. Chrome, Firefox, Edge or Safari, locally, in Docker or in the cloud.</p>
</div>
</div>
<p class="text-center"><a href="{{< ref "why-selenide" >}}" class="button button-secondary button-mobile-wide">See all features</a></p>
</section>

<section class="ai-band full-width bottom-reveal">
<div class="container">
<div class="row middle-xs">
<div class="col-xs-12 col-lg-6">
<p class="eyebrow eyebrow-light">AI &amp; agents</p>
<h2 class="section-title text-white">Your AI agent already speaks&nbsp;Selenide.</h2>
<p class="ai-lead">
Selenide's API is short, predictable and has been stable for 15 years, which is exactly the kind of code LLMs write well.
Now we give your agent a real browser to work with:
</p>
<ul class="ai-tools">
<li>
<strong>Selenide MCP</strong>
The agent opens pages, clicks, types and checks results live, through the Model Context Protocol. Listed in the <a href="https://registry.modelcontextprotocol.io/?q=selenide">Official MCP Registry</a>.
</li>
<li>
<strong>Selenide CLI</strong>
The same powers as plain shell commands. Cheaper on tokens, and it hands back ready-to-commit Java code.
</li>
</ul>
<p class="agent-list">Works with Claude Code, GitHub Copilot, Cursor, OpenAI Codex, Gemini CLI and any other MCP-compatible agent.</p>
<a href="{{< ref "ai" >}}" class="button button-mobile-wide">Give your agent a browser</a>
</div>
<div class="col-xs-12 col-lg-6">
<div class="terminal">
<div class="code-card-bar"><span></span><span></span><span></span><em>terminal</em></div>
<pre><span class="t-dim">$</span> npm install -g @selenide/cli
<span class="t-dim">$</span> selenide install --skills
<span class="t-dim">$</span> claude
<span class="t-prompt">&gt; Write a login test for the-internet.herokuapp.com/login</span>
<span></span>
<span class="t-dim">&#9679;</span> selenide open https://the-internet.herokuapp.com/login
<span class="t-dim">&#9679;</span> selenide setValue "#username" tomsmith
<span class="t-dim">&#9679;</span> selenide setValue "#password" "SuperSecretPassword!"
<span class="t-dim">&#9679;</span> selenide click "button[type=submit]"
<span class="t-dim">&#9679;</span> selenide should "#flash" text "You logged into a secure area!"
<span class="t-dim">&#9679;</span> selenide save src/test/java/LoginTest.java
<span class="t-ok">&#10003; Test written and verified in a real browser.</span></pre>
</div>
</div>
</div>
</div>
</section>

<section class="section bottom-reveal">
<p class="eyebrow">Beyond the browser</p>
<h2 class="section-title">One API for everything your UI&nbsp;touches.</h2>
<div class="mini-grid">
<div><h4>Mobile</h4><p>Test Android and iOS apps with the same <code>$</code> API via <a href="https://github.com/selenide/selenide/tree/main/modules/appium">selenide-appium</a>.</p></div>
<div><h4>Network</h4><p>A built-in proxy intercepts requests, mocks responses and even listens to WebSockets.</p></div>
<div><h4>Files</h4><p>Reliable downloads and uploads, including in headless and remote browsers.</p></div>
<div><h4>Clouds &amp; grids</h4><p>Selenium Grid, Selenoid, BrowserStack, TestMu&nbsp;AI. Switching takes one config line.</p></div>
<div><h4>Evidence</h4><p>Screenshots, full-page MHTML snapshots and video recordings of failed tests.</p></div>
<div><h4>Java &amp; Kotlin</h4><p>JUnit, TestNG, Cucumber or whatever runner you already use. Nothing in your build changes.</p></div>
</div>
</section>

<section class="full-width bg-alabaster py-7 bottom-reveal text-center">
<div class="container">
<p class="eyebrow">What people say</p>
<div class="row">
<div class="col-xs-12 col-md-10 col-md-offset-1">
<div class="testimonials">
<div class="js-slider testimonials-slider">
<div class="testimonials-item px-md-8">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
&ldquo;I've used Selenide for 4 years already and I can't stop praising it. It's much simpler and clearer, adds syntactic sugar, and I don't need to reinvent the wheel.&rdquo;
</blockquote>
<p class="testimonials-author text-right text-gray-chateau">Lana Petrenko<br>Senior Software Engineer in Test, Aledade</p>
</div>
<div class="testimonials-item px-md-8">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
&ldquo;Selenide can make a huge impact on and accelerate software delivery by introducing a concise API, shorter expressions, and many other capabilities.&rdquo;
</blockquote>
<p class="testimonials-author text-right text-gray-chateau">Hima Bindu Peteti<br>Senior SDET, Fannie Mae</p>
</div>
<div class="testimonials-item px-md-8">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
&ldquo;We have TONS of automation, and Selenide helps us keep the pace at all stages, from design to maintenance.&rdquo;
</blockquote>
<p class="testimonials-author text-right text-gray-chateau">Alexandr Sedyh<br>Quality control department, Infotech Group</p>
</div>
</div>
</div>
<p class="mt-2"><a class="link-arrow" href="{{< ref "quotes" >}}">More of what people say &rarr;</a></p>
</div>
</div>
</div>
</div>
</section>

<section class="section text-center bottom-reveal">
<p class="eyebrow">Made possible by</p>
<div class="logo-wall logo-wall-sponsors">
<a href="https://jb.gg/OpenSource?from=selenide.org"><img src="/img/sponsors/jetbrains.svg" alt="JetBrains"></a>
<a href="https://www.browserstack.com/?utm_source=selenide&utm_medium=partnered"><img src="/img/sponsors/browserstack.png" alt="BrowserStack"></a>
<a href="https://www.selenium.dev/"><img src="/img/sponsors/selenium.png" alt="Selenium"></a>
<a href="https://www.testmu.ai"><img src="/img/sponsors/testmu.svg" alt="TestMu AI"></a>
</div>
<p class="sponsor-note">Selenide is free and always will be. If it saves your team time, <a href="{{< param "github_sponsors" >}}">become a sponsor</a> and help keep it that way.</p>
</section>

<div class="cta-band full-width bottom-reveal">
<div class="container">
<div class="row middle-xs">
<div class="col-xs-12 col-md-7">
<h2 class="text-white mb-1">Your first green test is five minutes away.</h2>
<p class="cta-sub">Add one dependency and write one line. That's all the setup there is.</p>
</div>
<div class="col-xs-12 col-md-5 text-md-right">
<a href="{{< ref "quick-start" >}}" class="button button-mobile-wide">Quick Start</a>
<a href="https://github.com/selenide/selenide" class="button button-ghost button-mobile-wide">Star on GitHub</a>
</div>
</div>
</div>
</div>
