## Notes on SCSS folder structure so far

### Where shall things like this reside?
### HTML Advice
* Prevent IE from doing dumb stuff:
```HTML
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
```
* Instruct mobile device to keep viewport the amount of pixels it has available (prevents scrolling out)
```HTML
    <meta name="viewport" content="initial-scale=1.0, width=device-width">
```

* Minimize # of HTTP requests



### JS Advice
* Put JS calls at bottom of the page, right before closing body tag.
* Make JS external (AKA Cacheable)