### What problems Transparency solves?

Transparency is mainly used as a client-side templating solution. A common use case could be where a web browser fetches JSON data via AJAX and renders dynamic parts of a page depending on this data.

Transparency can be used on a server-side with Node.js.

### Why should I use Transparency and DOM based templating?

* Javascript is a powerful language. Why use anything less for the template logic? No nee to learn yet another microlanguage.
* Transparency templates are valid HTML and play nice with other tools.
* Transparency templates do not need to be compiled and do not contribute to page load latency
* Transparency's method of operating on DOM nodes is faster than strings and innerHTML 
* [Micro Templates Are Dead](http://blog.nodejitsu.com/micro-templates-are-dead)

### Where can I contact developers for further support?

Try 

* #transparency.js IRC channel on irc.freenode.net - [Web IRC access](http://webchat.freenode.net/)
* [Google discussion group](http://groups.google.com/group/transparencyjs)

### How fast is it?

[Transparency.js vs Handlebars](http://jsperf.com/transparency-vs-handlebars-infinite-list)

[DOM templates vs. innerHTML templates](http://jsperf.com/dom-vs-innerhtml-based-templating/366)

### Why Transparency.js is so fast?

Transparency operates on DOM nodes instead of creating strings and then putting the resulting text through the (browser) HTML parser. Javascript engines driving DOM manipulation code have become faster and faster making this approach the fastest way of dealing with HTML templating.  

There are variations between different web browsers and use cases but generally even in the worst scenario Transparency is at least as fast as competing solutions.

Also because Transparency templates do not need to be separately parsed or compiled Transparency does not increase the page load or Javascript code start-up time unlike the alternatives.

### How small it is?

Transparency is written in [CoffeeScript](http://coffeescript.org) programming language which
translates itself to more or less human-readable Javascript source code.

The translated .js file is 11 kBytes and minified version 4 kBytes as writing of this.

### What license Transparency.js uses?

MIT 

### What to do if the data does not match the templates?

The whole point is to use _[Ubiquitous Language](http://en.wikipedia.org/wiki/Domain-driven_design)_, so first, take a look on your data and templates and eliminate the differences. If that's not feasible, there's couple of options:

* Use directives to provide the mapping
* Preprocess the data to match the template before feeding it to `Transparency.render()`.

### How do I create event handlers?

Setting, e.g., `onclick` event handlers with directives is ugly and inefficient. Use your favorite javascript library instead. With JQuery, [`.on`](http://api.jquery.com/on/) is particularly good. See [To-do example](https://github.com/leonidas/transparency/tree/master/examples/todo-app) for
the details.

### How do I prepend/append content, e.g., in a chat application?

Define a separate DOM section as a template, render the data, clone the result and append it to your view. See
[Chat example](https://github.com/leonidas/transparency/tree/master/examples/chat) for the details.

### Should I use Transparency on server-side?

Probably not. On the server-side the templates would go through string -> DOM -> fill -> string transformation. On the client side the templates go through string -> DOM -> fill transformation. In most cases there would not be benefits running Transparency on the server, unless you simply prefer the API cleanliness.

If you need something similar to Transparency you might want to check Plates (below).

### How do I create attributes?

With directives.

Template:

```html
<div id="template">
  <a class="name"></a>  
</div>
```

Javascript:
```javascript
$(document).ready(function() {

  data = {
    link: "http://opensourcehacker.com",
    name: "Open Source Hacker"
    };

  directives = {
    name: function(elem) { 
          return {href: this.link};
      }
    };

  $("#template").render(data, directives);
});
```

Output:
```html
<div id="template">
  <a class="name" href="http://opensourcehacker.com">Open Source Hacker</a>  
</div>
```

### Are there other semantic template engines/frameworks?

* [KnockoutJS](http://knockoutjs.com/)
* [Plates](https://github.com/flatiron/plates)
* [Weld](https://github.com/hij1nx/weld)
* [Distal](http://code.google.com/p/distal/)
* [PURE](http://beebole.com/pure/documentation/)
