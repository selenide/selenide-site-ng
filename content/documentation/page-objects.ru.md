---
title: Page Objects
header: "Page Objects — это просто!"
description: "С Selenide пэдж обжекты получаются короткими и читаемыми. Никаких PageFactory, initElements и аннотаций: только ваша логика."
url: documentation/page-objects.html
group: guide
weight: 10
---

## Page Objects с Selenide

В мире тестирования очень популярен шаблон [Page Object](https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/).
Суть его в том, что для каждой страницы создаётся отдельный класс, _пэдж обжект_, который инкапсулирует логику работы с элементами этой страницы.
Считается, что так можно избежать дублирования локаторов в тестах.

А Selenide позволяет писать более короткие и читаемые пэдж обжекты. Вот как выглядит Page Object с Selenide:

```java
public class GoogleSearchPage {
  public GoogleResultsPage search(String query) {
    $(By.name("q")).setValue(query).pressEnter();
    return page(GoogleResultsPage.class);
  }
}

public class GoogleResultsPage {
  public ElementsCollection results() {
    return $$("#ires li.g");
  }
}
```

Как видите, никаких `PageFactory`, никаких `initElements` и прочего мусора.
Ваш пэдж обжект содержит только вашу логику.

А как выглядит тест? А вот так:

```java
GoogleSearchPage searchPage = open("/", GoogleSearchPage.class);
GoogleResultsPage resultsPage = searchPage.search("selenide");
resultsPage.results().shouldHave(size(10));
resultsPage.results().get(0).shouldHave(text("Selenide: Concise UI Tests in Java"));
```

Кто скажет, что это не просто?

Поскольку элементы Selenide ленивые, их можно хранить и в обычных полях. Искать их будут только в момент использования:

```java
public class LoginPage {
  private final SelenideElement username = $("#username");
  private final SelenideElement password = $("#password");

  public void loginAs(String user, String pass) {
    username.setValue(user);
    password.setValue(pass).pressEnter();
  }
}
```

## Классический вариант Page Object

Многим полюбился стиль, при котором на каждый элемент страницы создаётся отдельное поле с аннотацией.
У этого подхода есть недостатки, но если вам так хочется, Selenide позволяет делать и так:

```java
public class GoogleSearchPage {
  @FindBy(how = How.NAME, using = "q")
  private SelenideElement searchBox;

  public GoogleResultsPage search(String query) {
    searchBox.setValue(query).pressEnter();
    return page(GoogleResultsPage.class);
  }
}

public class GoogleResultsPage {
  @FindBy(how = How.CSS, using = "#ires li.g")
  public ElementsCollection results;
}
```

### Какие такие недостатки?

Один из недостатков «классического» варианта — он недостаточно динамичный.

Представьте страницу, на которой есть алфавит из 26 букв.
Вы действительно хотите объявить в пэдж обжекте **26 полей**, каждое с аннотацией `@FindBy`?

```java
class AlphabetPage {
  @FindBy(xpath = "//*[@letter='A']")
  WebElement a;

  @FindBy(xpath = "//*[@letter='B']")
  WebElement b;

  // 24 more elements ...
}
```

А что если пользователь может менять язык, а в разных языках разное количество букв?
Или погодите, не собираетесь ли вы создать 7164 пэдж обжекта, по одному на каждый язык? :)
Ах да, есть же кодогенерация, Lombok и процессинг аннотаций. Давайте, пусть ваше CV разбухнет.
Ещё AI попросите написать эти сотни пэдж обжектов...

**Или вы всё-таки предпочитаете один короткий метод?**

```java
public void pickLetter(char letter) {
  $(by("letter", String.valueOf(letter))).click();
}
```

## И напоследок про ООП

Напомню, что изначальный смысл пэдж обжектов состоял в том, чтобы инкапсулировать (то есть _прятать_!) логику работы с элементами страницы.
Тесты не должны ничего знать об элементах, локаторах и XPath. Вместо этого они должны вызывать методы пэдж обжекта.
Так что если уж вы объявляете поля для элементов, пусть они будут _приватными_!

Методы публичные, поля приватные.

Иначе зачем весь этот ООП?
