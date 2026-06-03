# ff-cookies — Firefox Cookie Export & CDP Injection

Export cookies from your Firefox default profile and inject them into any CDP-compatible browser (Chrome, Chromium, Lightpanda, etc.).

## The Problem

Browser automation tools need cookies to access authenticated sessions. Neither Chrome nor Firefox has a native `--cookie` CLI flag to load cookies from a file at launch. This toolkit solves that in two ways.

## Scripts

### `ff-cookies-export`

Exports cookies for a specific domain from your Firefox profile into CDP-compatible JSON.

```bash
ff-cookies-export github.com                  # stdout
ff-cookies-export github.com -o cookies.json  # to file
```

Output format — matches CDP `Network.Cookie` / `Storage.Cookie`:

```json
[
  {
    "name": "session",
    "value": "abc123",
    "domain": ".github.com",
    "path": "/",
    "expires": 1808748344.015,
    "secure": true,
    "httpOnly": true,
    "sameSite": "Lax"
  }
]
```

### `ff-cookies-inject`

Export + inject into a running Chrome via CDP in one shot.

```bash
ff-cookies-inject reddit.com https://www.reddit.com
```

Connects to Chrome's CDP WebSocket, creates a tab, injects cookies via `Storage.setCookies`, then navigates. Uses a persistent WebSocket connection — essential because CDP `Storage.setCookies` requires session state to be maintained.

Default CDP endpoint: `ws://192.168.1.5:9223/devtools/browser/...` (iMac). Override with `CDP_WS` env var.

## Method 1: CDP (headed Chrome, visible)

Uses `Storage.setCookies` — writes directly to the browser's cookie jar. More reliable than `Network.setCookies` for bulk pre-navigation injection.

```python
ws = connect("ws://chrome:9222/...")
ws → Target.createTarget(url="about:blank")
ws → Target.attachToTarget(flatten=True)
ws → Storage.setCookies(cookies=[...])   # inject all at once
ws → Page.navigate(url="https://...")
```

Works with any headful or headless Chrome/Chromium with `--remote-debugging-port`.

## Method 2: Lightpanda (headless, fastest)

Lightpanda is the only browser with a native `--cookie` CLI flag:

```bash
lightpanda fetch --cookie <(ff-cookies-export github.com) --dump markdown https://github.com
lightpanda serve --cookie <(ff-cookies-export github.com) --port 9222
```

## Field Mapping

| Firefox column | CDP field | Notes |
|---|---|---|
| `name` | `name` | Direct |
| `value` | `value` | Direct |
| `host` | `domain` | e.g. `.github.com` |
| `path` | `path` | Defaults to `/` |
| `expiry` | `expires` | Firefox **milliseconds** → seconds (float) |
| `isSecure` | `secure` | Omitted when false |
| `isHttpOnly` | `httpOnly` | Omitted when false |
| `sameSite` | `sameSite` | Bitfield: 0=None, 1=Lax, 2=Strict |

## Why Storage.setCookies over Network.setCookies?

From the CDP spec: `Storage.setCookies` interacts directly with the browser's persistent storage layer rather than the network request pipeline. It doesn't require `Network.enable`, doesn't evaluate cookies against active network targets, and is far more reliable for bulk-injecting state before navigation.

`Network.setCookies` is the legacy approach — it can fail silently if the context isn't perfectly aligned with an active frame.

## Requirements

- **Firefox** with the default profile at the standard path
- Python 3.8+ with `websockets` (`pip install websockets`)
- For CDP injection: Chrome/Chromium with `--remote-debugging-port`

### Firefox profile path

The default profile path is hardcoded to `~/.mozilla/firefox/xxdbg9sn.Default User/cookies.sqlite`. Edit the script if your profile is different.
