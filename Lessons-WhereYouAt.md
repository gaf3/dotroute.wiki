# Lesson One - Hello World

In this lesson, we'll go over routing parameters, functions, and how to work with controllers. 

## Goal

We're still working on "My Application" and storing everything to a directory called myapp.  If you want to actually write code, make sure you've done the previous lesson.  If you don't, go to [Where You At](http://gaf3.github.io/dotroute/lessons/where-you-at) and follow along. 

## Codin'

### Application 

In myapp/js/myapp.js, add to what's already there so it looks like this:

```javascript
MyApp = new DoTRoute.Application();

MyApp.template("Home","Hello, world!");
MyApp.route("home","/","Home");

MyApp.template("Where","I'm at {{=MyApp.current.path.place}}.");
MyApp.route("where","/where/{place}","Where");

MyApp.route("another/location","/another/location/{place}/{:^\\d+$}","Where",null,function() {
  if (this.application.current.path.place == "Work" && this.application.current.paths[3] > 6) {
    alert("Heading home!");
    this.application.go("where","Home");
  } else {
    this.application.render();
  }
});
```

### Index

The myapp/index.html file is fine as is.

## What's Happening

### Where

Now open the file index.html in a browser and you should still see "Hello, world!".

Now add #/where/Home.  You should should see "I'm at Home".  Let's go over what happened.

```javascript
MyApp.template("Where","I'm at {{=MyApp.current.path.place}}.");
```

This added a template like we did before, only this this time we actually used the templating engine, specifically interpolation.  Take a look see at what the template function is doing:

```javascript
MyApp.templates.Where.toString()
```

It's just taking exactly what we put in and creating a string with it.  This is the power of doT.js.  It's simple, efficient, and let's us do whatever we what. 

In this case, we're using the MyApp.current.path object.  Since this is regular ass JavaScript and our MyApp is in the global name space, we can just access it in our template.  Now how that place attribute was set is from the route.

```javascript
MyApp.route("where","/where/{place}","Where");
```

This registers a route as we did before, but the path is different.  Putting a name in curly braces allows a match on anything and stores that anything to the name in the curly braces.  You can see it in the pattern:

```javascript
MyApp.routes["where"].patterns
```

As you can see, we need an exact path of "where" for the first object and then we have no requirements for the second, just a parameter to store to. 

That's why in our template all we have to say is MyApp.current.path.place and we get the place pararmeter in the current path. 

### Another Location

Now throw #/another/location/Work/5 at the end of index.html.  You should see "I'm at Work".  

If that works, change it to #/another/location/Work/blah (replacing what you did before).  Nothing should happen (except an exception in the console). 

Now try #/another/location/Work/7 (replacing again). You should see a pop ip say "Heading home!" and then "I'm at Home".  If you notice, the URL changed too. 

There's a lot going on.  Let's break down the route. 

```javascript
MyApp.route("another/location","/another/location/{place}/{:^\\d+$}","Where",null,function() {
  if (this.application.current.path.place == "Work" && this.application.current.paths[3] > 6) {
    alert("Heading home!");
    this.application.go("where","Home");
  } else {
    this.application.render();
  }
});
```

First the path.  To see what that's doing, let's take a gander:
```javascript
MyApp.routes["another/location"].patterns
```
First, see why we're referencing routes that way?  Can't throw a slash in regular object notation.  Second, the last one's a regex now.  Type
```javascript
MyApp.routes["another/location"].patterns[3].regex
```
to see it.

Unlike the exact matching we've been doing, this is some fancier pattern matching.  It basically says I want nothing but numbers. 

The "Where" as the third argument means use the Where template.  The next 


Feel free to compare it to the one I made at [Hello World](http://gaf3.github.io/dotroute/lessons/hello-world) if you haven't already.
