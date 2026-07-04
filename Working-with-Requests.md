# Working with Requests

HTTP support in skJson (requires **Skript 2.15+**, skJson **6.0.0+**).

> [!NOTE]
> **6.0 HTTP:** robust `add "key:value" to query params`, MOCK without network, HEAD empty body, shared client with configurable timeouts. **5.6:** async `as non blocking` + `on received http response` on success and failure.

See [What's new in 6.0](Whats-New-in-6.0) for the full list.

## Configuration (`plugins/SkJson/config.yml`)

```yaml
plugin:
  max-threads: 2                      # HTTP worker threads
  http-request-timeout-seconds: 30  # full request timeout
  http-connect-timeout-seconds: 10    # TCP connect timeout
```

## Request Basics 📝

### Creating Requests
```applescript
# Create a GET request
set {_request} to prepare GET request on "https://api.example.com/data"

# Create a POST request
set {_request} to prepare POST request on "https://api.example.com/create"

# Create other HTTP methods
set {_request} to prepare PUT request on "https://api.example.com/update"
set {_request} to prepare DELETE request on "https://api.example.com/delete"
set {_request} to prepare PATCH request on "https://api.example.com/patch"
set {_request} to prepare HEAD request on "https://api.example.com/status"
set {_request} to prepare MOCK request on "https://api.example.com/get"
```

> [!TIP]
> **MOCK** (6.0+) returns local JSON `{"mock":true}` with status 200 — no network call. Useful for testing scripts offline.

### Setting Request Properties
```applescript
# Set headers
set {_request}'s headers to "Content-Type: application/json"

# Set query parameters (6.0+ recommended)
reset query params of {_request}
add "page:1" to query params of {_request}
add "limit:10" to query params of {_request}

# Alternative: set multiple at once (comma-separated strings)
set query params of {_request} to "key:value", "page:1"

# Set request body
set {_request}'s body to json from "{'name': 'John'}"

# Set attachments
set {_request}'s attachments to attachment("*/test.json")
```

## Executing Requests 🚀

### Blocking (synchronous) — default

Runs on Skript's async thread, **waits** for the response, then continues the trigger.

```applescript
set {_request} to prepare GET request on "https://api.example.com/data"
execute {_request}

set {_response} to last response of {_request}
# or: set {_response} to {_request}'s response

if {_response}'s status is "OK":
    send body of {_response}
```

Does **not** fire `on http response` — use `last response of {_request}`.

### Non-blocking (asynchronous)

Returns immediately; response arrives on the **main thread** via event.

```applescript
execute {_request} as non blocking

on http response:
    if event-response's status is "OK":
        send body of event-response
    else:
        send "Request failed"
```

Aliases: `as non-blocking`, `as not blocking`.

The event runs for **success and failure** (timeout, connection error, invalid request).

## Working with Responses 📥

### Accessing Response Data
```applescript
# Get response body
set {_body} to body of {_response}

# Get response headers
set {_headers} to headers of {_response}

# Get status code
set {_status} to status code of {_response}
```

### Checking Response Status
```applescript
# Check if request was successful
if status of {_response} is "OK":
    send "Request successful!"
else:
    send "Request failed!"
```

### Response Headers
```applescript
# Access specific header
set {_content_type} to value "Content-Type" of headers of {_response}

# Loop through headers
loop values of headers of {_response}:
    send "Header: %json-key% = %json-value%"
```

## Best Practices 💡

1. Always handle errors appropriately
2. Use appropriate HTTP methods
3. Set proper headers
4. Handle timeouts
5. Validate responses
6. Use meaningful variable names
7. Implement proper error handling

## Examples 📚

### API Integration
```applescript
# Create API request
set {_request} to prepare GET request on "https://api.example.com/users"
set {_request}'s headers to "{'Authorization': 'Bearer %{_token}%'}"

# Execute request
execute {_request}

# Handle response
set {_response} to {_request}'s response
if status of {_response} is "OK":
    set {_users} to body of {_response}
    send "Users loaded successfully!"
```

### File Upload
```applescript
# Create upload request
set {_request} to prepare POST request on "https://api.example.com/upload"
set {_request}'s headers to "{'Content-Type': 'multipart/form-data'}"
set {_request}'s attachments to attachment("*/test.json")

# Execute request
execute {_request} as non blocking

# Handle response
on received response:
    if status of event-response is "OK":
        send "File uploaded successfully!"
```

### Query Parameters (6.0+)

```applescript
set {_request} to prepare GET request on "https://api.example.com/search"
reset query params of {_request}
add "q:test" to query params of {_request}
add "page:1" to query params of {_request}
add "limit:10" to query params of {_request}

execute {_request}
set {_response} to last response of {_request}
if status of {_response} is "OK":
    send body of {_response}
```

## Common Issues and Solutions 🔍

### Timeout Handling
```applescript
# Set timeout in headers
set {_request}'s headers to "{'Timeout': '5000'}"

# Handle timeout
if status of {_response} is "FAILED":
    send "Request timed out!"
```

### Error Handling
```applescript
# Check response status code
if status code of {_response} is 404:
    send "Resource not found!"
else if status code of {_response} is 500:
    send "Server error!"
```

### Request Validation
```applescript
# Validate request before sending
if {_request}'s body is set:
    execute {_request}
else:
    send "Request body is required!"
```

## Next Steps 👣

- See how to [Modify JSON](Modifying-JSON)
- Return to [Working with Cache](Working-with-Cache)
- Check out [Working with Files](Working-with-Files)
- View [Examples](Examples) for more usage examples
- Learn about [Creating JSON](Creating-JSON) 

> [!NOTE]
> For more information about Markdown formatting and alerts, see [GitHub's discussion on Markdown alerts](https://github.com/orgs/community/discussions/16925). 