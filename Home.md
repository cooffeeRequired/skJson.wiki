# skJson Wiki

Welcome to the **skJson** wiki — documentation for the Skript JSON addon by [cooffeeRequired](https://github.com/cooffeeRequired).

> [!IMPORTANT]
> **Current stable release: [6.0.0](https://github.com/cooffeeRequired/skJson/releases/tag/6.0.0)**  
> Requires **Skript 2.15.0+** and **Java 21+**. SkJson will not load on Skript 2.14 or older.

## Project status

SkJson is **actively maintained** on [`main`](https://github.com/cooffeeRequired/skJson).

- Releases, CI, and bug fixes: [GitHub](https://github.com/cooffeeRequired/skJson)
- Issues: [GitHub Issues](https://github.com/cooffeeRequired/skJson/issues)
- Discord: [discord.gg/dsZq5Cs9fd](https://discord.gg/dsZq5Cs9fd)

See **[What's new in 6.0](Whats-New-in-6.0)** for the latest release. Previous: [What's new in 5.6](Whats-New-in-5.6).

---

## What is skJson?

skJson is a Skript addon for working with **JSON** (Gson) on Minecraft servers. You can:

- Create JSON from strings, files, URLs, and Bukkit objects (players, items, locations, …)
- Read and write values using **paths** (`user.profile.name`)
- **Loop** over JSON objects and arrays with `%json-key-N%` / `%json-value-N%`
- **Merge**, **deep copy**, and check **path existence**
- Use **in-memory cache** and **file watchers** for `.json` / `.jsonc` files
- Send **HTTP requests** with JSON bodies (HTTP module)

---

## Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **Java** | 21+ | 21+ |
| **Minecraft** | 1.16.5+ | Paper 1.21.x+ |
| **Skript** | **2.15.0+** | 2.15.4+ |
| **NBT-API** | Optional (bundled in jar) | — |

Download: **[Latest release — skjson.jar](https://github.com/cooffeeRequired/skJson/releases/latest)**

---

## Key features (6.0)

| Area | Highlights |
| --- | --- |
| **HTTP** | Robust query params, MOCK without network, GET/POST/PUT/PATCH/DELETE/HEAD, async events |
| **Paths** | `set value at path … in … to …`, `remove path`, `has path`, dot notation |
| **Merge** | `merge {_patch} into {_base}` — add `deeply` for deep merge |
| **Copy** | `deep copy of {_json}` — original unchanged |
| **Loops** | `loop values of {_json}` + nested `%json-key-2%` |
| **Files** | `.json` and `.jsonc`, bind, watch, save, virtual cache |
| **Syntax** | English aliases (`parse … as json`, `value at path … in`, `json cache`) |

---

## Documentation

### Getting started

- **[Installation & upgrade](Installation)** — install, Skript 2.15, migrate from 5.x
- **[What's new in 6.0](Whats-New-in-6.0)** — release notes, HTTP, performance
- **[What's new in 5.6](Whats-New-in-5.6)** — Skript 2.15 migration, unarchive

### Guides

- **[Creating JSON](Creating-JSON)** — create, parse, types, sorting
- **[Modifying JSON](Modifying-JSON)** — set, add, delete, merge, paths
- **[JSON loops](JSON-Loops)** — iterate keys/values, nested loops
- **[English syntax aliases](English-Syntax-Aliases)** — natural-language patterns
- **[Working with Files](Working-with-Files)** — files, bind, watchers, `.jsonc`
- **[Working with Cache](Working-with-Cache)** — virtual storage, save, watch
- **[Working with Requests](Working-with-Requests)** — HTTP module
- **[Examples](Examples)** — practical recipes

---

## Quick example

```applescript
set {_json} to parse "{""name"": ""Steve"", ""scores"": [10, 20, 30]}" as json

if {_json} has path "scores":
    loop values of {_json}:
        send "root key: %json-key-1%"

set {_copy} to deep copy of {_json}
set value at path "name" in {_copy} to "Alex"
# {_json} still has name Steve
```

---

## Support

| | Link |
| --- | --- |
| **Discord** | https://discord.gg/dsZq5Cs9fd |
| **Issues** | https://github.com/cooffeeRequired/skJson/issues |
| **Releases** | https://github.com/cooffeeRequired/skJson/releases |
| **Wiki repo** | https://github.com/cooffeeRequired/skJson.wiki |
| **Performance** | [performance.md](https://github.com/cooffeeRequired/skJson/blob/main/performance.md) |

---

## Contributing

Documentation lives in this wiki repository. To improve a page:

1. Fork or edit [skJson.wiki](https://github.com/cooffeeRequired/skJson.wiki)
2. Open a pull request with your changes

Code contributions: [cooffeeRequired/skJson](https://github.com/cooffeeRequired/skJson).

---

## License

MIT License — see the [LICENSE](https://github.com/cooffeeRequired/skJson/blob/main/LICENSE) in the main repository.
