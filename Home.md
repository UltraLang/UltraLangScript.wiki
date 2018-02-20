Welcome to UltraLangScript! UltraLangScript is a JavaScript library built for running everywhere. It is still in development, but here are the basics:

### Hosting

There currently isn't a hosted version of UltraLangScript, so you will need to host your own. Download [main.js](https://github.com/UltraLang/UltraLangScript/blob/master/main.js) to your server and link it with a `script` tag.

### Basic Syntax

The basic syntax is easy to learn. Every UltraLangScript command starts with `u(selector)` and then has more after it. For example:
```javascript
u("body").style({backgroundColor: "red"})
```
### Selectors

You can use selectors to select different things. They are different from CSS selectors. To use CSS selectors, see [Using CSS Selectors](#using-css-selectors) at the bottom of this page.
#### Classes

Classes use `u(".class")`

#### IDs

IDs use `u("#id")`