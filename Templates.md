# Templates

## Object

Templates aren't objects in an Application.  Just names mapped to functions outputted by doT.template(). Used as application.templates.{template name}.

## Application.template(name,text,custom,data)

Compiles and registers a template which can then be used by routes. 
- name - What to reference the template by in the app.
- text - Text to use in the template, first arg to doT.template().
- custom - Custom compile settings, second arg to doT.template().
- data - Compile time rendering data, second arg to doT.template(). Used mainly for partials.

Returns the template's compile function. This usually isn't needed as templates are typically referenced by name. 

## Suggestions

Do name as bumpy camels: Home, PlayRun. This is good to distinguish it from route names and follows along with partials. 

## Examples

```javascript
MyApp = new DoTRoute.Application();

MyApp.template("Simple","What's up, {{=MyApp.current.path.buddy}}?");
MyApp.route("hey","/hey/{buddy}","Simple");
```

Navigating to "#/hey/Joe" displays:

```html
What's up, Joe?
```

You can also load templates locally from the file system using ajax. 

Say you have a file, stuff/things.dot:

```html
<p> I like {{=it.stuff}} things</p>
```

You can load it like so

```javascript
MyApp = new DoTRoute.Application();
MyApp.template("People",$.ajax({url: "stuff/things.dot", async: false}).responseText);
```

There's better ways with error checking and such, but this works. 

For including other templates check out the [Partials](https://github.com/gaf3/dotroute/wiki/Partials) section.

See [doT.js](http://olado.github.io/doT/index.html) for more on how templating works.


