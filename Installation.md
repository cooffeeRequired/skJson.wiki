# Installation & upgrade

## Install SkJson 6.0.0

1. Install **[Skript 2.15.0 or newer](https://github.com/SkriptLang/Skript/releases)** on your server first.
2. Use **Java 21+** (required by modern Paper and Skript).
3. Download **`skjson.jar`** from the [6.0.0 release](https://github.com/cooffeeRequired/skJson/releases/tag/6.0.0) (or [latest](https://github.com/cooffeeRequired/skJson/releases/latest)).
4. Place the jar in `plugins/` (**one copy only** — duplicate jars cause load warnings).
5. **Restart** the server (recommended after Skript major updates).
6. Optional: edit `plugins/SkJson/config.yml` (HTTP, watchers, cache sizes, debug).

On startup you should see:

```
[SkJson] Enabling SkJson v6.0.0
[SkJson] Hooking into Skript plugin... Hooks initialized.
```

If Skript is **older than 2.15**, SkJson will **not register** and will disable itself.

---

## Dependencies

| Plugin | Required? | Notes |
| --- | --- | --- |
| **Skript** | **Yes** | 2.15.0+ |
| **NBT-API** | No | Shaded inside skjson.jar for item/entity serialization |

**Soft conflicts:** If you use **SkBee** or **skript-reflect**, load order may matter for bracket syntax — see [Creating JSON](Creating-JSON#working-with-json-data-).

---

## Upgrade from 5.6.0

1. Replace the old `skjson.jar` with **6.0.0**.
2. Restart the server.
3. If you use HTTP query params, prefer:

   ```applescript
   reset query params of {_req}
   add "key:value" to query params of {_req}
   ```

4. Enable HTTP if needed: `enabled-http: true` in config.

Full list: [What's new in 6.0](Whats-New-in-6.0).

---

## Upgrade from 5.4.x / 5.3

1. **Upgrade Skript to 2.15+** before updating SkJson.
2. Install **5.6.0** first if you are skipping releases, then **6.0.0** (or go directly to 6.0.0 with Skript 2.15+).
3. Re-test scripts that use:
   - `loop values of …`
   - `save json cache …` / virtual cache (use **`save json storage id …`** or patterns from [Working with Cache](Working-with-Cache))
   - `size of {_json}` → prefer **`json size of {_json}`**
4. **Removed behaviour:** automatic conversion of JSON to **`World`** / **`Chunk`**.

See [What's new in 5.6](Whats-New-in-5.6) for the 5.6 migration, then [What's new in 6.0](Whats-New-in-6.0).

---

## Build from source

```bash
git clone https://github.com/cooffeeRequired/skJson.git
cd skJson
./gradlew shadowJar -Penv=PROD
# Output: build/libs/skjson.jar
```

CI runs tests against Skript **2.15.4** on Paper **26.2**.
