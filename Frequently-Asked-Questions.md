### Why should I use DOM based templating and Transparency?

* innerHTML based templating is SLOW.
* Javascript is a powerful language. Why use anything less for the template logic?
* Transparency templates are valid HTML and play nice with other tools.
* [Micro Templates Are Dead](http://blog.nodejitsu.com/micro-templates-are-dead)

### What to do if the data does not match the templates?

The whole point is to use _[Ubiquitous Language](http://en.wikipedia.org/wiki/Domain-driven_design)_, so first, take a look on your data and templates and eliminate the differences. If that's not feasible, there's couple of options:

* Use directives to provide the mapping
* Preprocess the data to match template before feeding it to `Transparency.render()`.

### How do I create event handlers?

You certainly can set, e.g., `onclick` with directives

```javascript
directives = {
  foo: function() {return {onclick: "alert('Foobar')"};}
};
```

However, that's ugly and inefficient. I'd recommend using a [`jQuery.on`](http://api.jquery.com/on/) with 
an appropriate selector. See [To-do example](https://github.com/leonidas/transparency/tree/master/examples/todo-app) for
the details.

### How do I prepend/append content, e.g., in a chat application?

Define a separate DOM section as a template, render the data, clone the result and append it to your view. See
[Chat example](https://github.com/leonidas/transparency/tree/master/examples/chat) for the details.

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

### Is there other semantic template engines/frameworks?

* [KnockoutJS](http://knockoutjs.com/)
* [Plates](https://github.com/flatiron/plates)
* [Weld](https://github.com/hij1nx/weld)
* [Distal](http://code.google.com/p/distal/)
* [PURE](http://beebole.com/pure/documentation/)
