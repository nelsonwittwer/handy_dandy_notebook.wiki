# [Puppeteer](https://github.com/GoogleChrome/puppeteer/blob/master/docs/api.md)

Puppeteer allows you automate a Chromium instance to direct a browser programatically. Great for scraping, testing, etc.

### Setup

```javascript
(async () => {
  const browser = await puppeteer.launch({
  opts:...
});
```

Common options:

- headless (bool) - allows you to specify wether or not you want to graphically display the browser
- slowMo (integer milliseconds)  // slow down by 250ms
- devtools (bool) - allows you to open dev tools for breakpoints, etc

### Debugging

In order to put in a breakpoint, you must have `devtools: true` when you launch the browser.

From there, this lil beauty will open a breakpoint when needed:

```javascript
await page.evaluate(() => {debugger;});
```

