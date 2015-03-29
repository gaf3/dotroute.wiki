# Lesson Four - So Much ToDo

In this lesson, we'll actually create a semi useful app, and maybe troll Ember.js a little. 

## Goal

We're going to create Ember.js's ToDo example in doTRoute.js.  Seriously, I ain't trolling.  I just thought it'd be nice to see the same app done two different ways so folks can solidly evaluate which framework works best for them and their business needs. 

## Business Requirements

When starting a project, I find it best to have a solid set of business requirements which you can translate into a functional spec and use as a guide for decisions. But in this case since we're doing a comparison, we can start straight up with the functional spec.  Here the ToDO spec from the Ember site:

1. It displays a list of todos for a user to see. This list will grow and shrink as the user adds and removes todos.
2. It accepts text in an input for entry of new todos. Hitting the enter key creates the new item and displays it in the list below.
3. It provides a checkbox to toggle between complete and incomplete states for each todo. New todos start as incomplete.
4. It displays the number of incomplete todos and keeps this count updated as new todos are added and existing todos are completed.
5. It provides links for the user to navigate between lists showing all, incomplete, and completed todos.
6. It provides a button to remove all completed todos and informs the user of the number of completed todos. This button will not be visible if there are no completed todos.
7. It provides a button to remove a single specific todo. This button displays as a user hovers over a todo and takes the form of a red X.
8. It provides a checkbox to toggle all existing todos between complete and incomplete states. Further, when all todos are completed this checkbox becomes checked without user interaction.
9. It allows a user to double click to show a textfield for editing a single todo. Hitting the enter key or moving focus outside of this textfield will persist the changed text.
10. It retains a user's todos between application loads by using the browser's localstorage mechanism.

## Codin'

As with the other lessons, if you don't feel the awesome power that is the light of codin' today, I've already set one up.  Give it a gander at [So Much ToDo](http://gaf3.github.io/dotroute/lessons/so-much-todo).

### Setup

Create a directory called so-much-todo with a js subdirectory. 

Then grab [jQuery](http://jquery.com/) and [doT.js](http://olado.github.io/doT/) from the respective places and place them in so-much-todo/js.

Then grab doTRoute.js from the repo [here](https://github.com/gaf3/dotroute/blob/master/src/doTRoute.js), and place it in so-much-todo/js. 

Finally, grab the Ember files [style.css](http://emberjs.com.s3.amazonaws.com/getting-started/style.css) and [bg.png](http://emberjs.com.s3.amazonaws.com/getting-started/bg.png) place them in the so-much-todo directory. 

Finally create an index.html file in so-much-todo, which is basically stolen from Ember.js's site:

```html
<!doctype html>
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
        <input type="text" id="new-todo" placeholder="What needs to be done?" />
      </header>

      <section id="main">
        <ul id="todo-list">
          <li class="completed">
            <input type="checkbox" class="toggle">
            <label>Learn doTRoute.js</label><button class="destroy"></button>
          </li>
          <li>
            <input type="checkbox" class="toggle">
            <label>...</label><button class="destroy"></button>
          </li>
          <li>
            <input type="checkbox" class="toggle">
            <label>Productivity!</label><button class="destroy"></button>
          </li>
        </ul>

        <input type="checkbox" id="toggle-all">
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

This'll serve as a good starting point for what we want everything to look like.  Open up index.html in a browser to make sure everything checks out. 

### API

doTRoute.js is for when most of the work is done via and API and you need to just make the pretty.  So looking at the functional requirements, we'll need an API that:

1. Return list of todos - all, incomplete, and complete
2. Gives a count of todos - all, incomplete, and complete
3. Creates a new todo from a text of the todo
4. Allows a todo to be updated complete/incomplete
5. Allows all todos to be updated complete/incomplete, or change the text
6. Allows a todo to be deleted
7. Gives a count of todos
8. All this is saved using browser local storage

Since the writing of such an API is beyond the scope of this lesson, I just whipped it up.  Grab [todo.api.js](http://gaf3.github.io/dotroute/lessons/so-much-todo/js/todo.api.js) and throw it in the so-much-todo/js directory.

#### What it does

There's a lot in there, but we're only using some of the functionality externally. First a todo has the following properties:
- id - How to identify a todo, ie 5
- text - The text of the todo, "Get it done", etc.
- status - Whether the todo is "complete" or "incomplete"

And here's the API functions we care about
- load() - Loads todos from local storage (there's save() too but it's called automatically when needed)
- list(status) - Returns array of todos matching status, or all if status is null
- count() - Returns object of counts, including complete, incomplete, and total
- create(text) - Creates a new todo using text as text because yo dawg
- update(id,text,status) - Updates todo by id with text and/or status.  If id is null, all are updated
- destroy(id) - Delete todo by id
- purge() - Deletes all completed todos

Of course, I don't want to give you bum code, so I wrote unittests verify these and all the internal functions.  You can give it a shot [here](http://gaf3.github.io/dotroute/lessons/so-much-todo/test/) and see the tests themselves [here](http://gaf3.github.io/dotroute/lessons/so-much-todo/test/test_todo.api.js).

### Templating

You can always start wherever with these things, but I'm feeling templates at the moment.  We need to take that static mock up, split it up into useful parts, and breathe some life into them with some doT.js action. 

Since we really only have one page, we really only need one template.  This time, let's put our templates in separate files.

Every time we add a todo, update, whatevs, we'll need to refresh all the todos we're looking at.  So that list of todos is our only template. So rip out all this form the index.html body tag:

```html
<section id="todoapp">
  <header id="header">
    <h1>todos</h1>
    <input type="text" id="new-todo" placeholder="What needs to be done?" />
  </header>

  <section id="main">
    <ul id="todo-list">
      <li class="completed">
        <input type="checkbox" class="toggle">
        <label>Learn doTRoute.js</label><button class="destroy"></button>
      </li>
      <li>
        <input type="checkbox" class="toggle">
        <label>...</label><button class="destroy"></button>
      </li>
      <li>
        <input type="checkbox" class="toggle">
        <label>Productivity!</label><button class="destroy"></button>
      </li>
    </ul>

    <input type="checkbox" id="toggle-all">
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

and put in a separate file called todos.html in the so-much-todo directory. 

Then add all the required JavaScript, including a yet created so-much-todo.js, to index.html so it looks like this:

```html
<!DOCTYPE html>
<html>
    <head>
        <title>So Much ToDo!</title>
        <link rel="stylesheet" href="style.css">
        <script src="js/jquery.js"></script>
        <script src="js/doT.js"></script>
        <script src="js/doTRoute.js"></script>
        <script src="js/so-much-todo.js"></script>
    </head>
    <body>
    </body>
</html>
```

Ok, putting Humpty Dumpty bad together again.  In our app, all we need to do is load up our new template and create a route that renders it.  Here's how in so-much-todo.js:

```javascript
TodosApp = new DoTRoute.Application();

TodosApp.template("Todos",$.ajax({url: "todos.html", async: false}).responseText);
TodosApp.route("home","/","Todos");
```

We're just creating the application, using ajax to turn our one template file into a string, and then registering a route that renders that template. 

## Conclusion

Feel free to compare it to the one I made at [So Much ToDo](http://gaf3.github.io/dotroute/lessons/so-much-todo) if you haven't already.


