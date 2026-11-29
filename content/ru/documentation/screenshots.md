---
title: Скриншоты и видео
header: Скриншоты, исходный код страницы и видео
description: "Selenide автоматически делает скриншот и сохраняет исходный код страницы при каждом падении теста. Их также можно делать по требованию, сохранять для зелёных тестов или записывать видео."
url: documentation/screenshots.html
group: guide
weight: 20
---

## Умеет ли Selenide делать скриншоты?

Да, Selenide **автоматически** делает скриншот при каждом падении теста и сохраняет рядом HTML-код страницы.
Ссылки на оба файла есть в сообщении об ошибке, так что понять, что пошло не так, можно без перезапуска теста:

```
Element should have text "Hello, Johny!" {.welcome}
Element: '<div class="welcome">Hello, guest</div>'
Actual value: text="Hello, guest"
Screenshot: file:/.../build/reports/tests/1764424212345.0.png
Page source: file:/.../build/reports/tests/1764424212345.0.html
Timeout: 4 s.
```

По умолчанию Selenide складывает их в папку `build/reports/tests`.

### Можно ли сказать Selenide сохранять скриншоты в другую папку?

Да. Используйте system property `-Dselenide.reportsFolder=test-result/reports` или задайте папку прямо в коде:

```java
Configuration.reportsFolder = "test-result/reports";
```

### Можно ли сохранить страницу со стилями и картинками?

Да. В браузерах на основе Chromium (Chrome, Edge) Selenide умеет сохранять всю страницу в один MHTML-файл со стилями, картинками и шрифтами, так что в вашем браузере она будет выглядеть ровно так же, как во время теста:

```java
Configuration.savePageSourceWithResources = true;  // or -Dselenide.savePageSourceWithResources=true
```

## Скриншоты зелёных тестов: JUnit и TestNG

Обычно ничего настраивать не нужно, потому что Selenide сам делает скриншот, когда падает его проверка вроде `$.shouldBe(..)`.

А вот если вы хотите делать скриншоты
1. и в случае успешных тестов, или
2. при падении не-селенидовских проверок (какой-нибудь `assertEquals` или `assertThat`),

то добавьте пару строк для вашего тестового фреймворка:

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

С тонкими настройками (скриншоты и для успешных тестов, в своей папке):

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

С тонкими настройками:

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

Чтобы делать скриншоты после каждого теста, в том числе зелёного, выполните перед запуском тестов:

```java
ScreenShooter.captureSuccessfulTests = true;
```

</div>
<div id="tab-shot-junit4" class="js_tabs_content tabs-content">

Добавьте зависимость `com.codeborne:selenide-junit4`, а затем:

```java
import com.codeborne.selenide.junit.ScreenShooter;

public class MyTest {
  @Rule
  public ScreenShooter makeScreenshotOnFailure = ScreenShooter.failedTests();

  // ...
}
```

Чтобы делать скриншот после вообще каждого теста, в том числе зелёного:

```java
@Rule
public ScreenShooter makeScreenshotOnFailure = ScreenShooter.failedTests().succeededTests();
```

</div>
</div>

## В любой момент

Вы также можете сделать скриншот в любом месте теста одной строчкой:

```java
import static com.codeborne.selenide.Selenide.screenshot;

String pngFileName = screenshot("my_file_name");
```

При этом Selenide создаст два файла: `my_file_name.png` и `my_file_name.html`.

Или получите скриншот в нужном формате (`BASE64`, `BYTES` или `FILE`):

```java
String screenshotAsBase64 = Selenide.screenshot(OutputType.BASE64);
byte[] decoded = Base64.getDecoder().decode(screenshotAsBase64);
```

Чтобы снять только один элемент, вызовите `screenshot()` у него: `File logo = $("#logo").screenshot();`

## Запись видео {#video-recording}

Когда скриншота мало, чтобы разобраться с нестабильным (flaky) тестом, запишите его на видео.

1. Добавьте зависимость `com.codeborne:selenide-video-recorder:{{< param "current_version" >}}`.
2. Добавьте экстеншен в тестовый класс и пометьте аннотацией `@Video` тесты, которые хотите исследовать:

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

Для TestNG вместо экстеншена используйте `@Listeners(VideoRecorderListener.class)`.

Когда такой тест падает, в сообщении об ошибке появляется ссылка на видео:

```
Element should have text "Oreshnik"
Actual value: text="Kokoshnik"
Screenshot: file:/.../build/reports/tests/1732761758509.0.png
Page source: file:/.../build/reports/tests/1732761758509.0.html
Video: file:/.../build/reports/tests/1732761754743.0.mp4
```

По умолчанию видео сохраняются только для упавших тестов. Это можно изменить в `src/test/resources/selenide.properties`:

```properties
selenide.video.mode=ALL          # record all tests, not only @Video ones (skip some with @NoVideo)
selenide.video.save.mode=ALL     # keep videos of passing tests too
```

Для записи нужен установленный [FFmpeg](https://ffmpeg.org/). Все настройки описаны в [README видеорекордера](https://github.com/selenide/selenide/tree/main/modules/video-recorder).
