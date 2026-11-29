---
title: Документация
linkTitle: Selenide API
header: "Плохой софт не имеет документации. Отличный софт в ней не нуждается."
description: "Selenide настолько прост, что вам не придётся читать тонны документации. Весь API — это три вещи: открыть страницу, найти элемент, совершить действие или проверку. А здесь — справка по всему остальному."
url: documentation.html
outputs: [html]
menu:
  main:
    name: Документация
    weight: 3
---

## Три простых шага

1. Открыть страницу: `open(url)`
2. Найти элемент и совершить действие: `$(selector).click()`
3. Проверить условие: `$(selector).shouldHave(text("..."))`

```java
open("/login");
$("#submit").click();
$(".message").shouldHave(text("Hello"));
```

Вот и всё. Дальше — только подробности.

## Используйте мощь IDE

Весь Selenide API состоит из небольшого числа классов. Предлагаем прекратить читать, открыть IDE и просто начать печатать.

Наберите `$(selector).` — и IDE предложит всё, что можно сделать с элементом:

<img class="docs-img" src="/img/docs/ide-just-start-typing.png" alt="Selenide API: просто начните печатать в IDE">

IDE лучше любой документации, как и ваш AI-ассистент: API Selenide маленький и стабильный, поэтому модели пишут на нём хорошо.

## Справочник Selenide API

