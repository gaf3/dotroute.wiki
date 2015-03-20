# Partials

## Object

Partials are even less so in an Application.  Just names mapped to strings. Used as application.partials.{partial name}.

See doT.template() for more.

## partial(name,text)

Registers a partial template which can then be used by other templates. 
- name - What to reference the partial by in the app.
- text - Text to use in the template

Returns the partial's text. This usually isn't needed as partials are typically referenced by name. 

It doesn't compile the partial at this point.  That'll be done when it's used by another template.

Suggestion: name as bumpy camels: Header, DesignTabs. Then the app's partials can be sent as data to the template function and referenced easily from within that template.

```javascript
MyApp = new DoTRoute.Application();

MyApp.partial("Header","<h1>Top Stuff</h1>");
MyApp.partial("Footer","Bottom Stuff");

// Note the use of partials as the last arg
MyApp.template("Complex","{{#def.Header}}<p>I came in through the {{=it.door}} door.</p>{{#def.Footer}}",null,MyApp.partials);
```

