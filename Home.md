# skJson Wiki 📚

Welcome to the **skJson** wiki — documentation for the Skript JSON addon by [cooffeeRequired](https://github.com/cooffeeRequired).

> [!IMPORTANT]
> **Current stable release: [5.6.0](https://github.com/cooffeeRequired/skJson/releases/tag/5.6.0)**  
> Requires **Skript 2.15.0+** and **Java 21+**. SkJson will not load on Skript 2.14 or older.

## Project status (2025–2026) 🔄

The repository was **archived** for a time while Skript moved to new registration APIs. As of **5.6.0**, SkJson is **unarchived** and **actively maintained again**.

- New releases, CI, and bug fixes are back on [`main`](https://github.com/cooffeeRequired/skJson)
- Please report issues on [GitHub Issues](https://github.com/cooffeeRequired/skJson/issues)
- Join [Discord](https://discord.gg/dsZq5Cs9fd) for help

See **[What's new in 5.6](Whats-New-in-5.6)** for the full changelog and upgrade notes.

---

## What is skJson? 🤔

skJson is a Skript addon for working with **JSON** (Gson) on Minecraft servers. You can:

- Create JSON from strings, files, URLs, and Bukkit objects (players, items, locations, …)
- Read and write values using **paths** (`user.profile.name`)
- **Loop** over JSON objects and arrays with `%json-key-N%` / `%json-value-N%`
- **Merge**, **deep copy**, and check **path existence**
- Use **in-memory cache** and **file watchers** for `.json` files
- Send **HTTP requests** with JSON bodies (HTTP module)

---

## Requirements ✅

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Java** | 21+ | 21+ |
| **Minecraft** | 1.16.5+ | Paper 1.21.x+ |
| **Skript** | **2.15.0+** | 2.15.2+ |
| **NBT-API** | Optional (bundled in jar) | — |

Download: **[Latest release — skjson.jar](https://github.com/cooffeeRequired/skJson/releases/latest)**

---

## Key features (5.6) 🌟

| Area | Highlights |
|------|------------|
| **Syntax** | English aliases (`parse … as json`, `value at path … in`, `json cache`) |
| **Paths** | `has path`, `remove path`, `path … of`, dot notation |
| **Merge** | `merge {_patch} into {_base}` — add `deeply` for deep merge |
| **Copy** | `deep copy of {_json}` — original unchanged |
| **Loops** | `loop values of {_json}` + nested `%json-key-2%` |
| **Files** | Create, bind, watch, save JSON files and virtual cache |
| **HTTP** | Prepare/send requests with JSON payloads |

---

## Documentation 📑

### Getting started
- **[Installation & upgrade](Installation)** — install, Skript 2.15, migrate from 5.4.x
- **[What's new in 5.6](Whats-New-in-5.6)** — release notes, unarchive, breaking changes

### Guides
- **[Creating JSON](Creating-JSON)** — create, parse, types, sorting
- **[Modifying JSON](Modifying-JSON)** — set, add, delete, merge, paths
- **[JSON loops](JSON-Loops)** — iterate keys/values, nested loops
- **[English syntax aliases](English-Syntax-Aliases)** — natural-language patterns (5.5+)
- **[Working with Files](Working-with-Files)** — files, bind, watchers
- **[Working with Cache](Working-with-Cache)** — virtual storage, save, watch
- **[Working with Requests](Working-with-Requests)** — HTTP module
- **[Examples](Examples)** — practical recipes

---

## Quick example ⚡

```applescript
set {_json} to parse "{""name"": ""Steve"", ""scores"": [10, 20, 30]}" as json

if {_json} has path "scores":
    loop values of {_json}:
        send "root key: %json-key-1%"

set {_copy} to deep copy of {_json}
set value "name" of {_copy} to "Alex"
# {_json} still has name Steve
```

---

## Support 💬

| | Link |
|---|------|
| **Discord** | https://discord.gg/dsZq5Cs9fd |
| **Issues** | https://github.com/cooffeeRequired/skJson/issues |
| **Releases** | https://github.com/cooffeeRequired/skJson/releases |
| **Wiki repo** | https://github.com/cooffeeRequired/skJson.wiki |
| **Performance** | [performance.md](https://github.com/cooffeeRequired/skJson/blob/main/performance.md) |

---

## Contributing 🤝

Documentation lives in this wiki repository. To improve a page:

1. Fork or edit [skJson.wiki](https://github.com/cooffeeRequired/skJson.wiki)
2. Open a pull request with your changes

Code contributions: [cooffeeRequired/skJson](https://github.com/cooffeeRequired/skJson).

---

## License 📄

MIT License — see the [LICENSE](https://github.com/cooffeeRequired/skJson/blob/main/LICENSE) in the main repository.
