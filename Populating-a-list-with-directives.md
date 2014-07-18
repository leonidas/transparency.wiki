Sample is raw javascript, json, and HTML.

## JSON Sample

''' javascript

{
    "made-with-title": "made with:",
    "made-with-items": [
        {
            "href": "http://leaverou.github.io/prefixfree/",
            "icon": {
                "src": "media/img/logos/prefixfree.jpg",
                "title": "Prefix-Free"
            }
        },
        {
            "href": "http://modernizr.com",
            "icon": {
                "src": "media/img/logos/modernizr.jpg",
                "title": "Modernizr"
            }
        },
        {
            "href": "http://jquery.com",
            "icon": {
                "src": "media/img/logos/jquery.png",
                "title": "jQuery"
            }
        }
    ],
}

'''

## HTML Sample (reference class or data-bind)

''' html

<div class="col-md-6">
    <p data-bind="made-with-title"></p>
    <!-- li items will repeat -->
    <ul class="made-with-items">
        <li>
            <a data-bind="link" target="_blank">
                <img class="icon" />
            </a>
        </li>
    </ul>
</div>

'''

## JavaScript Sample

''' javascript

directive: {
    "made-with-items": {
        link: {
            href: function () { return this.href; }
        },
        // This was counter intuitive
        icon: {
           src: function () { return this.icon.src; },
           title: function () { return this.icon.title; }
       }
    }
}

$('#yourpage').render(data, directive);
'''