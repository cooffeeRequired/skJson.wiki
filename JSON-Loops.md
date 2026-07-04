# JSON loops 🔁

SkJson provides custom loop types so you can iterate JSON **objects** and **arrays** and read the current **key** or **value** inside the loop.

> Available since **4.1**; fixed and stabilised for **Skript 2.15** in **5.6.0**; unchanged in **6.0.0**.

---

## Basic loop

```applescript
set {_json} to json from "{""users"": {""alice"": 10, ""bob"": 20}}"

loop values of {_json}:
    send "key: %json-key-1%, value: %json-value-1%"
```

- Use **`loop values of {_json}`** (plural **values**) — not `loop value of`.
- **`%json-key-1%`** — key/index of the current entry (e.g. `alice`, `bob`, or `0`, `1` in arrays).
- **`%json-value-1%`** — parsed value at that entry.

---

## Loop with path

```applescript
set {_json} to json from "{""data"": {""items"": [1, 2, 3]}}}"

loop values "data" of {_json}:
    send "under data: %json-value-1%"
```

Or resolve a path first, then loop nested content in a second loop.

---

## Nested loops

For nested structures, increase the loop index in placeholders:

```applescript
set {_json} to json from "{""test"": [true, false, {""A"": [1, 8, 3]}]}"

loop values "test" of {_json}:
    send "L1 key: %json-key-1% value: %json-value-1%"
    loop values of json-value-1:
        send "  L2 key: %json-key-2% value: %json-value-2%"
```

| Placeholder | Meaning |
|-------------|---------|
| `%json-key-1%` / `%json-value-1%` | Outermost matching loop |
| `%json-key-2%` / `%json-value-2%` | Second nested loop |
| `%json-key-3%` … | Third level, etc. |

If multiple loops match, use **`json-key-1`**, **`json-key-2`**, … to pick the correct section (see parser error if ambiguous).

---

## Loop over root object keys

```applescript
set {_config} to json from "{""database"": {}, ""cache"": {}, ""debug"": true}"

loop values of {_config}:
    if "%json-key-1%" is "debug":
        continue
    send "section: %json-key-1%"
```

---

## Tips

1. **`values` vs `value`** — looping requires the **plural** expression (`values of`). Singular `value` is single-result only.
2. **Objects vs arrays** — keys are property names for objects; for arrays, keys are `"0"`, `"1"`, …
3. **Path `data.special`** — use dot paths when reading nested data outside loops; see [Modifying JSON](Modifying-JSON).
4. **Empty JSON** — looping an empty object/array runs zero times.

---

## Related

- [Creating JSON](Creating-JSON) — create and read values
- [Modifying JSON](Modifying-JSON) — change data inside structures
- [Examples](Examples) — more recipes
