# Application

Main object in the framework

## Object

- target - jQuery target for rendering. Used as $(application.target).
- pane - Window for rendering. Used as $(application.target,application.pane.document).
- routes - Object of all routes. Used as application.routes.{route name}.
- routing - Order of all routes. Used as part of matching.  First added is first matched.
- partials - Object of all partials. Used as application.partials.{partial name}.
- templates - Object of all templates. Used as application.templates.{template name}.
- controllers - Object of all controllers. Used as application.controllers.{controller name}.
- current - Object of what's current. 
  - controller - Current controller that was routed to. Can be null if current route lacks a controller.
  - route - Current route
  - paths - Array of what's in the path. 
  - path - Parameters object from path as defined by the route. 
  - query - Parameters object from the query. Not used for routing. 

### Examples with current

```
Hash: "#/this/that/5/" => current.paths: ["this","that","5",""]
Hash: "#/this/that/5/" => Route: "/this/{thing}/{id}/" => current.path: {thing: "this",id: 5}
Hash: "#/this?that=3" => current.query: {that: "3"}
```

## constructor(target,pane,wait)

Creates an application.  

- target(='body') - jQuery target for rendering. Assigned to this.target
- pane(=window) - Window for rendering. Assigned to this.pane
- wait(=false) - Whether to wait before starting app.  Used in the unit tests.

### Suggestions

Do name as bumpy camels: MyApp.  Makes it look important. 

### Examples

```javascript
// This is the most typical usage
MyApp = new DoTRoute.Application();

// This is how you'd open a test app
testing = window.open("", "_blank", "width=200, height=100");
testing.document.write("<span></span>");
MyTestApp = new DoTRoute.Application("span",testing,true);
```

## start() 

Adds events listeners on hashchange and load.  Normally called by default as part of the contructor.  Might need to add some unload action for route exiting. 

### Examples

```javascript
testing = window.open("", "_blank", "width=200, height=100");
testing.document.write("<span></span>");
MyTestApp = new DoTRoute.Application("span",testing,true);
/* Perform some other setup here */
MyTestApp.start();
```

## partial(name,text)

Registers a partial, which is used in templates. 

