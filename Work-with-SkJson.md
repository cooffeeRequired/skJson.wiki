<p align="center" style="align: center; text-align: center">
<img align="center" alt="SkJson" width="30%" src="https://i.ibb.co/zV3Pxht/New-Project-4.png">
</p>

<h1 align="center">Work with SkJson</h1>

## Získaní hodnot
- Máme dva hlavní způsoby jak hodnoty z proměnné získámé, jedná možnost je použití `exprese` a druhá je pomocí tzv. `literal accessability`, která nám dovoluje rovnou z proměnné získat hodnotu.
### 1. Expression
- `value[s]/element[s]` - toto Vám dovolí vzít konkretní hodnoty (list) a nebo jednu hodnotu právě z jsonu například
>[!IMPORTANT]
> json source od tuď [{_json}](https://github.com/cooffeeRequired/skJson/wiki#you-could-do-your-own-player-statistics-system-with-skjson)

> ```coffeescript
> set {_players::*} to values "players" of {_json}
> # Nebo pokud se bude jednat o plurar hodnotu jako je například 'string, integer, bool, a tak dále' tak můžeme použit value
> set {_corde} to value "players.933334f8-a330-4551-81dd-aafb677a8186.name" of {_json}
>
> # Můžeme použit také value když chceme vrátit něco jako JSON
> set {_player_json} to value "players.933334f8-a330-4551-81dd-aafb677a8186" of {_json}
> ```

### 2. Literal accessability
> [!IMPORTANT]
> v tomto je dovoleno jen čístě slova a nebo pomocné závorky pro array.
> ! NENÍ VŠAK DOVOLENO, JAKÉ KOLIV EXPRESE ANI PROMĚNNÉ
>
> json source od tuď [{_json}](https://github.com/cooffeeRequired/skJson/wiki#you-could-do-your-own-player-statistics-system-with-skjson)

- **Příklad**
 
```coffeescript
send {_json}.players
# toto je alternativa pro value "players" of {_json}

# Pokud budete chtít použit nějaký složitější tvar například jako je UUID.. 933334f8-a330-4551-81dd-aafb677a8186, je potřeba to zabalit do ", například

send {_json}.players."933334f8-a330-4551-81dd-aafb677a8186"

send {_json}.players.933334f8-a330-4551-81dd-aafb677a8186 # ❌ Vám vráti chybu.

# získaní hodnoty z array

set {_array_json} to json from "{J: [1,2,3]}"
send {_array_json}.J[0]

# Celé je to casesensitive takže pozor na velké a malé písmena.

send {_array_json}.j[0] # ❌ Vám vráti chybu.
# [0] známena že vezmi první element z pole a vrať

send {_array_json}.J # Vám vrátí [1,2,3]
# Ale v případě že bude * na konci, parser vám vráti správně formatováný skript list
send {_array_json}.J* # Vám vrátí 1, 2 and 3
```

## Měnení jsonu `PREPARING`
### Json array
- **`SET`**
- **`REMOVE`**
- **`ADD`**
- **`RESET`**
- **`REMOVE_ALL`**
### Json object
- **`SET`**
- **`REMOVE`**
- **`RESET`**
  

## Mapování a formatování

>Mapping/Formatting is a way to get values from `Skript Variable` or conversely how to make `json` from `Skript Variable`
>
>### Mapping
>```applescript
>    set {_json} to json from "{'A': true, 'B': 'Test', 'C': {'Another': 'player'}}"
>    map {_json} to {_json::*}
>
>    send {_json::C::Another}
>    # returns player
>```
>
>### Formatted
>```applescript
>    set {_format::test} to false
>    set {_format::test2::username} to "Jakub"
>    set {_format::test2::password} to "Some"
>
>    send {_format::*}'s form
>    # returns {"test": false, "test2": {"username": "Jakub", "password": "Some"}}
>```