# Routes

## Object

Maps a hash pattern to actions.

- application - The application that created the route
- name - The name of the route used for referencing. Used as application.routes.{route name}
- path - The path in text for matching hashes. Can have parameters and/or regular expressions.

```
"/this/that/" matches "#/this/this/" 
"/this/{thing}/" matches "#/this/*/" and whatever's in * ends up in application.current.path.thing
"/this/{:^\\d+$}/{:^\\w+$:i}/" matches "#/this/(any number)/(any word, case insensitive)/"
"/this/{id:\\d+}" matches "#/this/(any number)" and the number ends up in application.current.path.id
```

- patterns - The compile path for matching hashes

```
"/this/that/" becomes \[{exact: "this"},{exact: "that"},{exact: ""}] (Note the last blank, trailing /'s matter!)
"/this/{thing}/" becomes [{exact: "this"},{parameter: "thing"},{exact: ""}]
"/this/{:^\\d+$}/{:^\\w+$:i}/" becomes [{exact: "this"},{regex: /^\d+$/},{regex: /^\w+$/i},{exact: ""}]
"/this/{id:\\d+}" becomes [{exact: "this"},{parameter: "id",regex: /^\d+$/},{exact: ""}]
```

- template - The template object for this route.  Used by application.render in that if not template is specified, uses the current route's template. 
- controller - The controller object for this route.  Can be used to grab the controller's it context. 
- enter - Function called with entering the route.  Can be anonymous or part of its controller.
- exit - Function called with exiting the route.  Can be anonymous or part of its controller. 

## Application.route(name,path,template,controller,enter,exit)

Registers and wires up a route in your app
- name - What to reference the route by in the app.
- path - How to match to the route (see Route above for more)
- template - Optional template to use.  Can be a template function or the name of a template registered in the app.
- controller - Optional controller to use.  Can be a controller object or the name of a controller registered in the app.
- enter - Function to call when the route is enter.  Can be a function or the name of a function in the route's control. If no function is specified, an anonymous function that calls the route's application's render (which uses the default routes template) function will be generated and assigned.
- exit - Function to call when the route is exited.  Can be a function or the name of a function in the route's control. If no function is specified, an empty anonymous function will be generated and assigned.
Returns the created route object. This usually isn't needed as routes are typically referenced by name. 

## Suggestions

Do name similar to the path. For example if your path is "/stores/{id}/update/", you should call the route "stores/update".  This makes code fairly clear as to your intent.

## Examples

```javascript
MyApp = new DoTRoute.Application();

MyApp.template("Simple","What's up?");
MyApp.route("base","/","Simple");
```

Navigating to #/ (or blank) shows "What's up?"

```javascript
MyApp.template("Where","I'm at {{=this.application.current.path.place}}.");
MyApp.route("where/at","/where/at/{place}","Where");
```

Navigating to #/where/at/Home shows "I'm at Home."

```javascript
MyApp.route("location","/location/{at}",null,null,function() {
  alert("Switching it up!");
  this.application.go("where/at",this.application.current.path.at);
});
```

Navigating to #/location/Work pops up "Switcing it up!" and then shows "I'm at Work."

For routing with controllers, check out the [Controllers](https://github.com/gaf3/dotroute/wiki/Controllers) section.
