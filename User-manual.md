Here are listed usage patterns how to apply Transparency.js to common front end development problems.

This manual is Wiki-based so please feel free to contribute examples for your own use cases.

[Creating attributes with Transparency](https://github.com/leonidas/transparency/wiki/Creating-DOM-element-attributes-with-Transparency)

[Manipulate DOM directly with Transparency and jQuery](https://github.com/leonidas/transparency/wiki/Manipulate-DOM-directly-with-Transparency-and-jQuery)

[Populating a table using Transparency and CoffeeScript](https://github.com/leonidas/transparency/wiki/Populating-a-table-using-Transparency-and-CoffeeScript)

[Populating a table using Transparency, jQuery, JSON and AJAX](https://github.com/leonidas/transparency/wiki/Populating-a-table-using-jQuery-and-AJAX)

[Using Transparency with Backbone](http://esa-matti.suuronen.org/blog/2012/05/28/rendering-javascript-templates-without-rendering/)

### Setting event handlers

Setting, e.g., `onclick` event handlers with directives is ugly and inefficient. Use your favorite javascript library instead. With JQuery, [`.on`](http://api.jquery.com/on/) is particularly good. See [To-do example](https://github.com/leonidas/transparency/tree/master/examples/todo-app) for
the details.

### Prepending/appending content, chat-like, infinity scroll manner

Define a separate DOM section as a template, render the data, clone the result and append it to your view. See
[Chat example](https://github.com/leonidas/transparency/tree/master/examples/chat) for the details.
