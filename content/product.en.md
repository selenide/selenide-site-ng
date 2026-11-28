---
title: Product
menu:
  main:
    weight: 1
---

<div class="hero">
<div class="container">
<div class="row">
<div class="hero-info col-md-12">
<h1 class="hero-header">Why Selenide?</h1>
<p class="text-gray-chateau col-md-7">
<span class="small">
Selenide leverages low-level Selenium API to let you focus on test logic and not bother with technical details.
</span>
</p>
</div>
</div>
<div class="row mt-0">
<div class="col-xs-12 col-lg-6">
<a href="#" class="button_jumdotron js_scroll_button" data-target="#line2">
<img src="/img/group.svg" alt="Features" class="button_jumdotron-icon">
<span class="button_jumdotron-text">
<span class="button_jumdotron-header">Features for Test Writing</span>
<span class="button_jumdotron-view">View</span>
</span>
</a>
</div>
<div class="col-xs-12 col-lg-6">
<a href="#" class="button_jumdotron js_scroll_button" data-target="#line3">
<img src="/img/group.svg" alt="Features" class="button_jumdotron-icon">
<span class="button_jumdotron-text">
<span class="button_jumdotron-header">Features for Test Reporting and Debugging</span>
<span class="button_jumdotron-view">View</span>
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
<h4>Concise and human-readable</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-2.svg" alt="">
</div>
<h4>Focused solution for testing</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-3.svg" alt="">
</div>
<h4>Easy to start</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-4.svg" alt="">
</div>
<h4>Growing community</h4>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-xs-12">
<h3>Example of a test</h3>
<div class="mb-5">

```java
@Test
public void userCanLogin() {
  open("http://example.com/login");
  $(byName("user.name")).setValue("johny");
  $("#submit").click();
  $(".loading_progress").should(disappear); // Waits until element disappears
  $("#username").shouldHave(text("Hello, Johny!")); // Waits until element's text is displayed 
}
```

</div>
</div>
</div>


<div class="bottom-reveal full-width bg-alabaster py-8">
<div class="container">
<div class="row">
<div class="col-lg-6 col-xs-12 text-center">
<div class="image_wave_wrap is-left">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_1.png" srcset="/img/illustrations_1@2x.png 2x">
</div>
</div>
<div class="col-lg-6 col-xs-12">
<h3>Just focus on your test logic and let Selenide do the rest!</h3>
<p class="mb-5">You don't need to think how to initialize WebDriver, shutdown browser, handle timeouts and StaleElement Exceptions.</p>
<p class="mb-5">Write simple readable PageObjects without need for annotations and PageFactory.</p>
<p class="mb-5">Save time debugging your tests. Just look up the screenshots, read the error messages hints, analyze the actual page sources.</p>
<p class="text-gray-chateau">
<span class="small">
You can find more info here
</span>
</p>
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
<h3>Quick Start</h3>
<p class="mb-5">It's extremely easy to start using Selenide. Definitely not a rocket science.</p>
<a href="{{< ref "quick-start" >}}" class="button button-mobile-wide">
Quick Start
</a>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_4.png" srcset="/img/illustrations_4@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12 first-lg">
<h3>How many people are using Selenide?</h3>
<p class="mb-5">
Downloads statistics for last year:
</p>
<p class="mb-5">
<img class="mw-90 mb-6 mb-lg-0" src="/img/selenide.downloads.png">
</p>
</div>
</div>



<div id="line2" class="bottom-reveal row text-center py-4 mb-4">
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-5.svg" alt="">
</div>
<h4>Smart "zero-code" waiting</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-6.svg" alt="">
</div>
<h4>Useful syntax sugar methods</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-7.svg" alt="">
</div>
<h4>Rich library for locating of elements</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-8.svg" alt="">
</div>
<h4>Lazy locating of elements</h4>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_4.png" srcset="/img/illustrations_4@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12 first-lg">
<h3>Code sample smart waiting</h3>
<p class="mb-5">---code as example ---</p>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_4.png" srcset="/img/illustrations_4@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12 first-lg">
<h3>Code sample syntax sugar</h3>
<p class="mb-5">---code as example ---</p>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_4.png" srcset="/img/illustrations_4@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12 first-lg">
<h3>Code sample locators</h3>
<p class="mb-5">---code as example ---</p>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_4.png" srcset="/img/illustrations_4@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12 first-lg">
<h3>Code sample lazy location</h3>
<p class="mb-5">---code as example ---</p>
</div>
</div>


<div id="line3" class="bottom-reveal row text-center py-4 mb-4">
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-9.svg" alt="">
</div>
<h4>Screenshots and page source</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-10.svg" alt="">
</div>
<h4>Helpful error texts</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-11.svg" alt="">
</div>
<h4>Soft assertion mode</h4>
</div>
<div class="col-xs-12 col-sm-6 col-md-3 mb-4">
<div class="mb-4">
<img src="/img/icon-12.svg" alt="">
</div>
<h4>Environment information</h4>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_4.png" srcset="/img/illustrations_4@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12 first-lg">
<h3>Sample output - screenshot and page source</h3>
<p class="mb-5">---output as example ---</p>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_4.png" srcset="/img/illustrations_4@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12 first-lg">
<h3>Sample output - error texts</h3>
<p class="mb-5">---output as example ---</p>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_4.png" srcset="/img/illustrations_4@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12 first-lg">
<h3>Sample  - soft assertions</h3>
<p class="mb-5">--- example code &amp; output ---</p>
</div>
</div>

<div class="bottom-reveal row py-7">
<div class="col-lg-6 col-xs-12 text-center">
<img class="mw-90 mb-6 mb-lg-0" src="/img/illustrations_4.png" srcset="/img/illustrations_4@2x.png 2x">
</div>
<div class="col-lg-6 col-xs-12 first-lg">
<h3>Sample output - environment infos </h3>
<p class="mb-5">---output as example ---</p>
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
Gitter
</a>
<a href="#" class="button button-mobile-wide">
Slack Chat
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
<div class="testimonials-item px-md-8">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
"Selenide is really nice and capable tool for writing functional/acceptance tests for your browser-based UI. I encourage you to check Selenide out and give it a try."
</blockquote>
<p class="testimonials-author text-right text-gray-chateau">
span
KAUR MÄTAS,
<br>
LiveRebel engineer at ZeroTurnaround
</p>
</div>
<div class="testimonials-item px-md-8">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
"Selenide is really nice and capable tool for writing functional/acceptance tests for your browser-based UI. I encourage you to check Selenide out and give it a try."
</blockquote>
<p class="testimonials-author text-right text-gray-chateau">
KAUR MÄTAS,
<br>
LiveRebel engineer at ZeroTurnaround
</p>
</div>
<div class="testimonials-item px-md-8">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
"Selenide is really nice and capable tool for writing functional/acceptance tests for your browser-based UI. I encourage you to check Selenide out and give it a try."
</blockquote>
<p class="testimonials-author text-right text-gray-chateau">
KAUR MÄTAS,
<br>
LiveRebel engineer at ZeroTurnaround
</p>
</div>
<div class="testimonials-item px-md-8">
<blockquote class="mb-5 testimonials-text paragraph text-left font-italic font-weight-semibold text-dark">
"Selenide is really nice and capable tool for writing functional/acceptance tests for your browser-based UI. I encourage you to check Selenide out and give it a try."
</blockquote>
<p class="testimonials-author text-right text-gray-chateau">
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
