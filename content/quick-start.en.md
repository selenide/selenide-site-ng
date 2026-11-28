---
title: Quick Start
menu:
  main:
    weight: 2
---

<div class="hero">
<div class="container">
<div class="row middle-xs">
<div class="hero-info col-xs-12 col-md-6 col-lg-5">
<p class="hero-version">
<span class="yellow-mark">NEW</span>
Released Selenide {{< param "current_version" >}}</p>
<h1 class="hero-header">Quick Start</h1>
<div class="hero-text">
<p class="text-gray-chateau">
<span class="small">
It's extremely easy to start using Selenide. Definitely not a rocket science.
</span>
</p>
<p class="text-gray-chateau mb-4 mb-md-7 ">
<span class="small">
Here is the quick start guide to get you started.
</span>
</p>
<a target="_blank" href="https://vimeo.com/107647158" class="small paragraph button_play_link is-white">
<span class="button_play_link-icon"></span>
How to write UI test in 10 minutes
</a>
</div>
</div>
<div class="col-xs-12 col-md-6 col-lg-5 col-lg-offset-2 text-center">
<img src="/img/illustrations_2.png" srcset="/img/illustrations_2@2x.png 2x">
</div>
</div>
</div>
</div>

<div class="row">
<div class="col-xs-12">

<div class="tabs">
<div class="tabs-header">
<a href="#tab-1" class="js_tabs_link tabs-link is-active">For <strong>Maven</strong> users:</a>
<a href="#tab-2" class="js_tabs_link tabs-link">For <strong>Gradle</strong> users:</a>
</div>

<div id="tab-1" class="js_tabs_content tabs-content is-active">
<div class="mb-6 mb-md-8">

```xml
<dependency>
  <groupId>com.codeborne</groupId>
  <artifactId>selenide</artifactId>
  <version>{{< param "current_version" >}}</version>
  <scope>test</scope>
</dependency>
```

</div>
</div>
<div id="tab-2" class="js_tabs_content tabs-content">
<h2>Tab - 2</h2>
</div>
</div>
</div>
</div>
<div class="row">
<div class="col-xs-12">
<h2 class="font-weight-semibold strip_header">
<img class="strip_header-icon" src="/img/icon-3.svg" alt=""> Start writing test
</h2>

<ul class="dotted_list">
<li>Import required classes:</li>
</ul>
<div class="mb-5">

```java
import static com.codeborne.selenide.Selenide.*;
import static com.codeborne.selenide.Condition.*;
import static com.codeborne.selenide.Selectors.*;
```

</div>

<ul class="dotted_list">
<li>and write test:</li>
</ul>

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

<h2 class="mb-4">🤟 Ready! </h2>

<div class="bd_call_out">
<img class="bd_call_out-icon" src="/img/comment-solid.svg">
You can choose any testing framework you prefer: JUnit, TestNG, Cucumber, ScalaTest, JBehave - whatever.
Run as a usual tests. You can run from IDE, or as an ANT script, or “mvn test”. You don’t need to change anything in your process.
</div>




<div class="separator mb-lg-6"></div>

<h2>
Do you want to see a working example?
</h2>

<p class="mb-3">
We created <a href="#" class="text-heliotropepink font-weight-bold nounderline">Selenide examples</a> group on github with examples of using Selenide:
</p>

<ul class="dotted_list mb-4">
<li>
for testing <a href="#" class="text-heliotropepink font-weight-bold nounderline">Gmail,</a>
</li>
<li>
for testing 
<a href="#" class="text-heliotropepink font-weight-bold nounderline">Google search.</a>
</li>
<li>
for testing real 
<a href="#" class="text-heliotropepink font-weight-bold nounderline">internet-bank</a>
</li>
<li>
for testing real 
<a href="#" class="text-heliotropepink font-weight-bold nounderline">internet-bank</a>
</li>
</ul>

<h2 class="mb-4">Share your examples!</h2>

<p class="mb-4">If you have any examples of Selenide usage, feel free to share them with us!</p>

</div>
</div>

<div class="row">
<div class="col-xs-12 col-md-10 col-md-offset-1  col-lg-8 col-lg-offset-2">
<img class="rounded" src="/img/macos_sierra_2-wallpaper-1152x720.jpg">
</div>
</div>

<div class="row">
<div class="col-xs-12">
<div class="separator"></div>
</div>
</div>
