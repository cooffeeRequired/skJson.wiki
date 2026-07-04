# What's new in 5.6

> **Newer release:** [What's new in 6.0](Whats-New-in-6.0) — current stable **6.0.0**.

**Release:** [5.6.0 on GitHub](https://github.com/cooffeeRequired/skJson/releases/tag/5.6.0)

## Back from archive · active development

After a long pause, the **skJson repository was unarchived**. Version **5.6.0** is the first maintained release since **5.4.1** (August 2025).

**Active development has resumed** — fixes, Skript compatibility, and community PRs are welcome again.

---

## Skript 2.15 required

SkJson **5.6.0 only supports Skript 2.15.0+**.

Skript changed how addons register syntax (`SyntaxRegistry`) and event values (`EventValueRegistry`). SkJson 2.14 and older APIs are **no longer supported**.

| | |
|---|---|
| **Minimum Skript** | 2.15.0 |
| **Tested in CI** | 2.15.2 |
| **Java** | 21+ |

---

## New & improved syntax (5.5 + 5.6)

Detailed alias list: **[English syntax aliases](English-Syntax-Aliases)**.

| Feature | Example |
|---------|---------|
| Parse as JSON | `parse "{""a"": 1}" as json` |
| Value at path | `value at path "enabled" in {_json}` |
| Has path | `{_json} has path "user.name"` |
| Deep copy | `deep copy of {_json}` |
| Shallow merge | `merge {_patch} into {_base}` |
| Deep merge | `merge {_patch} into {_base} deeply` |
| Remove path | `remove path "nested.x" from {_json}` |
| JSON loop | `loop values of {_json}:` → `%json-key-1%` |
| Json cache | `create a virtual json cache named "id"` |
| Json size | `json size of {_json}` (not bare `size of`) |

---

## Performance & fixes

- Bounded **path token cache** — faster repeated path access
- Improved **resolve** / merge / navigation
- **Loop** `values of` iterates object/array **entries** correctly
- **`save json cache`** no longer parsed as **`save worlds`**
- Type checks: `{_x} is a json array` works on Skript 2.15

---

## Upgrade checklist

- [ ] Skript 2.15+ installed
- [ ] Java 21+
- [ ] Replace jar with 5.6.0
- [ ] Full server restart
- [ ] Test loops, cache save syntax, `json size of`
- [ ] Read [Installation](Installation) if coming from 5.4.x

**Changelog:** https://github.com/cooffeeRequired/skJson/compare/5.4.1...5.6.0
