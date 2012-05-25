# Context is everything

To measure a performance, one should first define the task. After that, the performance over that specific task can be measured. Clearly, any tool used for the task should produce the same end results, only with different performance.

Regarding template engines, there's no general 'performance' to be measured. It's either client-side performance or server-side performance.

**At the server-side**, the end result is a HTML string with rendered data values, e.g., something that Jade, Handlebars or numerous other template engines provide as an end result. After rendering, the HTML string is sent to the browser via HTTP.

**At the client-side**, HTML string provided by a template engine is just a part of the story. The goal at the client-side is to _show_ the results to the user, i.e., visible DOM elements with the data. For string-based template engines, it means that the result string needs to be set to `.innerHTML` attribute of the parent element. That's a significant part of the measurement, which is often forgotten.

This article is focused on client-side performance, as that's the primary target for Transparency.

# Show me the money

http://jsperf.com/transparency-vs-handlebars-finite-list/8  
http://jsperf.com/transparency-vs-handlebars-infinite-list/7  
http://jsperf.com/dom-vs-innerhtml-based-templating/366  

# How browsers work from template engine point of view?

# Strategies and tactics employed in Transparency