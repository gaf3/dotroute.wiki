# Lesson Four - So Much ToDo

In this lesson, we'll actually create a semi useful app, and maybe troll Ember.js a little. 

## Goal

We're going to create Ember.js's ToDo example in doTRoute.js.  Seriously, I ain't trolling.  I just thought it'd be nice to see the same app done two different ways so folks can solidly evaluate which framework works best for them and their business needs. 

## Functional Spec

The ToDo is a simple app that lists our what you need to do. Here the ToDo spec from the Ember site with some modifications to keep the active, completed language consistent (I'm a wicked fascist about specs like that)

1. It displays a list of todos for a user to see. This list will grow and shrink as the user adds and removes todos.
2. It accepts text in an input for entry of new todos. Hitting the enter key creates the new item and displays it in the list below.
3. It provides a checkbox to toggle between complete and active states for each todo. New todos start as active.
4. It displays the number of active todos and keeps this count updated as new todos are added and existing todos are completed.
5. It provides links for the user to navigate between lists showing all, active, and completed todos.
6. It provides a button to remove all completed todos and informs the user of the number of completed todos. This button will not be visible if there are no completed todos.
7. It provides a button to remove a single specific todo. This button displays as a user hovers over a todo and takes the form of a red X.
8. It provides a checkbox to toggle all existing todos between complete and active states. Further, when all todos are completed this checkbox becomes checked without user interaction.
9. It allows a user to double click to show a textfield for editing a single todo. Hitting the enter key or moving focus outside of this textfield will persist the changed text.
10. It retains a user's todos between application loads by using the browser's localstorage mechanism.

## Codin'

As with the other lessons, if you don't feel the AWESOME POWER that is codin', I've already set one up.  Give it a gander at [So Much ToDo](http://gaf3.github.io/dotroute/lessons/so-much-todo).

### Setup

Create a directory called so-much-todo with a js subdirectory. 

Then grab [jQuery](http://jquery.com/) and [doT.js](http://olado.github.io/doT/) from the respective places and place them in so-much-todo/js.

Then grab doTRoute.js from the repo [here](https://github.com/gaf3/dotroute/blob/master/src/doTRoute.js), and place it in so-much-todo/js. 

Next, grab the Ember files [style.css](http://gaf3.github.io/dotroute/lessons/so-much-todo/style.css) and [bg.png](http://gaf3.github.io/dotroute/lessons/so-much-todo/bg.png) place them in the so-much-todo directory. 

Finally create an index.html file in so-much-todo, which is basically stolen and "augmented" from Ember.js's site:

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <title>So Much ToDo!</title>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
        <section id="todoapp">
            <header id="header">
                <h1>todos</h1>
                <input type="text" id="new-todo" placeholder="What needs to be done?"/>
            </header>
            <section id="main">
                <ul id="todo-list">
                    <li class="completed">
                        <input type="checkbox" class="toggle" checked/>
                        <label>Learn doTRoute.js</label>
                        <button class="destroy"/>
                    </li>
                    <li>
                        <input type="checkbox" class="toggle" />
                        <label>...</label>
                        <button class="destroy"/>
                    </li>
                    <li>
                        <input type="checkbox" class="toggle" />
                        <label>Troll Ember.js</label>
                        <button class="destroy"/>
                    </li>
                </ul>
                <input type="checkbox" id="toggle-all" /> 
            </section>
            <footer id="footer">
                <span id="todo-count">
                    <strong>2</strong> todos left
                </span>
                <ul id="filters">
                    <li>
                        <a href="all" class="selected">All</a>
                    </li>
                    <li>
                        <a href="active">Active</a>
                    </li>
                    <li>
                        <a href="completed">Completed</a>
                    </li>
                </ul>
                <button id="clear-completed">
                    Clear completed (1)
                </button>
            </footer>
        </section>
        <footer id="info">
            <p>Double-click to edit a todo</p>
        </footer>
    </body>
</html>
```

This'll serve as a good starting point for what we want everything to look like.  Open up index.html in a browser to make sure everything checks out.  It should look like [this](http://gaf3.github.io/dotroute/lessons/so-much-todo/start.html). 

### API

doTRoute.js is for when most of the work is done via an API, typically RESTful, and you need to just make the pretty.  So looking at the functional requirements, we'll need an API that:

1. Return list of todos - all, active, and completed
2. Gives a count of todos - all, active, and completed
3. Creates a new todo from a text of the todo
4. Allows a todo to be updated, status and text
5. Allows all todos to be updated, at least status
6. Allows a todo to be deleted
7. Allows all completed todos to be deleted
8. All this is saved using browser local storage

Since the writing of such an API is beyond the scope of this lesson, I just whipped it up.  Grab [todo.api.js](http://gaf3.github.io/dotroute/lessons/so-much-todo/js/todo.api.js) and throw it in the so-much-todo/js directory.

In the API, a todo has the following properties:
- id - How to identify a todo, ie 5
- text - The text of the todo, "Get it done", etc.
- status - Whether the todo is "completed" or "active"

These are the functions we'll be using from the API:
- load() - Loads todos from local storage (there's save() too but it's called automatically when needed)
- list(status) - Returns array of todos matching status, or all if status is false
- count() - Returns object of counts, including completed, active, and total
- create(text) - Creates a new todo using text as text because yo dawg
- update(id,text,status) - Updates todo by id with text and/or status.  If id is false, all are updated
- destroy(id) - Delete todo by id
- purge() - Deletes all completed todos

Of course, I don't want to give you shite code, so I wrote unit tests verify these and all the internal functions.  You can give 'em a shot [here](http://gaf3.github.io/dotroute/lessons/so-much-todo/test/) and see the tests themselves [here](http://gaf3.github.io/dotroute/lessons/so-much-todo/test/test_todo.api.js).

### Templating

You can always start wherever with these things, but I'm feeling all templatey at the moment.  We're just going to use a single template because we really only have one view and I'm a proponent of only doing what you need to do to achieve success.  

Rip out everything in index.html's body tag and throw into a file called listing.html in the so-much-todo directory.  It should look like this:

```html
<section id="todoapp">
    <header id="header">
        <h1>todos</h1>
        <input type="text" id="new-todo" placeholder="What needs to be done?"/>
    </header>
    <section id="main">
        <ul id="todo-list">
            <li class="completed">
                <input type="checkbox" class="toggle" checked/>
                <label>Learn doTRoute.js</label>
                <button class="destroy"/>
            </li>
            <li>
                <input type="checkbox" class="toggle" />
                <label>...</label>
                <button class="destroy"/>
            </li>
            <li>
                <input type="checkbox" class="toggle" />
                <label>Troll Ember.js</label>
                <button class="destroy"/>
            </li>
        </ul>
        <input type="checkbox" id="toggle-all" /> 
    </section>
    <footer id="footer">
        <span id="todo-count">
            <strong>2</strong> todos left
        </span>
        <ul id="filters">
            <li>
                <a href="all" class="selected">All</a>
            </li>
            <li>
                <a href="active">Active</a>
            </li>
            <li>
                <a href="completed">Completed</a>
            </li>
        </ul>
        <button id="clear-completed">
            Clear completed (1)
        </button>
    </footer>
</section>
<footer id="info">
    <p>Double-click to edit a todo</p>
</footer>
```

Why .html when we're going to make it a template?  Well, it'll be mostly HTML, and most editors would rather render it like that.  Currently, I'm using an extension of .dot for my templates in honor of doT.js (with some editor changes), but I figured for someone starting out, best to just have what they already have work. 

As I've said before, use what works for you.  If there's a strong community preference (in the handful of people who actually know this framework exists) I'd be glad to set some standard. 

In any event, now add all the required JavaScript, including a yet created so-much-todo.js, to index.html so it looks like this:

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <title>So Much ToDo!</title>
        <link rel="stylesheet" href="style.css">
        <script src="js/jquery.js"></script>
        <script src="js/doT.js"></script>
        <script src="js/doTRoute.js"></script>
        <script src="js/todo.api.js"></script>
        <script src="js/so-much-todo.js"></script>
    </head>
    <body>
    </body>
</html>
```

Ok, time to put Humpty Dumpty back together again.  In our app, all we need to do is load up our new template files and create a route that renders it.  

Create a file called so-much-todo.js in so-much-todo/js (yo) and pimp it with this bling:

```javascript
SoMuch = new DoTRoute.Application();
SoMuch.ToDo = new todoAPI();
SoMuch.ToDo.load();

SoMuch.template("Listing",$.ajax({url: "listing.html", async: false}).responseText);

SoMuch.route("all","/","Listing");
```

Here's what we're doing:
- Creating an application named SoMuch
- Creating an API (from todo.api.js) to interact with todos and making it part of SoMuch
- Loading our saved todos from local storage (which don't exist yet, but will)
- Using ajax to load our listing template into our app's templates
- Creating a route that simply displays that template

Refresh index.html in your brower to make sure it still works.  Should look the same in the browser, with the source having less indenting. 

### Creating

For doing stuff, let's tackle creating first.  From our requirements, we need to be able to type a new todo in the top input text field, hit return and have it create a new todo. 

To do this, we need to respond when keys are pressed on that input.  We'll do that with a controller.  Here it is added to so-much-todo.js:

```javascript
SoMuch = new DoTRoute.Application();
SoMuch.ToDo = new todoAPI();
SoMuch.ToDo.load();

SoMuch.controller("Changes",null,{
    create: function(event) {
        if(event.keyCode == 13 && $(event.target).val().length) {
            this.application.ToDo.create($(event.target).val());
            this.application.refresh();
        }
    }
});

SoMuch.template("Listing",$.ajax({url: "listing.html", async: false}).responseText);

SoMuch.route("all","/","Listing");
```

Now modify the text input (note the id) in the listing.html template:

```html
<input 
    type="text" id="new-todo" placeholder="What needs to be done?" 
    onkeydown="SoMuch.controllers.Changes.create(event)" 
/>
```

How's how they work together.
- Every time you hit a key in that text box, our new create() function is called with an event containing
  - What key was pressed (keyCode)
  - What input triggered the event (target) 
- If the key pressed is enter (13) and there's something in the text field
  - Create a new todo using the api and the text from the input
  - Refreshes whatever the current route is

Refresh the page.  Type something in that top box and hit return.  It should disappear. 

How do we know it worked?  Easy.  In your console type:

```javascript
SoMuch.ToDo.todos
```

You should see a list with your new one it it.  Add a few more and check those as well. 

Wait a second.  We never tied our Changes controller to our Listing route.  Is there automagic afoot?

Nope. There's no need to tie them yet. A controller is just a bunch of related functions.  Its purpose is mainly good code organization.  We can call functions on it and have nothing to do with a route.  

The reason the refresh call works is that just reissues the current route in the application.  In doing so, we wipe the text box when we redisplay the page. 

Now we do need to eventuallty tie them together, which we'll do next. 

### Listing

From our requirements, we need to be able to list all todos, active todos, and completed todos.  So we should have the follow URLs and behaviors:
- / - List all todos
- /active/ - List all active todos
- /completed/ - List all completed todos

Let's start with the controller and routes first.  Make them look like this:

```javascript
SoMuch = new DoTRoute.Application();
SoMuch.ToDo = new todoAPI();
SoMuch.ToDo.load();

SoMuch.controller("Changes",null,{
    create: function(event) {
        if(event.keyCode == 13 && $(event.target).val().length) {
            this.application.ToDo.create($(event.target).val());
            this.application.refresh();
        }
    },
    all: function() {
        this.it = {
            todos: this.application.ToDo.list(),
            counts: this.application.ToDo.counts()
        };
        this.application.render(this.it);
    },
    some: function() {
        this.it = {
            todos: this.application.ToDo.list(this.application.current.path.status),
            counts: this.application.ToDo.counts()
        };
        this.application.render(this.it);
    }
});

SoMuch.template("Listing",$.ajax({url: "listing.html", async: false}).responseText);

SoMuch.route("all","/","Listing","Changes","all");
SoMuch.route("some","/{status:^(active|completed)$}/","Listing","Changes","some");
```

Here's what we did:
- The 'all' route now calls our controller's all() function when entered
- The all() function 
  - Gets all the todos and all the counts
  - Stores them to our controller context (it)
  - Renders the current template (listing) using the current context (it)
- The 'some' route 
  - Uses a regex to match '/' + either 'active' or 'completed' + '/'
  - Stores the result of that match to a path parameter called 'status'
  - Calls the some() function when entered
- The some() function 
  - Gets the todos matching the status parameter and all the counts 
  - Stores them to our controller context (it)
  - Renders the current template (listing) using the current context (it)

To make use of that new rendering context, let's modify the template.

In listing.html, update the todo-list to look like this:

```html
<ul id="todo-list">
    {{~it.todos :todo}}
    <li {{? todo.status == "completed" }}class="completed"{{?}}>
        <input 
            type="checkbox" class="toggle" 
            {{? todo.status == "completed" }}checked{{?}}
        />
        <label>{{=todo.text}}</label>
        <button class="destroy"/>
    </li>
    {{~}}
</ul>
```

Here's what it'll do now
  - Iterate over the todos in the current context (it) using doT.js's iteration (~)
  - Apply a class of 'completed' to list item (li) for completed todos using doT.js's conditionals (?)
  - Apply an attribute of checked to the checkboxes of completed todos using doT.js's conditionals (?)
  - Output the text of a todo as a label for each todo using doT.js's interpolation (=)

Then modify the footer:

```html
<footer id="footer">
    <span id="todo-count">
        <strong>{{=it.counts.active}}</strong> todo{{?it.counts.active > 1}}s{{?}} left
    </span>
    <ul id="filters">
        <li>
            <a 
                href="{{=SoMuch.link('all')}}" 
                {{?SoMuch.at('all')}}class="selected"{{?}}
            >All</a>
        </li>
        <li>
            <a 
                href="{{=SoMuch.link('some','active')}}" 
                {{?SoMuch.at('some','active')}}class="selected"{{?}}
            >Active</a>
        </li>
        <li>
            <a 
                href="{{=SoMuch.link('some','completed')}}" 
                {{?SoMuch.at('some','completed')}}class="selected"{{?}}
            >Completed</a>
        </li>
    </ul>
    <button id="clear-completed" onclick="SoMuch.controllers.Changes.purge()" >
        Clear completed ({{=it.counts.completed}})
    </button>
</footer>
```

Now we're:
  - Showing a count of active todos, and gets singulars and plurals right
  - Linking using our app's link() function by specifying the route name and parameter value
  - Conditionally setting the selected class using our app's at() function by specifying the route name and parameter value
  - Showing a count of completed todos on the clear-completed button

Refresh your index page.  Remeber those few you added before?  You should see them now.  The counts should be real too.  Plus clicking All, Active, and Completed should change what is listed.

If you're really itching to change the status, use the console to look at the id's of your todos with:

```javascript
SoMuch.ToDo.todos
```

Then change their status with:

```javascript
SoMuch.ToDo.update(<id>,null,"completed");
```

Make sure you refresh the page afterwards to see your change take effect. 

Or you can just do the next part. 

### Toggling

From our requirements, we need to be able toggle individual todos with their checkboxes.  We also need that top checkbox to be checked if all todos are completed.  Finally, we need to be able to click that checkbox and have all todos respond accordingly.  If that box is unchecked and we check it, then all todos should be completed.  If it's checked and we unchecked it, all todos need to  be active. 

We actually finished the routing in the last task, so all we need to do is controller and template changes.  Add this bad boy the controller after all the other functions (don't forget a comma above). 

```javascript
toggle: function(id,status) {
    this.application.ToDo.update(id,null,status);
    this.application.refresh();
}
```

Now we need to tie that to each todo's checkbox.  Add this onlick event to the todo-list:

```html
<input 
    type="checkbox" class="toggle" 
    onclick="SoMuch.controllers.Changes.toggle({{=todo.id}},'{{= todo.status == 'active' ? 'completed' : 'active'}}')" 
    {{? todo.status == "completed" }}checked{{?}}
/>
```

What we're doing here is saying
- When that checkbox is clicked, call our controller's toggle function
- Using the todo's id as the first argument
- Use some straight JavaScript and send the inverse of the current status as the second argument. 

Btw notice the quotes.  Using doT.js, Our goal is to produce something like 

```
    onclick="SoMuch.controllers.Changes.toggle(5,'completed')" 
```

So we have to have quotes wrapping our template command for the status, and since we're dealing with strings inside those commands, they need quotes too.  Since we're using double quotes when setting the onclick attribute, we have to wrap with single quotes outside doT.js.  

Also since my editor gets confused easily, I also used single quotes inside doT.js, but you don't have to.  You can use something other than EditPlus on Win7 via VM Fusion on a Mac while you're testing on Ubuntu via Virtual Box on that same Mac.  You know, be normal and pick a faction/OS, etc.  

We also need to via and update en masse.  Modify the toggle-all checkbox like so:

```html
<input 
    type="checkbox" id="toggle-all" 
    {{? it.counts.completed == it.counts.total }}checked{{?}}
    onclick="SoMuch.controllers.Changes.toggle(null,'{{= it.counts.completed == it.counts.total ? 'active' : 'completed'}}')"
 /> 
```

Our changes:
- If our total count is the same as the completed count then all are completed and this box should be checked
- If clicked, call toggle, but without an id (causing an update to all) 
- Send the status in the reverse of why the box is checked, if checked, send active.  If unchecked, send completed

Hit refresh and give it a shot. 

### Updating

Our requirements dictate that we can double click a todo and edit the text.  Let's do that now.

We're starting with the template changes first because it'll be easier to understand.  Heavily change the todo-list like so:

```html
<ul id="todo-list">
    {{~it.todos :todo}}
    <li {{? todo.status == "completed" }}class="completed"{{?}}>
        <div class="viewing">
            <input 
                type="checkbox" class="toggle" 
                onclick="SoMuch.controllers.Changes.toggle({{=todo.id}},'{{= todo.status == 'active' ? 'completed' : 'active'}}')" 
                {{? todo.status == "completed" }}checked{{?}}
            />
            <label ondblclick="SoMuch.controllers.Changes.edit(this)">{{=todo.text}}</label>
            <button class="destroy"/>
        </div>
        <div class="editing" style="display: none">
            <input 
                type="text" value="{{!todo.text}}" class='edit' 
                onkeydown="SoMuch.controllers.Changes.update(event,{{=todo.id}})"
                onblur="SoMuch.controllers.Changes.update(event,{{=todo.id}})"
            />
        </div>
    </li>
    {{~}}
</ul>
```

A lot happened here. 
- Our original listing was put into a div with a class of 'viewing'. We did this so it'll be easy to hide all that when we want to edit.
- There's a new div with a class of editing.  We'll be able to easily show this as we hide viewing.
- edit() on our controller is called when the label is double clicked.  This'll get things in motion in switching what's shown/hidden.
- There's a text field that comes pre loaded with the todos value and we used doT.js encoding command (!)
- That text field responds to keydown with udpate(), much like the new todo input we did earlier, though this also sends the id (needed for updating)
- We'll also respond to that text field losing focus (onblur) and call update() as well 

After that, add these two functions to our controller:

```javascript
edit: function(label) {
    $(label).parents("li").find(".viewing").hide();
    $(label).parents("li").find(".editing").show();
    $(label).parents("li").addClass("editing");
},
update: function(event,id) {
    if((event.keyCode == 13 || event.keyCode == null) && $(event.target).val().length) {
        this.application.ToDo.update(id,$(event.target).val());
        this.application.refresh();
    }
}
```

Pulling everything together:
- When the label is double clicked, the edit() function then
  - Goes up to the label's list item and tell the viewing div to hide and editing div to show
  - Goes up to the label's list item and adds the editing class to it
- When keys go down within that text field
  - If the keyCode is 13 (enter key) or null (onblur event) and we have something to update with (length)
    - Update using the id sent and the text of whatever trigger the event
    - Refresh the current route

If you think the class add on the edit() function is a little weird, it's because all this is stolen from Ember.js and that class was used to demonstrate attribute binding.  I'm not sure I would have done all the css and such that way if using doTRoute.js as a base, but hey, if the only weird thing from stealing a completely different framework example is an addClass call, we're doing pretty darn good. 

See if you're doing pretty darn good.  Refresh in your browser and see if that functionality works. 

### Deleting

Ok, we're almost done. First we need to be able to click the little x next to a todo and delete it.

Add this bad boy to your controller:

```javascript
destroy: function(id) {
    this.application.ToDo.destroy(id);
    this.application.refresh();
}
```

And then modify the list item in todo-list

```html
<button class="destroy" onclick="SoMuch.controllers.Changes.destroy({{=todo.id}})" />
```

Clicking that button calls destroy() on our controller with the id, which we then call destroy on the API with the id.

Refresh and try.  
 
### Clearing

Last one, even easier.

Controller:

```javascript
purge: function() {
    this.application.ToDo.purge();
    this.application.refresh();
}
```

Template:

```html
<button id="clear-completed" onclick="SoMuch.controllers.Changes.purge()" >
```

Click the button, call controller purge() which calls API purge() and done. 

Refresh and try.  If it works, you're done!

### Epilogue

Just to double check, your listing.html should look like this:

```html
<section id="todoapp">
    <header id="header">
        <h1>todos</h1>
        <input 
            type="text" id="new-todo" placeholder="What needs to be done?" 
            onkeydown="SoMuch.controllers.Changes.create(event)" 
        />
    </header>
    <section id="main">
        <ul id="todo-list">
            {{~it.todos :todo}}
            <li {{? todo.status == "completed" }}class="completed"{{?}}>
                <div class="viewing">
                    <input 
                        type="checkbox" class="toggle" 
                        onclick="SoMuch.controllers.Changes.toggle({{=todo.id}},'{{= todo.status == 'active' ? 'completed' : 'active'}}')" 
                        {{? todo.status == "completed" }}checked{{?}}
                    />
                    <label ondblclick="SoMuch.controllers.Changes.edit(this)">{{=todo.text}}</label>
                    <button class="destroy" onclick="SoMuch.controllers.Changes.destroy({{=todo.id}})" />
                </div>
                <div class="editing" style="display: none">
                    <input 
                        type="text" value="{{!todo.text}}" class='edit' 
                        onkeydown="SoMuch.controllers.Changes.update(event,{{=todo.id}})"
                        onblur="SoMuch.controllers.Changes.update(event,{{=todo.id}})"
                    />
                </div>
            </li>
            {{~}}
        </ul>
        <input 
            type="checkbox" id="toggle-all" 
            {{? it.counts.completed == it.counts.total }}checked{{?}}
            onclick="SoMuch.controllers.Changes.toggle(null,'{{= it.counts.completed == it.counts.total ? 'active' : 'completed'}}')"
         /> 
    </section>
    <footer id="footer">
        <span id="todo-count">
            <strong>{{=it.counts.active}}</strong> todo{{?it.counts.active > 1}}s{{?}} left
        </span>
        <ul id="filters">
            <li>
                <a 
                    href="{{=SoMuch.link('all')}}" 
                    {{?SoMuch.at('all')}}class="selected"{{?}}
                >All</a>
            </li>
            <li>
                <a 
                    href="{{=SoMuch.link('some','active')}}" 
                    {{?SoMuch.at('some','active')}}class="selected"{{?}}
                >Active</a>
            </li>
            <li>
                <a 
                    href="{{=SoMuch.link('some','completed')}}" 
                    {{?SoMuch.at('some','completed')}}class="selected"{{?}}
                >Completed</a>
            </li>
        </ul>
        <button id="clear-completed" onclick="SoMuch.controllers.Changes.purge()" >
            Clear completed ({{=it.counts.completed}})
        </button>
    </footer>
</section>
<footer id="info">
    <p>Double-click to edit a todo</p>
</footer>
```

And your so-much-todo/js/so-much-todo.js should look like this:

```javascript
SoMuch = new DoTRoute.Application();
SoMuch.ToDo = new todoAPI();
SoMuch.ToDo.load();

SoMuch.controller("Changes",null,{
    create: function(event) {
        if(event.keyCode == 13 && $(event.target).val().length) {
            this.application.ToDo.create($(event.target).val());
            this.application.refresh();
        }
    },
    all: function() {
        this.it = {
            todos: this.application.ToDo.list(),
            counts: this.application.ToDo.counts()
        };
        this.application.render(this.it);
    },
    some: function() {
        this.it = {
            todos: this.application.ToDo.list(this.application.current.path.status),
            counts: this.application.ToDo.counts()
        };
        this.application.render(this.it);
    },
    toggle: function(id,status) {
        this.application.ToDo.update(id,null,status);
        this.application.refresh();
    },
    edit: function(label) {
        $(label).parents("li").find(".viewing").hide();
        $(label).parents("li").find(".editing").show();
        $(label).parents("li").addClass("editing");
    },
    update: function(event,id) {
        if((event.keyCode == null || event.keyCode == 13) && $(event.target).val().length) {
            this.application.ToDo.update(id,$(event.target).val());
            this.application.refresh();
        }
    },
    destroy: function(id) {
        this.application.ToDo.destroy(id);
        this.application.refresh();
    },
    purge: function() {
        this.application.ToDo.purge();
        this.application.refresh();
    }
});

SoMuch.template("Listing",$.ajax({url: "listing.html", async: false}).responseText);

SoMuch.route("all","/","Listing","Changes","all");
SoMuch.route("some","/{status:^(active|completed)$}/","Listing","Changes","some");
```

## Conclusion

Well, congrats.  You've just completed you're first semi-useful doTRoute.js application!  Feel free to compare it to the one I made at [So Much ToDo](http://gaf3.github.io/dotroute/lessons/so-much-todo) if you haven't already.

You might want to compare with the same at [Ember.js](http://guides.emberjs.com/v1.10.0/getting-started/).  

With either tutorial, you should be able to answer these questions:
- How quickly was I able to complete the task?
- How well do I understand what's going on?
- How many new concepts did I have to learn?
- Would I want to dive into this code again?
- Would I be able to explain this code others?
- How confident am I in being able to estimate a similar project?
- Did I have fun?  Would I do this if I wasn't paid?
- What is that smell and where are my pants?

Keep in mind this isn't a completely fair comparision.  First, Ember.js uses its data lib, and we used our Todo API.  Second, Ember.js is responding to all sorts of events with data binding and doTRoute.js just responding to a few. 

You should notice that there's a lot less code with doTRoute.js.  That was my goal.  I wasn't seeing a need for all the event handling to justify the code cost of data binding.  When the business logic is server side, the client side has bundle events, lots of data going back and forth in bulk. 

You should also notice doTRoute.js isn't doing a whole lot.  Also my goal. I saw there was already a lot perfectly well functioning code out there so I didn't need to do much in doTRoute.js.  I'd rather use someone else's hard work than create yet another way of doing something long ago well solved. 

But as said before.  Use what works for you.  It's your butt on the line, not mine.  

Make sure you have pants. 