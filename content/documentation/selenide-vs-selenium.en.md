---
title: Selenide vs Selenium
header: Why isn't Selenium WebDriver enough?
description: "Selenium WebDriver is a great tool for driving browsers. Selenide is a tool for testing, built on top of it."
url: documentation/selenide-vs-selenium.html
group: guide
weight: 50
---

## Motivation

Selenium WebDriver is a great tool, but it's not a testing tool. It's a tool for driving browsers.

Selenide is a tool for automated testing, built on top of Selenium WebDriver.

### Why yet another Selenium wrapper?

There are several testing libraries around Selenium WebDriver, but most of them don't solve the main problem of UI tests:
instability caused by dynamic content, JavaScript, asynchronous loading, timeouts and so on. Selenide was created to solve exactly that.

## What does Selenide give you over plain Selenium?

First of all, Selenide makes your tests stable by solving (almost) all timing issues.

It gives you a concise API for using Selenium WebDriver in UI tests:

* Smart waiting
* Transparent WebDriver
* Convenience methods
* Automatic screenshots

The details are below. For a side-by-side comparison of the same test, see [Why Selenide]({{< ref "why-selenide" >}}).

### Smart waiting

Dynamic pages change all the time, and tests often need to wait until an element reaches the right state.
Selenide waits for you: each of the following lines waits until the described state is reached, 4 seconds by default.

```java
$("#topic").should(appear);
$("#topic").shouldBe(visible);

$("#topic").should(disappear);
$("h1").shouldHave(text("Hello"));
$(".message").shouldNotHave(text("Wait for loading..."));
$(".password").shouldNotHave(cssClass("errorField"));

$(".error").should(disappear);
```

### Transparent WebDriver

You don't need to work with WebDriver directly.
Selenide starts and shuts down the browser automatically whenever needed.

### Convenience methods

Selenide's concise API makes your tests shorter and more readable.
It has convenient methods for text fields, radio buttons, select boxes, finding elements by text and so on.

```java
@Test
public void canFillComplexForm() {
  open("/client/registration");
  $(By.name("user.name")).val("johny");
  $(By.name("user.gender")).selectRadio("male");
  $("#user.preferredLayout").selectOption("plain");
  $("#user.securityQuestion").selectOption("What is my first car?");
}
```

### Automatic screenshots

When a test fails, Selenide takes a screenshot automatically. You don't need to do anything for it.

## More benefits

This is just a short summary. There's much more:
* [Tests for mobile apps](https://github.com/selenide/selenide/tree/main/modules/appium)
* [Remote browsers]({{< ref "clouds" >}}): Grid, Selenoid, Moon, BrowserStack, TestMu AI…
* Downloading files
* [Video recording]({{< ref "screenshots" >}}#video-recording)
* [AI agents]({{< ref "ai" >}}) that drive the browser and write Selenide tests for you
* etc.

Watch this presentation to learn more about Selenide's benefits:

<div class="docs-embed">
<iframe src="https://www.youtube.com/embed/fR8CyLcxBZ0" title="Selenide presentation" allowfullscreen></iframe>
</div>

<div class="docs-embed">
<iframe src="https://docs.google.com/presentation/d/1ZksjuL2vPN_pkhMuon0HH4gm7KNmjU50pByRRGzgVko/embed?start=false&loop=false&delayms=3000" title="Selenide slides" allow="fullscreen" allowfullscreen></iframe>
</div>
