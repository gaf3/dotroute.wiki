# doTRoute.js

# Purpose

doTRoute.js isn't meant to be fancy or all encompassing.  It's for when you have an API that does most of the work and you need something to make the pretty.  You should use it to route displays as if they were separate web pages and from there just use regular ass code&trade;.

See the <a href="http://gaf3.github.io/dotroute/">main site</a> for more on reasons for creating and the like. For nuts and bolts, consult the Documentation links below.

# Typical Flow

1. You change the location hash ie, "#/this/that"
2. That triggers an event listener in your application object.
3. Your application object tries to match that hash against the route paths you defined, in the order you registered them.
4. With the first matching route, the application calls its enter function which usually is defined on a controller you registered. 
5. Enter function grabs some data, merges it with a template, and displays a page in the body tag. 
6. You do what you do on the page until you change the hash, and the cycle repeats. 

Now there can be more (or less) to it than that.  But this flow is a good starting point in understanding what's going on.

From here, consult the different docs:
- [Tutorial](https://github.com/gaf3/dotroute/wiki/Tutorials) - Start here if you're new to doTRoute.js.  The other docs are basically reference. 
- [Application](https://github.com/gaf3/dotroute/wiki/Application) - The main object
- [Templates](https://github.com/gaf3/dotroute/wiki/Templates) - Pages you'd like to display with placeholders for data as much logic as JavaScript natively provides.
- [Partials](https://github.com/gaf3/dotroute/wiki/Partials) - Bits of pages that you use over and over, like headers, footer, tab display, retro issues of Cat Fancy. 
- [Routes](https://github.com/gaf3/dotroute/wiki/Routes) - How your app translates hash urls into doin' stuff. 
- [Controllers](https://github.com/gaf3/dotroute/wiki/Controllers) - A means of bundling related functionality in areas. 

Make sure you check out [doT.js](http://olado.github.io/doT/index.html) for how to do templating.

