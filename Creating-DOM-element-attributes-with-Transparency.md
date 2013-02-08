### How do I create attributes?

With directives.

Template:

```html
<div class="template">
  <a class="my-item"></a>
  <p class="my-desc"></p>  
</div>
```

Javascript:
```javascript
$(document).ready(function() {

  data = {
    link: "http://opensourcehacker.com",
    title: "Open Source Hacker",
    desc: "<b>Hacking</b> is just another <i>service</i> I offer"
    };

  directives = {
    'my-item': { 
          href: function() { return this.link; },
          text : function() { return this.title; }
     },
    'my-desc': {
          html: function() { return this.desc; }
     }
  };

  $(".template").render(data, directives);
});
```

Output:
```html
<div class="template">
  <a class="my-item" href="http://opensourcehacker.com">Open Source Hacker</a>
  <p class="my-desc">
    <b>Hacking</b>is just another
    <i>service</i>I offer</p>
</div>
```
[JSFiddle](http://jsfiddle.net/V9KPA/)