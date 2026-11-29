---
title: Почему Selenide
menu:
  main:
    weight: 1
---

<div class="hero">
<div class="container">
<div class="row">
<div class="hero-info col-md-12">
<h1 class="hero-header">Почему Selenide?</h1>
<p class="text-gray-chateau col-md-7">
<span class="small">
Selenide предлагает высокоуровнеый язык для автотестов на базе низкоуровневого Selenium API,
чтобы вы могли сосредоточиться на тестовой логике и не беспокоиться о технических деталях.
</span>
</p>
</div>
</div>
<div class="row mt-0">
<div class="col-xs-12 col-lg-6">
<a href="#" class="button_jumdotron js_scroll_button" data-target="#line2">
<img src="/img/group.svg" alt="Features" class="button_jumdotron-icon">
<span class="button_jumdotron-text">
<span class="button_jumdotron-header">Возможности для написания тестов</span>
<span class="button_jumdotron-view">Заценить</span>
</span>
</a>
</div>
<div class="col-xs-12 col-lg-6">
<a href="#" class="button_jumdotron js_scroll_button" data-target="#line3">
<img src="/img/group.svg" alt="Features" class="button_jumdotron-icon">
<span class="button_jumdotron-text">
<span class="button_jumdotron-header">Возможности для отчётов и отладки</span>
<span class="button_jumdotron-view">Заценить</span>
</span>
</a>
</div>
</div>
</div>
</div>


<div id="line1" class="bottom-reveal row text-center py-4 mb-4">
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-1.svg" alt="">
</div>
<h4>Лаконичный и читабельный</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-2.svg" alt="">
</div>
<h4>Решение, ориентированное на тесты</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-3.svg" alt="">
</div>
<h4>Легко начать</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-4.svg" alt="">
</div>
<h4>Растущее коммьюнити</h4>
</div>
</div>

<!--
<div id="line2" class="bottom-reveal row text-center py-4 mb-4">
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-5.svg" alt="">
</div>
<h4>Умные ожидания</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-6.svg" alt="">
</div>
<h4>Низкоуглеводный синтаксический сахар</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-7.svg" alt="">
</div>
<h4>Мощные возможности для поиска элементов</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-8.svg" alt="">
</div>
<h4>Ленивая загрузка элементов</h4>
</div>
</div>

<div class="bottom-reveal row text-center py-4 mb-4">
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-9.svg" alt="">
</div>
<h4>Скриншоты</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-10.svg" alt="">
</div>
<h4>Полезные сообщения об ошибках</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-11.svg" alt="">
</div>
<h4>Софт ассерты</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-12.svg" alt="">
</div>
<h4>Информация о среде</h4>
</div>
</div>
-->

<div class="bottom-reveal row py-7">
<div class="col-xs-12">
<h3>Пример теста</h3>
<div class="mb-5">

```java
@Test
public void userCanLogin() {
  open("http://example.com/login");
  $(byName("user.name")).setValue("johny");
  $("#submit").click();
  $(".loading_progress").should(disappear); // Ждём, пока элемент пропадёт
  $("#username").shouldHave(text("Hello, Johny!")); // Ждём, пока появится нужный текст
}
```

</div>
</div>
</div>

<div class="bottom-reveal full-width bg-alabaster py-7">
<div class="container">
<div class="row">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_1.png" srcset="/img/illustrations_1@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12">
<h3>Просто сфокусируйся на бизнес-логике и позволь Селениду заняться остальным!</h3>
<p class="mb-5">Тебе не нужно думать, как инициализировать WebDriver, закрыть браузер, разбираться с таймаутами и StaleElementExceptions.</p>
<p class="mb-5">Пиши простые и легко читаемые PageObject'ы без необходимости дёргать PageFactory и прочего бойлерплейта.</p>
<p class="mb-5">Сэкономь время на отладке тестов. Селенид сам снимет скриншот, сохранит html-код страницы и сформирует сообщение об ошибке, в котором всё сразу будет понятно.</p>
<p class="text-gray-chateau small">Больше информации здесь: </p>
{{< social >}}
</div>
</div>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_4.png" srcset="/img/illustrations_4@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12 first-lg">
<h3>Лёгкий старт</h3>
<p class="mb-5">Начать использовать Селенид очень просто. Не нужно читать тонны документации.</p>
<a href="#" class="button button-mobile-wide">
Погнали!
</a>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_4.png" srcset="/img/illustrations_4@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12 first-lg">
<h3>Сколько людей использует Селенид?</h3>
<p class="mb-5">
Статистика скачиваний за последний год:
</p>
<p class="mb-5">
<img class="mw-90 mb-6 mb-lg-0" src="/img/selenide.downloads.png">
</p>
</div>
</div>

