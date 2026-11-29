---
url: ai.html
title: AI & Agents
description: "Selenide MCP and Selenide CLI give AI agents (Claude Code, GitHub Copilot, Cursor, OpenAI Codex, Gemini CLI) a real browser with smart waits, and turn what they do into clean Selenide Java tests."
menu:
  main:
    weight: 4
---

<div class="hero hero-page">
<div class="container">
<p class="eyebrow eyebrow-light">AI &amp; Agents</p>
<h1 class="hero-header">Give your AI agent a real browser.<br><span class="hero-header-accent">Get real Selenide tests back.</span></h1>
<p class="hero-lead">
<strong>Selenide MCP</strong> and <strong>Selenide CLI</strong> let your coding agent open pages, click, type and verify results in a real browser, with Selenide's smart waits built in.
When it's done, you get clean Java tests you can review and commit.
</p>
<div class="hero-actions">
<a href="#setup" class="button button-mobile-wide">Set up in one minute</a>
<a href="https://registry.modelcontextprotocol.io/?q=selenide" class="button button-ghost button-mobile-wide">View in the MCP Registry &rarr;</a>
</div>
<p class="agent-list">Works with Claude Code &middot; GitHub Copilot &middot; Cursor &middot; OpenAI Codex &middot; Gemini CLI &middot; Claude Desktop &middot; any MCP-compatible agent</p>
</div>
</div>

<section class="section">
<p class="eyebrow">Why Selenide for AI</p>
<h2 class="section-title">The best language for AI-written UI tests is the one with the least room for mistakes.</h2>
<div class="feature-grid">
<div class="feature-card">
<code class="feature-kicker">4 lines, not 17</code>
<h3>Fewer tokens, fewer mistakes</h3>
<p>A Selenide test is a quarter the length of plain Selenium. Your agent writes less, you review less, and there's less code for anything to go wrong in.</p>
</div>
<div class="feature-card">
<code class="feature-kicker">no Thread.sleep()</code>
<h3>Waits are not the agent's job</h3>
<p>Missing or hard-coded waits are the most common bug in generated UI tests. Selenide waits automatically in every check and every action, which removes that whole class of bugs.</p>
</div>
<div class="feature-card">
<code class="feature-kicker">since 2011</code>
<h3>Models already know it</h3>
<p>Fifteen years of a stable API, open source code, docs and blog posts mean today's models have seen plenty of Selenide. They write it fluently from the first prompt.</p>
</div>
<div class="feature-card">
<code class="feature-kicker">expected &middot; actual &middot; screenshot</code>
<h3>Failures an agent can fix</h3>
<p>Selenide's error messages say exactly what was expected and what was found. Agents use that to fix a broken test on their own, without guessing.</p>
</div>
</div>
</section>

<section class="section section-alt full-width">
<div class="container">
<p class="eyebrow">Two ways to plug in</p>
<h2 class="section-title">MCP for your IDE. CLI for your terminal. Same Selenide underneath.</h2>
<div class="tool-cards">
<div class="tool-card">
<p class="tool-badge">Selenide MCP</p>
<h3>A browser toolbox for any MCP client</h3>
<p class="tool-best">Best for Cursor, Copilot in VS Code, Claude Desktop and Claude Code.</p>
<ul class="check-list">
<li><strong>35 browser tools:</strong> navigate, click, fill forms, wait, tabs, frames, dialogs, file uploads, screenshots and DOM snapshots.</li>
<li><strong>Network and console:</strong> inspect requests through the Selenide proxy and read the browser console.</li>
<li><strong>Code generation:</strong> ranked locators and page object skeletons for the current page (with <code>--caps=codegen</code>).</li>
<li>Listed in the <a href="https://registry.modelcontextprotocol.io/?q=selenide">Official MCP Registry</a> as <code>org.selenide/mcp</code>.</li>
</ul>

```bash
npx @selenide/mcp
```

