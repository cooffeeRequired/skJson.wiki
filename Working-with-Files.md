# Working with Files 📁

This guide covers how to work with JSON files using skJson.

## File Operations 🔧

### Creating New Files
```skript
# Create empty JSON file
create json file "data.json"

# Create file with content
create json file "data.json" and write to it "{'name': 'John'}"

# Create with configuration
create json file "data.json" with configuration[replace=true, encoding=UTF-8]
```

### Binding Files
```skript
# Bind JSON file to a storage ID
bind json file "data.json" as "my-storage"

# Bind with watcher
bind json file "data.json" as "my-storage" and let bind storage watcher
```

### Unbinding Files
```skript
# Unbind storage
unbind json storage id "my-storage"
```

## File Watchers 👀

### Setting Up Watchers
```skript
# Bind storage watcher
bind storage watcher to "my-storage"

# Unbind storage watcher
unbind storage watcher from "my-storage"
```

### Watcher Events
```skript
on json watcher file change:
    set {_file} to event-file
    set {_uuid} to event-uuid
    set {_content} to event-json
    send "File %{_file}% has been changed!"
```

## File Management 📂

### Checking File Existence
```skript
if json file "data.json" exists:
    send "File exists!"
```

### Getting All JSON Files
```skript
# Get all JSON files in a directory
set {_files::*} to all json files from dir "plugins/Skript/data"
```

### File Path Operations
```skript
# Get file path from watcher event
on json watcher file change:
    set {_path} to event-file
    send "Changed file: %{_path}%"
```

## Best Practices 💡

1. Always use meaningful storage IDs
2. Implement proper error handling
3. Use file watchers for real-time updates
4. Keep file paths consistent
5. Use appropriate file encoding
6. Handle file permissions correctly
7. Backup important files regularly

## Examples 📚

### Player Data Storage
```skript
# Create player data file
create json file "plugins/Skript/playerdata/%player's uuid%.json"

# Bind to storage
bind json file "plugins/Skript/playerdata/%player's uuid%.json" as "player-%player's uuid%"

# Save player data
set {_data} to json from "{'name': '%player%', 'lastLogin': '%now%'}"
set json storage of id "player-%player's uuid%" to {_data}
save json storage id "player-%player's uuid%"
```

### Configuration File
```skript
# Create config file
create json file "plugins/Skript/config.json" and write to it "{'debug': false, 'maxPlayers': 100}"

# Bind with watcher
bind json file "plugins/Skript/config.json" as "config" and let bind storage watcher

# Watch for changes
on json watcher file change:
    if event-uuid is "config":
        send "Configuration has been updated!"
```

### File System Operations
```skript
# List all JSON files in directory
set {_files::*} to all json files from dir "plugins/Skript/data"

# Process each file
loop {_files::*}:
    set {_json} to json from file loop-value
    if json type of {_json} is json-object:
        send "Processing file: %loop-value%"
```

## Common Issues and Solutions 🔍

### File Not Found
```skript
# Always check if file exists
if json file "data.json" exists:
    set {_json} to json from file "data.json"
else:
    send "File not found!"
```

### Permission Issues
```skript
# Make sure the plugin has write permissions
create json file "data.json" with configuration[replace=true]
```

### File Encoding
```skript
# Specify encoding when creating file
create json file "data.json" with configuration[encoding=UTF-8]
```

## Next Steps 👣

- Learn about [Working with Cache](Working-with-Cache)
- Explore [Working with Requests](Working-with-Requests)
- See how to [Modify JSON](Modifying-JSON)
- Check out [Examples](Examples) for more usage examples
- Return to [Creating JSON](Creating-JSON) 

> [!NOTE]
> For more information about Markdown formatting and alerts, see [GitHub's discussion on Markdown alerts](https://github.com/orgs/community/discussions/16925). 