---
title: ЧАВО
header: Часто задаваемые вопросы
description: "Настройки, браузеры, гриды и облака, мобилки, скриншоты, окна, AI-агенты и лицензия: коротко о главном."
url: faq.html
type: documentation
---

## Мотивация

### Почему недостаточно Selenium WebDriver? Зачем понадобилась ещё одна обёртка над Selenium?

Вкратце: короче код, лучше читается, не надо переизобретать велосипед.

И куча дополнительных фич для тестирования.
И автоматические скриншоты и отчёты.
И запись видео.
И тесты для мобилок.
И AI-агенты, которые пишут тесты за вас.
И много чего ещё...

Подробный ответ [здесь]({{< ref "selenide-vs-selenium" >}}).

## Page Objects

### Можно ли использовать Page Objects с Selenide?

Да! Более того, с Selenide ваши page objects станут **короче и читабельнее**. [Тут подробности]({{< ref "page-objects" >}}).

## Настройки {#settings}

### Где найти список всех настроек Selenide?

Описание всех настроек и значений по умолчанию можно найти в [javadoc класса Configuration](https://selenide.org/javadoc/current/com/codeborne/selenide/Configuration.html).

### Как изменить настройки Selenide?

У Selenide очень разумные настройки по умолчанию, которые должны подойти большинству «нормальных» проектов.

Если хочется других настроек, передайте их через system properties:

```
-Dselenide.timeout=6000
```

либо задайте прямо в тестах:

```java
@BeforeAll
static void setUp() {
  Configuration.timeout = 6000;
}
```

Ещё можно создать файл `selenide.properties` в classpath (в типовом проекте это `src/test/resources/selenide.properties`):

```properties
selenide.timeout=6000
selenide.browser=edge
selenide.remote=https://hub.lambdatest.com/wd/hub
selenide.textCheck=FULL_TEXT
```

Настройки браузера не обязательно задавать глобально. Их можно передать и при открытии страницы:

```java
Config config = new SelenideConfig().browser("firefox").browserSize("800x600");
open("/one", config);
```

[Используйте вдумчиво!](/2024/09/15/selenide-7.5.0/#new-configuration-for-every-browser)

## Браузеры

### Какие браузеры можно использовать? Можно ли запускать тесты в headless-режиме?

Selenide запускает тесты в любом браузере, для которого есть WebDriver. Chrome, Firefox, Edge и Safari работают из коробки, и любой из них можно запустить в headless-режиме:

```
-Dselenide.browser=firefox -Dselenide.headless=true
```

Другие браузеры тоже можно использовать, передав имя класса вебдрайвера (или фабрики).
См. [Wiki](https://github.com/selenide/selenide/wiki/How-Selenide-creates-WebDriver).

### Как сказать Selenide использовать браузер с моим кастомным профилем?

Подсуньте Selenide экземпляр WebDriver, настроенный так, как вам нужно.
Подробности на [Wiki](https://github.com/selenide/selenide/wiki/How-Selenide-creates-WebDriver).

### Можно ли использовать Selenide в связке с Selenium Grid?

Да. Просто добавьте настройку при запуске тестов:

```
-Dselenide.remote=https://your.grid.com:5678/wd/hub
```

Большинство функционала заработает автоматически.
Но для некоторых фич (например, скачивания файлов) потребуется зависимость `com.codeborne:selenide-grid`.
См. [плагин selenide-grid](/2024/02/27/selenide-7.2.0/#download-files-to-folder-in-selenium-grid).

### Можно ли использовать Selenide в связке с Selenoid?

Да. Просто добавьте настройку при запуске тестов:

```
-Dselenide.remote=https://your.selenoid.com:5678/wd/hub
```

Большинство функционала заработает автоматически.
Но для некоторых фич (например, скачивания файлов) потребуется зависимость `com.codeborne:selenide-selenoid`.
См. [плагин selenide-selenoid](https://github.com/selenide/selenide/tree/main/modules/selenoid).

### Можно ли использовать Selenide с Moon, BrowserStack, TestMu AI, Testcontainers или другими облачными провайдерами?

Да. См. [Облака и гриды]({{< ref "clouds" >}}).

### Можно ли использовать Selenide для тестирования мобильных приложений?

Да, Selenide поддерживает мобильные приложения с помощью Appium:

1. Добавьте в зависимости селенидовский плагин [selenide-appium](https://github.com/selenide/selenide/tree/main/modules/appium).
2. Найдите рабочие примеры [на GitHub](https://github.com/selenide-examples/selenide-appium).
3. Посмотрите доклад [Selenide для мобилок](https://www.youtube.com/watch?v=Y04rU7qV7Vg).

## Билд-скрипты

### Можно ли запускать тесты Selenide на CI-сервере?

Да. Тесты на Selenide — это обычные тесты на JUnit или TestNG, поэтому они запускаются везде, где запускается ваш билд.
Примеры для Maven и Gradle — на [Wiki](https://github.com/selenide/selenide/wiki/Build-script/).

## Скриншоты

### Можно ли делать скриншоты?

Да. Selenide делает их автоматически при падении тестов, а ещё вы можете делать их когда угодно. См. [Скриншоты и видео]({{< ref "screenshots" >}}).

### Можно ли сказать Selenide сохранять скриншоты в определённую папку?

Да. См. [Скриншоты и видео]({{< ref "screenshots" >}}).

## Окна и вкладки браузера

### Как переключаться между окнами или вкладками браузера?

С помощью `switchTo()`:

* `switchTo().window(1)` переключает на второе окно или вкладку (по индексу)
* `switchTo().window("Checkout")` переключает по имени, handle или заголовку
* `closeWindow()` закрывает текущее окно

Selenide подождёт, пока окно появится. А «голый» API Selenium всегда под рукой: `getWebDriver().getWindowHandles()`.

## AI-агенты

### Могут ли AI-агенты писать тесты на Selenide?

Да. [Selenide MCP]({{< ref "mcp" >}}) и [Selenide CLI]({{< ref "cli" >}}) дают агентам вроде Claude Code, GitHub Copilot, Cursor, Codex и Gemini настоящий браузер и превращают их действия в код на Selenide.
См. [AI и агенты]({{< ref "ai" >}}).

## Исходный код

### Могу ли я посмотреть исходный код Selenide?

Конечно. Он [на GitHub](https://github.com/selenide/selenide/).

### Могу ли я вносить изменения в Selenide?

Конечно! На то он и open source. Смело создавайте
[pull request](https://github.com/selenide/selenide/pulls) или оформляйте свои пожелалки в виде
[feature request](https://github.com/selenide/selenide/issues).
Руководствуйтесь [гайдом для контрибьюторов](https://github.com/selenide/selenide/blob/main/CONTRIBUTING.md).

И мотивируйтесь: [Как законтрибьютить в опенсорс, чтобы не сгореть со стыда](https://www.youtube.com/watch?v=VtX7IpCHMS8&ab_channel=DEVCLUB.EU).

## Лицензия

### Сколько стоит Selenide? Можно ли передать исходный код наших тестов заказчику?

Selenide — __бесплатный__ продукт с __открытым исходным кодом__, распространяемый [по лицензии MIT](https://github.com/selenide/selenide/blob/main/LICENSE).
Проще говоря, вы можете делать с ним всё что угодно.

### А точно Selenide не станет платным?

Точно. Selenide всегда будет бесплатным.

* Во-первых, потому что мы верим в open source.
* Во-вторых, потому что мы не верим, что на этом можно много заработать. :)

Если Selenide экономит время вашей команде, вы можете [поддержать его на GitHub Sponsors]({{< param "github_sponsors" >}}).

## Об этом сайте

### Почему selenide.org на двух языках? {#two-languages}

Потому что русский здесь — язык, а не страна.

Автор Selenide — Андрей Солнцев, разработчик из Эстонии, для которого русский — родной язык.
Ему проще сначала писать на родном языке, а потом переводить на английский.
А ещё русская версия нужна множеству русскоязычных разработчиков по всему миру: в Эстонии, Латвии, Украине, Казахстане, Израиле, Германии и не только.

Содержание у обеих версий одинаковое — читайте на том языке, который вам удобнее.

## Полезно почитать

* Настройка Gradle, JUnit 5, Allure и Selenide: читайте [статью](https://medium.com/@rosolko/simple-allure-2-configuration-for-gradle-8cd3810658dd) на Medium, код берите на [GitHub](https://github.com/rosolko/allure-gradle-configuration)
* Один маленький шаг, который значительно ускоряет ваши тесты: [статья](https://medium.com/@rosolko/boost-you-autotests-with-fast-authorization-b3eee52ecc19) на Medium
* Ещё один способ ускорить тесты: [статья](https://medium.com/@rosolko/fast-authorization-level-local-storage-6c84e9b3cef1) на Medium
* Хороший обзор [что лучше, явные или неявные ожидания](https://seleniumcamp.com/talk/deep-dive-into-selenium-waits/) (спойлер: плохи и те, и другие — используйте селенидовские)
* Вечно полезная статья [как прочитать много данных с веб-страницы?](http://barancev.github.io/read-data-from-web-page/) (спойлер: через JavaScript)
