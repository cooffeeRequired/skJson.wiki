# Modifying JSON ✏️

This guide covers how to modify JSON in skJson.

> **Skript 2.15+** / skJson **6.0.0+**. See [Installation](Installation).

## Path write effect (6.0)

Preferred syntax for nested updates:

```applescript
set {_data} to parse "{""user"": {""name"": ""Alex""}}" as json
set value at path "user.name" in {_data} to "Bob"
set value of json path "score" in {_data} to 100
```

Uses a dedicated effect — faster than indirect setters in hot loops. See [What's new in 6.0](Whats-New-in-6.0).

## Merge & copy (5.5+)

### Deep copy
```applescript
set {_original} to json from "{""count"": 1, ""nested"": {""flag"": true}}"
set {_copy} to deep copy of {_original}
set value "count" of {_copy} to 99
# {_original} is unchanged
```

### Merge (shallow vs deep)
```applescript
set {_base} to json from "{""a"": 1, ""shared"": {""x"": 1}}"
set {_patch} to json from "{""b"": 2, ""shared"": {""y"": 2}}"

merge {_patch} into {_base}
# shallow: replaces whole "shared" object

merge {_patch} into {_base} deeply
# deep: merges nested keys under "shared"
```

### Remove / delete path
```applescript
set {_json} to json from "{""a"": 1, ""nested"": {""x"": 1}}"
remove path "nested.x" from {_json}
delete path "a" in {_json}
```

More aliases: [English syntax aliases](English-Syntax-Aliases).

---

## Basic Modifications 📝

### Setting Values
```applescript
# Set value using path
set json value "x.y" of {_json} to 1
set json values "x.y" of {_json} to 2, 3 and 4

# Set using literal syntax
set {_json}.list to "[]"
set {_json}.object to "{}"
set {_json}.object.key to "value"
set {_json}.object.val to "value 2"
```

### Adding Values
```applescript
# Add to array using path
add 10 to json array "x.y.z[]" of {_json}
add 20 and 30 and "lol" to json array "x.y.z" of {_json}

# Add using literal syntax
add 40 and "K" to {_json}.list
add location(0, 0, 0) and location(0, 0, 1) to {_json}.list
add 10 to {_json}.object
```

### Removing Values
```applescript
# Remove from array using path
remove 10 from json array "x.y.z" of {_json}
remove "lol" from json array "x.y.z" of {_json}

# Remove using literal syntax
remove 1 and 40 from {_json}.list
remove "good" from {_json}.list
remove "value" and "value 2" from {_json}.object
```

### Deleting Values
```applescript
# Delete using path
delete json value "x" of {_json}
delete json values "x.y" of {_json}

# Delete using literal syntax
delete {_json}.object
delete {_json}.list
delete {_json}.list[0]
```

### Getting Values
```applescript
# Get using path
set {_value} to json value "x.y" of {_json}
set {_values::*} to json values "x.y" of {_json}

# Get using literal syntax
send {_json}.list.0 #* -> 1
send {_json}.list.1 #* -> 2
send {_json}.list.2 #* -> "good"
send {_json}.list #* -> 1, 2, "good"
send {_json}.object.key #* -> "value"
```

### Removing All Values
```applescript
# Remove all using path
remove all 1 from json values "x.y" of {_json}
remove all 2 and 3 from json values "x.y" of {_json}

# Remove all using literal syntax
remove all 1 from {_json}.list
remove all "value" from {_json}.object
```

### Resetting Values
```applescript
# Reset using path
reset json array "x.y.z" of {_json}
reset json object "x.y" of {_json}

# Reset using literal syntax
reset {_json}.object
```

## Advanced Operations 🚀

### Working with Arrays
```applescript
# Access array elements
set {_first} to {_json}.items[0]

# Get array size (use "json size of" on Skript 2.15+)
set {_size} to json size of {_json}.items
set {_rootSize} to json size of {_json}

# Add multiple values
add 1, 2 and 3 to {_json}.items
```

### Working with Objects
```applescript
# Get all keys
set {_keys::*} to all keys of {_json}

# Check if key exists
if {_json} has key "name":
    send "Name exists!"

# Remove multiple keys
remove key "key1" and "key2" from {_json}
```

## Best Practices 💡

1. Always validate data before modification
2. Use meaningful path names
3. Handle errors appropriately
4. Keep JSON structure consistent
5. Document complex modifications
6. Use proper JSON formatting
7. Handle null values appropriately

## Examples 📚

### User Profile Update
```applescript
# Update user profile
set {_json}.user.name to "John Doe"
set {_json}.user.age to 30
set {_json}.user.address.city to "London"
set {_json}.user.address.country to "UK"
add "admin" to {_json}.user.roles
```

### Inventory Management
```applescript
# Add item to inventory
set {_item} to json from "{'id': '123', 'name': 'Sword', 'quantity': 1}"
add {_item} to {_json}.inventory.items

# Update item quantity
set {_json}.inventory.items[0].quantity to 5

# Remove item
remove {_json}.inventory.items[0]
```

### Complex Structure Modification
```applescript
# Create complex structure
set {_json} to json from "{r: [10, 20], a: {b: true}}"

# Modify nested structure
set json value "r[0].A" of {_json} to "classic set - array - nested"
set json value "r[1].c" of {_json} to "troll"
set json value "r[1].d" of {_json} to "troll 2"
set json value "r[1].e[0].x.b" of {_json} to "troll 3"
```

## Common Issues and Solutions 🔍

### Invalid Path
```applescript
# Check if path exists before modification
if {_json} has key "user":
    set {_json}.user.name to "John"
else:
    send "User path does not exist!"
```

### Type Mismatch
```applescript
# Ensure correct type
if json type of {_json}.age is json-primitive:
    set {_json}.age to 25
else:
    send "Age must be a number!"
```

### Value Removal
```applescript
# Remove specific value
remove false from {_json}

# Remove all occurrences
remove all false from {_json}

# Remove from specific path
remove values true from {_json}.a
```

## Next Steps 👣

- Return to [Working with Requests](Working-with-Requests)
- Check out [Working with Cache](Working-with-Cache)
- Learn about [Working with Files](Working-with-Files)
- View [Examples](Examples) for more usage examples
- See [Creating JSON](Creating-JSON) 

> [!NOTE]
> For more information about Markdown formatting and alerts, see [GitHub's discussion on Markdown alerts](https://github.com/orgs/community/discussions/16925).
