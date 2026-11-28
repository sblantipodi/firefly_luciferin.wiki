Keep **Web / MCP server** enabled in Firefly's **Mode** settings to use AI integration. Firefly must be running, with or without a desktop, and your AI client must support MCP over **Streamable HTTP**.

The MCP endpoint is **local to the machine running Firefly**: `http://127.0.0.1:33555/mcp`. A client on your PC cannot use its own `127.0.0.1` to reach Firefly running on a Raspberry Pi. For phone or browser control over the local network, use the separate [Firefly web interface](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access) on port **8091**.

## What is MCP?

The **Model Context Protocol (MCP)** is an open standard that allows AI assistants such as Claude Desktop, Cursor, Cherry Studio, and other MCP compatible clients to interact with applications through a standardized interface.

Firefly Luciferin includes a built in MCP server that exposes a set of tools allowing an AI assistant to:

* Retrieve information about your Firefly Luciferin instance.
* Discover connected Glow Worm devices.
* Change lighting effects.
* Adjust smoothing, capture aspect ratio, and manual or adaptive gamma.
* Automate common tasks using natural language.

Instead of navigating the UI manually, you can simply ask your AI assistant things like:

> "Set all LEDs to turquoise at 50% brightness."

or

> "Show me the currently connected Glow Worm devices."

The AI will call the appropriate MCP tool and Firefly Luciferin will perform the requested action.

---

## How it works

When Firefly Luciferin is running, it starts a local MCP server exposing a number of tools over **Streamable HTTP**.

The server runs locally and is **not exposed to the Internet**.

Typical architecture:

<img src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/mcpserver.jpg?raw=true">

The AI assistant communicates with Firefly Luciferin through MCP, while Firefly Luciferin continues communicating with your Glow Worm devices using its normal protocols.

---

## Available tools

The tools available depend on your Firefly Luciferin version. The following list includes the new smoothing, aspect ratio, and gamma controls:

| Tool | MCP name | Description |
| --- | --- | --- |
| **Get Info** | `getInfo` | Returns LED count and grouping, adaptive gamma, producer and consumer FPS, and capture state. |
| **Get Devices** | `getDevice` | Lists the names of detected Glow Worm devices. |
| **Set Effect** | `setEffect` | Changes the lighting effect, LED power, brightness, or solid color, and can start or stop capture when requested. |
| **Set Profile** | `setProfile` | Lists available profiles or applies a profile by name, restarting the instance. |
| **Set Smoothing Level** | `setSmoothingLevel` | Applies a built-in smoothing preset: `0` disables smoothing, while `1` through `6` provide increasingly smooth color transitions. |
| **Set Aspect Ratio** | `setAspectRatio` | Selects full screen capture, a manual black bar mode, or automatic black bar detection. |
| **Set Gamma** | `setGamma` | Sets manual gamma or configures automatic (adaptive) gamma and its brightness level. |

### Set Smoothing Level

The required `level` parameter is an integer from **0 to 6**. For example, `{"level": 3}` selects smoothing level 3, and `{"level": 0}` disables smoothing.

The tool applies the same presets as the interface and returns the applied level and smoothing parameters. It restarts capture only if capture is already running and the parameters change. It does not start capture when stopped.

### Set Aspect Ratio

The required `aspectRatio` parameter accepts:

| Value | Behavior |
| --- | --- |
| `AUTO` | Automatically detects black bars and switches between capture modes. |
| `FULLSCREEN` | Captures the full screen. |
| `LETTERBOX` | Excludes horizontal black bars. |
| `PILLARBOX` | Excludes vertical black bars. |

For example, `{"aspectRatio": "AUTO"}` enables automatic detection. Selecting a manual mode disables automatic detection. When automatic detection is enabled, the current capture matrix remains in use until detection selects a mode.

The tool returns the selected mode, automatic detection state, and current LED matrix name. It does not start or stop capture or change LED power.

### Set Gamma

Provide at least one of these parameters:

| Parameter | Values | Behavior |
| --- | --- | --- |
| `gamma` | `1.0`, `1.2`, `1.4`, `1.6`, `1.8`, `2.0`, `2.2`, `2.4`, `2.6`, `2.8`, `3.0`, `4.0`, `5.0`, `6.0`, `8.0`, `10.0` | Sets manual gamma, or the baseline when automatic gamma is enabled. |
| `automatic` | `true` or `false` | Enables or disables adaptive gamma. |
| `level` | `LOW`, `MEDIUM`, `HIGH` | Selects the adaptive gamma brightness level. |

Providing `gamma` alone selects manual gamma. Providing `level` enables automatic gamma, unless `automatic` is explicitly `false`. An explicit `automatic` value always takes precedence. Settings you do not supply retain their current values, except for this automatic mode selection.

Examples of tool arguments:

* `{"gamma": 2.2}` selects manual gamma 2.2.
* `{"automatic": true, "level": "HIGH"}` enables adaptive gamma at the high brightness level.
* `{"gamma": 2.4, "automatic": true}` sets the adaptive gamma baseline to 2.4.
* `{"automatic": false}` disables adaptive gamma and uses the existing manual gamma value.

The tool returns the applied gamma value, automatic mode state, and adaptive brightness level. It does not start, stop, or restart capture or change LED power.

---

## Configuring your AI client

Every MCP client has its own configuration format, but the only information you generally need is the local HTTP endpoint exposed by Firefly Luciferin.

The endpoint is available only while Firefly Luciferin is running.

Example configuration:

```
http://127.0.0.1:33555/mcp
```

Refer to your AI client's documentation for the exact configuration syntax.

---

## Example prompts

Once configured, you can simply chat with your AI assistant.

Examples:

* "List all my Glow Worm devices."
* "What effect is currently active?"
* "Switch to Rainbow."
* "Set the LEDs to Solid Blue."
* "Set smoothing to level 3."
* "Disable smoothing."
* "Enable automatic black bar detection."
* "Switch to Letterbox mode."
* "Set manual gamma to 2.2."
* "Enable automatic gamma at the high brightness level."
* "Tell me information about my Firefly Luciferin instance."

The assistant will automatically choose the correct MCP tool without requiring you to know any implementation details.

---

## Security

The MCP server is designed to operate **locally**.

* It listens only on the local machine.
* It is intended to be accessed by trusted local AI clients.
* No cloud service is required.
* Your lighting devices remain under your local control.

---

## Technical notes

Firefly Luciferin implements a lightweight MCP server based on the **Streamable HTTP** transport defined by the Model Context Protocol specification. The server exposes a collection of tools that allow AI clients to inspect the current application state and execute supported lighting commands through standard MCP tool calls.
