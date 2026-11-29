---
title: Облака и гриды
header: Запуск браузеров в облаках и гридах
description: "Selenium Grid, Testcontainers, TestMu AI, BrowserStack, Sauce Labs, Moon, Selenoid: чтобы перейти на удалённый браузер, достаточно одной настройки."
url: documentation/clouds.html
group: guide
weight: 40
---

* [Selenium Grid](#selenium-grid)
* [Testcontainers](#testcontainers)
* [TestMu AI (ex. LambdaTest)](#testmu-ai)
* [BrowserStack](#browserstack)
* [Sauce Labs](#sauce-labs)
* [Moon](#moon)
* [Selenoid](#selenoid)
* [Другие облачные провайдеры](#other)

Самый простой, быстрый и надёжный способ — запускать браузер рядом с тестом (т.н. «локальный» запуск).
Или в докере на той же машине.

Но люди не ищут простых путей. Иногда им хочется запускать браузер в облаках.
В теории это может дать вам некоторые плюсы: практически бесконечное масштабирование и запуск разных версий разных браузеров.
Но, конечно, есть и свои сложности и ограничения.

Selenide позволяет и то, и другое. Чтобы запустить браузер удалённо, задайте настройку `remote`:

```java
Configuration.remote = "https://your-cloud-provider.com/wd/hub";
```

## Selenium Grid {#selenium-grid}

Написан на Java командой Selenium.

Как использовать:

```xml
<dependency>
  <groupId>com.codeborne</groupId>
  <artifactId>selenide-grid</artifactId>
  <version>{{< param "current_version" >}}</version>
</dependency>
```

Плюсы:
* Работает без докера. Поддерживает все браузеры (для которых есть вебдрайвер) любых версий.
* Масштабируется: можно запускать много нодов на разных ОС с разными версиями браузеров.
* Можно запускать на своих серверах и локально.

Минусы:
* Не поддерживает операции с буфером обмена.

## Testcontainers {#testcontainers}

Позволяет одной аннотацией запустить браузер в докер-контейнере.

Рабочий пример: [selenide-examples/testcontainers](https://github.com/selenide-examples/testcontainers/).

Плюсы:
1. Позволяет запускать разные версии браузеров.
2. Умеет записывать видео с тестов (и ещё куча фич Testcontainers).
3. Большинство фич Selenide продолжают работать: скриншоты, прокси, CDP и т.д.

Минусы:
1. Некоторые фичи Selenide могут не работать (например, буфер обмена).
2. Поддерживаются только браузеры, способные работать в докере (Safari — нет).

## TestMu AI (ex. LambdaTest) {#testmu-ai}

Рабочий пример: [selenide-examples/selenide-lambdatest](https://github.com/selenide-examples/selenide-lambdatest).
Сайт: [testmu.ai](https://www.testmu.ai/blog/selenium-testing-with-selenide-using-intellij-maven/?utm_source=selenide&utm_medium=partnered).

Тесты на Selenide, которые запускают браузер на серверах TestMu AI. Как видите, настройка минимальная:

```java
Configuration.remote = "https://hub.lambdatest.com/wd/hub";
Configuration.browserCapabilities.setCapability("LT:Options", Map.of(
  "user", "unclebob",
  "accessKey", "0123456789001234567890"
));
```

Плюсы:
1. Позволяет запускать разные версии браузеров.

Минусы:
1. Некоторые фичи Selenide могут не работать (например, буфер обмена, прокси, скачивание файлов в папку).

## BrowserStack {#browserstack}

Рабочий пример: [selenide-examples/selenide-browserstack](https://github.com/selenide-examples/selenide-browserstack).
Сайт: [browserstack.com](https://www.browserstack.com/?utm_source=selenide&utm_medium=partnered).

Тесты на Selenide, которые запускают браузер на серверах BrowserStack. И снова настройка минимальная:

```java
Configuration.remote = "https://hub-cloud.browserstack.com/wd/hub";
Configuration.browserCapabilities.setCapability("bstack:options", Map.of(
  "userName", "unclebob",
  "accessKey", "0123456789001234567890"
));
```

Плюсы:
1. Позволяет запускать разные версии браузеров.

Минусы:
1. Некоторые фичи Selenide могут не работать (например, буфер обмена, прокси, скачивание файлов в папку).

## Sauce Labs {#sauce-labs}

Sauce Labs тоже запускает браузеры и мобильные приложения на своих серверах.

Рабочий пример: [selenide-examples/selenide-saucelabs](https://github.com/selenide-examples/selenide-saucelabs).
Сайт: [saucelabs.com](https://saucelabs.com/).

Плюсы:
1. Позволяет запускать разные версии браузеров.

Минусы:
1. Некоторые фичи Selenide могут не работать (например, буфер обмена, прокси).

## Moon {#moon}

Как Selenium Grid, но в докере (Kubernetes). Написан на Go, поэтому работает быстро и потребляет мало памяти.

Как использовать:

```xml
<dependency>
  <groupId>com.codeborne</groupId>
  <artifactId>selenide-moon</artifactId>
  <version>{{< param "current_version" >}}</version>
</dependency>
```

* [Исходники на GitHub](https://github.com/selenide/selenide/tree/main/modules/moon)
* [Рабочий пример](https://github.com/selenide/selenide/tree/main/modules/moon/src/test/java/it/moon)

Плюсы:
1. Поддерживается Selenide напрямую.
2. Поддерживает фичи Selenide, которые не обязательно работают в других облаках: буфер обмена, скачивание файлов.
3. Позволяет запускать разные версии браузеров.
4. Умеет записывать видео с тестов.

Минусы:
1. Поддерживаются только браузеры, способные работать в докере (Safari — нет).

## Selenoid {#selenoid}

Как Selenium Grid, но в докере. Написан на Go, поэтому работает быстро и потребляет мало памяти.

Как использовать:

```xml
<dependency>
  <groupId>com.codeborne</groupId>
  <artifactId>selenide-selenoid</artifactId>
  <version>{{< param "current_version" >}}</version>
</dependency>
```

* [Исходники на GitHub](https://github.com/selenide/selenide/tree/main/modules/selenoid)
* [Рабочий пример](https://github.com/selenide/selenide/tree/main/modules/selenoid/src/test/java/it/selenoid)

Плюсы:
1. Поддерживается Selenide напрямую.
2. Поддерживает фичи Selenide, которые не обязательно работают в других облаках: буфер обмена, скачивание файлов.
3. Позволяет запускать разные версии браузеров.
4. Умеет записывать видео с тестов.

Минусы:
1. Поддерживаются только браузеры, способные работать в докере (Safari — нет).

## Другие облачные провайдеры {#other}

Теоретически остальные облачные провайдеры должны интегрироваться так же легко.

Какие ещё провайдеры пробовали вы? Плюсы, минусы, подводные камни?
Расскажите и [поделитесь кодом](https://github.com/selenide/selenide/discussions).

И самое главное: _стоило ли оно того_?
Расскажите, какие проблемы решает для вас удалённый запуск браузера и ради чего стоило поступиться скоростью, удобством и некоторыми фичами.