See [Partials](https://github.com/gaf3/dotroute/wiki/Partials) for usage.

## template(name,text,custom,data)

Compiles and registers a template, which takes data and formats for web pages. 

See [Templates](https://github.com/gaf3/dotroute/wiki/Templates) for usage.

## controller(name,base,actions)

Registers a controller, a bundle of related functionality.  If requested, will extend from another. 

See [Controllers](https://github.com/gaf3/dotroute/wiki/Controllers) for usage.

## route(name,path,template,controller,enter,exit)

Registers a route, which maps patterns against a hash and calls functions. 

See [Routes](https://github.com/gaf3/dotroute/wiki/Routes) for usage.

## link(route,[arguments]) 

Generates a link to a route, including wildcard and/or parameter values
- route - The name of a registered route or an actual route object to link to.  Typically just the name. 
- arguments - Multiple extra arguments to set for non exact matches, parameters, regexes, etc. 

Note:If you send it a string for the route and that string isn't the name of a registered route, it'll throw an exeception.

### Examples

```javascript
MyApp = new DoTRoute.Application();

MyApp.route("base","/");
MyApp.link("base");
// Returns "#/"

MyApp.route("fun/times","/fun/times/");
MyApp.link("fun/times");  // Note the use of the route name, not the path
// Returns "#/fun/times/"

var where = MyApp.route("where","/where/{place}");
MyApp.link(where,"Home"); // Using an actual route instead of the name
// Returns "#/where/Home"

MyApp.route("specific","/this/{id:\\d+}");
MyApp.link("specific",5);
// Returns "#/this/5"

MyApp.link("specific","fun");
// Returns "#/this/fun" but should it throw an exception instead?

MyApp.route("full","/that/{:^\\d+$}/{:^\\w+$:i}/");
MyApp.link("full",5,"edit");
// Returns "#/that/5/edit/"

MyApp.link("nope");
// Throws DoTRoute.Exception("Can't find route: nope")
```

Obivously, these make more sense templates than in code.  Here's how you use these in a template with some anchor tags:

```html
<a href="{{= MyApp.link('base'); }}">Base</a>
<a href="{{= MyApp.link('fun/times')); }}">Fun Times</a>
<a href="{{= MyApp.link('where','Home'); }}">I'm Home</a>
<a href="{{= MyApp.link('specific',5); }}">Specific #5</a>
<a href="{{= MyApp.link("full",5,"edit"); }}">Edit Full #5</a>
```

Which'll generate:

```html
<a href="#/">Base</a>
<a href=""#/fun/times/">Fun Times</a>
<a href="#/where/Home">I'm Home</a>
<a href="#/this/5">Specific #5</a>
<a href="#/that/5/edit/">Edit Full #5</a>
```

You can also use what's in the path as arguments to your links.  Say you're at "#/specific/7" and want to create that edit link.

Here's the template:

```html
<a href="{{= MyApp.link('full',MyApp.current.path.id,'edit'); }}">Edit Full #{{=MyApp.current.path.id}}</a>
```

Which'll generate:

```html
<a href="#/that/7/edit/">Edit Full #7</a>
```

## go(route,[arguments]) 

Jumps to a route, including wildcard and/or parameter values. Does this by calling link() and setting the location hash. 
- route - The name of a registered route or an actual route object to link to.  Typically just the name. 
- arguments - Multiple extra arguments to set for non exact matches, parameters, regexes, etc. 

If you send it a string starting with "#/" for the route, it'll just use that to set the hash and not even check routes. 

Note:If you send it a string for the route and that string doesn't start with "#/" and isn't the name of a registered route, it'll throw an exeception.

### Examples

```javascript
MyApp = new DoTRoute.Application();

MyApp.route("base","/");
MyApp.link("base");
// Jumps to base

MyApp.route("fun/times","/fun/times/");
MyApp.go("fun/times");  // Note the use of the route name, not the path
// Jumps to fun/times

var where = MyApp.route("where","/where/{place}");
MyApp.go(where,"Home"); // Using an actual route instead of the name
// Jumps to where with MyApp.current.path.place = "Home" 

MyApp.route("specific","/this/{id:\\d+}");
MyApp.go("specific",5);
// Jumps to where with MyApp.current.path.id = "5" 

MyApp.go("specific","fun");
// Throws DoTRoute.Exception("Unable to route: #/this/fun")

MyApp.route("full","/that/{id:^\\d+$}/{:^\\w+$:i}/");
MyApp.go("full",5,"edit");
// Jumps to full with MyApp.current.path.id = 5 and MyApp.current.paths = ["that","5","edit"]

MyApp.go("nope");
// Throws DoTRoute.Exception("Can't find route: nope")
```

Obivously, these make more sense templates than in code.  Here's how you use these in a template with some button:

```html
<button OnClick="MyApp.go('base')">Base</button>
<button OnClick="MyApp.go('fun/times'))">Fun Times</button>
<button OnClick="MyApp.go('where','Home')">I'm Home</button>
<button OnClick="MyApp.go('specific',5)">Specific #5</button>
<button OnClick="MyApp.go('full',5,'edit')">Edit Full #5</button>
```

Which'll is already pure HTML, so what you see up there is exactly. what you get.  And since it's pure HTML, mind the quotes.  Notice how we're using " for the OnClick and ' for the function arguments.  Since we're not in doT.js as we would be with links we have to be careful. 

But you can do interesting things with templates.  Say you're at "#/specific/7" and want to create that edit button.

Here's the template:

```html
<button OnClick="MyApp.go('full',{{=MyApp.current.path.id}},'edit')">Edit Full #{{=MyApp.current.path.id}}</button>
```

Which'll generate (because this is actually a template):

```html
<button OnClick="#/that/7/edit/">Edit Full #7</button>
```

## at(route,[arguments]) 

Determines if at a route, including wildcard and/or parameter values. Does this by checking the curret route and matching arguments to current paths. 
- route - The name of a registered route or an actual route object to link to.  Typically just the name. 
- arguments - Multiple extra arguments to check for non exact matches, parameters, regexes, etc. 

It'll only check the arguments if you send them.  To check later arguments while skipping earlier, jsut set earlier to null. 

### Examples

```javascript
MyApp = new DoTRoute.Application();

MyApp.route("base","/");
MyApp.at("base") // False
MyApp.go("base");
MyApp.at("base") // True

MyApp.route("full","/that/{id:^\\d+$}/{:^\\w+$:i}/");
MyApp.go("full",5,"edit");
MyApp.at("full") // True
MyApp.at("full",4) // False
MyApp.at("full",5) // True
MyApp.at("full",5,"edit") // True
MyApp.at("full",null,"edit") // True
```

Obivously, these make more sense templates than in code.  Here's how you use these in a template with some special classes for active links:

```html
<a href="{{= MyApp.link('base'); }}" {{?MyApp.at('base')}}class="active"{{?}}>Base</a>
<a href="{{= MyApp.link('fun/times')); }}" {{?MyApp.at('fun/times')}}class="active"{{?}}>Fun Times</a>
<a href="{{= MyApp.link('where','Home'); }}" {{?MyApp.at('where','Home')}}class="active"{{?}}>I'm Home</a>
<a href="{{= MyApp.link('specific',5); }}" {{?MyApp.at('specific',5)}}class="active"{{?}}>Specific #5</a>
<a href="{{= MyApp.link("full",5,"edit"); }}" {{?MyApp.at('full',5,"edit")}}class="active"{{?}}>Edit Full #5</a>
```

Which'll generate while at "#/":

```html
<a href="#/" class="active">Base</a>
<a href=""#/fun/times/">Fun Times</a>
<a href="#/where/Home">I'm Home</a>
<a href="#/this/5">Specific #5</a>
<a href="#/that/5/edit/">Edit Full #5</a>
```

And will generate while at "#/that/5/edit":

```html
<a href="#/">Base</a>
<a href=""#/fun/times/">Fun Times</a>
<a href="#/where/Home">I'm Home</a>
<a href="#/this/5">Specific #5</a>
<a href="#/that/5/edit/" class="active">Edit Full #5</a>
```

You can also use what's in the path as arguments to your links.  Say you're at "#/specific/7" and want to create that edit link with active.

Here's the template:

```html
<a 
  href="{{= MyApp.link('full',MyApp.current.path.id,'edit'); }}" 
  {{?MyApp.at('full',MyApp.current.path.id,'edit')}}class="active"{{?}}
>Edit Full #{{=MyApp.current.path.id}}</a>
```

Which'll generate:

```html
<a 
  href="#/that/7/edit/"
  class="active"
>Edit Full #7</a>
```

## render(it,template,target,pane) 

Renders a template.

- it - Context to use for template data
- template(this.current.route.template) - Template function to use
- target(this.target) - jQuery target for rendering.
- pane(this.pane) - Window for rendering.

All this does is call the template function with the it as its data and sends the results to the $(target) in the pane window. 

Btw, the it argument doesn't have a default, but it's fine to send a null if the template isn't looking for it.  

This is typically used in the route enter function with a controller. 

```javascript
MyApp = new DoTRoute.Application();

MyApp.template("View",'This is my data: {{=this.it.data}}');

MyApp.controller("Viewer",null,{
  data: function() {
    this.it = {data: someAPI.data(this.application.current.path.id)};
    this.application.render(this.it);
  }
});

MyApp.route("view","/view/{id:^\\d+$}","View","Viewer","data");

// Going to #/view/5, calls Viewer.data() which grabs 5's data and creates a page with that data.
```

Notice that we're not specifying the template. That means the function is just using the current route's template. This is automagic but useful.  So far, I've seen many routes use the same controller so it makes sense to just use the current routes template rather than specify it.

In really simple pages, there isn't a controller at all.  So the route can just can the application's render function and it'll just work.  If this automagic becomes confusing, I'll get rid of it.

## refresh() 

Refreshes the current route.  Nothing fancy, just calls the interal router as if there was a hash change.

### Examples

I've been using this in controllers after saving to my API's. 

```javascript
MyApp = new DoTRoute.Application();

MyApp.template("Edit",
  '<input type="text" id="data" value="{{=this.it.data}}"/>' +
  '<button OnClick="MyApp.controllers.Saver.save()">Save</button>'
);

MyApp.controller("Saver",null,{
  data: function() {
    this.it = {data: someAPI.data(this.application.current.path.id)};
    this.application.render(this.it);
  },
  save: function() {
    someAPI.save(this.application.current.path.id,$("#data").val());
    this.application.refresh();
  }
});

MyApp.route("edit","/edit/{id:^\\d+$}","Edit","Saver","data");

// Going to #/edit/5, calls Saver.data() which grabs 5's data and creates a page with it and a Save button.
// Clicking the Save button takes the current value of data, saves it to 5, and then refreshes the edit page.
```

If you notice, we're setting the data with the template and grabbing it with jQuery.  Some folks might not like this, preferring a two way model instead.  While that would work fine here, the moment the set and get need to be different, that pattern breaks down. 

I understand there'd be less chance of errors if the mechanism in each direction was the same, but if you do miss the value or the id, it's real easy to figure it out with FireBug or the like.  I'd rather work towards easy to understand code than a nanny style paradigm. 

