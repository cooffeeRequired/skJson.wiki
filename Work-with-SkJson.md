<p align="center" style="align: center; text-align: center">
<img align="center" alt="SkJson" width="30%" src="https://i.ibb.co/zV3Pxht/New-Project-4.png">
</p>

<h1 align="center">Work with SkJson</h1>

## Obtaining values
- We have two main ways of getting values from a variable, one is by using `expression` and the other is by using `literal accessibility` which allows us to get the value directly from the variable.
### 1. Expression
- `value[s]/element[s]` - this allows you to take concrete values (list) or a single value just from json for example
>[!IMPORTANT]
> json source from here [{_json}](https://github.com/cooffeeRequired/skJson/wiki#you-could-do-your-own-player-statistics-system-with-skjson)

> ```coffeescript
> set {_players::*} to values "players" of {_json}
> > # Or if it is a plurar value such as 'string, integer, bool, and so on' we can use value
> set {_corde} to value "players.933334f8-a330-4551-81dd-aafb677a8186.name" of {_json}
>
> # We can also use value when we want to return something as JSON
> set {_player_json} to value "players.933334f8-a330-4551-81dd-aafb677a8186" of {_json}
> ```

### 2. Literal accessibility
> [!IMPORTANT]
> only read words or auxiliary brackets for arrays are allowed in this.
> ! HOWEVER, NO COLLIDE EXPRESSIONS OR VARIABLES ARE ALLOWED
>
> json source from here [{_json}](https://github.com/cooffeeRequired/skJson/wiki#you-could-do-your-own-player-statistics-system-with-skjson)

- **Example**
 
```coffeescript
send {_json}.players
# this is an alternative for the value "players" of {_json}

# If you want to use some more complex form such as UUID.. 933334f8-a330-4551-81dd-aafb677a8186, you need to wrap it in ", for example

send {_json}.players."933334f8-a330-4551-81dd-aafb677a8186"

send {_json}.players.933334f8-a330-4551-81dd-aafb677a8186 # ❌ will return an error.

# getting a value from an array

set {_array_json} to json from "{J: [1,2,3]}"
send {_array_json}.J[0]

# The whole thing is casesensitive so watch out for case.

send {_array_json}.j[0] # ❌ will return an error.
# [0] knows that take the first element from the array and return

send {_array_json}.J # return [1,2,3]
# But if there is a * at the end, the parser will return a correctly formatted script list
send {_array_json}.J* # will return 1, 2 and 3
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