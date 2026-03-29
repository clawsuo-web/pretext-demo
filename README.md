# pretext-demo

A React demo comparing two approaches to measuring multiline text height in the browser.

## Pages

### 📐 Traditional DOM Measurement
Uses `getBoundingClientRect()` on a hidden off-screen element.  
Every call forces a **layout reflow** — one of the most expensive browser operations.

### ⚡ pretext Library
Uses [`@chenglou/pretext`](https://github.com/chenglou/pretext) — measures text height via Canvas font metrics and pure arithmetic.  
**Zero DOM layout reflows.** Supports multilingual text, emoji, mixed bidirectional text.

## How to run

```bash
npm install
npm start
```

## Key insight

| Approach | Reflows per measurement | Notes |
|---|---|---|
| DOM (`getBoundingClientRect`) | 1 | Flushes pending styles, forces full layout recalculation |
| pretext `layout()` | 0 | Pure arithmetic over cached glyph widths |

For virtual lists, chat messages, or any UI requiring height estimation before render, pretext is significantly faster.

## Tech

- React 18 + TypeScript
- `@chenglou/pretext` v0.0.3
- `react-router-dom` for page routing
