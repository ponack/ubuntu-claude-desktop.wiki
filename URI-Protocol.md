# URI Protocol

Ubuntu Claude Desktop registers the `claude://` URI scheme, allowing you to send questions from the browser, terminal, or other applications.

## Scheme

```
claude://ask?q=<URL-encoded question>
```

## Usage

### From terminal

```bash
xdg-open "claude://ask?q=What%20is%20the%20speed%20of%20light"
```

### From a browser

Create an HTML link:

```html
<a href="claude://ask?q=Explain quantum computing">Ask Claude</a>
```

### From a script

```bash
#!/bin/bash
# Encode the question and open it
question=$(python3 -c "import urllib.parse; print(urllib.parse.quote('$*'))")
xdg-open "claude://ask?q=$question"
```

## Behavior

When a `claude://ask?q=...` URL is opened:

1. The app window is shown and focused
2. A new conversation is created
3. The question is automatically sent
4. Claude begins streaming a response

## Limits

- Query text is capped at 10,000 characters for safety
- Only the `ask` path is currently supported
- The question is URL-decoded before sending

## Comparison with DBus

| Feature | URI Protocol | DBus |
|---------|-------------|------|
| Works from browser | Yes | No |
| Works from terminal | Yes | Yes |
| Works from scripts | Yes | Yes |
| Show/Hide control | No | Yes |
| Quick-ask toggle | No | Yes |
| Requires app running | No (launches it) | Yes |
