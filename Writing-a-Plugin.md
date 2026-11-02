# Writing a Plugin

A plugin is a folder with a `plugin.json` manifest and an entry JavaScript module. It gets loaded at runtime from `~/.fluidnc-webcontrol/plugins` (or `/var/lib/fluidnc-webcontrol/plugins` on the pre-flashed image) — no rebuild of the app itself needed, whether installing via Browse, a `.zip`, or dropping a folder in by hand during development.

This is a **full-trust model**, deliberately — the same one OctoPrint plugins or npm packages use. A plugin gets direct access to the live serial connection and program runner, not a restricted permission-scoped API. Pretending otherwise with a thin wrapper wouldn't provide real security, just a false sense of it. Only install plugins you trust.

## Minimum file layout

```
your-plugin-id/
├── plugin.json          # required — manifest
├── index.js             # required — entry module (path set by plugin.json's "entry")
├── settingsSchema.json  # optional — declarative Settings UI
├── package.json         # optional — if your plugin needs its own npm dependencies
└── README.md            # optional — shown to users who read the source
```

## plugin.json

```json
{
  "id": "your-plugin-id",
  "name": "Your Plugin Name",
  "version": "0.1.0",
  "author": "you",
  "description": "One sentence describing what it does.",
  "entry": "index.js",
  "panel": false,
  "panelColumn": "left"
}
```

