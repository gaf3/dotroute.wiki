# Templates

## Object

Templates aren't objects in an Application.  Just names mapped to functions outputted by doT.template(). Used as application.templates.{template name}.

See doT.template() for more.

## template(name,text,custom,data)

Compiles and registers a template which can then be used by routes. 
- name - What to reference the template by in the app.
- text - Text to use in the template, first arg to doT.template().
- custom - Custom compile settings, second arg to doT.template().
- data - Compile time rendering data, second arg to doT.template(). Used mainly for partials.
Returns the template's compile function. This usually isn't needed as templates are typically referenced by name. 

Suggestion: name as bumpy camels: Home, PlayRun. This is good to distinguish it from route names and follows along with partials. It can then be referenced easily as  part of templates: MyApp.templates.Home.

```javascript
MyApp = new DoTRoute.Application();

MyApp.template("Simple","What's up?");
   
MyApp.partial("Header","<h1>Top Stuff</h1>");
MyApp.partial("Footer","Bottom Stuff");

// Note the use of partials as the last arg
MyApp.template("Complex","{{#def.Header}}<p>I came in through the {{=it.door}} door.</p>{{#def.Footer}}",null,MyApp.partials);
```

See doT.template() for more.