Полный справочник — в [Selenide javadoc](https://selenide.org/javadoc/current/).
Экскурсию по тому, как Selenide устроен внутри, можно найти на [Selenide DeepWiki](https://deepwiki.com/selenide/selenide).
Ниже — классы, которые вам понадобятся чаще всего.

### com.codeborne.selenide.Selenide

[source](https://github.com/selenide/selenide/blob/main/statics/src/main/java/com/codeborne/selenide/Selenide.java) · [javadoc](https://selenide.org/javadoc/current/com/codeborne/selenide/Selenide.html)

Ядро библиотеки. Основные методы — `open`, `$` и `$$`. Для читаемости импортируйте их статически: `import static com.codeborne.selenide.Selenide.*`.

* `open(String url)` открывает браузер (если он ещё не открыт) и загружает URL.
* `$(String cssSelector)` возвращает `SelenideElement` — первый элемент на странице, подходящий под CSS-селектор.
* `$(By)` делает то же самое для любого локатора `By`.
* `$$(String cssSelector)` возвращает `ElementsCollection` — все элементы, подходящие под CSS-селектор.
* `$$(By)` делает то же самое для любого локатора `By`.

В Kotlin, где `$` неудобен, используйте синонимы `element()` и `elements()`.

Получив `SelenideElement` с помощью `$`, вы можете совершить с ним действие:

```java
$(byText("Sign in")).click();
```

или даже несколько действий сразу:

```java
$(byName("password")).setValue("qwerty").pressEnter();
```

либо проверить условие:

```java
$(".welcome-message").shouldHave(text("Welcome, user!"));
```

«Два доллара» `$$` удобны, когда нужный элемент — один из группы однотипных. Например, вместо

```java
$(byXpath("//*[@id='search-results']//a[contains(text(),'selenide.org')]")).click();
```

можно написать более читаемый вариант:

```java
$$("#search-results a").findBy(text("selenide.org")).click();
```

Большинство операций над элементами, полученными через `$` и `$$`, автоматически ждут столько, сколько нужно по контексту. Поэтому в большинстве случаев об ожиданиях можно вообще не думать, даже на очень динамичных страницах.

Не стесняйтесь искать другие методы в классе `Selenide`: наберите в IDE `Selenide.` и посмотрите подсказки. Вот лишь несколько примеров:
[sleep()](https://selenide.org/javadoc/current/com/codeborne/selenide/Selenide.html#sleep(long)),
[refresh()](https://selenide.org/javadoc/current/com/codeborne/selenide/Selenide.html#refresh()),
[title()](https://selenide.org/javadoc/current/com/codeborne/selenide/Selenide.html#title()),
[executeJavaScript(String jsCode, Object... arguments)](https://selenide.org/javadoc/current/com/codeborne/selenide/Selenide.html#executeJavaScript(java.lang.String,java.lang.Object...)).

### com.codeborne.selenide.SelenideElement

[source](https://github.com/selenide/selenide/blob/main/src/main/java/com/codeborne/selenide/SelenideElement.java) · [javadoc](https://selenide.org/javadoc/current/com/codeborne/selenide/SelenideElement.html)

`SelenideElement` описывает элемент на странице. Обычно его получают с помощью `$`. Он ленивый: Selenide ищет элемент, только когда вы его используете, и ищет заново, если страница изменилась.

#### Поиск внутренних элементов

* `find(String cssSelector)` / `$(String cssSelector)`
* `find(By)` / `$(By)`
* `findAll(String cssSelector)` / `$$(String cssSelector)`
* `findAll(By)` / `$$(By)`

`$` и `$$` — просто короткие синонимы для `find` и `findAll`. С их помощью можно шаг за шагом строить цепочку локаторов:

```java
$("#header").find("#menu").findAll(".item");
```

#### Проверки (assertions)

* `should(Condition)` / `shouldBe(Condition)` / `shouldHave(Condition)`
* `shouldNot(Condition)` / `shouldNotBe(Condition)` / `shouldNotHave(Condition)`

Выбирайте тот синоним, с которым строка кода читается как обычная английская фраза:

```java
$("input").should(exist);
$("input").shouldBe(visible);
$("input").shouldHave(exactText("Some text"));
```

Проверки играют в Selenide роль явных ожиданий (explicit waits). Они **ждут**, пока условие (`visible`, `enabled`, `text("some text")`) не выполнится или не истечёт таймаут. Таймаут задаётся в `Configuration.timeout`, по умолчанию 4000 мс.
Проверку можно поставить перед действием, чтобы дождаться нужного состояния: `$("#submit").shouldBe(enabled).click();`

Можно задать таймаут и для отдельной проверки:

```java
$("input").shouldBe(visible, Duration.ofSeconds(30));
```

#### Действия

* `click()`, `doubleClick()`, `contextClick()`, `hover()`
* `setValue(String)` / `val(String)`, `append(String)`, `clear()`
* `pressEnter()`, `pressEscape()`, `pressTab()`, `press(Keys...)`
* `selectOption(String)`, `selectOptionByValue(String)`, `selectRadio(String value)`, `setSelected(boolean)`
* `dragAndDrop(to("#target"))`, `scrollTo()`, `scrollIntoView(...)`
* …

Большинство действий возвращают тот же `SelenideElement`, поэтому их можно объединять в цепочки: `$("#edit").setValue("text").pressEnter();`

#### Получение состояния и атрибутов

* `getValue()` / `val()`
* `attr(String)`, `data(String)`
* `text()`: видимый текст на странице
* `innerText()`: текст элемента в DOM
* `getSelectedOption()`, `getSelectedOptionText()`, `getSelectedOptionValue()`
* `isDisplayed()`: false, если элемент невидим или его нет в DOM, иначе true
* `exists()`: true, если элемент есть в DOM, иначе false

#### Другие полезные методы

* `uploadFromClasspath(String fileName)`, `uploadFile(File...)`
* `download()`: скачивает файл и возвращает его
* `screenshot()`: делает скриншот только этого элемента
* `toWebElement()`: отдаёт «голый» селениумовский `WebElement`

### com.codeborne.selenide.Condition

[source](https://github.com/selenide/selenide/blob/main/src/main/java/com/codeborne/selenide/Condition.java) · [javadoc](https://selenide.org/javadoc/current/com/codeborne/selenide/Condition.html)

Условия используются в проверках `should` / `shouldNot`. Импортируйте их статически, чтобы код оставался читаемым:

| Условие | Пример |
|---|---|
| `visible` / `appear` | `$("input").shouldBe(visible)` |
| `exist` | элемент есть в DOM, возможно, невидимый |
| `hidden` / `disappear` | `$(".spinner").should(disappear)` |
| `enabled` / `disabled` | `$("#submit").shouldBe(enabled)` |
| `interactable`, `clickable`, `editable` | `$("#name").shouldBe(editable)` |
| `checked`, `selected`, `focused`, `readonly`, `empty` | `$("h2").shouldBe(empty)` |
| `text(String)` | подстрока: `$("h1").shouldHave(text("Hello"))` |
| `exactText(String)` | весь текст целиком |
| `textCaseSensitive(String)`, `exactTextCaseSensitive(String)` | |
| `matchText(String regex)` | `$("#id").shouldHave(matchText("\\d+"))` |
| `value(String)`, `name(String)`, `id(String)`, `type(String)` | `$("input").shouldHave(value("John"))` |
| `attribute(name)`, `attribute(name, value)` | `$("#input").shouldHave(attribute("required"))` |
| `cssClass(String)` | `$("#list li").shouldHave(cssClass("checked"))` |

### com.codeborne.selenide.Selectors

[source](https://github.com/selenide/selenide/blob/main/src/main/java/com/codeborne/selenide/Selectors.java) · [javadoc](https://selenide.org/javadoc/current/com/codeborne/selenide/Selectors.html)

Селекторы `By`, которых нет в стандартном Selenium WebDriver: поиск элементов по тексту, атрибутам, лейблам или внутри shadow DOM.

* `byText` ищет элемент по точному тексту, `withText` — по подстроке.
* `byLabel` ищет поле ввода по тексту его лейбла.
* `byPlaceholder`, `byTitle`, `byValue`, `byAltText` ищут элементы по соответствующим атрибутам.
* `byTestId` ищет элемент по атрибуту `data-test-id`.
* `by(attributeName, attributeValue)` ищет элемент по любому атрибуту.
* `shadowCss(selector, shadowHost)` ищет элемент внутри shadow DOM.
* `byXpath`, `byId`, `byName`, `byClassName`… — для всего остального.

```java
$(byText("Login")).shouldBe(visible);
$(byLabel("Email")).setValue("john@example.com");
$(By.xpath("//div[text()='Login']")).shouldBe(visible);  // можно использовать любой org.openqa.selenium.By
$(byXpath("//div[text()='Login']")).shouldBe(visible);   // или его аналог из Selectors
```

### com.codeborne.selenide.ElementsCollection

[source](https://github.com/selenide/selenide/blob/main/src/main/java/com/codeborne/selenide/ElementsCollection.java) · [javadoc](https://selenide.org/javadoc/current/com/codeborne/selenide/ElementsCollection.html)

Коллекция всех элементов, подходящих под локатор. Обычно её получают с помощью `$$`.

#### Проверки

* `shouldBe`, например `$$(".errors").shouldBe(empty)`
* `shouldHave`, например `$$("#mytable tbody tr").shouldHave(size(2))`

Проверки коллекций тоже ждут, пока условие (`size(2)`, `empty`, `texts("a", "b", "c")`) не выполнится или не истечёт `Configuration.timeout`.

#### Получение состояния

* `size()`, `isEmpty()`
* `texts()`: видимые тексты всех элементов, например `["a", "", "c"]` для `<li>a</li><li hidden>b</li><li>c</li>`

#### Выборка элементов

* `filterBy(Condition)` возвращает только элементы, удовлетворяющие условию, например `$$("#multirowTable tr").filterBy(text("Norris"))`
* `excludeWith(Condition)` делает наоборот, например `$$("#multirowTable tr").excludeWith(text("Chuck"))`
* `get(int)` возвращает n-й элемент как `SelenideElement`
* `first()`, `last()`
* `findBy(Condition)` возвращает первый элемент, удовлетворяющий условию

### com.codeborne.selenide.CollectionCondition

[source](https://github.com/selenide/selenide/blob/main/src/main/java/com/codeborne/selenide/CollectionCondition.java) · [javadoc](https://selenide.org/javadoc/current/com/codeborne/selenide/CollectionCondition.html)

Условия для проверок `ElementsCollection`. Их тоже импортируйте статически.

* `empty`, например `$$("#list li").shouldBe(empty)`
* `size(int)`, например `$$("#list li").shouldHave(size(10))`
* `sizeGreaterThan(int)`, `sizeGreaterThanOrEqual(int)`, `sizeLessThan(int)`, `sizeLessThanOrEqual(int)`, `sizeNotEqual(int)`
* `texts(String...)`: подстроки, `exactTexts(String...)`: тексты целиком, `textsInAnyOrder(String...)`
* `itemWithText(String)`, `allMatch(...)`, `anyMatch(...)`, `noneMatch(...)`, `attributes(...)`

### com.codeborne.selenide.WebDriverRunner

[source](https://github.com/selenide/selenide/blob/main/statics/src/main/java/com/codeborne/selenide/WebDriverRunner.java) · [javadoc](https://selenide.org/javadoc/current/com/codeborne/selenide/WebDriverRunner.html)

Методы для управления браузером:

* `isChrome()`, `isFirefox()`, `isHeadless()`
* `url()` возвращает текущий URL
* `source()` возвращает HTML-код текущей страницы
* `getWebDriver()` возвращает объект `WebDriver` (созданный Selenide или установленный вами), так что «чистый» Selenium API всегда под рукой
* `setWebDriver(WebDriver)` указывает Selenide использовать драйвер, который вы создали сами. С этого момента закрывать его — ваша забота (например, `getWebDriver().quit()`).

### com.codeborne.selenide.Configuration

[source](https://github.com/selenide/selenide/blob/main/statics/src/main/java/com/codeborne/selenide/Configuration.java) · [javadoc](https://selenide.org/javadoc/current/com/codeborne/selenide/Configuration.html)

Настройки ваших Selenide-тестов, например:

* `timeout`: сколько ждут проверки и действия, в миллисекундах. По умолчанию 4000; поменять можно, например, так: `Configuration.timeout = 6000;`
* `browser`: `"chrome"`, `"firefox"`, `"edge"`, `"safari"`
* `headless`
* `baseUrl`
* `remote`: URL Selenium Grid или облачного провайдера
* `reportsFolder`
* …

Любую настройку можно передать и как system property, что удобно на CI: `-Dselenide.baseUrl=https://staging-server.com/start`.
Или положить их в `src/test/resources/selenide.properties`. Подробности — в [FAQ]({{< ref "faq" >}}#settings).
