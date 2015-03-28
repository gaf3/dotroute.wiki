# Lesson Two - Where You At

In this lesson, we'll go over route parameters and route functions. 

## Goal

We're still working on "My Application" and storing everything to a directory called myapp.  If you want to actually write code, make sure you've done the previous lesson.  If you don't wanna, go to [Where You At](http://gaf3.github.io/dotroute/lessons/where-you-at) and follow along. 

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

In this case, we're using the MyApp.current.path object.  Since this is regular ass JavaScript and our MyApp is in the global name space, we can just access it in our template as MyApp.current.path.place.  

Now how that place attribute was set is from the route.

```javascript
MyApp.route("where","/where/{place}","Where");
```

This registers a route as we did before, but the path is different.  Putting a name in curly braces allows a match on anything and stores that anything to the name in the curly braces.  You can see it in the pattern:

```javascript
MyApp.routes["where"].patterns
```

There you go. We need an exact path of "where" for the first object and then we have no requirements for the second, just a parameter to store to. 

That's why all we have to say in our template is MyApp.current.path.place and we get the place pararmeter in the current path. 

### Another Location

Now throw #/location/Work/ at the end of index.html.  You should see a pop up say "Switching it up!" and then "I'm at Work".  If you notice, the URL changed too. 

There's a little more going on than before.  Let's break down the route. 

```javascript
MyApp.route("location","/location/{at}",null,null,function() {
  alert("Switching it up!");
  this.application.go("where",this.application.current.path.at);
});
```

The path is like before, though different pattern and parameter.  With the third and foruth arguments null, we're saying we're not going to bother with a template or controller. With the fifth set to a function, we're saying we want to execute that function when that route's entered. 

That function is pretty simple.  It pops up a message about switching things up and demonstrates a new function, go().  You'll use this function a lot.  It's basically a client side redirect.  The go() function takes it a route, and any parameters the route needs and contructs a link (using the documented link() function) and then sets the browsers hash with it.

Pulling it all together, when we created the route, we gave it an enter function, so it didn't create the default.  With no need to render, we had no need for a template.  When we entered the route, we got our pop up, and then swtiched things over to our other route. 

#### MyApp vs. this.application

If you notice, in our template we referenced our app as "MyApp" but it our enter function we referenced it as "this.application".  Honestly, my reasoning is murky.  All routes and controllers reigstered through an app know who their app is, so might as well use it for this.application.  In a render function, however, this.application or this.current won't work.  So since we're force to use MyApp in templates, for consistency we might went to use it routes in controllers. 

I decided against that, though not strongly, because the more you can use this.application, the more portable code will be.  It's easier to reuse without switching all the MyApp's.  Is that the best decision?  Not sure.  My feelings were the template logic should often be simple and only call on the app in few specific cases.  Whereas with routes and controllers, the app's going to be referenced a lot.  We'll see.

Another way it is to be consistent in your development (across multiple apps) and always use MyApp or application as the application variable. 

You could also always send the application as part of the it object, like it.application.  I'm open to ideas.  Whatever's cleanest and easiest is fine with me.

These alternatives are totally up to you.  I'm not saying you have to do it one way or another.  Just what's made sense so far for me.

## Conclusion

Ok, that's it so far for this lesson.  You now understand route parameters and functions!

Feel free to compare it to the one I made at [Where You At](http://gaf3.github.io/dotroute/lessons/where-you-at) if you haven't already.
