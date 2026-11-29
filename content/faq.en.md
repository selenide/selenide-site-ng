---
title: FAQ
header: Frequently asked questions
description: "Settings, browsers, grids and clouds, mobile, screenshots, windows, AI agents and the license, answered briefly."
url: faq.html
type: documentation
---

## Motivation

### Why isn't Selenium WebDriver enough? Why yet another Selenium wrapper?

In short: shorter code, easier to read, no need to reinvent the wheel.

And lots of features for testing.
And automatic screenshots and reports.
And video recording.
And tests for mobile apps.
And AI agents that write the tests for you.
And much, much more...

The longer answer is [here]({{< ref "selenide-vs-selenium" >}}).

## Page objects

### Can I use page objects with Selenide?

Yes! Moreover, your page objects get **concise and readable** with Selenide. See [more details here]({{< ref "page-objects" >}}).

## Settings {#settings}

### Where can I find the list of all Selenide settings?

All settings and their default values are described in the [javadoc of Configuration](https://selenide.org/javadoc/current/com/codeborne/selenide/Configuration.html).

### How can I change Selenide settings?

Selenide's defaults are sensible and should suit most "normal" projects.

If you want different settings, pass them as system properties:

```
-Dselenide.timeout=6000
```

or set them right from your tests:

```java
@BeforeAll
static void setUp() {
  Configuration.timeout = 6000;
}
```

Or create the file `selenide.properties` in the classpath (in a typical project, that's `src/test/resources/selenide.properties`):

```properties
selenide.timeout=6000
selenide.browser=edge
selenide.remote=https://hub.lambdatest.com/wd/hub
selenide.textCheck=FULL_TEXT
```

You don't always have to set browser settings globally. You can also pass them when opening a page:

```java
Config config = new SelenideConfig().browser("firefox").browserSize("800x600");
open("/one", config);
```

[Use carefully!](/2024/09/15/selenide-7.5.0/#new-configuration-for-every-browser)

## Browsers

### Which browsers can I use? Can I run tests headless?

Selenide runs tests in any browser that has a WebDriver. Chrome, Firefox, Edge and Safari work out of the box, and any of them can run headless:

```
-Dselenide.browser=firefox -Dselenide.headless=true
```

Other browsers can be used by passing a WebDriver class name or a factory class name.
See the [wiki](https://github.com/selenide/selenide/wiki/How-Selenide-creates-WebDriver).

### How can I make Selenide use a browser with my custom profile?

Give Selenide a WebDriver instance configured the way you need.
See the [wiki](https://github.com/selenide/selenide/wiki/How-Selenide-creates-WebDriver) for details.

### Can I use Selenide with Selenium Grid?

Yes. Just add a property when running tests:

```
-Dselenide.remote=https://your.grid.com:5678/wd/hub
```

Most features work out of the box.
For some (e.g. downloading files) you'll need the dependency `com.codeborne:selenide-grid`.
See the [selenide-grid plugin](/2024/02/27/selenide-7.2.0/#download-files-to-folder-in-selenium-grid).

### Can I use Selenide with Selenoid?

Yes. Just add a property when running tests:

```
-Dselenide.remote=https://your.selenoid.com:5678/wd/hub
```

Most features work out of the box.
For some (e.g. downloading files) you'll need the dependency `com.codeborne:selenide-selenoid`.
See the [selenide-selenoid plugin](https://github.com/selenide/selenide/tree/main/modules/selenoid).

### Can I use Selenide with Moon, BrowserStack, TestMu AI, Testcontainers or other cloud providers?

Yes. See [Clouds & grids]({{< ref "clouds" >}}).

### Can I use Selenide to test mobile apps?

Yes, Selenide supports mobile apps through Appium:

1. Add the Selenide plugin [selenide-appium](https://github.com/selenide/selenide/tree/main/modules/appium) to your dependencies.
2. Find working examples [on GitHub](https://github.com/selenide-examples/selenide-appium).
3. Watch a talk about [using Selenide for mobile](https://www.youtube.com/watch?v=Y04rU7qV7Vg).

## Build scripts

### Can I run Selenide tests on a CI server?

Yes. Selenide tests are ordinary JUnit or TestNG tests, so they run anywhere your build runs.
See the [wiki](https://github.com/selenide/selenide/wiki/Build-script/) for Maven and Gradle examples.

## Screenshots

### Can I take screenshots?

Yes. Selenide takes them automatically on failures, and you can take them whenever you want. See [Screenshots & video]({{< ref "screenshots" >}}).

### Can I tell Selenide to save screenshots to a specific folder?

Yes. See [Screenshots & video]({{< ref "screenshots" >}}).

## Browser windows and tabs

### How can I switch between browser windows or tabs?

Use `switchTo()`:

* `switchTo().window(1)` switches to the second window or tab (by index)
* `switchTo().window("Checkout")` switches by name, handle or title
* `closeWindow()` closes the current one

Selenide waits for the window to appear. And the raw Selenium API is always there: `getWebDriver().getWindowHandles()`.

## AI agents

### Can AI agents write Selenide tests?

Yes. [Selenide MCP]({{< ref "mcp" >}}) and [Selenide CLI]({{< ref "cli" >}}) give agents like Claude Code, GitHub Copilot, Cursor, Codex and Gemini a real browser and turn what they do into Selenide code.
See [AI & Agents]({{< ref "ai" >}}).

## Source code

### Can I see the source code of Selenide?

Sure. It's [on GitHub](https://github.com/selenide/selenide/).

### Can I modify Selenide?

Sure! It's open source. You can create a
[pull request](https://github.com/selenide/selenide/pulls) or a
[feature request](https://github.com/selenide/selenide/issues).
See the [contributing guide](https://github.com/selenide/selenide/blob/main/CONTRIBUTING.md).

## License

### How much does Selenide cost? Can I share the source code of my tests with my customer?

Selenide is a __free__, __open-source__ product distributed under the [MIT license](https://github.com/selenide/selenide/blob/main/LICENSE).
In short, you can do anything with it.

### Will Selenide become paid at some point?

No. For sure. Selenide will always be free.

* Firstly, because we believe in open source.
* Secondly, because we don't believe we could earn much money this way. :)

If Selenide saves your team time, you can [support it on GitHub Sponsors]({{< param "github_sponsors" >}}).

## About this site

### Why is selenide.org in two languages? {#two-languages}

Because Russian here is a language, not a country.

Selenide was created by Andrei Solntsev, a software developer from Estonia whose native language is Russian.
It's easier for him to write in his native language first and then translate into English.
The Russian version also serves the many Russian-speaking developers around the world: in Estonia, Latvia, Ukraine, Kazakhstan, Israel, Germany and beyond.

Both versions have the same content, so pick whichever you prefer.

## Nice to read

* Setting up Gradle, JUnit 5, Allure and Selenide: read the [post](https://medium.com/@rosolko/simple-allure-2-configuration-for-gradle-8cd3810658dd) on Medium, grab the code from [GitHub](https://github.com/rosolko/allure-gradle-configuration)
* A small step that dramatically speeds up your tests: read the [post](https://medium.com/@rosolko/boost-you-autotests-with-fast-authorization-b3eee52ecc19) on Medium
* Another way to speed up your tests: read the [post](https://medium.com/@rosolko/fast-authorization-level-local-storage-6c84e9b3cef1) on Medium