<p><a class="link-arrow" href="{{< ref "mcp" >}}">Selenide MCP docs &rarr;</a></p>
</div>
<div class="tool-card">
<p class="tool-badge">Selenide CLI</p>
<h3>Selenide as shell commands</h3>
<p class="tool-best">Best for Claude Code, OpenAI Codex, Gemini CLI, and for you.</p>
<ul class="check-list">
<li><strong>Cheap on tokens:</strong> one short shell call per step, no tool schemas loaded into context.</li>
<li><strong>Records as it goes:</strong> every command becomes a line of Selenide code. <code>selenide code</code> prints it, <code>selenide save</code> writes the test file.</li>
<li><strong>Ships its own agent skill:</strong> <code>selenide install --skills</code> teaches your agent the full command set.</li>
<li><strong>Parallel sessions:</strong> <code>-s &lt;name&gt;</code> runs isolated browsers side by side.</li>
</ul>

```bash
npm install -g @selenide/cli
```

<p><a class="link-arrow" href="{{< ref "cli" >}}">Selenide CLI docs &rarr;</a></p>
</div>
</div>
</div>
</section>

<section class="section">
<p class="eyebrow">How it works</p>
<h2 class="section-title">From a sentence to a committed test.</h2>
<div class="steps">
<div class="step"><span>1</span><h4>You ask</h4><p>"Write a test for the login page." Plain language, in your agent's chat or terminal.</p></div>
<div class="step"><span>2</span><h4>The agent drives</h4><p>It opens a real browser through Selenide and clicks, types and checks, step by step.</p></div>
<div class="step"><span>3</span><h4>Selenide verifies</h4><p>Every step waits and checks for real. Nothing is assumed, so the steps that pass are steps that work.</p></div>
<div class="step"><span>4</span><h4>You commit</h4><p>The steps become a readable Selenide Java test that runs in your build like any other.</p></div>
</div>

<div class="compare compare-even">
<div class="compare-col">
<p class="compare-label">The agent runs</p>
<div class="terminal">
<pre><span class="t-dim">$</span> selenide open https://the-internet.herokuapp.com/login
<span class="t-dim">$</span> selenide setValue "#username" tomsmith
<span class="t-dim">$</span> selenide setValue "#password" "SuperSecretPassword!"
<span class="t-dim">$</span> selenide click "button[type=submit]"
<span class="t-dim">$</span> selenide should "#flash" text "You logged into"
<span class="t-dim">$</span> selenide save src/test/java/LoginTest.java</pre>
</div>
</div>
<div class="compare-col">
<p class="compare-label">You get</p>

```java
open("https://the-internet.herokuapp.com/login");
$("#username").setValue("tomsmith");
$("#password").setValue("SuperSecretPassword!");
$("button[type=submit]").click();
$("#flash").shouldHave(text("You logged into"));
```

</div>
</div>
</section>

<section class="section section-alt full-width">
<div class="container">
<p class="eyebrow">Ideas to try</p>
<h2 class="section-title">Things people ask their agents to do with Selenide.</h2>
<div class="prompt-grid">
<blockquote>Write Selenide tests for the checkout flow on staging.example.com, including the error cases.</blockquote>
<blockquote>This test fails on CI. Open the page, find out why and fix the locator.</blockquote>
<blockquote>Generate a page object for the account settings page.</blockquote>
<blockquote>Find elements that have no stable locators and suggest data-test attributes for them.</blockquote>
<blockquote>Check that every field of the signup form shows a validation error when left empty.</blockquote>
<blockquote>Click through the new design on localhost:3000 and tell me what looks broken.</blockquote>
</div>
</div>
</section>

<section id="setup" class="section">
<p class="eyebrow">Setup</p>
<h2 class="section-title">One minute, any agent.</h2>
<p class="section-sub">You need <strong>Java 17+</strong>, <strong>Node.js</strong> (for <code>npx</code>/<code>npm</code>) and a browser. Selenium Manager downloads the right driver automatically.</p>

<div class="tabs setup-tabs">
<div class="tabs-header">
<a href="#tab-claude" class="js_tabs_link tabs-link is-active">Claude Code</a>
<a href="#tab-cursor" class="js_tabs_link tabs-link">Cursor</a>
<a href="#tab-copilot" class="js_tabs_link tabs-link">VS Code / Copilot</a>
<a href="#tab-codex" class="js_tabs_link tabs-link">OpenAI Codex</a>
<a href="#tab-gemini" class="js_tabs_link tabs-link">Gemini CLI</a>
</div>

<div id="tab-claude" class="js_tabs_content tabs-content is-active">
<p>Add the MCP server:</p>

```bash
claude mcp add selenide -- npx @selenide/mcp
```

