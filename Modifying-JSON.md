# Modifying JSON 🔧

This guide covers how to modify and manipulate JSON data in skJson.

## Basic Modifications 📝

### Setting Values
```coffee
# Set value using path
set {_json}.name to "John"
set {_json}.age to 25

# Set nested values
set {_json}.user.address.city to "New York"

# Set value using JSON path
set value of json path "user.address.city" in {_json} to "New York"
```

### Adding Values
```coffee
# Add to array
add "item1" to {_json}.items
add "item2" to {_json}.items

# Add to object
set {_json}.newField to "value"

# Add to JSON path
add "item" to json path "items" in {_json}
```

### Removing Values
```coffee
# Remove from array
remove "item1" from {_json}.items

# Remove from object
remove {_json}.oldField

# Remove using JSON path
remove value of json path "items.0" in {_json}
```

## Advanced Operations 🚀

### Working with Arrays

~~ set {_last} to {_json}.items[-1] ~~ # comming soon
```coffee
# Access array elements
set {_first} to {_json}.items[0]

# Get array size
set {_size} to json size of {_json}.items

# Add multiple values
add 1, 2 and 3 to {_json}.items
```

### Working with Objects
```coffee
# Get all keys
set {_keys::*} to all keys of {_json}

# Check if key exists
if {_json} has key "name":
    send "Name exists!"

# Remove multiple keys
remove key "key1" and "key2" from {_json}
```

## JSON Path Operations 🗺️

### Using JSON Path
```coffee
# Create JSON path
set {_path} to json path "user.address.city" in {_json}

# Add to path
add "newCity" to {_path}

# Set value using path
set value of json path "user.address.city" in {_json} to "New York"
```

### Path Validation
```coffee
# Check if path exists
if {_json} has values "user.address.city":
    send "Path exists!"

# Check if key exists in path
if {_json} has key "user.address.city":
    send "Key exists in path!"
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
```coffee
# Update user profile
set {_json}.user.name to "John Doe"
set {_json}.user.age to 30
set {_json}.user.address.city to "London"
set {_json}.user.address.country to "UK"
add "admin" to {_json}.user.roles
```

### Inventory Management
```coffee
# Add item to inventory
set {_item} to json from "{'id': '123', 'name': 'Sword', 'quantity': 1}"
add {_item} to {_json}.inventory.items

# Update item quantity
set {_json}.inventory.items[0].quantity to 5

# Remove item
remove {_json}.inventory.items[0]
```

### Complex Structure Modification
```coffee
# Create complex structure
set {_json} to json from "{r: [10, 20], a: {b: true}}"

# Modify nested structure
set value of json path "r[0].A" in {_json} to "classic set - array - nested"
set value of json path "r[1].c" in {_json} to "troll"
set value of json path "r[1].d" in {_json} to "troll 2"
set value of json path "r[1].e[0].x.b" in {_json} to "troll 3"
```

## Common Issues and Solutions 🔍

### Invalid Path
```coffee
# Check if path exists before modification
if {_json} has key "user":
    set {_json}.user.name to "John"
else:
    send "User path does not exist!"
```

### Type Mismatch
```coffee
# Ensure correct type
if json type of {_json}.age is json-primitive:
    set {_json}.age to 25
else:
    send "Age must be a number!"
```

### Value Removal
```coffee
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