# Lesson Three - In and Out

In this lesson, we'll go over templating with partials, and those pesky controllers. 

## Goal

We're still working on "My Application" and storing everything to a directory called myapp.  If you want to actually write code, make sure you've done the previous lessons.  If you don't wanna, go to [In And Out](http://gaf3.github.io/dotroute/lessons/in-and-out) and follow along. 

## Codin'

### Application 

In myapp/js/myapp.js, add to what's already there so it looks like this:

```javascript
MyApp = new DoTRoute.Application();

MyApp.template("Home","Hello, world!");
MyApp.route("home","/","Home");

MyApp.template("Where","I'm at {{=MyApp.current.path.place}}.");
MyApp.route("where","/where/{place}","Where");

MyApp.route("location","/location/{at}",null,null,function() {
  alert("Switching it up!");
  this.application.go("where",this.application.current.path.at);
});

MyApp.partial("Header","<h1>Top Stuff</h1>");
MyApp.partial("Footer","Bottom Stuff");

var complex = "{{#def.Header}}\n" +
              "<p>I came in through the {{=it.door}} door.</p>\n" + 
              "{{#def.Footer}}";

MyApp.template("Complex",complex,null,MyApp.partials);

MyApp.controller("Doors",null,{
  front: function() {
    this.it = {door: "front"};
    this.application.render(this.it);
  },
  back: function() {
    this.it = {door: "back"};
    this.application.render(this.it);
  },
  side: function() {
    this.it = {door: "side"};
    this.application.render(this.it);
  },
  check: function() {
    alert("Make sure you check the " + this.it.door + " door.");
  }
});

MyApp.route("south","/south/","Complex","Doors","front");
MyApp.route("north","/north/","Complex","Doors","back","check");
MyApp.route("east","/east/","Complex","Doors","side");
```

### Index

The myapp/index.html file is fine as is.

## What's Happening

### The Doors

Now open the file index.html in a browser and you should still see "Hello, world!".

Now add #/south/.  You should see "Top Stuff" with "I came in through the front door" and all the door links at the bottom.

Clicking "#/north", you should see "Top Stuff" with "I came in through the back door" and still all the door links at the bottom.

Clicking anything from "#/north" you should see a pop up "Make sure you check the back door." before switching.

Lot going on here.  Let's go over it bit by bit. 

### Partials

```javascript
MyApp.partial("Header","<h1>Top Stuff</h1>");
```

This registers a partial template in our application.  Partials are for bits of templating you want to use over and over again.  This commands takes the string we send and stores it to the partials object by "Header".  Do 

```javascript
MyApp.partials.Header
```

in the console to see. 

Though not compiled when you register them, you can put all sorts of logic in them.  We'll use that in a later lesson.  For now, understand

```javascript
MyApp.partial("Footer","Bottom Stuff");
```

does the same with registering a simple footer.

With the partials registered, we can use them in templates.

```javascript
var complex = "{{#def.Header}}\n" +
              "<p>I came in through the {{=it.door}} door.</p>\n" + 
              "{{#def.Footer}}";

MyApp.template("Complex",complex,null,MyApp.partials);
```

This compiles and registers a template called "Complex" using our partials.  Our template string has references to the names of our partials and we're sending our applications partials object as the last object in our template() call.

This is all from doT.js. Our doTRoute.js template() function calls the doT.js template() function, and its third argument can be an object, by which partials are referenced by name.

What's the null in our call?  That's compile settings you can send to doT.js.  Consult [doT.js](http://olado.github.io/doT/index.html) for more. I haven't used them yet. 

Looking at it in the console:

```javascript
MyApp.templates.Complex.toString()
```

we can see it just replace the references with the strings in our partials.  Nothing fancy, but useful for large, repetitive content. 

#### Get Set

What is =it. in the template?  That's what you'll usually see in templates for rendering data.  That's the object sent to our application's render function.  We'll see how it gets set in a bit. 

### Controllers

Here's the big one, Elizabeth:

```javascript
MyApp.controller("Doors",null,{
  front: function() {
    this.it = {door: "front"};
    this.application.render(this.it);
  },
  back: function() {
    this.it = {door: "back"};
    this.application.render(this.it);
  },
  side: function() {
    this.it = {door: "side"};
    this.application.render(this.it);
  },
  check: function() {
    alert("Make sure you check the " + this.it.door + " door.");
  }
});
```

Like the other similar functions, this registers a controller and stores it to our application's controllers object.  Controllers in doTRoute.js bundle related functionality around a common set of data (read "model" if you want).  You could probably write an app using only route enter/exit functions, but using controllers makes things easier to understand. 

The first argument is the name you want to reference the controller by.  Check out our app's controllers object in the console to see:

```javascript
MyApp.controllers.Doors
```

The second optional argument is a controller you want to extend, meaning copy its properties.  This can be a full fledge controller, or, as in most cases, just a the name of a controller already registered.  We'll proably do this in a later lesson. 

The third argument is the functions you want to define for this controller.  These functions are typically used as the enter functions on a route, but can have other purposes too.  

We can see this in the routes that follow:

```javascript
MyApp.route("south","/south/","Complex","Doors","front");
MyApp.route("north","/north/","Complex","Doors","back","check");
MyApp.route("east","/east/","Complex","Doors","side");
```

With the fourth argument "Doors" for all these, we're saying use the Doors controller with these routes.  This is used as shorthand for specifying the enter and exit functions for the route.  Note:

```javascript
MyApp.route("south","/south/","Complex","Doors","front");
```

Instead of sending an anonymous function for a route enter function, we're telling our app to use the front function on the Doors controller.  Nothing amazing, just line up the names for what you want. 

Similarlly:

```javascript
MyApp.route("north","/north/","Complex","Doors","back","check");
```

says use the Doors controller's back function for enter and its check function for exit. 

Looking at these functions, we can finally where =it.'s at. 

```javascript
  front: function() {
    this.it = {door: "front"};
    this.application.render(this.it);
  },
```

It comes from the controller's it object. 

Pulling all this together, we can see end to end how routes and controllers interact:

1. When the hash is set to "#/south/", the south route is matched.  
2. Once matched, our app calls its enter function, which is the Doors controller's front function.  
3. That function sets the controller context to an object where the door attribute equals "front".  
4. That object is then sent to the application's render function
5. Our Complex template then renders "I came in through the front door"

The same is true with the north route.  The only difference is the data and it also has an exit function that pops up you should check the back door every time you leave the route. 

If you're wondering, yes, you don't have to have a property called it in your controller. You can send whatever you want to render as an object.  I've been doing this so far because it's clear that the it in controller is the it in the template.  

It's also nice to maintain that information for other calls, like for the check function. 

But as said before, use whatever makes sense to you. 

## Conclusion

Feel free to compare it to the one I made at [In And Out](http://gaf3.github.io/dotroute/lessons/in-and-out) if you haven't already.

So this ends the tool box lessons, lessons for showing you what it can do.  Subsequent lessons will be more cookbook based, i.e. if you want to do this, here's how. 

And enough of this drab looking bullcrap.  Let's do something pretty. 