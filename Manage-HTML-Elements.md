### Setting and getting innerHTML
Simply use `u().set(innerHTML)` and `u().get()`

**Note:** Most commands that get data, such as `u().get()` return the value of the first result. For example, `<p>hello</p><p>world</p>` and `u("p").get()` will return `"hello"`. See [Extracting Elements](#extracting-elements)

### Attributes
`u.set(attr,value)` and `u().get(attr)` are used for attributes

#### Multiple uses
Many UltraLangScript commands have multiple uses. UltraLangScript automatically determines what to do based on arguments and the type of selector used.

### Event listeners

Event listeners can be added using `u().on(event,listener)`. For example, `u("p").on("click",function (){u("p").set("clicked!")})`.
### Adding Children

Use `u().add(childUltraLangObject)` to add children.

**Note:** This ONLY accepts UltraLang element objects. Use `u("div").add(u("<p>hello</p>"))`, not `u("div").add(document.getElementById("p"))`