<p>Or use the CLI with its bundled skill:</p>

```bash
npm install -g @selenide/cli
selenide install --skills        # -> .claude/skills/selenide-cli/
```

</div>

<div id="tab-cursor" class="js_tabs_content tabs-content">
<p>Add to <code>.cursor/mcp.json</code> in your project (or <code>~/.cursor/mcp.json</code> globally):</p>

```json
{
  "mcpServers": {
    "selenide": {
      "command": "npx",
      "args": ["@selenide/mcp"]
    }
  }
}
```

</div>

<div id="tab-copilot" class="js_tabs_content tabs-content">
<p>Add to <code>.vscode/mcp.json</code> in your project, then pick the <em>selenide</em> tools in Copilot's agent mode:</p>

```json
{
  "servers": {
    "selenide": {
      "command": "npx",
      "args": ["@selenide/mcp"]
    }
  }
}
```

</div>

<div id="tab-codex" class="js_tabs_content tabs-content">
<p>Use the CLI with the skill for agents that read <code>.agents/skills/</code>:</p>

```bash
npm install -g @selenide/cli
selenide install --skills=agents   # -> .agents/skills/selenide-cli/
```

<p>Or add the MCP server to <code>~/.codex/config.toml</code>:</p>

```toml
[mcp_servers.selenide]
command = "npx"
args = ["@selenide/mcp"]
```

</div>

<div id="tab-gemini" class="js_tabs_content tabs-content">
<p>Add to <code>~/.gemini/settings.json</code> (or <code>.gemini/settings.json</code> in your project):</p>

```json
{
  "mcpServers": {
    "selenide": {
      "command": "npx",
      "args": ["@selenide/mcp"]
    }
  }
}
```

<p>Or use the CLI: <code>npm install -g @selenide/cli</code>, then <code>selenide install --skills=agents</code>.</p>
</div>
</div>

<div class="setup-tip">
<strong>Tip:</strong> both tools accept the usual Selenide settings, such as <code>--browser=firefox</code>, <code>--headless</code>, <code>--base-url=https://staging.example.com</code> or <code>--remote=http://grid:4444/wd/hub</code>. Point your agent at staging, a Selenium Grid or a cloud browser.
</div>
</section>

<section class="section section-alt full-width">
<div class="container">
<p class="eyebrow">Fair questions</p>
<h2 class="section-title">Good to know.</h2>
<div class="faq">
<details open>
<summary>MCP or CLI: which one should I use?</summary>
<p>Use MCP if your agent lives in an IDE or chat app. Use the CLI if it lives in a terminal: it's cheaper on tokens and produces test code as it goes. Both run the same Selenide underneath, so you can also use both.</p>
</details>
<details>
<summary>Does it work with my agent?</summary>
<p>Selenide MCP works with any client that supports the Model Context Protocol. Selenide CLI works with any agent that can run shell commands. We don't depend on any particular model or vendor.</p>
</details>
<details>
<summary>Where does the browser run? Is my data sent anywhere?</summary>
<p>Selenide MCP and Selenide CLI run on your machine and start the browser locally, or on your own grid if you pass <code>--remote</code>. Selenide itself sends nothing anywhere. Your agent's AI provider sees what the agent reads, as with any other tool.</p>
</details>
<details>
<summary>Can it run headless or in CI?</summary>
<p>Yes. Pass <code>--headless</code>, or <code>--remote=&lt;grid url&gt;</code> to use a Selenium Grid, Selenoid or a cloud provider.</p>
</details>
<details>
<summary>Do the generated tests depend on AI?</summary>
<p>No. The output is plain Selenide Java. It runs with JUnit or TestNG in your normal build, with no agent, MCP server or API key involved.</p>
</details>
</div>
</div>
</section>

<div class="cta-band full-width">
<div class="container">
<div class="row middle-xs">
<div class="col-xs-12 col-md-7">
<h2 class="text-white mb-1">Let your agent write the next test.</h2>
<p class="cta-sub">One command to install. Then just ask.</p>
</div>
<div class="col-xs-12 col-md-5 text-md-right">
<a href="#setup" class="button button-mobile-wide">Set up now</a>
<a href="https://github.com/selenide/selenide" class="button button-ghost button-mobile-wide">Star on GitHub</a>
</div>
</div>
</div>
</div>
