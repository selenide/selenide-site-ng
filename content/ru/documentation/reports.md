---
title: Отчёты
description: "Скорее всего, вам не нужны навороченные отчёты: сообщения об ошибках Selenide и так рассказывают всю историю. Если всё-таки хочется, есть встроенный текстовый отчёт и интеграция с Allure."
url: documentation/reports.html
group: guide
weight: 30
---

* [YAGNI](#yagni)
* [Текстовый отчёт](#text-report)
* [Отчёт Allure](#allure-report)

## YAGNI

Для начала подумайте дважды: возможно, вам вовсе не нужны никакие особые отчёты.

И Gradle, и Maven генерируют вполне хорошие отчёты о прохождении тестов, в которые включены все ошибки.
При падении теста Selenide генерирует подробное сообщение об ошибке,
включая [скриншот]({{< ref "screenshots" >}}) и HTML страницы.
Как правило, этого достаточно, чтобы понять, почему тест упал:

```
Element should be hidden {#gameWin}
Element: '<img class="gameOver" id="gameWin" src="img/thumbs-up.jpeg"></img>'
Screenshot: file:/.../hangman/build/reports/tests/1510751914648.0.png
Page source: file:/.../hangman/build/reports/tests/1510751914648.0.html
Timeout: 4 s.
```

Но если вы всё-таки очень хотите отчёты, есть два варианта: текстовый отчёт и Allure.

## Текстовый отчёт {#text-report}

Простой отчёт, встроенный в Selenide. Он показывает все шаги, сделанные в ходе теста:

```
+----------------------+---------------------------------------------+--------+----------+
|Element               |Subject                                      |Status  |ms.       |
+----------------------+---------------------------------------------+--------+----------+
|open                  |http://localhost:2070/                       |PASSED  |4669      |
|open                  |http://localhost:2070/fakeLogin?username=bob |PASSED  |1324      |
|By.linkText: Quicky   |click()                                      |PASSED  |793       |
|#btn-message-reply    |click()                                      |PASSED  |1002      |
|By.name: message.text |should be(focused)                           |PASSED  |57        |
|By.name: message.text |should have(text 'long thread')              |PASSED  |47        |
|By.name: message.text |set value(Hello world!)                      |PASSED  |69        |
|#send-button          |click()                                      |PASSED  |1051      |
|.alert-success        |should be(visible)                           |PASSED  |71        |
+----------------------+---------------------------------------------+--------+----------+
```

Выглядит просто, но содержит всю необходимую информацию.
Чтобы включить такой отчёт:

1. [Настройте в своём проекте slf4j](https://github.com/selenide/selenide/wiki/slf4j) (де-факто стандартный API логирования в Java).
2. Добавьте экстеншен, листенер или рул для вашего тестового фреймворка:

<div class="tabs setup-tabs">
<div class="tabs-header">
<a href="#tab-report-junit5" class="js_tabs_link tabs-link is-active">JUnit 5</a>
<a href="#tab-report-testng" class="js_tabs_link tabs-link">TestNG</a>
<a href="#tab-report-junit4" class="js_tabs_link tabs-link">JUnit 4</a>
</div>
<div id="tab-report-junit5" class="js_tabs_content tabs-content is-active">

```java
import com.codeborne.selenide.junit5.TextReportExtension;

@ExtendWith({TextReportExtension.class})
public class MyTest {
  // ...
}
```

</div>
<div id="tab-report-testng" class="js_tabs_content tabs-content">

```java
import com.codeborne.selenide.testng.TextReport;

@Listeners({TextReport.class})
public class MyTest {
  // ...
}
```

</div>
<div id="tab-report-junit4" class="js_tabs_content tabs-content">

```java
import com.codeborne.selenide.junit.TextReport;

public class MyTest {
  @Rule
  public TextReport textReport = new TextReport();

  // ...
}
```

</div>
</div>

## Отчёт Allure {#allure-report}

Часто автоматизаторы зачем-то хотят «красивые» отчёты. Говорят, для менеджмента.
Мы настроены скептически: менеджмент эти отчёты почти не читает. Подумайте дважды, прежде чем тратить время на украшательство отчётов.

Но если вы всё-таки настаиваете, настройте [Allure](https://allurereport.org/) — популярный бесплатный инструмент для отчётов от компании [Qameta Software](https://qameta.io/).
У него есть встроенная интеграция с Selenide, и да, отчёты у него действительно красивые. :)

1. Добавьте в проект зависимость `io.qameta.allure:allure-selenide` (последней версии).
2. Добавьте листенер в начале тестов:

```java
@BeforeAll
static void setupAllureReports() {
  SelenideLogger.addListener("AllureSelenide", new AllureSelenide());

  // либо для тонкой настройки:
  SelenideLogger.addListener("AllureSelenide", new AllureSelenide()
      .screenshots(false)
      .savePageSource(true)
  );
}
```

См. пример проекта [Selenide + Allure](https://github.com/selenide-examples/selenide-allure-junit).

<div class="setup-tip">
<strong>NB!</strong> Метод <code>SelenideLogger.addListener</code> должен быть вызван в том же потоке, что и сам тест.
Некоторые тестовые фреймворки вызывают методы <code>@BeforeAll</code> и <code>@Test</code> в разных потоках, и тогда ваш листенер не получит событий из теста.
В таком случае перенесите инициализацию в метод <code>@BeforeEach</code> или даже <code>@Test</code>.
</div>

P.S. Умоляю, только не берите BDD ради красивых отчётов! BDD вообще не для этого. Это процесс _разработки_.
Если внедрить его только технически, не меняя процесс, вы лишь огребёте новых проблем.
