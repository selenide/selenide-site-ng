---
title: Selenide MCP
header: Selenide MCP server
description: "An MCP server that lets AI agents control a real browser through Selenide: with smart waits, screenshots, network logs and Selenide code generation."
url: documentation/mcp.html
group: ai
weight: 60
---

Selenide MCP is a [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants control a real browser through Selenide.
Your agent gets tools to open pages, click, type, wait, inspect the DOM and take screenshots, and every action uses Selenide's smart waits.

* npm package: [@selenide/mcp](https://www.npmjs.com/package/@selenide/mcp)
* Official MCP Registry: [org.selenide/mcp](https://registry.modelcontextprotocol.io/?q=selenide)
* Sources: [modules/mcp](https://github.com/selenide/selenide/tree/main/modules/mcp)

Prefer the terminal? [Selenide CLI]({{< ref "cli" >}}) gives agents the same powers as shell commands.

## Requirements

* Java 17+
* A browser: Chrome, Firefox, Edge or Safari
* Node.js (for `npx`)

## Installation

### Claude Code

```bash
claude mcp add selenide-mcp -- npx @selenide/mcp
```

With options:

```bash
claude mcp add selenide-mcp -- npx @selenide/mcp \
  --browser=chrome --base-url=https://app.example.com --remote=http://selenium-hub:4444/wd/hub
```

### Any other MCP client

Most clients (Cursor, Claude Desktop, Gemini CLI, Windsurf…) use the same JSON format:

```json
{
  "mcpServers": {
    "selenide-mcp": {
      "command": "npx",
      "args": ["@selenide/mcp", "--browser=chrome"]
    }
  }
}
```

Step-by-step instructions for Cursor, VS Code / GitHub Copilot, Codex and Gemini CLI are on the [AI & Agents]({{< ref "ai" >}}#setup) page.

<div class="setup-tip">
The package was previously published on npm as <code>selenide-mcp</code>. That name still works as a deprecated shim, but new configs should use <code>@selenide/mcp</code>.
</div>

## Tools

Selenide MCP gives your agent 35 browser tools:

| Group | Tools |
|---|---|
| Navigation | `browser_navigate`, `browser_back`, `browser_forward`, `browser_refresh`, `browser_get_url` |
| Inspecting the page | `browser_snapshot`, `browser_find`, `browser_find_all`, `browser_get_text`, `browser_screenshot` |
| Actions | `browser_click`, `browser_hover`, `browser_type`, `browser_set_value`, `browser_append`, `browser_clear`, `browser_press_key`, `browser_select_option`, `browser_fill_form`, `browser_drag_and_drop`, `browser_upload_file` |
| Waiting | `browser_wait_for`: for text to appear or disappear, or an element to become visible or hidden |
| Tabs, frames, dialogs | `browser_tab_new`, `browser_tab_list`, `browser_tab_select`, `browser_tab_close`, `browser_frame_select`, `browser_frame_reset`, `browser_handle_dialog`, `browser_resize` |
| Debugging | `browser_console_logs`, `browser_network_requests`, `browser_network_request`, `browser_execute_js` |
| Session | `browser_close` |

### Code generation

Add `--caps=codegen` to enable two more tools that turn what the agent sees into Selenide code:

* `browser_generate_locator` suggests a robust Selenide locator for an element.
* `browser_generate_page_object` generates a Selenide page object skeleton for the current page.

```bash
claude mcp add selenide-mcp -- npx @selenide/mcp --caps=codegen
```

## Configuration

Pass options as arguments after `@selenide/mcp`.

### Browser

| Parameter | Description | Default |
|---|---|---|
| `--browser=<name>` | Browser to use: `chrome`, `firefox`, `edge`, `safari` | `chrome` |
| `--browser-version=<ver>` | Browser version | latest installed |
| `--browser-size=<WxH>` | Window size, e.g. `1920x1080` | `1366x768` |
| `--browser-binary=<path>` | Path to the browser executable | from PATH |
| `--browser-position=<XxY>` | Window position, e.g. `0x0` | none |
| `--timezone=<zone>` | Timezone for all tabs and windows, e.g. `Europe/Tallinn` | system default |
| `--headless` | Run the browser in headless mode | `false` |

### Timeouts

| Parameter | Description | Default |
|---|---|---|
| `--timeout=<ms>` | Default element wait timeout | `4000` |
| `--polling-interval=<ms>` | Polling interval for conditions | `200` |
| `--page-load-timeout=<ms>` | Page load timeout | `30000` |
| `--page-load-strategy=<s>` | `normal`, `eager` or `none` | `normal` |

### Navigation and remote browsers

| Parameter | Description | Default |
|---|---|---|
| `--base-url=<url>` | Base URL prepended to relative paths | `http://localhost:8080` |
| `--remote=<url>` | Remote WebDriver URL, e.g. `http://selenium-hub:4444/wd/hub` | none |
| `--remote-read-timeout=<ms>` | Read timeout for remote connections | `90000` |
| `--remote-connection-timeout=<ms>` | Connection timeout for remote connections | `10000` |

### Proxy and files

| Parameter | Description | Default |
|---|---|---|
| `--proxy-enabled` | Enable Selenide's built-in proxy | `false` |
| `--proxy-host=<host>` | Proxy host | none |
| `--proxy-port=<port>` | Proxy port | `0` |
| `--downloads-folder=<path>` | Folder for downloaded files | `build/downloads` |
| `--reports-folder=<path>` | Folder for screenshots and reports | `build/reports/tests` |
| `--file-download=<mode>` | `HTTPGET`, `PROXY`, `FOLDER` or `CDP` | `HTTPGET` |
| `--no-screenshots` | Don't take screenshots on failure | screenshots on |
| `--no-save-page-source` | Don't save page source on failure | saving on |

### Behavior

| Parameter | Description | Default |
|---|---|---|
| `--fast-set-value` | Set input values directly via JS (faster) | `false` |
| `--click-via-js` | Click via JS | `false` |
| `--webdriver-logs` | Collect WebDriver logs | `false` |
| `--no-reopen-browser-on-fail` | Don't reopen the browser after a failure | reopens |
| `--text-check=<mode>` | `PARTIAL_TEXT` or `FULL_TEXT` | `PARTIAL_TEXT` |
| `--selector-mode=<mode>` | `CSS` or `Sizzle` | `CSS` |
| `--assertion-mode=<mode>` | `STRICT` or `SOFT` | `STRICT` |
| `--caps=<list>` | Extra tool groups to enable, e.g. `codegen` | none |

### Browser capabilities

`--capability=<name>=<value>` adds a WebDriver capability. You can repeat it.
The value is parsed as JSON if it starts with `{` or `[`, as a boolean or integer if it looks like one, and as a plain string otherwise.
JSON values let you set nested capabilities, such as Chrome arguments, which are added to Selenide's default ones:

```json
{
  "mcpServers": {
    "selenide-mcp": {
      "command": "npx",
      "args": [
        "@selenide/mcp",
        "--capability=goog:chromeOptions={\"args\":[\"--no-sandbox\"]}",
        "--capability=selenoid:options={\"enableVNC\":true}"
      ]
    }
  }
}
```

If the same capability is given more than once, the last value wins.
