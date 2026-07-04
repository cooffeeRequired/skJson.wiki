# English syntax aliases 🇬🇧

Since **5.5** (stable in **5.6.0**, documented for **6.0.0**), SkJson accepts more natural English patterns alongside classic syntax. Both forms compile to the same behaviour.

---

## Creating & parsing

| Alias | Classic (still valid) |
|-------|------------------------|
| `parse {_x} as json` | `json from {_x}` |
| `json parsed from {_x}` | `json from {_x}` |

```applescript
set {_json} to parse "{""enabled"": true}" as json
```

---

## Reading values

| Alias | Classic |
|-------|---------|
| `value at path "p" in {_json}` | `value "p" of {_json}` |
| `values at path "p" in {_json}` | `values "p" of {_json}` |
| `path "p" of {_json}` | (path expression) |

```applescript
set {_v} to value at path "user.name" in {_json}
set {_list::*} to values "scores" of {_json}
```

---

## Path checks

| Alias | Classic |
|-------|---------|
| `{_json} has path "a.b"` | same |
| `{_json} contains path "a.b"` | same (alias) |
| `{_json} does not have path "x"` | negation |

```applescript
if {_json} has path "settings.debug":
    send "debug flag exists"
```

---

## Type checks

| Alias | Classic |
|-------|---------|
| `{_json} is a json object` | `json type of {_json} is json object` |
| `{_json} is a json array` | `json type of {_json} is json array` |
| `{_json} is empty json` | `json {_json} is empty` |

---

## Merge & copy

| Syntax | Description |
|--------|-------------|
| `merge {_patch} into {_base}` | Shallow merge |
| `merge {_patch} into {_base} deeply` | Deep merge |
| `deep copy of {_json}` | Clone without mutating original |
| `remove path "x.y" from {_json}` | Remove nested key |
| `delete path "x" in {_json}` | Alias for delete/remove path |

```applescript
set {_copy} to deep copy of {_original}
merge {_defaults} into {_config} deeply
```

---

## Cache & storage

| Alias | Classic |
|-------|---------|
| `create a virtual json cache named "id"` | `create json virtual storage named "id"` |
| `json cache "id" exists` | `json storage with id "id" is cached` |
| `json cache "id" is watched` | listened / watcher conditions |
| `save json storage id "id"` | `save json storage id "id"` (use explicit form; avoid ambiguous `save json cache` alone) |

```applescript
create a virtual json cache named "player-data"
assert json cache "player-data" exists
set {_data} to json storage of id "player-data"
```

---

## Size & format

| Alias | Notes |
|-------|--------|
| `json size of {_json}` | Prefer over bare `size of {_json}` (Skript 2.15 conflict) |
| `{_json} as compact json` | Minified string |
| `{_json} as pretty printed` | Formatted output |

---

## Sorting

| Alias |
|-------|
| `{_json} sorted by key in ascending order` |
| `{_json} sorted by value in descending order` |

---

## Related pages

- [What's new in 6.0](Whats-New-in-6.0)
- [What's new in 5.6](Whats-New-in-5.6)
- [JSON loops](JSON-Loops)
- [Working with Cache](Working-with-Cache)
