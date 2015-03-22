# Lesson One - Hello World

In this lesson, we'll create a basic app to understand the skeleton of doTRoute.js. 

## Goal

We're creating an app called "My Application" and storing everything to a directory called myapp.  We're putting JavaScript files in myapp/js, we'll have a one page centered around index.html, and we'll keep our app itself in one file in myapp/js.  You don't always have to do it this way, and for larger apps you'll want to separate things, but that's what I'm going with here. 

### But I don't want to write code!

Oh fine, skip all the coding parts and go here: [Hello World](http://gaf3.github.io/dotroute/tutorials/hello-world) for the Test section on. You can type in all the console commands I mention from there and see the haps. 

## Codin'

### Dependencies

So start off by creating the directory for your app, myapp.  Then create a directory called js in it. 

First grab [jQuery](http://jquery.com/) and [doT.js](http://olado.github.io/doT/) from the respective places and place them in myapp/js.

Then grab doTRoute.js from the repo [here](https://github.com/gaf3/dotroute/blob/master/src/doTRoute.js), and place it in myapp/js. 

### Application 

Let's start off with a real basic application file.  In myapp/js, create a file myapp.js because yo dawg.  Here's its contents:

```javascript
MyApp = new DoTRoute.Application();

MyApp.template("Home","Hello, world!");
MyApp.route("home","/","Home");
```

### Index

Now create a file myapp/index.html:

```html
<!DOCTYPE html>
<html>
    <head>
        <title>My Application</title>
        <script src="js/jquery.js"></script>
        <script src="js/doT.js"></script>
        <script src="js/doTRoute.js"></script>
        <script src="js/myapp.js"></script>
    </head>
    <body>
    </body>
</html>
```

### Test

Now open the file index.html in a browser and you should see "Hello, world!".

## WHAT DID YOU DO!?!?!?

Yeah yeah, your first app in three lines. Wheee! But my goal here is to educate, not impress. So let's break down step by step what happened.  First the HTML.

### HTML

```html
<script src="js/myapp.js"></script>
```

Including your code caused it to run. So let's go over that. 

### JavaScript

```javascript
MyApp = new DoTRoute.Application();
```

This created an application object.  Since you sent no arguments (which would have been target, pane, and wait), those undefineds defaulted to the body tag (target) of the current window (pane).  That's where your app going to render templates by default: in the body tag of the current window. 

Ya, so that means you can do different tags (actually jQuery search expressions) and in different windows.  In fact, the unit tests don't bother with mocking or anything.  They just open new windows and test in an alternate reality, where cats and dogs are friends. 

Back in this reality, since no wait argument was sent, the app is going to immediately start listening to changes on that window's hash.  So every time that hash changes, your app is going to say "I DID SOMETHING!".

```javascript
MyApp.template("Home","Hello, world!");
```

This compiled and registered the template code "Hello, world!" (which is the text argument) to a template named "Home" (the name argument).  The purpose of a template is to take in some data (or none in this case) merge with a design, and output some HTML.  

In doTRoute.js, a compiled template is just a function that takes in an object and spits out the HTML rendered using that object, straight up from doT.js.  

Registering just means it can be referenced by name in other aspects of your app.  Your app does this by assigning that compiled function to MyApp.templates.Home.  Open up FireBug or whatever and type 
```javascript
MyApp.templates.Home.toString()
```
in the console you should see what your function actually looks like.

Now there were two other arguments you didn't set, custom and data, but we'll go over those later.  For now, let's figure out what happened with the route. 

```javascript
MyApp.route("home","/","Home");
```

This created and registered a route named "home" (name argument) which will try to match "/" (path argument) and grabbed the "Home" template for rendering. The purpose of a route is to take browser URL's hash (The stuff after and including the #) and do something.  

In doTRoute.js, a route maps a path to actions, like mapping "/" to rendering the template "Home".  Now registered, other aspects can reference the route by name as it's tied to.  Go ahead and type
```javascript
MyApp.routes["home"]
```
in the console you should see your route (you'll see in later lessons why we use this notation instead).  

The application also added the route's name to to the list MyApp.routing.  The list is maintained so that the application will check routes' paths in the same order you added them, keeping things predictable.  Type
```javascript
MyApp.routing
```
in the console to see the list of route names. 

Also, that path argument wasn't merely left as is.  It was broken down into more manageable chunks and stored in your route's patterns attribute.  First the front "/" was trimmed off.  Then it was split the remaining "/".  Since we didn't put anything about parameters or regexes (more later), it created a patterns for an exact much of, well. nothing.  Just type in the console 
```javascript
MyApp.routes["home"].patterns
```
to see what I mean.

We'll get to how this matched in a sec.  Later, we'll get to what happened with the three other arguments we didn't set, controller, enter, and exit.

So with all the pieces in place, we can go over what your application did for ya. 

### Application

When the page loaded, your application's router() function was called. Oh btw, that function isn't in the docs because you'll never call it directly.  The purpose of the router is to look at the hash and determine which way the code should go, which route it should take.  

It did this by first calling match(), another function not in the docs.  That took the hash, assumed "#/" if blank, and then promptly trimmed off the front "#/" (ya, that seems silly now) and split it up by "/" and assigned that [""] array to the MyApp.current.paths variable.  Check it out in the console if you want.
```javascript
MyApp.current.paths
```

Then the app went through MyApp.routing, which is the list of routes in the order they were added, and tried to find a match.  The only route we have is "home" which has patterns of [{exact: ""}].  Since the paths array of [""] matches [{exact: ""}] exactly, the application set a few things, including MyApp.current.route to our "home" route.  Type 
```javascript
MyApp.current.route
```
to see. Once set, the application called our "home" route's enter function. 

Wait a second, we didn't specify an enter function.  Yep, this is the wee bit of automagic in doTRoute.js. Here's what happened when we created the route, retcon flashback style.  

With no enter argument, an anonymous function that calls the application's render function was assigned to that route's enter attribute.  So when our home route was entered, the application just rendered that route's template (the render function uses the current route's template if none is specified).  

Also, an empty anonymous function was assigned to the route's exit attribute.  This is so we can exit the route and have a callback waiting for us.  

Check them out in the console:
```javascript
MyApp.routes["home"].enter.toString()
MyApp.routes["home"].exit.toString()
```

What about controller?  
```javascript
MyApp.routes["home"].controller
```
We don't need no stinkin' controller!  But we will in a later lesson. 

Once the application render function was called, it called MyApp.current.route.template() and produced "Hello, world!".  That HTML was then sent to $(MyApp.target,MyApp.pane.document).html(<right in here>) and our body tag back in index.html now says "Hello, world!".

Feel free to compare it to the one I made at (http://gaf3.github.io/dotroute/tutorials/hello-world)[http://gaf3.github.io/dotroute/tutorials/hello-world] if you haven't already.