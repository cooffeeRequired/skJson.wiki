# What's new in 6.0

**Release:** [6.0.0 on GitHub](https://github.com/cooffeeRequired/skJson/releases/tag/6.0.0)

SkJson **6.0.0** builds on the **5.6** baseline. This release focuses on **outgoing HTTP reliability** and **core JSON** path APIs, plus performance work on hot paths.

> [!IMPORTANT]
> SkJson **6.0.0 requires Skript 2.15.0 or newer**. It will not load on Skript 2.14 or older.

> [!NOTE]
> SkJson handles **outgoing** HTTP requests (`execute {_request}` / `on received http response`). It does not provide an embedded web server or incoming syntax such as `reply … with …`.

Previous major release: [What's new in 5.6](Whats-New-in-5.6).

---

## Requirements

| | |
| --- | --- |
| **Java** | 21+ (CI: **25**) |
| **Minecraft** | 1.16.5+ (CI: Paper **26.2**) |
| **Skript** | **2.15.0+** (tested with **2.15.4**) |
| **Optional** | NBT-API (shaded in jar) |

**Recommended stack:** Paper 1.21.x+, Java 21+, Skript 2.15.4+.

---

## HTTP module

| Feature | Example |
| --- | --- |
| Query params (recommended) | `add "key:value" to query params of {_req}` |
| Reset params | `reset query params of {_req}` |
| MOCK (no network) | `prepare MOCK request on "https://example.com/get"` |
| Async | `execute {_req} as non blocking` + `on received http response` |
| Methods | GET, POST, PUT, PATCH, DELETE, HEAD, MOCK |
| Website JSON | `json from website "https://api.example.com/data"` |

### Multiple query parameters

Prefer adding each pair separately:

```applescript
set {_req} to prepare GET request on "https://api.example.com/get"
reset query params of {_req}
add "skjson:demo" to query params of {_req}
add "probe:1" to query params of {_req}
set {_req}'s headers to json from "{'Accept':'application/json'}"
execute {_req}
set {_res} to last response of {_req}
```

Values may contain colons. Avoid relying on comma/`and` lists on `set query params of {_req}`.

### MOCK requests

Returns a local synthetic `200` with `{"mock":true}` — no socket opened:

```applescript
set {_req} to prepare MOCK request on "https://example.com/status"
execute {_req}
set {_res} to last response of {_req}
```

Works with blocking and non-blocking `execute`.

### HEAD requests

`prepare HEAD request on …` / `execute {_req}` yields an **empty body**. Do not parse `%body of {_res}%` as JSON.

### Configuration

Shared HTTP client settings in `plugins/SkJson/config.yml`:

```yaml
plugin:
  enabled-http: true
  max-threads: 2
  http-request-timeout-seconds: 30
  http-connect-timeout-seconds: 10
```

Full guide: [Working with Requests](Working-with-Requests).

---

## Core JSON

| Feature | Example |
| --- | --- |
| Path write | `set value at path "user.name" in {_json} to "Bob"` |
| Remove path | `remove path "nested.x" from {_json}` |
| Delete path | `delete path "a" in {_json}` |
| JSONC files | `json from file "config.jsonc"` — comments + trailing commas |
| Has path | `{_json} has path "user.name"` (no console spam if missing) |

Path write guide: [Modifying JSON](Modifying-JSON).

### Path write / remove example

```applescript
set {_cfg} to json from "{user: {name: ""Alex""}}"
set value at path "user.name" in {_cfg} to "Bob"
remove path "user.role" from {_cfg}
```

---

## Performance (6.0)

See also [performance.md](https://github.com/cooffeeRequired/skJson/blob/main/performance.md) in the main repo.

| Area | Improvement |
| --- | --- |
| JSON primitives | `parse "…" as json` fast-path for numbers/booleans/strings |
| Path reads | `value at path "…" in {_json}` uses bounded path-token cache |
| Path writes | `set value at path "…" in {_json} to …` for tight update loops |
| Array indices | `value at path "items.0.name" in {_json}` resolves correctly |
| File watcher | Hash compare before full reload on bind/watch |
| Disk writes | Shared JSON serializer |
| NBT | Optional LRU cache (`nbt-cache-size` in config) |
| HTTP MOCK | No network stack |
| HTTP query params | Correct multi-param URLs without broken keys |

Tune in `config.yml`:

```yaml
json:
  path-token-cache-size: 1024
plugin:
  nbt-cache-size: 256
```

---

## Bug fixes (since 5.6.0)

### HTTP

- Multiple `key:value` query params no longer merge into one broken URL key
- MOCK no longer attempts a real HTTP call
- HEAD empty body handled correctly

### Syntax and behaviour

- Dedicated `set value at path … in … to …` effect for path writes
- `remove path` / `delete path` without rebuilding whole documents
- `has path` / `contains path` — quiet when key is missing
- `loop values of {_json}:` iterates entries (`%json-key-1%`, `%json-value-1%`)
- `.jsonc` accepted in file and bind/watch flows

---

## Full example

```applescript
# HTTP GET + parse response
set {_req} to prepare GET request on "https://api.example.com/get"
reset query params of {_req}
add "id:42" to query params of {_req}
set {_req}'s headers to json from "{'Accept':'application/json'}"
execute {_req}
set {_res} to last response of {_req}
set {_body} to parse "%body of {_res}%" as json
send "id: %value at path ""args.id"" in {_body}%"

# Async status check
set {_req} to prepare GET request on "https://api.example.com/status"
execute {_req} as non blocking

on received http response:
    broadcast "API: %status of event-response%"

# Config patch in memory
set {_cfg} to json from file "plugins/MyPlugin/config.jsonc"
set value at path "features.rtp" in {_cfg} to true
remove path "deprecated.old_flag" from {_cfg}
```

---

## Upgrade from 5.6.0

- [ ] Replace `skjson.jar` with **6.0.0** (single copy in `plugins/`)
- [ ] Restart the server
- [ ] HTTP: switch to `add "key:value" to query params of {_req}` for multiple params
- [ ] Enable HTTP if needed: `enabled-http: true` in config
- [ ] Review cache sizes if you use heavy path or NBT workloads

Upgrade from older versions: [Installation](Installation) and [What's new in 5.6](Whats-New-in-5.6).

**Changelog:** [5.6.0...6.0.0](https://github.com/cooffeeRequired/skJson/compare/5.6.0...6.0.0)

---

## Related pages

- [Installation & upgrade](Installation)
- [Working with Requests](Working-with-Requests)
- [Modifying JSON](Modifying-JSON)
- [Working with Files](Working-with-Files) — `.jsonc` support
- [English syntax aliases](English-Syntax-Aliases)
