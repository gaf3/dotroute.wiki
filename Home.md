# doTRoute.js

# Purpose

doTRoute.js isn't meant to be fancy or all encompassing.  It's for when you have an API that does most of the work and you need something to make the pretty.  It's not intended as a replacement for Angular.js or Ember.js.  They're good when lots of the business logic is client side.  doTRoute.js is when most of the logic is server side.  You should use it to route displays as if they were separate web pages and from there just use regular ass code(tm). 

# Typical Flow

1. You change the location hash ie, "#/this/that"
2. That triggers an event listener in your application object.
3. Your application object tries to match that hash against the route paths you defined, in the order you registered them.
4. With the first matching route, the application calls its enter function which usually is defined on a controller you registered. 
5. Enter function grabs some data, merges it with a template, and displays a page in the body tag. 
6. You do what you do on the page until you change the hash, and the cycle repeats. 

Now there can be more (or less) to it than that.  There's a exit function called on the previous route before you enter the new one.  Your controller can also respond to JavaScript actions on the page.  You can embed references to your controllers directly in your templates.  You also can have a route rending a template without a controller, or even a route that just redirects to another hash.  But this flow is a good starting point in understanding what's going on.

From here, consult the different docs:
- [Application](https://github.com/gaf3/dotroute/wiki/Application) - The main object
- [Templates](https://github.com/gaf3/dotroute/wiki/Templates) - Pages you'd like to display with placeholders for data as much logic as JavaScript natively provides.
- [Partials](https://github.com/gaf3/dotroute/wiki/Partials) - Bits of pages that you use over and over, like headers, footer, tab display, retro issues of Cat Fancy. 
- [Routes](https://github.com/gaf3/dotroute/wiki/Routes) - How your app translates hash urls into doin' stuff. 
- [Controllers](https://github.com/gaf3/dotroute/wiki/Controllers) - A means of bundling related functionality in areas. 

I also plan to work on a cookbook of common needs and solutions.  Feel free to message me with your needs. 

# Suggestions

Included are some suggested naming conventions.  These are just suggestions based on what's worked well so far (keep in mind, at the time of this writing the framework is 4 days old).  The framework doesn't depend on any sort of naming convention for automagic or anything.

Along those lines, please feel free to suggest any changes.  Not a JavaScript expert in any sense. 

# Reference

Make sure you check out [doT.js](http://olado.github.io/doT/index.html) for how to do templating.

# Reasons for Creating

## Issues

I've been working with Ember.js and Angular.js and realized at the core, my goals differ from their authors' goals. 

### Explicit/Implicit

Not a slight against Ember.js and Angular.js specifically, I've found many frameworks do a lot of automagic under the hood.  While this pattern is great for getting simple applications up and running quickly, it often makes complex applications harder, especially if the framework's core philosophy didn't anticipate what your application is trying to do. 

I prefer to write more code if it's easier to read and understand, else you're merely trading initial dev time (fixed cost) later maintenance time (variable cost), and that just doens't add up.

### Data Binding

I neither need nor want data binding.  In the example Todo app for Ember, the ability to change a title multiple places simultaneously, while neato, is something I can't fathom ever needing.  I feel many of emberizing/angularizing hoops I'm having to jump through revolve around just that.  So for my needs, it's a high cost with little gain.  

### Logicless Templates

All templates have logic, that's what makes them a template and not a static file.  When you use a templating system that's called "logicless," it means you move the exact same logic you'd put in a template to some other part of the code.  You see this most common with simple boolean expressions have to be set as a variable in the model only to be used in if statements somewhere else (which is logic btw). This separates what's happening from where it's used and creates more code that is harder to understand. 

### The _____ Way

This seems to be a rising problem with frameworks in general.  Often they have their own version of functionality that are less encompassing than what's already there.  This often results in constantly having to do things the _____ way, and unless the authors anticipated your application's goals, you'll end up writing klugey looking code, or worse, be blocked.

## Goals

### Play Nice

I find jQuery very useful, doT.js looks promising, and thought routing shouldn't be to tough.  I wanted all these pieces to work together and use what they've done vs. build on it.  I want to make it easy to call a route function from an OnClick tag, do something in a controller from outside it, and it all just work.

### Beyond CRUD

For my applications, I'm doing a lot more than modifying a single model at a time.  Most of what I do is verb based, not noun based.  I never even planned to even stick with MVC strictly.

### Native Asynchronicity

I want asynchronous calls to work the way the good JavaScript Lord intended.  A route start can make an async calls that'll later call the template render command or something along those lines.

### Keep It Simple

All and all, I didn't want to pack in a bunch of automagic features that makes your first app a few lines of code.  It's not the first day of a project I care about.  It's all the other days. I wanted to take patterns that we'd normally do over and over and abstract them with easy to use functionality.

