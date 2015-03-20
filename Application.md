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

```
URL: "#/this/that/5/" => current.paths: ["this","that","5",""]
URL: "#/this/that/5/" => Route: "/this/{thing}/{id}/" => current.path: {thing: "this",id: 5}
URL: "#/this?that=3" => current.query: {that: "3"}
```

## constructor(target,pane,wait)

Creates an application.  

- target(='body') - jQuery target for rendering. Assigned to this.target
- pane(=window) - Window for rendering. Assigned to this.pane
- wait(=false) - Whether to wait before starting app.  Used in the unit tests.

Suggestion:  name as bumpy camels: MyApp.  Makes it look important. 

```javascript
// This is the most typical usage
MyApp = new DoTRoute.Application();

// This is how you'd open a test app
testing = window.open("", "_blank", "width=200, height=100");
testing.document.write("<span></span>");
MyTestApp = new DoTRoute.Application("span",testing,true);
```

## start() 

Adds events listeners hashchange  Normally called by default as part of the contructor

```javascript
testing = window.open("", "_blank", "width=200, height=100");
testing.document.write("<span></span>");
MyTestApp = new DoTRoute.Application("span",testing,true);
// Perform some other setup
MyTestApp.start();
```

