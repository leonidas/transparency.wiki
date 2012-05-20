### How do I create attributes?

With directives.

Template:

```html
<div id="template">
  <a class="my-item"></a>  
</div>
```

Javascript:
```javascript
$(document).ready(function() {

  data = {
    link: "http://opensourcehacker.com",
    title: "Open Source Hacker"
    };

  directives = {
    'my-item': { 
          href: function() { return this.link; },
          text : function() { return this.title }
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