| Field | Required | Notes |
|---|---|---|
| `id` | Yes | Lowercase letters, numbers, and hyphens only — becomes the folder name and the `/api/plugins/<id>` route prefix |
| `name` | Yes | Display name in the Plugins list |
| `version` | Yes | Shown in the Plugins list and used to detect available updates via Browse |
| `author` | No | Shown in the Plugins list |
| `description` | No | Shown in the Plugins list |
| `entry` | Yes | Relative path to your entry module, e.g. `"index.js"` |
| `panel` | No | Set `true` if this plugin renders a live panel on the main dashboard (below Actions), not just a Settings page. Your plugin must register a `GET /panel` route (see below) returning a self-contained HTML page — the frontend just iframes whatever that route returns |
| `panelColumn` | No | `"left"` (default, below Actions) or `"right"` (next to Jog Control) — only matters if `panel: true` |
| `tool` | No | Set `true` if this is a one-off generator/wizard (configured occasionally, not glanced at during a job) rather than a live dashboard panel — see [Tool plugins](#tool-plugins-the-tools-tab) below |
| `fullscreen` | No | Only meaningful with `tool: true`. Set `true` if your dialog needs real screen space (a live camera preview, a large visual editor) instead of the normal small centered modal. It fills the browser window (not real browser fullscreen) — see [Fullscreen tool dialogs](#fullscreen-tool-dialogs) below |

## Entry module

The entry module must export an `activate(ctx)` function. It can optionally return a cleanup function, called when the plugin is uninstalled or reloaded.

```js
export function activate(ctx) {
  ctx.registerAction('say-hello', async () => {
    return { message: 'Hello from your plugin!' };
  });

  // Optional cleanup, called on uninstall/reload
  return () => {
    // clear intervals, close handles, etc.
  };
}
```

## The PluginContext API

`activate(ctx)` receives a `PluginContext` with direct access to the app's real internals — see [`backend/src/plugins/types.ts`](https://github.com/MP3DPT/fluidnc-webcontrol/blob/master/backend/src/plugins/types.ts) for the exact interface.

| Member | What it does |
|---|---|
| `ctx.connection` | The live `FluidNCConnection` — send G-code lines, listen for status/probe events, same object the core app uses |
| `ctx.runner` | The `ProgramRunner` that streams loaded G-code jobs |
| `ctx.settings.get()` | Returns this plugin's current settings as a flat object (includes `enabled` alongside whatever fields your schema declares) |
| `ctx.settings.update(partial)` | Merges `partial` into this plugin's saved settings |
| `ctx.broadcast(type, data)` | Sends a message to every connected browser — shows up in the Console log for recognized types |
| `ctx.registerBeforeRun(hook)` | Registers an async hook awaited before every job run starts — e.g. "turn on the spindle and wait for spin-up" (this is how Smart Plug Control works) |
| `ctx.registerAction(id, handler)` | Registers a named async action the UI can invoke — e.g. a "Test" button in Settings. `handler` receives optional `params` and its return value is sent back to the UI |
| `ctx.app` | A full Express `Router`, mounted at `/api/plugins/<id>` — use it for anything an action/hook can't do: streaming responses, custom content types, or the `panel` page your manifest declared |

### `registerAction` in practice

Every "Test", "Check", or button-triggered action you see in a plugin's Settings panel is a `registerAction` call. From [`fan-shim-control`](https://github.com/MP3DPT/fluidnc-webcontrol/blob/master/plugins/fan-shim-control/index.js):

```js
ctx.registerAction('check-now', async () => {
  const tempC = readCpuTempC();
  return { message: `CPU at ${tempC.toFixed(1)}°C, fan is currently ${fan.state ? 'on' : 'off'}` };
});

ctx.registerAction('test-on', async () => {
  fan.set(true);
  return { message: 'Fan SHIM: forced on' };
});
```

Each action id must also be declared under `"actions"` in `settingsSchema.json` (see below) for a button to actually appear in the UI.

### `registerBeforeRun` in practice

This is how a plugin does something before every job, unconditionally, without the core app needing to know it exists — e.g. Smart Plug Control turning the spindle plug on and waiting out a spin-up delay before the first G-code line is sent.

```js
ctx.registerBeforeRun(async () => {
  const settings = ctx.settings.get();
  if (!settings.enabled || !settings.autoStart) return;
  await turnPlugOn();
  await sleep(settings.spinUpSeconds * 1000);
});
```

### A live dashboard panel (`ctx.app`)

If `plugin.json` sets `"panel": true`, register a `GET /panel` route returning self-contained HTML — no build step, no bundler, just a string:

```js
export function activate(ctx) {
  ctx.app.get('/panel', (_req, res) => {
    res.set('Content-Type', 'text/html');
    res.send('<!doctype html><html><body>Hello from my panel</body></html>');
  });
}
```

The real bundled example is [`zprobe-touchplate`](https://github.com/MP3DPT/fluidnc-webcontrol/blob/master/plugins/zprobe-touchplate/index.js) — its panel talks back to the parent app via `postMessage` for live machine state and to invoke actions, since an iframe can't call `ctx` directly.

### Tool plugins (the Tools tab)

Set `"tool": true` in `plugin.json` instead of (or alongside) `"panel"` for something you configure occasionally and use once — a G-code generator, a setup wizard — rather than something worth permanently occupying dashboard space. It's listed under the sidebar's **Tools** tab; opening it shows a modal that iframes a `GET /dialog` route your plugin registers, using the same self-contained-HTML contract and `postMessage` bridge as a `panel` route:

```js
export function activate(ctx) {
  ctx.app.get('/dialog', (_req, res) => {
    res.set('Content-Type', 'text/html');
    res.send(renderDialogHtml());
  });

  ctx.registerAction('generate', async (params) => {
    const gcode = buildGcode(params);
    return { filename: 'my-toolpath.gcode', gcode, lines: gcode.split('\n').length };
  });
}
```

Two extra `postMessage` types are available only inside a tool dialog (in addition to the ones documented in the parent-communication comment at the top of [`PluginToolDialog.tsx`](https://github.com/MP3DPT/fluidnc-webcontrol/blob/master/frontend/src/components/PluginToolDialog.tsx)):

| Message | What it does |
|---|---|
| `{ type: 'loadGcode', name, gcode }` | Loads `gcode` into the Program tab under `name` — the same path the File Manager's own load/drag-and-drop uses. This is *not* `ctx.runner.load()` — the frontend's 3D preview and current filename are local React state, only ever set by the browser's own load path |
| `{ type: 'closeToolDialog' }` | Closes the modal — send this once you're done, typically right after `loadGcode`, e.g. after a short delay so the user sees a "Loaded N lines" confirmation first |

The real bundled example is [`surfacing-generator`](https://github.com/MP3DPT/fluidnc-webcontrol/blob/master/plugins/surfacing-generator/index.js) (see [Surfacing / Facing](Plugin-Surfacing-Facing) for what it does from a user's perspective).

### Fullscreen tool dialogs

Set `"fullscreen": true` alongside `"tool": true` if your dialog needs more room than the normal small centered modal — a live camera preview for part calibration/alignment is the motivating case, but any visual editor qualifies. Nothing changes in your plugin's own code: `/dialog` still returns the same self-contained HTML, with the same `postMessage` bridge.

What the app does with the flag:

- The dialog fills the whole browser window, edge to edge (no centered box, no padding, no rounded corners), instead of the normal small modal
- The browser's own chrome (tabs, address bar) stays visible, so the user can still reach the rest of their browser while the dialog is open
- Escape and `{ type: 'closeToolDialog' }` close it exactly as they do for a normal tool dialog

This is deliberately a window-fill only, **not** the browser's real Fullscreen API. An earlier version also requested real fullscreen, and it was removed: the browser only honours that request inside the click that triggers it, so it was unreliable, and a native `<input type="file">` picker forces real fullscreen to exit, which closed the whole dialog mid-selection. Nothing for a plugin author to do beyond setting the manifest field.

### Core state passed to tool dialogs (`coreState`)

When your dialog's iframe finishes loading, the app posts it a `coreState` message with settings your plugin would otherwise have to ask the user for again:

```js
window.addEventListener('message', (event) => {
  if (event.data?.type !== 'coreState') return;
  const { config, workingArea, parkCorner } = event.data;
  // ...
});
```

| Field | Meaning |
|---|---|
| `config` | Your plugin's own saved settings (what `ctx.settings.get()` returns on the backend) |
| `workingArea` | `{ width, height }` from **Settings → Working Area** (the spoilboard size). `0` means "not configured" — fall back to asking the user |
| `parkCorner` | `{ x, y }` from **Settings → Working Area → Park Corner**, where each axis is `'home'` or `'far'`. Use it to send the spindle to the user's own configured safe corner instead of duplicating that setting |

It is sent once per dialog open, from the iframe's `load` event, so register your `message` listener before the page finishes loading (an inline script in `<head>` or at the top of `<body>` is fine). Treat the values as a snapshot taken when the dialog opened.

## settingsSchema.json

Optional, but this is what actually draws your plugin's Settings page — no separate frontend code needed for ordinary fields.

```json
{
  "fields": [
    { "key": "threshold", "type": "number", "label": "Threshold", "unit": "°C", "default": 65 },
    { "key": "enabledFeature", "type": "checkbox", "label": "Enable extra behavior", "default": true },
    {
      "key": "mode",
      "type": "select",
      "label": "Mode",
      "default": "a",
      "options": [
        { "value": "a", "label": "Mode A" },
        { "value": "b", "label": "Mode B" }
      ]
    },
    { "key": "apiKey", "type": "password", "label": "API key", "default": "" },
    { "key": "advancedField", "type": "text", "label": "Only shown in mode B", "showIf": { "mode": "b" } },
    { "type": "hint", "text": "Plain explanatory text, no input." }
  ],
  "actions": [
    { "id": "test-on", "label": "Test", "enabledIf": { "mode": "b" } }
  ]
}
```

| Field type | Renders as |
|---|---|
| `text` | Single-line text input |
| `password` | Text input whose value is masked and treated as sensitive (redacted to just "is it set" in diagnostics exports) |
| `number` | Numeric input, optional `unit` label |
| `checkbox` | Toggle |
| `select` | Dropdown, needs `options: [{ value, label }]` |
| `hint` | No input — just displays `text` |

Any field (or `hint`) can take `"showIf": { "otherKey": value }` to only render when another field currently equals that value — this is how Smart Plug Control and Notifications hide provider-specific fields until you've picked a provider. `actions[].enabledIf` works the same way for buttons.

## Distribution

Package your plugin as a `.zip` with `plugin.json` at the root (or inside a single wrapper folder — the installer strips one level of wrapper automatically either way):

```bash
cd your-plugin-id
zip -r ../your-plugin-id.zip .
```

Users install it via **Plugins → Install from .zip**, pasting a direct download URL or uploading the file. Hosting it as a GitHub Release asset works well, same as the app's own plugin index does.

## Full working examples

Every plugin under [`plugins/`](https://github.com/MP3DPT/fluidnc-webcontrol/tree/master/plugins) in the main repo is a real, shipped example — `zprobe-touchplate` for a dashboard panel, `smart-plug-control` for `registerBeforeRun` and a `showIf`-heavy settings schema, `fan-shim-control` for a simple polling loop with test actions, `notifications` for a multi-provider settings schema, `webcam-preview` for `ctx.app` serving something other than a `panel` route (its MJPEG proxy), and `surfacing-generator` for a `tool: true` plugin with a `/dialog` route and `loadGcode`/`closeToolDialog`.
