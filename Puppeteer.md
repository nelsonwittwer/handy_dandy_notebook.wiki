# [Puppeteer](https://github.com/GoogleChrome/puppeteer/blob/master/docs/api.md)

Puppeteer allows you automate a Chromium instance to direct a browser programatically. Great for scraping, testing, etc.

### Setup

```javascript
(async () => {
  const browser = await puppeteer.launch({
  opts:...
});

Common options:

- headless (bool) - allows you to specify wether or not you want to graphically display the browser
