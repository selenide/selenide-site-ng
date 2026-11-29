---
title: Selenide vs Selenium
header: Почему обычного Selenium WebDriver недостаточно?
description: "Selenium WebDriver — отличный инструмент для управления браузером. А Selenide — инструмент для тестирования, построенный на его основе."
url: documentation/selenide-vs-selenium.html
group: guide
weight: 50
---

## Мотивация

Selenium WebDriver — отличный инструмент. Но это не инструмент для тестирования. Это инструмент для управления браузером.

А Selenide — инструмент для автоматических тестов, построенный на базе Selenium WebDriver.

### Почему понадобилась ещё одна обёртка для Selenium?

Да, есть и другие библиотеки для тестирования поверх Selenium WebDriver. Но большинство из них не решает главную проблему UI-тестов:
нестабильность из-за динамического контента, JavaScript, асинхронной загрузки, таймаутов и т.д. Selenide был создан именно для решения этой проблемы.

## Что даёт Selenide по сравнению с голым Selenium?

Прежде всего, Selenide делает ваши тесты стабильными, решая (почти) все проблемы с ожиданиями.

Selenide предлагает лаконичный API для использования Selenium WebDriver в UI-тестах:

* Умные ожидания
* Прозрачный WebDriver
* Удобные методы
* Автоматические скриншоты

Подробности ниже. Сравнение одного и того же теста бок о бок — на странице [Почему Selenide]({{< ref "why-selenide" >}}).

### Умные ожидания

Динамические страницы постоянно меняются, и тестам часто нужно подождать, пока элемент придёт в нужное состояние.
Selenide ждёт за вас: каждая из строк ниже ждёт, пока описанное состояние наступит (по умолчанию до 4 секунд).

```java
$("#topic").should(appear);
$("#topic").shouldBe(visible);

$("#topic").should(disappear);
$("h1").shouldHave(text("Hello"));
$(".message").shouldNotHave(text("Wait for loading..."));
$(".password").shouldNotHave(cssClass("errorField"));

$(".error").should(disappear);
```

### Прозрачный WebDriver

Вам не нужно работать с WebDriver напрямую.
Selenide сам откроет браузер, когда он понадобится, и закроет, когда он больше не нужен.

### Удобные методы

Лаконичный API Selenide делает ваши тесты короче и читабельнее.
В нём есть масса удобных методов для текстовых полей, радиокнопок, выпадающих списков, поиска элементов по тексту и т.д.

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

### Автоматические скриншоты

Когда тест падает, Selenide автоматически делает скриншот. Вам ничего не нужно для этого делать.

## Больше преимуществ

Это лишь краткий обзор. Есть ещё:
* [Тесты для мобильных приложений](https://github.com/selenide/selenide/tree/main/modules/appium)
* [Удалённые браузеры]({{< ref "clouds" >}}): Grid, Selenoid, Moon, BrowserStack, TestMu AI…
* Скачивание файлов
* [Запись видео]({{< ref "screenshots" >}}#video-recording)
* [AI-агенты]({{< ref "ai" >}}), которые управляют браузером и пишут тесты на Selenide за вас
* и т.д. и т.п.

В этом видео можно узнать больше о преимуществах Selenide:

<div class="docs-embed">
<iframe src="https://www.youtube.com/embed/fR8CyLcxBZ0" title="Презентация Selenide" allowfullscreen></iframe>
</div>

<div class="docs-embed">
<iframe src="https://docs.google.com/presentation/d/1ZksjuL2vPN_pkhMuon0HH4gm7KNmjU50pByRRGzgVko/embed?start=false&loop=false&delayms=3000" title="Слайды Selenide" allow="fullscreen" allowfullscreen></iframe>
</div>
