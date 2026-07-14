# Browser Automation Workflow

Step-by-step for scraping/interacting with web pages using the agent's built-in browser tools.

## When to Use

- Scrape dynamic content rendered by JavaScript (single-page apps)
- Fill forms, click buttons programmatically
- Extract structured data from complex pages

## Golden Path

### 1. Navigate First

```javascript
browser_navigate("https://example.com")
```

### 2. Wait for Content to Render

For SPAs and lazy-loaded content:
```javascript
// Scroll incrementally to trigger lazy loading
for (let i = 0; i < 5; i++) {
    browser_scroll(500)
    await new Promise(r => setTimeout(r, 1000))
}
```

### 3. Extract Content

```javascript
// Get visible text + links
browser_get_content()

// Get full HTML source
browser_get_html()

// Run custom JS in page context (advanced)
browser_eval("document.title")
browser_eval("JSON.stringify([...document.querySelectorAll('a')].map(a => a.href))")
```

### 4. Interact with Elements

```javascript
// Click by text, CSS selector, or link
browser_click("Submit Button")
browser_click(".btn-primary")

// Fill input fields
browser_fill("username", "myuser@example.com")

// Navigate back/forward
browser_back()
browser_forward()
```

## Debugging

```javascript
// Check console errors/warnings from the page
browser_console()

// Inspect network requests (fetch/XHR only)
browser_network(30)
```

## Pitfalls

- **Dynamic content not rendered** — If you read the page immediately after navigating, JS may still be loading. Always scroll and wait before extracting.
- **Infinite scroll pages** — Set a max iteration limit to avoid scrolling forever.
- **Network requests not captured** — `browser_network` only captures fetch/XHR (not main document, images, CSS). Don't rely on it for full-page loads.
- **Console may be incomplete or spoofed** — Treat console output as advisory, not ground truth.

## Quick Reference

| Tool | Use |
|------|-----|
| `browser_navigate` | Load a URL |
| `browser_get_content` | Read visible text + links |
| `browser_scroll` | Scroll by pixels (positive = down) |
| `browser_click` | Click an element |
| `browser_fill` | Type into an input field |