<div class="bottom-reveal full-width bg-alabaster py-7">
<div class="container">
<div class="row">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/bitmap-copy.png" srcset="/img/bitmap-copy@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12">
<p class="font-weight-semibold">Introductional text</p>
<h3><span class="text-heliotropepink block-on-mobile">Very bright and funny slogan</h3>
<p>We are proud, very proud, we don't know yet why</p>
<p class="mb-5">Try to push the button, perhaps you win some prize</p>
<a href="#" class="button button-mobile-wide">
Button
</a>
</div>
</div>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_3.png" srcset="/img/illustrations_3@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12 first-lg">
<h3>Do you want to talk about it?</h3>
<p class="mb-5">Where You can ask question or discuss any topic about Selenide in English:</p>
<a href="#" class="button button-mobile-wide">
Google group
</a>
<a href="#" class="button button-mobile-wide">
Email
</a>
</div>
</div>

<div class="full-width bg-alabaster py-7 bottom-reveal text-center">
<div class="container">
<div class="row">
<div class="col-xs-12">
<h3>Testimonials</h3>
</div>
</div>
<div class="row">
<div class="col-xs-12 col-md-10 col-md-offset-1 col-md-offset-1">

<div class="testimonials">
<div class="js-slider testimonials-slider">
<div class="testimonials-item px-md-7">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
"Selenide is really nice and capable tool for writing functional/acceptance tests for your browser-based UI. I encourage you to check Selenide out and give it a try."
</blockquote>
<p class="testimonials-author small text-right text-gray-chateau">
KAUR MÄTAS,
<br>
LiveRebel engineer at ZeroTurnaround
</p>
</div>
<div class="testimonials-item px-md-7">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
"Selenide is really nice and capable tool for writing functional/acceptance tests for your browser-based UI. I encourage you to check Selenide out and give it a try."
</blockquote>
<p class="testimonials-author small text-right text-gray-chateau">
KAUR MÄTAS,
<br>
LiveRebel engineer at ZeroTurnaround
</p>
</div>
<div class="testimonials-item px-md-7">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
"Selenide is really nice and capable tool for writing functional/acceptance tests for your browser-based UI. I encourage you to check Selenide out and give it a try."
</blockquote>
<p class="testimonials-author small text-right text-gray-chateau">
KAUR MÄTAS,
<br>
LiveRebel engineer at ZeroTurnaround
</p>
</div>
<div class="testimonials-item px-md-7">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
"Selenide is really nice and capable tool for writing functional/acceptance tests for your browser-based UI. I encourage you to check Selenide out and give it a try."
</blockquote>
<p class="testimonials-author small text-right text-gray-chateau">
KAUR MÄTAS,
<br>
LiveRebel engineer at ZeroTurnaround
</p>
</div>
</div>
</div>
</div>
</div>
</div>
</div>

<div class="bg-baltic-sea bottom-reveal full-width text-center py-5">
<div class="container">
<div class="row middle-xs py-1">
<div class="text-sm-left col-xs-12 col-sm-6 col-md-8">
<h2 class="mb-1 text-white">Try Selenide</h2>
<p class="text-jumbo my-1">
<span class="block-on-tablet">
Already using Selenide?
</span>
<a class="text-heliotropepink font-weight-semibold" href="#">Selenide for profesionals</a>
</p>
</div>
<div class="col-xs-12  col-sm-6 col-md-4 text-sm-right">
<a href="#" class="button button-mobile-wide">
Quick Start
</a>
</div>
</div>
</div>
</div>
