---
title: Screenshots & video
header: Screenshots, page source and video
description: "Selenide takes a screenshot and saves the page source automatically on every failure. You can also take them on demand, keep them for passing tests, or record a video."
url: documentation/screenshots.html
group: guide
weight: 20
---

## Can Selenide take screenshots?

Yes, Selenide takes a screenshot **automatically** on every test failure, and saves the HTML source of the page next to it.
Links to both files are in the error message, so you can see what went wrong without rerunning the test:

```
Element should have text "Hello, Johny!" {.welcome}
Element: '<div class="welcome">Hello, guest</div>'
Actual value: text="Hello, guest"
Screenshot: file:/.../build/reports/tests/1764424212345.0.png
Page source: file:/.../build/reports/tests/1764424212345.0.html
Timeout: 4 s.
```

By default, Selenide saves them to the folder `build/reports/tests`.

### Can I tell Selenide to save screenshots to a specific folder?

Yes. Use the system property `-Dselenide.reportsFolder=test-result/reports`, or set the folder from your code:

```java
Configuration.reportsFolder = "test-result/reports";
```

### Can I save the page with styles and images?

Yes. In Chromium-based browsers (Chrome, Edge), Selenide can save the whole page as a single MHTML file, with styles, images and fonts, so it looks in your browser exactly as it did during the test:

```java
Configuration.savePageSourceWithResources = true;  // or -Dselenide.savePageSourceWithResources=true
```

## Screenshots of passing tests: JUnit and TestNG

Normally you don't need to set anything up, because Selenide takes a screenshot whenever one of its checks like `$.shouldBe(..)` fails.

But if you also want screenshots
1. of successful tests, or
2. when a non-Selenide check fails (like `assertEquals` or `assertThat`),

add a couple of lines for your test framework:

<div class="tabs setup-tabs">
<div class="tabs-header">
<a href="#tab-shot-junit5" class="js_tabs_link tabs-link is-active">JUnit 5</a>
<a href="#tab-shot-kotlin" class="js_tabs_link tabs-link">JUnit 5 (Kotlin)</a>
<a href="#tab-shot-testng" class="js_tabs_link tabs-link">TestNG</a>
<a href="#tab-shot-junit4" class="js_tabs_link tabs-link">JUnit 4</a>
</div>
<div id="tab-shot-junit5" class="js_tabs_content tabs-content is-active">

```java
@ExtendWith({ScreenShooterExtension.class})
public class MyTest {
  // ...
}
```

With customization (screenshots of successful tests too, in a custom folder):

```java
public class MyTest {
  @RegisterExtension
  static ScreenShooterExtension screenshotEmAll =
      new ScreenShooterExtension(true).to("target/screenshots");
}
```

</div>
<div id="tab-shot-kotlin" class="js_tabs_content tabs-content">

```kotlin
@ExtendWith(ScreenShooterExtension::class)
class MyTest {
  // ...
}
```

With customization:

```kotlin
class MyTest {
  companion object {
    @JvmField
    @RegisterExtension
    val screenshotEmAll = ScreenShooterExtension(true).to("target/screenshots")
  }
}
```

</div>
<div id="tab-shot-testng" class="js_tabs_content tabs-content">

```java
import com.codeborne.selenide.testng.ScreenShooter;

@Listeners({ScreenShooter.class})
public class MyTest {
  // ...
}
```

To take screenshots after every test, even successful ones, run this before your tests:

```java
ScreenShooter.captureSuccessfulTests = true;
```

</div>
<div id="tab-shot-junit4" class="js_tabs_content tabs-content">

Add the dependency `com.codeborne:selenide-junit4`, then:

```java
import com.codeborne.selenide.junit.ScreenShooter;

public class MyTest {
  @Rule
  public ScreenShooter makeScreenshotOnFailure = ScreenShooter.failedTests();

  // ...
}
```

To take a screenshot of every test, even successful ones:

```java
@Rule
public ScreenShooter makeScreenshotOnFailure = ScreenShooter.failedTests().succeededTests();
```

</div>
</div>

## Whenever you want

You can also take a screenshot at any moment with a single line of code:

```java
import static com.codeborne.selenide.Selenide.screenshot;

String pngFileName = screenshot("my_file_name");
```

Selenide creates two files: `my_file_name.png` and `my_file_name.html`.

Or get the screenshot in the format you need (`BASE64`, `BYTES` or `FILE`):

```java
String screenshotAsBase64 = Selenide.screenshot(OutputType.BASE64);
byte[] decoded = Base64.getDecoder().decode(screenshotAsBase64);
```

To capture a single element, call `screenshot()` on it: `File logo = $("#logo").screenshot();`

## Video recording

When a screenshot isn't enough to understand a flaky test, record a video of it.

1. Add the dependency `com.codeborne:selenide-video-recorder:{{< param "current_version" >}}`.
2. Add the extension to the test class and annotate the tests you want to investigate with `@Video`:

```java
@ExtendWith(VideoRecorderExtension.class)
class CheckoutTest {
  @Test
  @Video
  void canPayWithCard() {
    // ...
  }
}
```

For TestNG, use `@Listeners(VideoRecorderListener.class)` instead of the extension.

When such a test fails, the error message contains a link to the video:

```
Element should have text "Oreshnik"
Actual value: text="Kokoshnik"
Screenshot: file:/.../build/reports/tests/1732761758509.0.png
Page source: file:/.../build/reports/tests/1732761758509.0.html
Video: file:/.../build/reports/tests/1732761754743.0.mp4
```

By default, videos are kept only for failed tests. Change that in `src/test/resources/selenide.properties`:

```properties
selenide.video.mode=ALL          # record all tests, not only @Video ones (skip some with @NoVideo)
selenide.video.save.mode=ALL     # keep videos of passing tests too
```

The recorder needs [FFmpeg](https://ffmpeg.org/) installed. See the [video recorder README](https://github.com/selenide/selenide/tree/main/modules/video-recorder) for all settings.
