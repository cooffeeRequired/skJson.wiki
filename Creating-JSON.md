# Creating JSON in Skript 🎨

This guide shows how to create and read JSON with skJson.

> **Requires Skript 2.15+** and skJson **6.0.0+**. See [Installation](Installation).

## Basic JSON Creation 📝

### From String
```applescript
# Create JSON from a string
set {_json} to json from "{'name': 'John', 'age': 25}"

# English alias (5.5+)
set {_json} to parse "{'name': 'John', 'age': 25}" as json

# Create with nested structure
set {_json} to json from "{'user': {'name': 'John', 'age': 25, 'address': {'city': 'New York'}}}"
```

### From Objects
```applescript
# Create from Skript objects
set {_json} to json from player's location
set {_json} to json from player's inventory
set {_json} to json from diamond tools
```

### From Website
```applescript
# Create from a website
set {_json} to json from website "https://api.example.com/data.json"
```

### From File
```applescript
# Create from a file
set {_json} to json from file "plugins/Skript/data.json"
```

## Working with JSON Data 🔧

>[!IMPORTANT]
> Conflict: 
> - Skript-reflect: if you use skript-reflect, don't use the `[]` access for the field, but wrap the number for the example. `{_array}.0` == `{_array}[0]`
> - SkBee - SkJson is now set to be loaded before SkBee to prevent conflicts.

### Accessing Values
```applescript
# Get values using path
set {_name} to value "name" of {_json}
set {_age} to value "age" of {_json}

# English aliases (5.5+)
set {_name} to value at path "name" in {_json}
set {_enabled} to path "settings.enabled" of {_json}

# Get multiple values
set {_values::*} to values "items" of {_json}

# Get all keys
set {_keys::*} to all keys of {_json}
```

### Pretty Printing
```applescript
# Print JSON with formatting
send {_json} as pretty print

# Print without colors
send {_json} as uncolored pretty print
```

## JSON Types and Validation ✅

### Checking JSON Type
```applescript
# English aliases (5.6+)
if {_json} is a json object:
    send "This is a JSON object"
else if {_json} is a json array:
    send "This is a JSON array"

# Classic form (still supported)
if json type of {_json} is json-object:
    send "This is a JSON object"
else if json type of {_json} is json-array:
    send "This is a JSON array"
else if json type of {_json} is json-primitive:
    send "This is a primitive value"
else if json type of {_json} is json-null:
    send "This is null"
```

### Checking if Empty
```applescript
if {_json} is empty:
    send "JSON is empty"

# English alias
if {_json} is empty json:
    send "JSON is empty"
```

### Checking if a path exists (5.5+)
```applescript
if {_json} has path "user.profile":
    set {_name} to value "user.profile.name" of {_json}
else:
    send "Profile path missing"
```

### Checking Values and Keys
```applescript
# Check if JSON has specific values
if {_json} has values 1 and 3:
    send "Values exist!"

# Check if JSON has specific keys
if {_json} has keys "name" and "age":
    send "Keys exist!"
```

## Sorting JSON Data 📊

### Sorting by Key
```applescript
# Sort in ascending order by key
set {_sorted} to {_json} in ascending order by key

# Sort in descending order by key
set {_sorted} to {_json} in descending order by key
```

### Sorting by Value
```applescript
# Sort in ascending order by value
set {_sorted} to {_json} in ascending order by value

# Sort in descending order by value
set {_sorted} to {_json} in descending order by value
```

## Best Practices 💡

1. Always validate JSON before using it
2. Use pretty print for debugging
3. Handle errors appropriately
4. Use meaningful variable names
5. Comment your code
6. Use proper JSON formatting
7. Handle null values appropriately

## Examples 📚

### Creating a Player Profile
```applescript
set {_profile} to json from "{'name': '%player%', 'uuid': '%player's uuid%', 'lastLogin': '%now%'}"
```

### Creating an Inventory Snapshot
```applescript
set {_inventory} to json from player's inventory
set {_inventory}.owner to player's name
set {_inventory}.timestamp to now
```

### Creating from Website Data
```applescript
set {_json} to json from website "https://api.example.com/users"
if json type of {_json} is json-array:
    loop values of {_json}:
        send "User: %json-value%"
```

## Common Issues and Solutions 🔍

### Invalid JSON Format
```applescript
# Wrong
set {_json} to json from "{name: John}" # Missing quotes

# Correct
set {_json} to json from "{'name': 'John'}"
```

### Accessing Nested Values
```applescript
# For nested objects
set {_value} to value "user.address.city" of {_json}

# Using JSON path
set {_value} to value of json path "user.address.city" in {_json}
```

## Next Steps 👣

- [JSON loops](JSON-Loops) — `loop values of {_json}`
- [English syntax aliases](English-Syntax-Aliases)
- [Working with Files](Working-with-Files)
- [Working with Cache](Working-with-Cache)
- [Modifying JSON](Modifying-JSON) — merge, deep copy
- [Examples](Examples) 

> [!NOTE]
> For more information about Markdown formatting and alerts, see [GitHub's discussion on Markdown alerts](https://github.com/orgs/community/discussions/16925). 